# Avoid a Full Rebuild of a Reused Replica After a Snapshot Purge

## Summary

When a V1 volume replica fails and Longhorn reuses it, the rebuild is meant to send only what changed. In some cases it sends the whole volume again, although the replica's data is intact.

The cause is a snapshot purge that runs on the healthy replicas while the replica is away. The purge merges a parent snapshot `P` into its child `C` and renames the result to `C`. The rebuild matches snapshot files by name, so it treats the replica's `P` as an extra disk, deletes it, and then finds that its old `C` differs from the merged `C` almost everywhere.

This enhancement makes two cooperating changes for V1 volumes:

1. **longhorn-manager** no longer purges snapshots before it rebuilds a *reused* replica, which removes the most common trigger. The purge stays when the volume is near a snapshot limit.
2. **longhorn-engine** replays the purge on the reused replica before the rebuild (it *folds* the replica's extra snapshots into their children) instead of deleting them, so the rebuild finds the same names on both sides and sends only the differences, whichever purge or snapshot change the healthy replicas made while the replica was away, as long as the replica's chain is an earlier copy of theirs (see the rules of the planner).

### Related Issues

- https://github.com/longhorn/longhorn/issues/11113

## Motivation

### Goals

- A reused V1 replica is rebuilt by sending only the data that changed while it was away, even if a snapshot purge, a snapshot deletion, or a new snapshot on the healthy replicas happened in that time. This holds when each snapshot that the replica lost on the healthy replicas was merged into a child that the replica also has; the other cases are in the non-goals.
- A failed rebuild attempt does not make the next attempt a full copy.

### Non-goals

- Snapshots that exist only on the healthy replicas and sit between a snapshot of the replica and its child. If the data of the replica's snapshot `P` went into such a snapshot `U` (source `U → R`, replica `P → R`), folding `P` into `R` would not make the chains equal, so `P` is not folded and the data of `U` is still sent in full, as before this enhancement. Likewise, a snapshot of the replica above the only snapshot that both sides have, whose data was merged into a snapshot the replica lacks, is deleted and sent again.
- V2 data engine volumes. The manager change applies to V1 volumes only; a V2 volume keeps the purge before the rebuild. Whether V2 has the same problem is not investigated.

## Proposal

The root cause is a purge on the healthy replicas that the failed replica did not see. Two changes address it at two points:

- **Prevent the common case (manager)**:
   The purge before a rebuild exists to reclaim space for an empty target. For a reused replica it is what renames the snapshot that holds the data. Skipping it keeps the chains of the healthy replicas and the reused replica aligned. The purge after the rebuild still runs.
- **Repair the chain for the common causes (engine)**:
   A user or recurring snapshot taken on top of the system snapshot, a snapshot deleted while the replica is away, or a skipped post-rebuild purge each make the healthy replicas merge and rename. The engine replays that merge on the reused replica, using the same operation the purge uses, before the rebuild compares the two sides.

### User Stories

#### Story 1 — a node fails and a rebuild is interrupted

A 400 GB volume has a replica on a node that is rebooted. Longhorn reuses the replica when the node returns. The first rebuild attempt fails (for example the target process restarts). Without this enhancement, the next attempt runs a purge on the healthy replicas first. That purge renames the system snapshot that the failed attempt left, the rebuild then deletes the replica's valid copy, and the full 400 GB is sent again.

With this enhancement, the next attempt skips that purge. The retry sends only the data written since, and a failed attempt does not turn the next one into a full copy.

#### Story 2 — snapshots change while a replica is away

While a replica is down for maintenance, a recurring job takes a snapshot and its retention deletes an older one. On return, the replica holds a snapshot that the healthy replicas have merged into its child.

Without this enhancement, the rebuild deletes that snapshot and resends the merged data. With it, the engine folds the same snapshot on the replica first, and the rebuild sends about the new data only.

### User Experience In Detail

No user action, setting, CRD field or UI change is needed. The user sees a shorter rebuild and less network and disk write volume.

When a volume is near a snapshot limit, nothing changes for the user: the purge still runs before the rebuild.

### API changes

- **Sync agent gRPC (`longhorn/types`, `protobuf/ptypes/syncagent.proto`)**: one new RPC.

  ```proto
  rpc SnapshotRemoveLocal(SnapshotRemoveLocalRequest) returns (google.protobuf.Empty) {}

  // SnapshotRemoveLocalRequest removes one snapshot disk of the replica of this sync agent:
  // It marks the disk as removed, coalesces it into its only child and replaces the child with the result.
  message SnapshotRemoveLocalRequest {
    string name = 1;
  }
  ```

  Status codes: `Aborted` when the removal started and ended with an error, `FailedPrecondition` when it is refused (for example another purge or removal is running), `Unimplemented` from an older sync agent.

## Design

### Implementation Overview

#### Root cause in short

```txt
healthy replica, while the target is away:   target (reused), unchanged:
  purge: P merged into C, result named C       P (holds the data) -> C (small) -> head
  P is gone:  C(merged) -> head
rebuild matches files by name:
  P is only on the target  -> "extra disk", deleted
  C differs almost entirely -> the whole file is read, sent and written
```

A purge can run while a replica is away for three reasons:

| Trigger | Mechanism |
| --- | --- |
| A failed rebuild attempt | Each rebuild takes its own system snapshot. The purge after a rebuild starts only after a successful `ReplicaAdd`, so after a failed attempt that system snapshot is still there. The next attempt runs the purge before the rebuild (`auto-cleanup-system-generated-snapshot`, default true), which merges and renames it on the healthy replicas only. |
| The post-rebuild purge was skipped | The concurrent-purge limit, or a failure to start it, leaves the extra system snapshot. The next purge renames it. |
| A snapshot appears on top of the system snapshot, or a snapshot is deleted | A user or recurring snapshot on top gives the system snapshot a snapshot child, so the next purge renames it. A user snapshot deleted on the healthy replicas is merged into its child the same way. |

In the normal path (a successful rebuild, the post-rebuild purge ran, nothing on top) the old system snapshot is already merged on every replica and reuse works.

#### Skip the purge before the rebuild of a reused V1 replica (longhorn-manager)

`EngineController.runRebuild` skips the purge before the rebuild when `shouldSkipPreRebuildPurge` is true:

```go
skip = engine is V1  &&  isReusedReplicaRebuild(replica)  &&  !isSnapshotCapacityReached(engine, hasBackingImage)
```

- **Reused replica** `isReusedReplicaRebuild`:
   The replica is rebuilding and `Spec.LastHealthyAt != ""`.
   A fresh replacement also starts with `RebuildRetryCount` at the maximum, so the count alone cannot tell the two apart. A fresh replacement has no data to keep, so it keeps the purge.
- **Capacity guard**:
   The rebuild starts by taking a snapshot, and the engine refuses it when the volume is at a limit. The rebuild then fails before it reaches the purge after it, so nothing ever frees room. The purge that was skipped is the one that could make room, so the skip is a prediction and the purge is **kept** when the manager cannot rule a refusal out:
  - the snapshot count reached `SnapshotMaxCount`, counting the backing file of a backing-image volume as one more snapshot;
  - the head file does not fit in what is left of `SnapshotMaxSize` (a backing image, or a size that cannot be read, counts as reached);
  - the global limit `MaxSnapshotNum` (250), counting the backing file;
  - the snapshot listing failed (`SnapshotsError`) or has no volume head yet.
- **Retry after a refusal**:
   If the engine still refuses the rebuild snapshot with one of the three known capacity messages (`isSnapshotCapacityError`), the manager purges and calls `ReplicaAdd` once more. The engine checks capacity before it changes the replica, so the retry starts from the same state. The engine owner is checked before that purge and again after its wait, so a node that no longer owns the engine never purges on the healthy replicas. This is the same pattern as the check before the first `ReplicaAdd`.

The purge after a successful rebuild is unchanged.

#### Fold the target-only snapshots instead of deleting them (longhorn-engine)

`Task.foldTargetOnlySnapshots` runs in `AddReplica` before `ReplicaPrepareRebuild`, so it does not hold the controller lock while data is written. It reads the snapshot maps of one read-write replica and read-only replica of the target, asks the planner which target snapshots to fold, and folds them on the target, in order. It changes only the target.

**Planner** `types.GetFoldableExtraSnapshots(fromSourceSnaps, toTargetSnaps)` returns the snapshots that a rebuild may fold.
A target snapshot is foldable when:

- Its name is not on the source.
- It has exactly one child.
- That child is a snapshot that is on the source (the volume head and the backing file are not in the maps, so they never qualify).
- On the source, the parent of that child is not a snapshot that the replica lacks. A name shared with the source does not prove that the source merged the snapshot into that child: if the source has a snapshot `U` between them (source `U → R`, replica `P → R`), the data of `P` is in `U`, and folding `P` into `R` would still leave `U` to be sent in full. Such a snapshot is not folded and is left to `removeExtraDisks`.

This is the same rule that the replica's own purge uses `processPrepareRemoveDisks`:

- A snapshot with exactly one child is coalesced into it.
- A leaf is removed
- A snapshot with several children is skipped.
  
When the replica's chain is an earlier copy of the healthy replicas' chain (the replica was one of them before it failed), a purge can only have merged such a snapshot into that one child, and a snapshot that the healthy replicas created later sits above that child, never between the two. The last rule above rejects the case where that does not hold, so folding the snapshot on the target reproduces the result of the healthy replicas. After each fold the planner applies the result to a copy of the chain before it looks at the next snapshot, so a chain of purged system snapshots folds in order. Leaves, snapshots with several children and snapshots whose child is also target-only are left to `removeExtraDisks`.

**RPC** `SnapshotRemoveLocal(name)` on the sync agent of the target marks one snapshot as removed and coalesces it into its only child, using the purge lock, so it cannot overlap a purge. The merged file keeps the child's name. The normal sync then compares the file with the source's, and only the differing ranges are sent.

**Fail closed.** The sync agent keeps folding after the caller gave up (a deadline or a lost connection), because the removal does not use the RPC context. So a failure must never lead to deleting the snapshot that is being written:

| Result of the fold | What the rebuild does |
| --- | --- |
| Success | continues with the normal rebuild |
| `Unimplemented` (old sync agent) | logs, falls back to the previous behavior: `removeExtraDisks` deletes the extra snapshots and the data is sent again |
| `Aborted` (the removal started and ended with an error) | the same fallback; nothing is running on the replica |
| Any other error, including a deadline, a lost connection, `FailedPrecondition` and a transport `Unknown` | **fails the rebuild**, so it is retried. Every retry must establish that no fold is running before extra-disk cleanup and prevent a fold from starting during cleanup, even if snapshot discovery fails or produces no fold candidates. If this cannot be established, the retry must fail without deleting or syncing snapshot data. |

The sync agent answers a removal that started and ended with an error with `Aborted`, which the gRPC transport never produces, so it can be told apart from a transport `Unknown`.

#### Why both changes

| | Manager skip | Engine fold |
| --- | --- | --- |
| Needs new images of | longhorn-manager | longhorn-engine in the instance manager (the fold runs in the instance manager process) |
| Prevents | the purge before the rebuild from renaming the system snapshot (failed attempt, the reporter's case) | any merge that the healthy replicas did while the replica was away, including a user snapshot on top, a deleted snapshot, a skipped post-rebuild purge, or the post-rebuild purge that follows another replica's rebuild |
| Alone | small, easy to backport; leaves the other triggers | repairs every trigger but still needs the capacity guard if the pre-purge is kept |
| Risk | a volume at a snapshot limit cannot rebuild unless the guard keeps the purge | a failed fold must not lose data (fail closed) |

The fold was not run without the manager skip. Running the cases without the skip would show whether the capacity guard could be dropped; that is left as a possible simplification

### Test plan

- Node reboot:  
   Reboot the node of a replica or hold its agent down for a few minutes.  
   Expect: Replica reused after the node returns. Depend on the healthy replica.  
   Original: Full resend.  
- Plain write while away:  
   Fail a replica, write 100 MiB, let it rebuild.  
   Expect: About 100 MiB received; no Removed extra disks; pre-purge skipped in the manager log.  
   Original: Whole volume may be resent.
- User snapshot on top:  
   Fail a replica (contain 2 GiB data), write 100 MiB, take a user snapshot, rebuild.  
   Expect: About 100 MiB.  
   Original: About 2 GiB.

### Upgrade strategy

- **Both the instance-manager image and the volume's engine image must include the changes.**
  - Rebuild orchestration runs in the instance-manager process, but the replica launches its sync agent from the engine executable. Updating either image alone does not enable folding end to end.
- **Mixed versions retain the previous behavior wherever folding is unavailable.**
  - An old instance-manager orchestrator does not issue the fold RPC. A new orchestrator with an old replica engine receives `Unimplemented` from the sync agent and falls back to `removeExtraDisks`. Independently, a new manager can still skip the pre-rebuild purge for eligible reused replicas.

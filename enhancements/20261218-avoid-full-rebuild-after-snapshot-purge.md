# Avoid a Full Rebuild of a Reused Replica After a Snapshot Purge

## Summary

When a replica of a V1 or V2 volume fails and Longhorn reuses it, the rebuild is meant to send only what changed. In some cases it sends the whole volume again, although the replica's data is intact.

The cause is a snapshot purge that runs on the healthy replicas while the replica is away. The purge merges a parent snapshot `P` into its child `C` and renames the result to `C` (on V1 the engine merges the files, on V2 the purge deletes the system snapshot `P` and its child `C` takes over the clusters). The rebuild matches snapshots by name, so it treats the replica's `P` as an extra disk, deletes it, and then finds that its old `C` differs from the merged `C` almost everywhere.

The most common purge of this kind is the one that **longhorn-manager itself starts before it rebuilds a replica**. This enhancement makes longhorn-manager skip that purge when it rebuilds a *reused* replica, on both data engines. If a V1 engine refuses the rebuild because the volume is at a snapshot limit, the manager purges then and retries once. The purge after a successful rebuild is unchanged.

Repairing the replica's chain in **longhorn-engine** (folding the replica's extra snapshots into their children instead of deleting them) would also cover the purges that the manager does not start. That is a larger change, and it is **not part of this enhancement**. It is tracked as a separate improvement (see the non-goals).

### Related Issues

- https://github.com/longhorn/longhorn/issues/11113

## Motivation

### Goals

- A reused replica of a V1 or V2 volume is not rebuilt in full because of the snapshot purge that the manager starts before the rebuild. This includes the retry after a failed rebuild attempt, which is the case in the report.
- A failed rebuild attempt does not make the next attempt a full copy.
- A volume that is at a snapshot limit keeps rebuilding: the engine refuses the rebuild snapshot, the manager purges and adds the replica again.

### Non-goals

- **Folding the replica's extra snapshots in longhorn-engine.** The engine could replay on the reused replica the merge that the healthy replicas made (a new sync agent RPC and a step in `AddReplica` before the rebuild). It would remove the full copy for every purge that happens while the replica is away, including the ones below. It changes the engine, the sync agent protocol and the instance manager image, so it is left to a separate improvement ticket.
- **Purges that the manager does not start before the rebuild.** The skip does not stop a purge that runs on the healthy replicas for another reason while the replica is away, for example:
  - a snapshot that a user or a recurring job deletes on the healthy replicas (the deletion merges it into its child);
  - the purge that follows the rebuild of another replica of the same volume.
- The checksum that a purge invalidates (a pruned snapshot is read in full on both sides although less is sent) is a separate topic.
- **The `local` data engine.** A `local` volume has a single replica and no rebuild, so the purge skip does not apply to it and its behavior does not change.

## Proposal

The root cause is a purge on the healthy replicas that the failed replica did not see. The manager starts one such purge on its own: the purge before a rebuild.

That purge exists to reclaim space before a rebuild. This pays off for an empty replacement replica. For a reused replica it is what renames the snapshot that holds the data. Skipping it keeps the snapshot chains of the healthy replicas and the reused replica aligned, so the rebuild finds the same names on both sides and sends only the differences. The purge after the rebuild still runs, when all replicas have the same chain.

The manager does not predict the snapshot capacity. If a V1 engine refuses the snapshot that starts the rebuild because the volume is at a limit, the manager purges and adds the replica again once (see the retry below). The refusal happens before the engine changes anything, so the failed attempt is cheap. A V2 engine does not refuse the rebuild snapshot for capacity.

### User Stories

#### Story 1 — a node fails and a rebuild is interrupted

A 400 GB volume has a replica on a node that is rebooted. Longhorn reuses the replica when the node returns. The first rebuild attempt fails (for example the target process restarts). Without this enhancement, the next attempt runs a purge on the healthy replicas first. That purge renames the system snapshot that the failed attempt left, the rebuild then deletes the replica's valid copy, and the full 400 GB is sent again. The second purge will cause the full rebuild.

With this enhancement, the next attempt skips that purge. The retry sends only the data written since, and a failed attempt does not turn the next one into a full copy.

#### Story 2 — a snapshot is taken while a replica is away

While a replica is down, a recurring job takes a snapshot on top of the volume's last system snapshot. Without this enhancement, the purge before the rebuild gives that system snapshot a snapshot child, renames it on the healthy replicas, and the rebuild sends the merged data again. With it, the purge does not run before the rebuild, the names still match, and only the new data is sent.

(If the same job also *deletes* an older snapshot on the healthy replicas while the replica is away, that deletion is a purge that this enhancement does not prevent. See the non-goals.)

### User Experience In Detail

No user action, setting, CRD field or UI change is needed. The user sees a shorter rebuild and less network and disk write volume.

When a V1 volume is at a snapshot limit, the first attempt to add the replica is refused, and the purge and the second attempt follow. The user sees one extra "Start rebuilding" event and a warning in the manager log, and the rebuild succeeds as it did before.

### API changes

None.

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

A purge can run while a replica is away for three reasons. The last column says what this enhancement does about each.

| Trigger | Mechanism | Covered here |
| --- | --- | --- |
| A failed rebuild attempt | Each rebuild takes its own system snapshot. The purge after a rebuild starts only after a successful `ReplicaAdd`, so after a failed attempt that system snapshot is still there. The next attempt runs the purge before the rebuild (`auto-cleanup-system-generated-snapshot`, default true), which merges and renames it on the healthy replicas only. | Yes. The purge before the rebuild is skipped. |
| The post-rebuild purge was skipped | The concurrent-purge limit, or a failure to start it, leaves the extra system snapshot. The next purge renames it. | Yes, when that next purge is the one before the rebuild. |
| A snapshot appears on top of the system snapshot, or a snapshot is deleted | A user or recurring snapshot on top gives the system snapshot a snapshot child, so the next purge renames it. A user snapshot deleted on the healthy replicas is merged into its child the same way, by the purge that the deletion starts. | Only the purge before the rebuild is prevented. A purge that the deletion itself starts, or that follows another replica's rebuild, still renames. |

In the normal path (a successful rebuild, the post-rebuild purge ran, nothing on top) the old system snapshot is already merged on every replica and reuse works.

#### Skip the purge before the rebuild of a reused replica (longhorn-manager)

`EngineController.runRebuild` skips the purge before the rebuild when `shouldSkipPreRebuildPurge` is true. It is evaluated once per rebuild, only when `auto-cleanup-system-generated-snapshot` is on (with the setting off, no purge runs before the rebuild anyway):

```go
func shouldSkipPreRebuildPurge(r *longhorn.Replica, e *longhorn.Engine) bool {
   // The local data engine has one replica and no rebuild and is not covered, and keeps the purge.
   if types.IsDataEngineLocal(e.Spec.DataEngine) {
      return false
   }
   // Only a reused replica has data that is worth keeping in sync.
   return isReusedReplicaRebuild(r)
}
```

The skip needs one condition besides the engine type. If it fails, the purge runs before the rebuild exactly as it did before this enhancement. The snapshot capacity is not part of the decision (see "Why the capacity is not predicted").

The function covers V1 and V2 volumes. The problem is the same on both engines: the rebuild matches the snapshots of the target by name, deletes the ones that the source does not have, and sends again a snapshot that the purge changed. On V2 this is `RebuildingDstStart` (it deletes the lvols that are not in the source list) and `rebuildingDstShallowCopyPrepare` (a snapshot is reused only when its timestamp, actual size and checksum equal the source's; a purge clears the checksum and changes the size of the child). The V2 analysis comes from reading `longhorn-spdk-engine`. It is not measured on a cluster yet.

**What V2 saves depends on the checksum.** The target reuses a V2 snapshot only when its checksum equals the source's, so the skip saves traffic only for snapshots that already have a checksum. A reviewer measured two cases on a V2 volume: with the data in a hashed user snapshot over an empty system snapshot, the target received 4260 MiB before this change and 105 MiB with it; with the data in an unhashed system snapshot, both sent about 4.3 GiB again. The skip does not remove a full copy in the second case. It only stops the purge from making the first case worse.

**Summary of the scope:**

| | V1 | V2 | local |
|---|---|---|---|
| The pre-rebuild purge is skipped for a reused replica | yes | yes | no (one replica, no rebuild) |
| The snapshot capacity is predicted | no | no | n/a |
| The retry after a capacity refusal | yes | no, a V2 rebuild is never refused for capacity | n/a |
| Traffic saved | the files that match by name | only the snapshots that already have a checksum | n/a |

##### Condition 1: the replica is reused

`isReusedReplicaRebuild(r)` is `IsRebuildingReplica(r) && r.Spec.LastHealthyAt != ""`, where `IsRebuildingReplica` is `RebuildRetryCount != 0 && HealthyAt == "" && FailedAt == ""`.

| Replica | `IsRebuildingReplica` | `LastHealthyAt` | Result |
| --- | --- | --- | --- |
| A failed replica that is being reused | true | set (it was read/write once) | reused, skip |
| A fresh replacement replica | true | empty | not reused, purge kept |
| A healthy or failed replica that is not rebuilding | false | any | not reused, purge kept |

`RebuildRetryCount` cannot tell the first two apart, because a fresh replacement is also created with the count at its maximum. `LastHealthyAt` can: a fresh replacement was never read/write, so it has no data to keep, and the purge before its rebuild does no harm and frees space as before.

##### Why the capacity is not predicted

The rebuild starts by taking a snapshot, and a V1 engine refuses it when the volume is at a limit (the snapshot count, the snapshot size, or the maximum of 250 disks). The rebuild then fails before it reaches the purge after it, so nothing frees room. An earlier version of this enhancement predicted the refusal from the snapshot listing of the engine status and kept the purge when it could not rule one out. That prediction copies the rules of `canDoSnapshot` in longhorn-engine (the backing file counted as a snapshot, the size summed along the head chain, removed snapshots counted for the total), and every review found another miscount. It is not needed: the engine checks the capacity before it changes the replica, so the refused attempt costs one call, and the retry below gives the same result as the purge that used to run first. The retry then is the only safeguard, and it relies on `isSnapshotCapacityError` to match the engine's messages (see the retry below and the test plan).

##### What the skip path still does

- **It waits for a purge that is already running (V1)**:  
   Skipping the purge must not skip the wait. A purge that is already running on the healthy replicas (for example the one after the rebuild of another reused replica) coalesces and renames their snapshots, and a rebuild that starts under it fails verification and is retried. The skip path therefore waits until no replica of the engine reports a running purge, with the same checks as the wait after starting a purge (the engine is still running and owned by this node, the replica address is unchanged, a timeout), but starts no purge of its own. It waits one poll interval before the first read, even when nothing is running, so the wait is the same as the one before a purge that the manager starts.  
   The wait reads the purge status **from the engine through the proxy on every tick**, not from the engine CR. The engine monitor refreshes the CR only every few seconds, and it keeps the previous status when a request fails, so the CR can show "not purging" while a purge that started a moment ago is running. A status that cannot be read defers the rebuild: a failed request, a replica that cannot be asked (an error with an empty state), or a state that is still in progress keeps the wait going until the timeout. A replica whose last purge failed (state `error`) does not block, because nothing is running. The wait before a purge that the manager starts uses the same read.  
   **V2 does not wait.** The V2 instance manager does not implement the purge status yet (`SnapshotPurgeStatus` returns an empty map), so a wait would only delay the rebuild by `2 * EnginePollInterval` (10 seconds). The purge call of V2 is synchronous and holds the engine lock, so a rebuild never starts in the middle of a purge; see the non-goals for the case that the purge ends just before. When the V2 purge status is implemented, the wait can be enabled for V2 as well.
- **It retries once after a refusal (V1)**:  
   If the V1 engine still refuses the rebuild snapshot with one of the three known capacity messages (`isSnapshotCapacityError`: `is equal or larger than snapshotMaxCount`, `snapshot count total is already too big`, `is not enough for head file`), the manager purges and calls `ReplicaAdd` once more. The engine checks capacity before it changes the replica (`canDoSnapshot` runs before the snapshot of `addReplicaNoLock`; `Task.AddReplica` only runs idempotent checks before it), so the retry starts from the same state. The engine owner is checked before that purge and again after its wait, so a node that no longer owns the engine never purges on the healthy replicas. This is the same pattern as the check before the first `ReplicaAdd`.  
   A V2 rebuild has no such retry, and needs none: the V2 engine does not refuse the rebuild snapshot for capacity.

The purge after a successful rebuild is unchanged.

#### What this enhancement does not change

- The engine: a rebuild still deletes the extra snapshots of the target (`removeExtraDisks`) and sends the differences.
- The checksum handling of a purge.

### Test plan

Measure the data received by the target instance manager, and read the manager log for the skip message. Each case needs a volume with a reused replica. Run the node reboot, plain write and failed attempt cases on a V1 volume **and** on a V2 volume (V2 with fast replica rebuild enabled, so that the target can reuse its intact snapshots).

On V2, run each case twice: with the data in a user snapshot that has a checksum, and with the data in a system snapshot that has none. Expect a small transfer in the first run; the second run may still send the data again (see "What V2 saves depends on the checksum").

- Node reboot:  
   Reboot the node of a replica or hold its agent down for a few minutes.  
   Expect: the replica is reused after the node returns; about the written data is sent; "Skipping snapshot purge before rebuilding" in the manager log.  
   Original: full resend.
- Plain write while away:  
   Fail a replica, write 100 MiB, let it rebuild.  
   Expect: about 100 MiB received; no `Removed extra disks`; the pre-rebuild purge is skipped.  
   Original: the whole volume may be resent.
- Failed attempt:  
   Fail a replica, write data, kill the target instance manager during the rebuild, let the next attempt run.  
   Expect: no full copy over the two attempts.  
   Original: the next attempt purges first and resends the volume.
- User snapshot on top:  
   Fail a replica (holding 2 GiB), write 100 MiB, take a user snapshot, rebuild.  
   Expect: about 100 MiB.  
   Original: about 2 GiB.
- Fresh replacement keeps the purge:  
   Delete a replica so that a replacement is created, rebuild.  
   Expect: the purge runs before the rebuild as before.
- Volume at a snapshot limit (V1):  
   Set `snapshotMaxCount` so that the count is reached, fail a replica, rebuild.  
   Expect: the first `ReplicaAdd` is refused, the manager logs "The engine refused the snapshot of the rebuild", purges, adds the replica again, and the rebuild succeeds. This case is required: it confirms that `isSnapshotCapacityError` matches the message that arrives through the instance manager. Repeat it for the size limit (`snapshotMaxSize`) and for a volume with a backing image. On V2 the rebuild is not refused, so no purge runs and the rebuild succeeds.
- Not covered (documents the limit):  
   Fail a replica, delete a user snapshot on the healthy replicas, rebuild.  
   Expect: the data of the merged snapshot may be resent. This is the case for the engine improvement.

The earlier runs of the same cases were made on V1 with the manager skip **and** the engine fold together. The manager skip alone was not measured, and V2 was not measured at all, so the expected values above are to be confirmed by these runs.

### Upgrade strategy

- **Only the longhorn-manager image changes.** The skip, the retry and the wait are all in the manager, for both data engines. No engine image, instance manager image, CRD field or setting is involved, and no upgrade ordering applies.

# Avoid a Full Rebuild of a Reused Replica After a Snapshot Purge

## Summary

When a V1 volume replica fails and Longhorn reuses it, the rebuild is meant to send only what changed. In some cases it sends the whole volume again, although the replica's data is intact.

The cause is a snapshot purge that runs on the healthy replicas while the replica is away. The purge merges a parent snapshot `P` into its child `C` and renames the result to `C`. The rebuild matches snapshot files by name, so it treats the replica's `P` as an extra disk, deletes it, and then finds that its old `C` differs from the merged `C` almost everywhere.

The most common purge of this kind is the one that **longhorn-manager itself starts before it rebuilds a replica**. This enhancement makes longhorn-manager skip that purge when it rebuilds a *reused* V1 replica. The purge stays when the volume is near a snapshot limit, and the purge after a successful rebuild is unchanged.

Repairing the replica's chain in **longhorn-engine** (folding the replica's extra snapshots into their children instead of deleting them) would also cover the purges that the manager does not start. That is a larger change, and it is **not part of this enhancement**. It is tracked as a separate improvement (see the non-goals).

### Related Issues

- https://github.com/longhorn/longhorn/issues/11113

## Motivation

### Goals

- A reused V1 replica is not rebuilt in full because of the snapshot purge that the manager starts before the rebuild. This includes the retry after a failed rebuild attempt, which is the case in the report.
- A failed rebuild attempt does not make the next attempt a full copy.
- A volume that is near a snapshot limit keeps rebuilding as before: the purge still runs there.

### Non-goals

- **Folding the replica's extra snapshots in longhorn-engine.** The engine could replay on the reused replica the merge that the healthy replicas made (a new sync agent RPC and a step in `AddReplica` before the rebuild). It would remove the full copy for every purge that happens while the replica is away, including the ones below. It changes the engine, the sync agent protocol and the instance manager image, so it is left to a separate improvement ticket.
- **Purges that the manager does not start before the rebuild.** The skip does not stop a purge that runs on the healthy replicas for another reason while the replica is away, for example:
  - a snapshot that a user or a recurring job deletes on the healthy replicas (the deletion merges it into its child);
  - the purge that follows the rebuild of another replica of the same volume.

  If such a purge renames a snapshot that the replica still holds, the rebuild resends its data, as before this enhancement.
- **V2 data engine volumes.** The change applies to V1 volumes only; a V2 volume keeps the purge before the rebuild. Whether V2 has the same problem is not investigated.
- The checksum that a purge invalidates (a pruned snapshot is read in full on both sides although less is sent) is a separate topic.

## Proposal

The root cause is a purge on the healthy replicas that the failed replica did not see. The manager starts one such purge on its own: the purge before a rebuild.

That purge exists to reclaim space before a rebuild. This pays off for an empty replacement replica. For a reused replica it is what renames the snapshot that holds the data. Skipping it keeps the snapshot chains of the healthy replicas and the reused replica aligned, so the rebuild finds the same names on both sides and sends only the differences. The purge after the rebuild still runs, when all replicas have the same chain.

The skip is a prediction that the engine can still take the snapshot that the rebuild starts with. The manager therefore keeps the purge whenever it cannot rule out a refusal (see `shouldSkipPreRebuildPurge`), and it purges and retries once if the engine refuses after all.

### User Stories

#### Story 1 — a node fails and a rebuild is interrupted

A 400 GB volume has a replica on a node that is rebooted. Longhorn reuses the replica when the node returns. The first rebuild attempt fails (for example the target process restarts). Without this enhancement, the next attempt runs a purge on the healthy replicas first. That purge renames the system snapshot that the failed attempt left, the rebuild then deletes the replica's valid copy, and the full 400 GB is sent again. The second purge will cause the full rebuild.

With this enhancement, the next attempt skips that purge. The retry sends only the data written since, and a failed attempt does not turn the next one into a full copy.

#### Story 2 — a snapshot is taken while a replica is away

While a replica is down, a recurring job takes a snapshot on top of the volume's last system snapshot. Without this enhancement, the purge before the rebuild gives that system snapshot a snapshot child, renames it on the healthy replicas, and the rebuild sends the merged data again. With it, the purge does not run before the rebuild, the names still match, and only the new data is sent.

(If the same job also *deletes* an older snapshot on the healthy replicas while the replica is away, that deletion is a purge that this enhancement does not prevent. See the non-goals.)

### User Experience In Detail

No user action, setting, CRD field or UI change is needed. The user sees a shorter rebuild and less network and disk write volume.

When a volume is near a snapshot limit, nothing changes for the user: the purge still runs before the rebuild.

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

#### Skip the purge before the rebuild of a reused V1 replica (longhorn-manager)

`EngineController.runRebuild` skips the purge before the rebuild when `shouldSkipPreRebuildPurge` is true. It is evaluated once per rebuild, only when `auto-cleanup-system-generated-snapshot` is on (with the setting off, no purge runs before the rebuild anyway):

```go
func shouldSkipPreRebuildPurge(r *longhorn.Replica, e *longhorn.Engine, hasBackingImage bool) bool {
   return !types.IsDataEngineV2(e.Spec.DataEngine) &&
      isReusedReplicaRebuild(r) &&
      !isSnapshotCapacityReached(e, hasBackingImage)
}
```

All three conditions must hold. If anyone fails, the purge runs before the rebuild exactly as it did before this enhancement. Every condition is built so that **doubt keeps the purge**: a wrong "do not skip" costs only the old behavior, a wrong "skip" can make a rebuild fail.

##### Condition 1: the engine is a V1 engine

`!types.IsDataEngineV2(e.Spec.DataEngine)`

The rename-on-purge problem was analysed and tested for V1 only. A V2 volume keeps the purge before the rebuild. Whether V2 needs the same change is not investigated.

##### Condition 2: the replica is reused

`isReusedReplicaRebuild(r)` is `IsRebuildingReplica(r) && r.Spec.LastHealthyAt != ""`, where `IsRebuildingReplica` is `RebuildRetryCount != 0 && HealthyAt == "" && FailedAt == ""`.

| Replica | `IsRebuildingReplica` | `LastHealthyAt` | Result |
| --- | --- | --- | --- |
| A failed replica that is being reused | true | set (it was read/write once) | reused, skip |
| A fresh replacement replica | true | empty | not reused, purge kept |
| A healthy or failed replica that is not rebuilding | false | any | not reused, purge kept |

`RebuildRetryCount` cannot tell the first two apart, because a fresh replacement is also created with the count at its maximum. `LastHealthyAt` can: a fresh replacement was never read/write, so it has no data to keep, and the purge before its rebuild does no harm and frees space as before.

##### Condition 3: the snapshot capacity is not reached

`!isSnapshotCapacityReached(e, hasBackingImage)`

The rebuild starts by taking a snapshot, and the engine refuses it when the volume is at a limit. The rebuild then fails before it reaches the purge after it, so nothing ever frees room. The purge that is skipped is the one that could make room. So the skip is a prediction that the engine will accept the snapshot, and the purge is **kept** (the function returns true) when the manager cannot rule a refusal out. This follows the engine's own check before it creates a snapshot. The prediction uses the snapshot listing in the engine status, which the engine monitor refreshes by polling.

The function answers "reached" in each of these cases:

| # | Case | Test | Why |
| --- | --- | --- | --- |
| 3a | The listing cannot be trusted | `Status.SnapshotsError != ""`, or the listing has no volume head | A failed listing leaves the map of an earlier poll, which may predate the last snapshot. A map without the head has not been filled yet. |
| 3b | The snapshot count limit | Snapshots that are not removed and are not the head, plus one for a backing-image volume, `>= Spec.SnapshotMaxCount` (a limit of 0 means none) | The engine counts the backing file of a backing-image volume as one more snapshot. |
| 3c | The snapshot size limit | `Spec.SnapshotMaxSize > 0` and the head size is larger than `SnapshotMaxSize` minus the sizes of the snapshots that are not removed | This is how the engine refuses the head file. A backing image, a size that does not parse, or a missing head counts as reached, because the listing does not include the size of the backing file. |
| 3d | The global limit on disks | The number of entries in the listing (removed snapshots and the head included) plus one for the backing file is `>= MaxSnapshotNum` (250) | The listing leaves the backing file out, but it is a disk of the replica too. It is counted for every volume, because purging one disk early costs nothing and a rejected rebuild does. |

`hasBackingImage` comes from the volume spec (`Spec.BackingImage != ""`). If the volume cannot be read, the manager assumes it has a backing image, which is the cautious answer for 3b and 3c.

Purging removes the system snapshots that are marked removed, so it can make room only for 3d, or for a system snapshot that is not marked removed yet. It still keeps the old behavior for 3a to 3c, because it is the safe default.

##### What the skip path still does

- **It waits for a purge that is already running**:  
   Skipping the purge must not skip the wait. A purge that is already running on the healthy replicas (for example the one after the rebuild of another reused replica) coalesces and renames their snapshots, and a rebuild that starts under it fails verification and is retried. The skip path therefore waits until no replica of the engine reports `IsPurging`, with the same checks as the wait after starting a purge (the engine is still running and owned by this node, the replica address is unchanged, a timeout), but starts no purge of its own. It waits one poll interval before the first read, even when nothing is running. The status comes from the engine monitor, which refreshes it only every few seconds, so a purge that started a moment ago (for example the one after the rebuild of another reused replica) is not visible yet, and reading it at once would start the rebuild under that purge. The purge before the rebuild always had this wait, so the skip path adds no delay compared with before this enhancement.
- **It retries once after a refusal**:  
   If the engine still refuses the rebuild snapshot with one of the three known capacity messages (`isSnapshotCapacityError`: `is equal or larger than snapshotMaxCount`, `snapshot count total is already too big`, `is not enough for head file`), the manager purges and calls `ReplicaAdd` once more. The engine checks capacity before it changes the replica, so the retry starts from the same state. The engine owner is checked before that purge and again after its wait, so a node that no longer owns the engine never purges on the healthy replicas. This is the same pattern as the check before the first `ReplicaAdd`.

The purge after a successful rebuild is unchanged.

#### What this enhancement does not change

- The engine: a rebuild still deletes the extra snapshots of the target (`removeExtraDisks`) and sends the differences.
- The data engine V2 path.
- The checksum handling of a purge.

### Test plan

Measure the data received by the target instance manager, and read the manager log for the skip message. Each case needs a V1 volume with a reused replica.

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
- Volume at a snapshot limit:  
   Set `snapshotMaxCount` so that the count is reached, fail a replica, rebuild.  
   Expect: the purge runs before the rebuild, and the rebuild succeeds.
- Not covered (documents the limit):  
   Fail a replica, delete a user snapshot on the healthy replicas, rebuild.  
   Expect: the data of the merged snapshot may be resent. This is the case for the engine improvement.

The earlier runs of the same cases were made with the manager skip **and** the engine fold together. The manager skip alone was not measured, so the expected values above for the cases beyond the failed attempt are to be confirmed by these runs.

### Upgrade strategy

- **Only the longhorn-manager image changes.** The skip, the capacity prediction and the wait are all in the manager. No engine image, instance manager image, CRD field or setting is involved, and no upgrade ordering applies.

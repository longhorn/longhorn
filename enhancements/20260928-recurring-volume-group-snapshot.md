# Recurring Volume Group Snapshot

## Summary

This LEP extends the Volume Group Snapshot LEP (LEP 20260811): introduced the SnapshotGroup CRD and controller, so a set of volumes can be snapshot together as one group. 
It adds new RecurringJob task types: `snapshot-group`. On each scheduled run the job creates one `SnapshotGroup` through the group snapshot feature, covering the volumes the job selects.

### Related Issues

https://github.com/longhorn/longhorn/issues/13821
https://github.com/longhorn/longhorn/issues/13349

## Motivation

### Goals

- Add a RecurringJob task, `snapshot-group`, that creates a `SnapshotGroup` on a cron schedule. 
- Reuse the existing RecurringJob configuration model so users configure group jobs the same way as other jobs.
- Never delete groups that the job did not create (groups made by users, CSI, or other jobs).
- Ensure `snapshot-delete` task skips deletion of snapshots belonging to group, and delete the oldest snapshot that is independent of any groups.
- Add `Snapshot Group` as an option in the task dropdown when creating a recurring job in the Longhorn UI.
- Make failures visible: a run that cannot create a group reports the reason through events and job status instead of failing silently.

### Non-goals [optional]

- A group-level retention task: which lets the job keep the newest N groups it created and deletes older whole groups, so group snapshots do not pile up on member volumes.
- Application-level consistency (pausing the application). This remains future work in longhorn/longhorn#2128.
- Changes to the SnapshotGroup CRD, its controller, or its webhooks.

## Proposal

- Introduce a new `RecurringJobType`: snapshot-group
- Recurring job periodically creates `snapshotGroup` to take snapshot of the volume groups.

### User Stories

- The user can create a RecurringJob with `spec.task=snapshot-group` to instruct Longhorn periodically take snapshots for the multi-volume applications.

### User Experience In Detail

1. The user labels PVCs to be used for snapshot grouping (the label should be of format: `recurring-job-group.longhorn.io/app-demo: enabled`).
2. The user creates a RecurringJob:
  ```yaml
  apiVersion: longhorn.io/v1beta2
  kind: RecurringJob
  metadata:
   name: recurring-group-snapshot
   namespace: longhorn-system
  spec:
   cron: '* * * * *'
   groups: 
   - app-demo
   labels: {}
   name: recurring-group-snapshot
   task: snapshot-group
  ```
3. On each run, one `SnapshotGroup` appears in longhorn-system, carrying a label that identifies the creating job.

### API changes
- The REST API is unchanged: `snapshotCR` responses already include `snapshotGroup` (introduced by LEP 20260811).
- The Go client (`client/generated_snapshot_cr.go`) gains a `SnapshotGroup` field so the recurring job pod can read it. This only brings the client in line with the existing response and adds no new endpoint, parameter or behavior.

## Design

### Implementation Overview

1. **Task registration**:
   - Add `RecurringJobTypeSnapshotGroup`, register in [isValidRecurringJobTask()](https://github.com/longhorn/longhorn-manager/blob/c15c9afe72e4203df5b20536ac5f4e32ad189ecc/datastore/longhorn.go#L6741). 
   - For `snapshot-group`, reject `labels` that contain `=` or use the reserved `RecurringJob` key, which `snapshot` jobs use to find their own snapshots.
2. **Dispatch**:
  - Add explicit switch cases for task so neither falls into the per-volume [default: StartVolumeJobs](https://github.com/longhorn/longhorn-manager/blob/master/app/recurring_job.go#L92) path.
3. **StartSnapshotGroupJob**:
  - modeled on `StartSystemBackupJob`.
  - Resolve member volumes once per run (the job label and `groups`). Reject the run with an event if any member cannot join (restoring, faulted, local data engine, legacy linked clone, or detached when not allowed), if count-based `retain` is not less than a member's `snapshotMaxCount`, or if a member has reached its snapshot count or size limit (retention still runs in this case).
  - Generate a group name and create one `SnapshotGroup`, labeled with the job name and the run name (the Kubernetes Job name, passed as `JOB_NAME`).
  - Apply retention to the job's own `Ready` and `Failed` groups: `Failed` first, then `Ready` but not ready to use, then the oldest. Skip groups whose snapshots are still read by an active backup.
  - If the run is rejected by validation, the group creation is refused by the admission webhook, or the group ends `Failed` (or `Ready` but `not ready to use`), record an event and end the run without failing the process, since a retry in the same schedule slot cannot change the outcome. 
  - Transient errors (API errors, the wait timing out, or the group being deleted while waiting) record an event and fail the process so that Kubernetes retries the Job; the retry resumes the group the run already created.
4. **Concurrency**: 
   - If the current run's own group already exists (after a pod or container restart), wait for it to finish and record its result; if a previous run's group is still unfinished, skip the current run with an event and create no new group.
5. **snapshot-delete interaction**:
  - Modify `snapshot-delete` to skip snapshots labeled as group members, and delete the oldest non-member snapshot on that volume.

### Test plan

1. Deploy a multi-volume application.
2. Create a RecurringJob with the `snapshot-group` task type, targeting the app's `Groups` label.
3. Wait for the job to run on schedule.
4. Verify a `SnapshotGrou`p is created containing a snapshot for each labeled volume, taken as one run.
5. Verify a second run while the first is still `InProgress` is skipped (event logged, no new group created).
6. Trigger `snapshot-delete` on a member volume and verify group snapshots are skipped, with the oldest non-member snapshot removed instead.

### Upgrade strategy

The new task type has no effect on existing RecurringJobs, and the base LEP's group toggle and CRD are unchanged. The feature depends on the SnapshotGroup CRD and controller from the base LEP, so it can only be used on versions that include them.

## Note [optional]

Additional notes.

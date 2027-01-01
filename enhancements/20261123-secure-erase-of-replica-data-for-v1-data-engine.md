# Secure Erase of Replica Data for V1 Data Engine

## Summary

Longhorn never overwrites v1 replica data when it lets go of it. Deleting a volume, a replica, or a snapshot unlinks files. Trimming a filesystem punches holes. In both cases the old blocks go back to the free space of the node's filesystem, and Longhorn does not change their content. Until something else uses them again, it can be possible to read their content back from the raw device.

This proposal adds an erase method to each filesystem disk of a node. The administrator sets it in the Node resource, and can change it at any time. For a disk whose erase method is `zero`:

- The manager of the node creates an erase folder at the root of the disk.
- A replica deletion, a snapshot purge, a snapshot revert, and a rebuild let go of replica image files. Each such file moves into the erase folder. The operation continues at once.
- An erase scanner in the default instance manager of the node reports the files of the erase folder. The manager names the oldest ready file, and the eraser of the instance manager overwrites it with zeros and removes it. The status of the default instance manager shows a summary for each disk.
- A change of the disk to the empty value removes the erase folder without an overwrite, and stops the overwrite in progress.

The result is a NIST SP 800-88 Rev. 2 "Clear" on a best-effort basis. It is not a "Purge". It is not related to device-level commands such as ATA Secure Erase or NVMe Sanitize.

### Related Issues

- https://github.com/longhorn/longhorn/issues/7699
- https://github.com/longhorn/longhorn/issues/7700 (test)
- https://github.com/longhorn/longhorn/issues/14621 (v2 data engine counterpart, out of scope here)
- https://github.com/longhorn/longhorn/issues/14626 (orphaned replica data, out of scope here)

## Motivation

Users who must follow a data sanitization policy must show that volume data is not left readable on a node disk after it is removed. The request behind this feature came from an auditor. The auditor asked for an overwrite of the files under the replica directory, with DoD and NIST as the reference.

Two facts shape the design:

- The current standard does not ask for multiple passes. [NIST SP 800-88 Rev. 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r2.pdf) (September 2025, supersedes Rev. 1) states in its change log that the "clear" method "was clarified such that multi-pass overwrite is not needed". It calls the pass-count language of DoD 5220.22-M obsolete, and it notes that DoD removed overwriting specifications from NISPOM in 2006. Thus this proposal has one method only: one pass of zeros.
- Data that has been released cannot be found again. After a file is unlinked or a hole is punched, the file no longer addresses its blocks. An overwrite of the remaining files at volume deletion does not reach blocks that an earlier snapshot deletion released. Thus each release must be covered when it occurs, not once at the end.

### Terms

- **Replica image file**: a file in a replica's data directory that holds volume data. It is the volume head or a snapshot (`volume-head-*.img`, `volume-snap-*.img`), or a temporary data file that a backup restore left behind (`volume-delta-*.img`, `*.img.snap_tmp`).
- **Data release**: the event in which replica data blocks leave Longhorn's control and return to the free space of the node's storage. The last name of a replica image file is unlinked, the file is truncated, or a hole is punched in it.
- **Whole-file release**: a data release that lets go of an entire replica image file. Examples: a snapshot file that a purge removes, the old volume head after a revert, every file of a deleted replica.
- **Range release**: a data release that punches a hole in a replica image file that stays in use. Examples: a filesystem trim, the pruning of a snapshot.
- **Secure erase**: an overwrite of replica data before its data release.
- **Disk erase method**: the secure erase setting of one node disk: empty (`""`, no secure erase; also when the setting is missing) or `zero`. A release follows the value at the time of the release, and an overwrite follows the value at the time of the overwrite. It is not a property of a volume.
- **Erase folder**: the directory `erase` at the root of a node disk, with one subdirectory for each replica directory. The erase items of that disk wait there until they are overwritten and removed. It exists only while the disk erase method of the disk is `zero`. The manager of the node creates and removes it.
- **Erase item**: one replica image file of a whole-file release in `erase/<replica directory>/`, named `<UUIDv7>-<original file name>`. It has no metadata file.
- **Erase scanner**: the part of the default instance manager that keeps the state of the erase folders of its disks in memory. It scans them every minute and takes the result that the eraser reports. It decides which erase items are ready, and sends an event when the state changes.
- **Eraser**: the part of the default instance manager that overwrites one erase item, the one that longhorn-manager names. It is passive: it starts no overwrite on its own.
- **Erase cancellation**: the removal of the erase items of a disk without an overwrite. It occurs when the user changes the disk erase method of that disk to empty. An overwrite in progress stops.
- **Reachable replica**: a replica whose data directory the Longhorn components on its node can access, whether or not its replica process runs.
- **Unerased release**: a data release without a completed overwrite, or data left behind. The disk is set to `zero` at the time of the release. An erase cancellation is not an unerased release. A range release from a filesystem trim or the pruning of a snapshot is not one either, because secure erase does not cover it.

### Goals

- Let an administrator set a disk erase method on each filesystem disk of a node. The setting is in the Node resource and in the default disks configuration. Let the administrator change it at any time.
- For a disk whose disk erase method is `zero`, overwrite every whole-file release of a reachable v1 replica before the file is removed:
  - replica deletion, which includes volume deletion, eviction, and cleanup of failed replicas;
  - snapshot purge (leaf removal and coalesce);
  - snapshot revert (the discarded volume head);
  - removal of extra files when a rebuild prepares a reused replica directory;
  - removal of the target replica image files of a local rebuild sync that fails, before the rebuild falls back to the remote sync.
- Show a summary of the erase items of each disk in the status of the default instance manager of the node. The summary includes the progress of the current overwrite.
- Let an administrator give up the waiting overwrites of a disk at once: a change of the disk to empty is an erase cancellation.
- Do not let secure erase fail or hold up a volume operation or a resource deletion. Do not keep data on a disk because an overwrite failed.
- Never overwrite a replica image file that a replica still uses or that a process still has open.
- Do not lose a waiting overwrite when a replica process, an instance manager, or a node restarts.
- Log every unerased release of a whole-file release that Longhorn detects.
- Keep the API data-engine neutral, so that the v2 data engine can adopt it without an API change.

### Non-goals

- NIST SP 800-88 "Purge" or "Destroy". An in-place overwrite of a file on a host filesystem cannot make sure that the original physical blocks are overwritten. See [Limitations](#limitations).
- The v2 data engine. Tracked in https://github.com/longhorn/longhorn/issues/14621.
- Orphaned replica data: no overwrite when the orphan is deleted, and no record of that deletion as an unerased release. Tracked in https://github.com/longhorn/longhorn/issues/14626.
- Replicas whose node is down when they are removed, and replicas on a disk that is not ready. Their data stays on the disk, is removed as today, or moves into the erase folder when the folder is at the disk path. The same applies to a node or disk that leaves the cluster unexpectedly.
- An overwrite of data that a disk released before its erase method changed to `zero`.
- Filesystem trim: separate ticket. The pruning of a snapshot is also a range release, and this proposal does not cover it. See [Limitations](#limitations).
- Ranges that the receiver of a rebuild punches in a reused replica directory, and files that a backup restore removes or replaces itself. They are not overwritten and not logged. See [Limitations](#limitations).
- Control of single erase items through Kubernetes resources, for example to skip or to retry an overwrite.
- Data outside the replica data directory: backing image files, temporary files of the backing image manager, and backups in the backupstore.
- Detection or blocking of storage on which the overwrite has no effect.
- Read-back verification of the overwrite.
- Secure erase with an engine image that does not have this feature.

## Proposal

Add an erase method to each disk of a node: `eraseMethod` in the disk spec of the Node resource. Its value is empty (`""`, the default: no secure erase) or `zero`. A missing field is the same as the empty value. Only a filesystem disk can have `zero`. The administrator can change the value at any time. There is no global default.

The manager of the node owns the erase folder `<disk>/erase`. For `zero`, it creates the folder. For the empty value, it removes the folder with its content. That removal is the erase cancellation. The erase folder is the only state of the setting on the host.

The erase folder is the switch for each whole-file release:

- The engine has one helper for each whole-file release of a replica image file. When the erase folder of the disk exists, the helper moves the file into it. When the folder does not exist, the helper removes the file as today. The command line of the engine and replica processes does not change, and they need no new request.
- At a replica deletion, the manager of the node moves the replica image files of the directory into the erase folder, one by one. Then it removes the rest of the directory as today. When the folder does not exist, it removes the directory as today.

The operation continues at once after the move. The erase item keeps the data on the disk until the overwrite is done, so the work continues after a restart. The overwrite works on the replica image file, below the block device of the volume. Writes through the block device only reach the volume head and cannot touch snapshot files.

The default v1 instance manager of each node has an erase scanner and an eraser. The scanner scans the erase folders every minute and keeps their state in memory. An item is ready only when no name of the file is left in a replica directory. The kernel must also confirm that no process has the file open. Otherwise it is blocked. This is not a failure. The manager polls the instance manager for a summary and the oldest ready items of each disk. It shows the summary in the InstanceManager status, and asks the eraser to overwrite the oldest ready item of each idle disk. One overwrite runs on each disk at a time. The scanner sends an event when its state changes, so the manager polls again in about one second.

Secure erase is best-effort. If an overwrite cannot be done or fails, the data is released, and the component that detects it logs an unerased release.

### User Stories

#### Story 1: deleting a volume under a sanitization policy

An operator must show that the data of an application that is no longer used is not left on the node disks.

- **Before**: Deleting the volume unlinks the replica files. The operator logs in to every node that held a replica and overwrites the files by hand before the deletion. The operator cannot do this for snapshots that were deleted earlier.
- **After**: Before the volume is created, the administrator sets `eraseMethod: zero` on every disk that can hold a replica of the volume. Snapshot deletions, reverts, and finally the volume deletion let go of files. Longhorn overwrites each such file before it removes it. Prune and the rebuild and restore releases in [Limitations](#limitations), and a filesystem trim (see [Non-goals](#non-goals)), are not overwritten. The operator watches `status.eraseStatus` of the default v1 Instance Manager resource of each node. Each disk that held a replica of the volume is clear only in one state. The default v1 instance manager of the node is `running`, and its `status.eraseStatus` has the disk with `itemCount` at `0`. Then the operator checks the Longhorn logs for unerased releases.

#### Story 2: putting existing volumes under secure erase

A cluster already holds volumes with regulated data. The operator must cover their later releases.

- **Before**: Not possible in Longhorn.
- **After**: The administrator sets `eraseMethod: zero` on the disks that hold the replicas. From then on, each whole-file release on these disks becomes an erase item. The change is not retroactive. Data that the disks released before the change stays in their free space.

#### Story 3: an overwrite that takes too long

A large volume on a slow disk is deleted. The operator needs the space back before the overwrite can finish.

- **Before**: Not applicable.
- **After**: The operator reads the summary of the disk in `status.eraseStatus` of the default v1 Instance Manager resource of the node. `currentFile` shows the file that the eraser overwrites now, and `currentFileSize` shows its apparent size. `currentFileErasedBlockCount` and `currentFileBlockCount` show the progress of that overwrite. The manager refreshes this summary at each poll, at least once in 60 seconds. The operator reads the summary two times, with at least two minutes between the readings, while the instance manager is `running`. From the increase of `currentFileErasedBlockCount`, the operator estimates the time that the overwrite still needs. When that time is too long, the administrator sets the erase method of the disk to empty. This is an erase cancellation for the whole disk. The manager removes the erase folder of the disk. The eraser stops the overwrite in progress after its current chunk of 1 MiB or less, because the file has no name any more. The space of that file comes back when the eraser closes the file. Later releases on the disk remove their files as today, until the administrator sets `zero` again.

### User Experience In Detail

#### Setting the disk erase method

In the Node resource:

```yaml
apiVersion: longhorn.io/v1beta2
kind: Node
metadata:
  name: node-1
  namespace: longhorn-system
spec:
  disks:
    default-disk-1a2b3c4d:
      diskType: filesystem
      path: /var/lib/longhorn/
      allowScheduling: true
      eraseMethod: zero
```

The same change with `kubectl`:

```shell
kubectl -n longhorn-system patch nodes.longhorn.io node-1 --type merge \
  -p '{"spec":{"disks":{"default-disk-1a2b3c4d":{"eraseMethod":"zero"}}}}'
```

In the default disks configuration of a new node:

```yaml
node.longhorn.io/default-disks-config: '[{"path":"/mnt/disk1","allowScheduling":true,"eraseMethod":"zero"}]'
```

A disk without the field has the empty erase method: no secure erase. The CRD accepts only `""` and `zero`. The admission webhook rejects `zero` on a block disk.

The administrator can change the value at any time:

- A change to `zero` applies to the releases after the erase folder exists. It is not retroactive.
- A change to the empty value is an erase cancellation. The manager removes the erase folder with all erase items of the disk, without an overwrite. The overwrite in progress on the disk stops. Later releases on the disk remove their files as today.

Longhorn does not show the value that a disk uses now, and records no event for a change.

#### What the user observes

- Deleting a volume or a replica, purging snapshots, and reverting to a snapshot do not wait for the overwrite. On a disk set to `zero`, the replica image files that they let go of become erase items. Longhorn overwrites them afterwards.
- The default v1 Instance Manager resource of each node shows a summary of the erase items of each filesystem disk, by disk UUID:

  ```yaml
  apiVersion: longhorn.io/v1beta2
  kind: InstanceManager
  metadata:
    name: instance-manager-0a1b2c3d
    namespace: longhorn-system
  status:
    currentState: running
    eraseStatus:
      7d6c5b4a-1f2e-4d3c-9b8a-0e1f2a3b4c5d:
        itemCount: 3
        itemSize: 23622320128
        blockedItemCount: 1
        currentFile: pvc-1a-3f2b9c1d/01a253aa-4f00-7e5f-8a9b-0c1d2e3f4a5b-volume-snap-s1.img
        currentFileSize: 21474836480
        currentFileBlockCount: 5242880
        currentFileErasedBlockCount: 2149581
  ```

  A disk is clear only when the instance manager is `running` and its summary of the disk has `itemCount` at `0`. The field is missing when the instance manager does not support this feature. A disk has no key before its first scan ends, and after a poll with an answer in which its disk condition `Ready` is not `True`. The list of ready items is not in the status. In the state `unknown`, for example while the node is down, the field keeps its last value and does not show a clear disk. The Node shows the UUID of each disk in `status.diskStatus.<disk name>.diskUUID`.
- The disk condition `DiskEraserReady` shows whether the manager applied the erase method of the disk. It is `True` when the disk is set to `zero` and the erase folder exists. It is `False` with a reason and a message when a step failed, and the manager tries again at its next reconcile. A disk has no such condition only in one state. Its erase method is empty, and no erase folder exists.
- The space of the erase folder counts in the load of the disk for the replica scheduler. A disk with a large backlog has the disk condition `Schedulable` at `False` with the reason `DiskPressure`. Until the overwrites end, it takes no new replica, and the auto-balance moves no replica to it. A volume or claim expansion of a replica on it is refused.
- The disk space of an erase item stays in use until the item is overwritten and removed. Thus space comes back later than the operation reports. A new item shows in the summary within about one minute, at the next scan.
- A file that a process can still read is blocked, and `blockedItemCount` counts it. The instance manager overwrites it after the file is closed. An example: a backup of a snapshot reads the file of that snapshot, and a purge coalesces the parent of the snapshot. The coalesce releases the old file of the snapshot, which the backup still has open.
- A filesystem trim and the pruning of a snapshot behave as today on every disk.
- The component that detects an unerased release writes it to its log. Examples: the overwrite returned an I/O error, or the host has file leases disabled.

#### Limitations

The documentation must state these clearly.

- Secure erase is a best-effort "Clear". Through the filesystem, it overwrites the blocks that the replica image file currently maps. It protects against reading released blocks back from the node disk with ordinary tools.
- It has no effect when the storage under the replica directory does not overwrite in place. In these cases the old content can stay after the overwrite:
  - copy-on-write filesystems such as Btrfs and ZFS, and XFS files that share extents through reflink. The overwrite goes to new blocks, and the filesystem releases the old blocks unchanged;
  - ext4 mounted with `data=journal`: a copy of the data is also in the journal;
  - thin-provisioned LVM with snapshots, or a snapshot taken below the filesystem;
  - flash storage: the flash translation layer can keep old content in blocks that are no longer mapped.
  Longhorn does not detect or block these configurations.
- For a "Purge", use an encrypted volume and make its passphrase unrecoverable. The LUKS2 header with the wrapped volume key is stored in the volume data. Thus every replica holds a copy of it, and a snapshot file or a backup can hold one too. Deleting the Kubernetes Secret alone does not remove those copies.
- The pruning of a snapshot punches holes as today, also on a disk set to `zero`, and Longhorn does not overwrite or log these ranges.
- A rebuild into a reused replica directory punches holes in files where the source has holes. A backup restore removes and replaces some files itself. Longhorn does not overwrite these releases, and does not log them.
- A change of a disk to `zero` is not retroactive. A volume is covered only while each of its replicas is on a disk set to `zero`. A replica on a disk without secure erase releases its files as today.
- After a user removes the erase folder by hand, a release removes its file as today without a log, until the manager creates the folder again.
- Do not remove or add single files in the erase folder while the instance manager runs. Otherwise the instance manager can overwrite a snapshot file that a replica still uses. To give up the overwrites of a disk, set the disk to the empty value.
- A change of a disk to the empty value is an erase cancellation. The removed erase items are not unerased releases. Longhorn does not count them.
- The overwrite never blocks a release. The log is the complete record of the unerased releases that Longhorn detects. For an audit, collect the logs. The summary in the InstanceManager status is for observation only. While the instance manager is in the state `unknown`, the summary keeps its last value, as the instance list does. Thus a disk is clear only while the instance manager is `running`. The scanner scans every minute, so a new item can be missing from the summary for about one minute.
- Like the instance list, the summary can be stale while the default instance manager is `running` and its disk service does not answer. Then the scheduler can use a stale `itemSize`.
- After a disk is unmounted, the summary can show the disk as clear until the disk condition `Ready` becomes `False` and the next poll ends, about 90 seconds at most.
- The scheduler counts the erase folder as 0 while the summary of the disk is missing, or while the instance manager is not `running`. The actual space condition still holds, because `StorageAvailable` comes from `statfs`.
- The value follows the erase scanner. Thus it changes at most once a minute, or at once after an overwrite ends. The disk condition `Schedulable` follows at most 30 seconds later.
- A large erase backlog also refuses a volume or claim expansion of a replica on that disk, until the overwrites end.
- The instance manager overwrites a file only after every process has closed it. A process that keeps the file open keeps the file and its space in the erase folder.
- The overwrite needs file leases. Set the host sysctl `fs.leases-enable` to `1`. When leases are disabled, the instance manager removes each file without an overwrite and logs an unerased release.
- On kernel 4.18, a second cached directory entry of an inode makes the kernel refuse the write lease ([`fs/locks.c`](https://github.com/torvalds/linux/blob/v4.18/fs/locks.c#L1649-L1666) `check_conflicting_open`). An example is an inode with two erase items after an interrupted coalesce. Such an item can stay blocked as long as the kernel keeps both directory entries in its cache.
- A slow or failing disk delays the overwrite of its erase items for as long as necessary. There is no time limit. The instance manager does not try again after an overwrite returns an error. It removes the file and logs an unerased release. When the removal of the file also fails, for example on a read-only filesystem, the next scan finds the file again. Then the instance manager overwrites it again, at most once a minute, and logs each failed attempt.
- A replica whose node is down when it is removed is not overwritten. A replica on a disk that is not ready is overwritten only when the erase folder is at the disk path. Otherwise its files are removed as today. Data that stays on the disk and can later appear as orphaned replica data. Deleting that orphan does not overwrite it until https://github.com/longhorn/longhorn/issues/14626 is implemented.
- Deleting a volume or an instance manager does not wait for the erase items. Evict the replicas of a disk before you remove the disk from Longhorn. On a disk set to `zero`, the eviction moves their image files into the erase folder. The disk is clear only in one state. The default v1 instance manager of the node is `running`, and its `status.eraseStatus` has the disk with `itemCount` at `0`.
- Uninstalling Longhorn, a downgrade, deleting a Node resource, and removing a disk from Longhorn do not wait for erase items. The items stay in the erase folder of each disk, and nothing processes them. A disk that a user removes from the node spec keeps its erase folder. To keep the guarantee, wait until each disk is clear, or overwrite and remove the files by hand. A disk is clear only in one state. The default v1 instance manager of the node is `running`, and its `status.eraseStatus` has the disk with `itemCount` at `0`. [A downgrade of Longhorn is not supported](https://longhorn.io/docs/latest/deploy/upgrade/).
- Data outside the replica directory (backing images, backups) is not covered.
- Encrypted volumes are treated like other volumes.
- An engine image without this feature does not support secure erase. Its replica processes remove released files as today, also on a disk set to `zero`, and record nothing. Longhorn does not check the engine image. A replica deletion is not affected, because the manager does it.

#### Documentation

The [longhorn/website](https://github.com/longhorn/website) documentation changes in three places. The version of the website is not fixed yet.

- `nodes-and-volumes/nodes/disks-or-nodes-eviction.md`, section "Check Eviction Status": a note to check the default v1 Instance Manager resource of the node before the disk is removed. The disk is clear only in one state. The default v1 instance manager of the node is `running`, and its `status.eraseStatus` has the disk with `itemCount` at `0`. The summary is keyed by disk UUID. The Node shows the UUID of each disk in `status.diskStatus.<disk name>.diskUUID`. A disk condition `DiskEraserReady` with the status `False` shows that the manager did not apply the erase method of the disk. The note also gives the alternative: remove the disk from Longhorn, and overwrite and remove the files in `<disk>/erase` by hand.
- The Node disk settings: the new field `eraseMethod`, its values, and its effect on a change. This includes the key of the default disks configuration annotation, and the host sysctl `fs.leases-enable`.
- A new page for the secure erase feature, with the user experience and the limitations of this proposal.

### API changes

#### CRD

- New field `Node.spec.disks.<disk name>.eraseMethod`: empty (`""`, the default: no secure erase) or `zero`. A missing field is the same as the empty value. Only a filesystem disk can have `zero`. A filesystem disk serves only the v1 data engine ([`util.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/util/util.go#L894-L900) `GetDataEngineForDiskType`), so the method covers v1 replicas only. The field can change at any time. The field has the named type `DiskEraseMethod` with the CRD enum marker `+kubebuilder:validation:Enum="";zero`, as `diskType` and `diskDriver` have enum markers ([`node.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/k8s/pkg/apis/longhorn/v1beta2/node.go#L166-L173)). The admission webhook rejects `zero` on a block disk. No mutator sets a default, and existing Node specs need no conversion. Thus an unrelated update of a Node does not change its disks. The validator rejects a change of an existing block disk while the v2 data engine is disabled ([`validator.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/webhook/resources/node/validator.go#L208-L215)). It also rejects any disk change after the Kubernetes Node was deleted ([`validator.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/webhook/resources/node/validator.go#L118-L141)). An otherwise permitted update still passes these checks, because no component adds the field to an existing disk spec.
- The default disks configuration annotation `node.longhorn.io/default-disks-config` accepts `eraseMethod` for each disk. Its entries already use the disk spec ([`types.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/types/types.go#L1485-L1488) `DiskSpecWithName`).
- New disk condition type `DiskEraserReady` in `Node.status.diskStatus.<disk name>.conditions`. The node controller sets it when the spec erase method of the disk is `zero`. It also sets it after a change to the empty value, while an erase folder exists. Reasons for `False`: `EraseFolderCreationFailed` and `EraseFolderRemovalFailed`. See [Disk erase method and erase folder](#disk-erase-method-and-erase-folder-longhornlonghorn-manager).
- New field `InstanceManager.status.eraseStatus`: a map from disk UUID to the summary of the erase items of that disk. It holds the last answer of the default v1 instance manager. The instance manager monitor writes it with the instance list. Only the default v1 instance manager has it. See [Erase summary and next erase](#erase-summary-and-next-erase-longhornlonghorn-manager). A disk is clear only in one state. The default v1 instance manager of the node is `running`, and its `status.eraseStatus` has the disk with `itemCount` at `0`.

  | Field | Type | Content |
  | --- | --- | --- |
  | `itemCount` | integer | count of erase items: the files in the subdirectories of the erase folder |
  | `itemSize` | integer | total allocated bytes of the files in the erase folder; an inode with more than one name counts once |
  | `blockedItemCount` | integer | count of blocked items at the last scan. A process has the file open, also the eraser during the overwrite of the current file, or a name of the file is left in a replica directory |
  | `currentFile` | string | path of the file that the eraser overwrites now, relative to the erase folder; `""` when no overwrite runs |
  | `currentFileSize` | integer | apparent size (`st_size`) of the current file in bytes; `0` when no overwrite runs. It can be larger than the allocated bytes of a sparse file |
  | `currentFileBlockCount` | integer | count of allocated 4 KiB blocks that the overwrite of the current file writes; `0` when no overwrite runs |
  | `currentFileErasedBlockCount` | integer | count of blocks that the overwrite of the current file wrote so far; `0` when no overwrite runs |

  The ready items of the `DiskEraseStatus` answer are not in the status.

This proposal adds no other condition type.

#### Events

This proposal adds no event.

#### Longhorn REST API

The node model has one flat object for each disk, which embeds the disk spec and the disk status ([`model.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/api/model.go#L505-L528)). The `diskUpdate` action takes the disk spec as its input. Thus the disk object and the input of `diskUpdate` get `eraseMethod` from the spec. The REST model of the instance manager lists its status fields one by one ([`model.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/api/model.go#L631-L645) `InstanceManager`). This proposal does not add `eraseStatus` to it. The `diskUpdate` action replaces all disks of the node ([`node.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/manager/node.go#L102-L115)). A client that sends a disk without the field sets it to the empty value. On a disk set to `zero`, this is an erase cancellation. The Longhorn UI shows the field in the disk settings and keeps it when it updates the disks.

#### Instance manager disk service (`longhorn/types`, `imrpc`)

Two new RPCs for filesystem disks. Block disks are not supported. The API version of the instance manager disk service stays 1. An older instance manager answers `Unimplemented`. The manager calls them only on the default v1 instance manager of the node.

| RPC | Request | Answer |
| --- | --- | --- |
| `DiskEraseStatus` | the filesystem disks of the node whose disk condition `Ready` is `True`, each with its disk UUID and its path | for each disk of the request, a summary with the fields of `eraseStatus`, and the 10 oldest ready items. Each ready item is its path relative to the erase folder, in the same form as the item of `DiskEraseItemStart`. A disk whose state the scanner does not know has no summary |
| `DiskEraseItemStart` | the disk UUID, the disk path, and the item, as its path relative to the erase folder | `started`, `busy`, `notReady`, or `notFound` |

The size of the `DiskEraseStatus` answer does not depend on the count of erase items. The call also tells the scanner which disks to scan, and keeps it running (see [Erase scanner and eraser](#erase-scanner-and-eraser-longhornlonghorn-instance-manager)).

#### Engine (`longhorn/longhorn-engine`)

No RPC of the engine, the replica, the sync agent, or the instance manager proxy changes. The command line of the engine and replica processes does not change.

## Design

### Implementation Overview

#### Erase primitive (`longhorn/sparse-tools`)

One implementation overwrites a file. Only the instance manager uses it.

- `EraseFile(ctx, file, progress)` overwrites the allocated extents of an open file with zeros.
- The caller gives an open file. The primitive opens the same inode again through `/proc/self/fd/<fd>` with `O_WRONLY|O_DIRECT`, and does not change the descriptor of the caller. FIEMAP, which sparse-tools already uses with the sync flag, lists the allocated extents, so delayed allocations have extents. The primitive skips holes and unwritten (preallocated, never written) extents. They hold no volume data, and an overwrite of a hole allocates new blocks and can fill the disk.
- The overwrite never writes after the end of the file. Offsets and lengths are aligned to 4 KiB, the direct I/O alignment of sparse-tools. The primitive rounds each allocated extent out to 4 KiB, but not past the end of the file, and writes it. Volume sizes are multiples of 2 MiB.
- It writes `0x00` over the extents in chunks of 1 MiB or less, and ends with `fdatasync`.
- The primitive stops between two chunks when its context is canceled. It calls the `progress` function of the caller with two values: the bytes written so far, and the total bytes that it writes. It calls it once after FIEMAP, before the first chunk, and again after each chunk. The caller can stop the overwrite from that function. The primitive returns the number of bytes written, and whether it completed. After a write error, it syncs what it wrote and returns the error with the bytes written. It never releases anything itself.

#### Disk erase method and erase folder (`longhorn/longhorn-manager`)

The disk monitor runs every 30 seconds ([`disk_monitor.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/monitor/disk_monitor.go#L32)). For each filesystem disk, it also reports whether `<disk>/erase` exists. The disk monitor calls the node controller only when its data changes ([`disk_monitor.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/monitor/disk_monitor.go#L165-L175)). Thus a change of the folder starts a reconcile, also a removal of the folder by hand.

In each reconcile, the node controller of the manager on the node handles each ready filesystem disk of its node. It makes the erase folder agree with the current erase method in the spec:

1. With the spec value `zero`, the controller creates `<disk>/erase` if it is missing. This also creates the folder again after a removal by hand.
2. With the empty spec value, the controller removes `<disk>/erase` with all of its content if it exists. This is the erase cancellation. The controller logs the removal in one line.

The instance manager never creates or removes the folder.

The controller shows the result in the new disk condition `DiskEraserReady` in `status.diskStatus.<disk name>.conditions`:

| State of the disk | `DiskEraserReady` |
| --- | --- |
| Spec `zero`, and the folder exists | `True` |
| Spec `zero`, and the creation of the folder failed | `False`, reason `EraseFolderCreationFailed`, with the error in the message |
| Spec empty, and the folder still exists | `False`, reason `EraseFolderRemovalFailed`, with the error in the message |
| Spec empty, and no folder exists | No condition: the controller removes the condition |

The next reconcile tries a failed step again. The removal of the folder can fail when a release moves a file into it at the same time. The next reconcile removes the rest. The controller does not handle a disk that is not ready, and does not change its condition. Its folder, if any, stays until the disk is ready again.

#### Whole-file release in the engine (`longhorn/longhorn-engine`)

A replica directory is `<disk path>/replicas/<replica directory>` ([`types.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/types/types.go#L1066-L1068) `GetReplicaDataPath`). Thus the erase folder of a replica is `../../erase`, seen from its directory. It is on the same filesystem as the replica directory, so a rename moves a file into it.

One helper releases a replica image file. The replica process and the sync agent both use it:

1. It creates only the subdirectory `<disk>/erase/<replica directory>/`, with `mkdir`, not with `MkdirAll`. Thus the helper never creates the erase folder itself. When `mkdir` succeeds or fails with `EEXIST`, the helper goes on with step 2. When `mkdir` fails with `ENOENT`, the disk has no erase folder. Then the helper removes the file as today without a log.
2. It renames the file to `<disk>/erase/<replica directory>/<UUIDv7>-<file name>`. When the rename fails with `ENOENT`, an erase cancellation removed the erase folder after step 1, or the file does not exist. Then the helper removes the file as today without a log, and ignores an `ENOENT` of the removal.
3. When `mkdir` or the rename fails for another reason, the helper removes the file as today and logs an unerased release.

A UUIDv7 starts with its creation time, so the names sort by age. The file name alone is not unique enough. A user can give the same snapshot name again while an earlier item of that name still waits (see [Note](#note)). The helper uses a plain rename. This proposal takes the chance of two equal UUIDv7 values as zero.

The helper moves only the `.img` file. The `.img.meta` file and the checksum file of a released file hold no volume data. The replica removes them as today ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L886-L909) `rmDisk`). The helper does not create the erase folder; only the manager of the node does.

`rmDisk` also removes names that are not data releases. An example is the old head name after a snapshot, which is a second name of the new snapshot file. Another example is the name of the removed snapshot in a coalesce. Thus the helper replaces only the removals listed below.

##### Snapshot purge

A purge handles a removed snapshot in one of three ways. The way depends on the position of the snapshot in the chain ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L555-L604) `processPrepareRemoveDisks`):

- Remove (the snapshot is a leaf): `RemoveDiffDisk` releases the snapshot file with the helper.
- Coalesce and replace (the snapshot has one child that is not the head). As today, the sync agent copies the data of the child into the snapshot file. That copy overwrites in place the data of the removed snapshot that the child shadowed. Then `ReplaceDisk` replaces the child with the merged file. It releases the old file of the child with the helper.
- Prune (the snapshot is directly under the head): the sync agent punches the ranges of the snapshot that the head shadows, as today. See [Limitations](#limitations).

The purge does not change a removed snapshot that has more than one child, as today. Leaf removal and coalesce do not wait for the overwrite. Their requests keep their timeouts.

The coalesce of a removed snapshot `A` with its child `B`, on a disk with an erase folder. `P` is the inode of the file of `A`, and `C` is the inode of the file of `B`. `ReplaceDisk` links the file of `A` under the name of `B`, after it removes the old file of `B` ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L407-L472) `hardlinkDisk`, `ReplaceDisk`). The columns show the inode of each name after the step.

| Step | Done by | `volume-snap-A.img` | `volume-snap-B.img` | erase item |
| --- | --- | --- | --- | --- |
| Start | | `P` | `C` | |
| 1. Copy the data of `B` into the file of `A` | sync agent | `P`, now merged | `C` | |
| 2. Move the file of `B` into the erase folder (today: remove it) | replica | `P` | none | `C` |
| 3. Link the file of `A` under the name of `B` | replica | `P` | `P` | `C` |
| 4. Remove the name of `A`, its `.img.meta` file, and its checksum file, as today, and open the disk chain again on the name of `B` | replica | none | `P` | `C` |
| 5. Overwrite `C` and remove the item | eraser | none | `P` | none |

Only step 2 is different from today, and step 5 is new. Between steps 3 and 4, the inode `P` has two names. The name that step 4 removes is not a data release, so it does not use the helper.

The replica process can end between steps 3 and 4. Then both names stay and refer to `P`. A later purge does the coalesce again, and its step 2 moves `volume-snap-B.img`, now a name of `P`, into the erase folder. After its step 4, the name of `B` in the replica directory and the erase item both refer to `P`. The link rule of the scanner keeps that item blocked (see [Erase scanner and eraser](#erase-scanner-and-eraser-longhornlonghorn-instance-manager)). The write lease alone does not catch it, because no process has the file open while the volume is detached. When the replica releases `B` later, all names of `P` are erase items, and the eraser overwrites `P` once.

##### Snapshot revert

A revert creates a new head and removes the old one. `revertDisk` releases the old head with the helper ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L911-L955)). The revert does not wait for the overwrite.

##### Rebuild

When a rebuild prepares a reused replica directory, the replica removes the files that the source does not have. It uses `DiskRemove` with `force` ([`rebuild.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/controller/rebuild.go#L211-L238)), which calls `RemoveDiffDisk`. Thus these files go through the helper as a leaf removal does.

A local rebuild sync can fail. Today the sync agent then removes each target file that it has handled, and falls back to the remote sync ([`server.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/sync/rpc/server.go#L475-L498) `fileSyncLocal`). These files are a replica image file and its `.img.meta` file for each disk of the chain ([`rebuild.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/controller/rebuild.go#L176-L196)). The sync agent releases each handled `.img` file with the helper, and removes the `.img.meta` files as today. Then the rebuild falls back to the remote sync, as today. It does not wait for the overwrite.

The receiver of the rebuild syncs each file in place. Where the source has a hole, it punches a hole in the target file without a check of the target content ([`handlers.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/vendor/github.com/longhorn/sparse-tools/sparse/rest/handlers.go#L190-L203)). A local rebuild does the same in the local sync of sparse-tools ([`local.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/vendor/github.com/longhorn/sparse-tools/sparse/local.go#L143-L151) `syncHoleInterval`). This is a range release. A backup restore also removes and replaces files itself. Longhorn does not overwrite these releases and does not log them. This is a documented limitation.

#### Replica deletion (`longhorn/longhorn-manager`)

Today the replica controller in the manager pod on the node of the replica asks the instance manager to delete the replica instance ([`replica_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/replica_controller.go#L590-L679) `DeleteInstance`). Then the controller removes the data directory itself in the host namespace ([`replica_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/replica_controller.go#L298-L319)), and releases the finalizer. It removes the directory in two cases. The Replica resource is the active one, or no other Replica resource of the volume refers to the same node, disk, and directory ([`replica_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/replica_controller.go#L1050-L1061) `hasMatchingReplica`). Live engine upgrade and migration create such inactive resources.

The new flow replaces only the removal of the directory. It runs only when the rule of today removes the directory: the Replica resource is active, or it has no matching Replica resource. Otherwise the controller moves and removes nothing, as today.

1. When the directory has replica image files, the controller creates `<replica.Spec.DiskPath>/erase/<replica directory>/` with `mkdir` in the host namespace. It uses the same disk path as `types.GetReplicaDataPath`. When `mkdir` fails with `ENOENT`, the disk has no erase folder. Then the controller removes the directory as today without a log. When `mkdir` fails for another reason, the controller removes the directory as today and logs an unerased release. A directory without image files needs no subdirectory.
2. The controller moves each replica image file of the directory into this subdirectory, one by one, in the host namespace. It uses the rename rules of the engine helper (see [Whole-file release in the engine](#whole-file-release-in-the-engine-longhornlonghorn-engine)). A move that fails with `ENOENT` removes that file as today without a log. A move that fails for another reason removes that file as today and logs an unerased release.
3. Then the controller removes the rest of the directory as today. The other files hold no volume data.
4. The controller releases the finalizer, as today.

The replica image files are the names in [`constant.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/util/disk/constant.go#L4-L19): `volume-head-*.img`, `volume-snap-*.img`, `volume-delta-*.img`, and `*.img.snap_tmp`. A replica directory has no subdirectories today. A change that adds subdirectories or other data file names must change this rule too.

When a step returns an error, the controller keeps the finalizer. An example is a failed removal of a file after a failed move. The next reconcile continues with the files that are left. A file that is already in the erase folder stays there.

The controller does not wait for the overwrite, and it sends no request to the instance manager for it. A replica process can still run at this time. The scanner cannot get the write lease while that process has a file open, so the file is blocked.

The controller runs `os.Mkdir` and `os.Rename` in the host namespace with `lhns.RunFunc`, as the disk monitor does for a host step today ([`disk_utils.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/monitor/disk_utils.go#L422-L426)). `os.Mkdir` creates no parent directory, so the controller never creates the erase folder.

Volume deletion, eviction, and the cleanup of a failed replica all delete Replica resources, so they use the same flow. The controller handles a replica whose node is down as today. The manager that takes over cannot reach the directory, logs this, and releases the finalizer.

A disk that a user removes from the node spec keeps its erase folder. The user handles it by hand. The webhook rejects the removal of a disk that still has scheduled storage, so no replica of the disk releases files into that folder later.

#### Erase scanner and eraser (`longhorn/longhorn-instance-manager`)

The default v1 instance manager has two parts for secure erase: the erase scanner and the eraser. Both run in the instance manager process. An instance manager does not know whether it is the default one. The manager calls the two RPCs only on the default one. The disk service does not implement `DiskCreate` for the filesystem disk type today ([`disk.go`](https://github.com/longhorn/longhorn-instance-manager/blob/2bb1f53df8/pkg/disk/disk.go#L147-L149)). Thus an instance manager does not know the disks of its node. The request of `DiskEraseStatus` tells it.

##### Erase scanner

The scanner keeps the state of the erase folders of the disks in memory. It scans the disks of the last `DiskEraseStatus` request. When it gets no call for 5 minutes, it stops and drops its state. Thus a previous default instance manager stops its scanner soon after a change of the default, and no request has to tell it. The scanner drops the state of a disk that the last request does not name. When a later request names the disk again, the disk has no summary until its next scan ends.

The scanner scans a disk every minute and at the first call that names the disk. It also scans it after each end report of the eraser whose removals succeeded. A start notification of the eraser does not start a scan. A scan of a disk has these steps:

1. When `<disk>/erase` does not exist, the disk has a summary of zeros and no ready item. For a disk set to the empty value, the manager removes the folder, so its summary is zeros.
2. It lists each subdirectory `erase/<replica directory>/`. It records the names of each regular file by inode (device and inode number). It sorts all items of the disk by the UUIDv7 at the start of the file name, so the oldest item comes first.
3. **Link rule.** For each item, it compares `st_nlink` of the file with the count of recorded names of the inode under the erase folder. A larger `st_nlink` means that a name is left in a replica directory, and a replica can still use the file. Then the item is blocked. This is also true when no process has the file open, for example while the volume is detached.
4. **Write lease.** For each other item, it opens the file. It takes a write lease (`fcntl` with `F_SETLEASE` and `F_WRLCK`), and releases it at once. The kernel grants it only when no other descriptor of the inode is open, in any process or pod. When the kernel refuses it because the file is open, the item is blocked. The file of the current overwrite is blocked too, because the eraser holds it open. When the open fails with `ENOENT`, the item is gone, and the scanner skips it. An open that fails with another error gives a blocked item, and the scanner logs the error. Otherwise the item is ready. A lease refused with `EINVAL` also gives a ready item, and the eraser handles the failure. After each item, the scanner closes the file. `EINVAL` occurs when leases are disabled on the host ([`leases-enable`](https://github.com/torvalds/linux/blob/v6.12/fs/locks.c#L96-L124), checked at [`fs/locks.c:1852`](https://github.com/torvalds/linux/blob/v6.12/fs/locks.c#L1852)) or on a filesystem without lease support.
5. It removes an empty `erase/<replica directory>/` only when `<disk>/replicas/<replica directory>` no longer exists. Thus an orphaned replica keeps its empty subdirectory until the orphan is gone.

When the eraser reports a failed removal, the scanner takes the names of the inode out of its ready list in memory, until the next scan. At the next scan, the file goes through the normal checks, and the manager can start a new overwrite of it.

A blocked item is not a failure. The scanner checks it again at its next scan. For each disk, the scanner keeps the count and the size of the items, and the count of blocked items. It also keeps the 10 oldest ready items, and the recorded names of each inode. The size counts the allocated bytes of each inode once.

A scan, a report, or a start notification can change the state of a disk. Then the scanner sends an event on the existing InstanceWatch stream. Examples of a change are a new item, a removed item, a new ready item, and the start or the end of an overwrite. The end of the first scan of a disk is also a change, also when the summary is zeros. InstanceWatch sends only `emptypb.Empty` through one `notifyChan`, and each watcher goroutine writes to that channel ([`instance.go`](https://github.com/longhorn/longhorn-instance-manager/blob/2bb1f53df8/pkg/instance/instance.go#L751-L871) `handleNotify`, `InstanceWatch`). Thus InstanceWatch can start one more goroutine for each stream. This goroutine gets the events of the scanner and writes to the same channel. The proto does not change. The instance manager monitor of the manager marks an update on any message, and polls at its next tick of 1 second. Without a message it polls every 60 seconds ([`instance_manager_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/instance_manager_controller.go#L2982-L3036), [`types.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/engineapi/types.go#L65-L67)). Thus the manager learns of a change in about one second, and of a new release within about one minute.

##### Eraser

The eraser is passive. It overwrites only the file that the manager names with `DiskEraseItemStart`, and starts no overwrite on its own. It runs one overwrite for each disk at a time. It keeps the current file, its size, its count of blocks, and its progress in memory. A block is 4 KiB, the I/O unit and the direct I/O alignment of the erase primitive. The count of blocks is the count of allocated blocks that the overwrite writes. The eraser gets it from the first call of the `progress` function, after FIEMAP.

`DiskEraseItemStart` names the disk UUID, the disk path, and the item, as its path relative to the erase folder. The eraser handles it in these steps:

1. When the scanner does not know a disk with this UUID and path, it answers `notFound`. When the disk is marked busy, it answers `busy`. Otherwise it marks the disk busy. The check and the mark are one operation on the state of the eraser, so a second call answers `busy`.
2. It opens the file. When the open fails with `ENOENT`, it answers `notFound`. When the open fails with another error, it logs the error and answers `notReady`. After the open, it gets `st_nlink`, the device, and the inode number of the descriptor with `fstat`.
3. **Link rule again.** It reads a snapshot of the names of the inode that the scanner recorded, once. It uses this snapshot for the removals at the end. It compares `st_nlink` with the count of names in the snapshot. It continues only when the two are equal and `st_nlink` is larger than 0. Otherwise it closes the file and answers `notReady`. A smaller `st_nlink` means that a recorded name went away after the scan.
4. **Write lease again.** It takes the write lease again and releases it at once. When the kernel refuses it because the file is open, it closes the file and answers `notReady`. When the kernel refuses it with `EINVAL`, it goes on with step 5, and the overwrite fails at once (see the end below).
5. It records the inode of the file as the inode of the current overwrite. Then it notifies the scanner that the overwrite started, without a wait, and answers `started`. Then it overwrites the file with the erase primitive in the background. After an `EINVAL` in step 4, it goes to the failure end in the background, without a call of `EraseFile`.

Each `notFound` or `notReady` answer in steps 2 to 4 closes the file, if it is open, and clears the busy mark of the disk.

During the overwrite, the eraser checks `st_nlink` of its descriptor with `fstat` after each write of 1 MiB or less. When the count is 0, an erase cancellation removed the file, and the eraser stops.

The result decides the end:

- The overwrite completed: the eraser removes every recorded name of the inode under the erase folder, and closes the file. It reports the success to the scanner.
- The overwrite returned an error, or the kernel refused the lease with `EINVAL`. Then the eraser removes every recorded name of the inode without more overwrite, and closes the file. It logs an unerased release and reports the failure to the scanner. It does not try again when the removal succeeds.
- In both cases, a removal of a name can fail with an error other than `ENOENT`, for example on a read-only filesystem. Then the eraser logs the error and adds the failed removal to its report.
- The overwrite stopped because `st_nlink` became 0, or because the context of the eraser was canceled. An example of a canceled context is the end of the instance manager. Then the eraser closes the file. It removes no name, logs nothing, and reports nothing.

At each end, the eraser clears the current overwrite state and the busy mark of the disk: the inode, the file path, the size, and the block counts. It does this before it sends its report.

The link rule makes sure that the eraser overwrites each inode once. An erase item cannot get a new name later, because the replica creates links only from names in its own directory ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L814-L867) `linkDisk`). After the move into the erase folder, no process can open the file by a path in a replica directory. Only a descriptor that was opened before the move matters, and the lease detects it.

The replica process and its sync agent read replica image files. The readers are:

- the frontend I/O of the replica, a backup, a rebuild file send, and a local rebuild;
- the source of a clone, an export to a backing image, a snapshot hash, and a coalesce or a prune.

All these processes run in an instance manager pod on the node of the disk. The state in Kubernetes cannot prove that a descriptor is closed. For example, a backup reports completion before it closes the snapshot chain that it reads. Thus the scanner and the eraser rely on the kernel, not on the state in Kubernetes.

A restart of the instance manager or of the node loses only the memory of the scanner and the eraser. The scanner scans again, and the manager asks again for a partly overwritten file. The eraser then overwrites it from the beginning.

Two instance managers can work on one disk for a while, for example during an upgrade. While the eraser of the previous one has a file open, the scanner of the new one finds the file blocked. A second overwrite of the same file has no risk. It only costs I/O.

##### `DiskEraseStatus` answer

The answer has, for each disk of the request, a summary and the 10 oldest ready items. Each ready item is its path relative to the erase folder, for example `pvc-1a-3f2b9c1d/01a253ab-1c00-7a2b-9c3d-4e5f6a7b8c9d-volume-snap-s2.img`. The instance manager monitor gives it unchanged to `DiskEraseItemStart`.

The scanner gives the counts, the size, and the ready items of its last scan. The eraser gives the current file and its progress at the time of the call. A disk has no summary until its first scan ends.

#### Erase summary and next erase (`longhorn/longhorn-manager`)

The summary is in `status.eraseStatus` of the default v1 Instance Manager resource of the node, with one key for each disk UUID. The instance manager monitor writes it. The ready items are only in the answer of `DiskEraseStatus` and in the memory of the monitor. They are not in the status, because the status must have a fixed size for each disk.

The instance manager monitor already polls each instance manager: once at its start, after InstanceWatch messages, and every 60 seconds ([`instance_manager_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/instance_manager_controller.go#L2961-L3048)). For the default v1 instance manager of the node, each poll also calls `DiskEraseStatus` of its disk service. An older instance manager answers `Unimplemented`. This is a poll without an answer.

- The request names the filesystem disks in the Node spec that have a disk UUID in the Node status and whose disk condition `Ready` is `True`. The 60-second poll keeps the scanner running. A disk that becomes not ready loses its summary at the next poll that gets an answer of `DiskEraseStatus`, and does not show as clear.
- The monitor puts the summary of each disk of the answer into `status.eraseStatus.<disk UUID>`. A disk without a summary in the answer has no key.
- The monitor writes `eraseStatus` with the instance list, in the same status update of the Instance Manager resource ([`instance_manager_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/instance_manager_controller.go#L3074-L3081) `syncInstances`, [`instance_manager_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/instance_manager_controller.go#L3100-L3122) `updateInstanceMap`). The check for a change compares `eraseStatus` too.

**Next erase.** The monitor runs this step in every poll that gets an answer of `DiskEraseStatus`, after `syncInstances`, also when `im.Status` did not change. It starts the next overwrite only for a disk of the request with three properties. Its spec erase method is `zero`, its summary shows no current file, and its answer has ready items. It calls `DiskEraseItemStart` for the oldest ready item:

- `started`: the eraser runs. The scanner sends an event, so the next poll shows the current file.
- `busy`: the monitor waits for the next poll.
- `notReady` or `notFound`: the monitor tries the next ready item of the answer.
- An RPC error: the monitor logs the error, goes on to the other disks, and tries again at the next poll.

Thus only one overwrite runs on each disk at a time. When the overwrite ends, the scanner scans the disk and sends an event. The next poll, about one second later, starts the next item.

**Polls without an answer.** A poll that does not get an answer of `DiskEraseStatus` does not change `eraseStatus`. Examples are an RPC error and an `Unimplemented` answer.

The instance manager controller also removes `eraseStatus` in `syncInstanceStatus`, where it already removes the instance list ([`instance_manager_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/instance_manager_controller.go#L687-L715)). This applies in the states `stopped`, `error`, `starting`, and `upgrading`. In the state `unknown`, for example after the node went down, `syncMonitor` starts no new monitor. While no monitor polls, `eraseStatus` keeps its last value, as the instance list does. A deleted Instance Manager resource takes the field with it. A new default instance manager starts without the field.

A disk is clear only when two conditions are true. The default v1 instance manager of the node is in the state `running`. Its `status.eraseStatus` has the UUID of the disk, with `itemCount` at `0`. Any other state, also `unknown`, does not show a clear disk. The UUID of a disk is in `status.diskStatus.<disk name>.diskUUID` of the Node.

#### Erase folder space in the replica scheduler (`longhorn/longhorn-manager`)

The files of the erase folder take space that Longhorn cannot give to a new replica. Thus this space counts in the load of the disk for the replica scheduler. No new field goes into the Node resource.

**Source of the value.** `GetDiskSchedulingInfo` fills a new field `DiskSchedulingInfo.StorageErasing` ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L1639-L1659)):

1. It takes `Node.status.diskStatus.<disk name>.instanceManagerName` ([`node.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/k8s/pkg/apis/longhorn/v1beta2/node.go#L213)). For a v1 filesystem disk, the disk monitor sets it to the default v1 instance manager of the node ([`disk_monitor.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/monitor/disk_monitor.go#L288-L293)).
2. It reads that InstanceManager resource with `GetInstanceManagerRO` ([`longhorn.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/datastore/longhorn.go#L4987-L4989)).
3. It takes `status.eraseStatus[<disk UUID>].itemSize`, the allocated bytes of the erase folder as the erase scanner counts them.

The value is 0 in four cases. The name is empty, the resource is gone, the instance manager is not `running`, or the summary has no entry for the disk. A failed read gives 0 and no error, so a scheduling decision never fails because of this field. The state check is necessary, because an instance manager in the state `unknown` keeps its last summary.

The node controller needs no change and no new watch. It calls `GetDiskSchedulingInfo` itself for the disk condition `Schedulable` ([`node_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/node_controller.go#L1032)).

**The two checks.** `IsSchedulableToDisk` checks two conditions today ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L1274-L1311)):

| Condition | Today | With this proposal |
| --- | --- | --- |
| Actual space | `StorageAvailable - requiredStorage > StorageMaximum * MinimalAvailablePercentage / 100` | no change |
| Scheduling space | `size + StorageScheduled <= (StorageMaximum - StorageReserved) * OverProvisioningPercentage / 100` | `size + StorageScheduled + StorageErasing` against the same limit |

`IsSchedulableToDiskConsiderDiskPressure` adds the field to its usage percentage ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L1428-L1449)):

| Check | Today | With this proposal |
| --- | --- | --- |
| Usage percentage | `(requiredStorage + StorageScheduled + StorageReserved) * 100 / StorageMaximum < diskPressurePercentage` | `requiredStorage + StorageScheduled + StorageReserved + StorageErasing` against the same `StorageMaximum` |

This term has no `statfs` source, so the field is counted once, unlike in the balance score. The failure message of `IsSchedulableToDisk` (line 1305) and the log fields of `IsSchedulableToDiskConsiderDiskPressure` (lines 1429 to 1436) also name `StorageErasing`.

**Callers of the two checks.**

- The node controller calls `IsSchedulableToDisk` with the size 0 for the disk condition `Schedulable`, and sets `False` with the reason `DiskPressure` when it fails. Thus a disk with a large erase backlog reports `DiskPressure`, and takes no new replica until the overwrites end. This is intended.
- `CheckReplicasSizeExpansion` calls `IsSchedulableToDisk` for an expansion ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L1661-L1721)). Its callers are the claim resize webhook, the REST manager, and the volume controller. Thus a large erase backlog also refuses a volume or claim expansion. The user accepts this.
- `FilterNodesSchedulableForVolume` calls `IsSchedulableToDisk` ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L1463-L1495)). The zone and node auto-balance use it, so they also avoid such a disk.
- The replica auto-balance for disk pressure uses `IsSchedulableToDiskConsiderDiskPressure` ([`volume_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/volume_controller.go#L4193-L4280) `checkReplicaDiskPressuredSchedulableCandidates`). Thus it moves no replica to a disk with a large erase backlog.

**What does not change.** `ValidateDiskAvailableForExpansion` ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L1313-L1345)), `IsDiskUnderPressure` ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L1453-L1460)), `isDiskNotFull` ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L1633-L1637)), and the balance score do not change. Each of them starts from `StorageAvailable`. `StorageAvailable` comes from `statfs` ([`file.go`](https://github.com/longhorn/go-common-libs/blob/d3ec8b4403d1/io/file.go#L237-L274) `GetDiskStat`). The node controller truncates it to 100 MiB for a filesystem disk ([`node_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/node_controller.go#L896-L903)). Thus the files of the erase folder already lower it. The balance score uses it too ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L784) `getDiskWithMostBalanceScore`). A second subtraction of `StorageErasing` there counts the same space twice.

`StorageScheduled` does not change. It is the sum of the replica `Spec.VolumeSize`, the backing image `Status.RealSize`, and the shard `Spec.Size` on the disk ([`node_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/node_controller.go#L993-L1027)). It keeps its meaning: the space of the components that Longhorn operates. An earlier version of this requirement added the erase folder to `StorageScheduled`, which changed its users. With `StorageScheduled` unchanged, they keep their behavior:

- The node validator rejects the removal of a disk while its `StorageScheduled` is not 0 ([`validator.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/webhook/resources/node/validator.go#L228-L236)). Thus the erase folder never blocks the removal of a disk from the node spec.
- The node metrics ([`node_collector.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/metrics_collector/node_collector.go#L326-L331)) and the REST disk object ([`model.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/api/model.go#L505-L517)) show `StorageScheduled` as today.
- CSI `GetCapacity` keeps its formula: the over-provisioning limit minus `StorageScheduled` ([`controller_server.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/csi/controller_server.go#L834-L845)). It skips a disk whose condition `Schedulable` is not `True`. Thus a disk in `DiskPressure` from an erase backlog gives no capacity there.

The scheduler reads the InstanceManager resource when it schedules. Thus the value is as fresh as the scanner: it changes at most once a minute, or at once after an overwrite ends. The disk condition `Schedulable` follows the sync of the node controller, at most 30 seconds later.

#### Recording unerased releases

The component that detects an unerased release writes it to its log, with the operation, the replica directory, the file, and the reason. The log is the complete record. Longhorn raises no event for it.

| Case | Record |
| --- | --- |
| The engine helper cannot rename a file, for a reason other than `ENOENT` | The replica process or the sync agent removes the file as today and logs an unerased release |
| The manager cannot move a replica image file of a deleted replica, for a reason other than `ENOENT` | The manager removes that file as today and logs an unerased release |
| The write lease is refused with `EINVAL` | The eraser removes the file without an overwrite and logs an unerased release |
| The overwrite fails | The eraser removes the file and logs an unerased release |
| The removal of a name fails at the end of an overwrite | The eraser logs the error. A failed removal after a failed overwrite is already logged as an unerased release |
| The overwrite stops because the instance manager ends, or because an erase cancellation removed the file | Not an unerased release; no log. After an instance manager restart, the eraser overwrites the file again from the beginning |

#### Failure handling summary

| Situation | Behavior |
| --- | --- |
| Overwrite returns an error (for example I/O error, no space) | File removed; unerased release logged; failure reported to the scanner; no retry when the removal succeeds |
| Write lease refused with `EINVAL` | The scanner marks the item ready; the eraser removes the file without an overwrite and logs an unerased release |
| File still open in a process | Item blocked; checked again at the next scan; not an unerased release |
| File has a name in a replica directory | Item blocked; nothing overwritten and nothing released |
| All names of one inode are erase items | The inode is overwritten once, and all its names are removed |
| After the scan, a recorded erase name went away, or a reader opened the file | `notReady`; the manager tries the next ready item; the next scan updates the state |
| The item named in `DiskEraseItemStart` does not exist, or the scanner does not know the disk | `notFound`; the manager tries the next ready item |
| An overwrite already runs on the disk | `busy`; the manager waits for the next poll |
| The open of the named item fails with an error other than `ENOENT` | Logged; `notReady`; the scanner also finds the item blocked |
| `DiskEraseItemStart` returns an RPC error | The monitor logs it, goes on to the other disks, and tries again at the next poll |
| The status did not change in a poll, but ready items wait | The monitor still runs the next-erase step in that poll |
| The disk condition `Ready` of a disk is not `True` | The disk is not in the request; at the next poll that gets an answer, `eraseStatus` has no key for it, and the disk has no ready item |
| Instance manager or node restarts during an overwrite | No log; the scanner scans again, and the manager asks again for the file, which is overwritten from the beginning |
| The instance manager is `stopped`, `error`, `starting`, or `upgrading` | The instance manager controller removes `eraseStatus` with the instance list |
| The instance manager is `unknown`, for example while its node is down | `eraseStatus` keeps its last value, as the instance list; the disk does not show as clear |
| The Instance Manager resource is deleted | The field goes with the resource; a new default instance manager starts without it |
| Default instance manager changes | The previous one finishes the overwrite in progress; its scanner stops within 5 minutes; the scanner of the new one finds the file blocked while the previous one has it open |
| No `DiskEraseStatus` call for 5 minutes | The scanner stops; an overwrite in progress continues to its end |
| Disk changed to the empty value | Erase cancellation. The manager removes the erase folder. The eraser stops after its current write, without a log and without a report |
| Removal or creation of the erase folder fails | `DiskEraserReady` `False` with the reason of the step; the next reconcile tries again |
| Erase folder removed by hand while the disk is set to `zero` | Releases remove their files as today, without a log, until the manager creates the folder again |
| Replica deletion stops after some files moved | The finalizer stays; the next reconcile moves the files that are left and removes the directory |

### Test plan

#### Unit tests

- Erase primitive:
  - It writes only allocated extents. Holes stay holes, and the allocated size does not increase.
  - It leaves zeros in every allocated extent.
  - It calls the progress function once before the first chunk with the total bytes to write, and after each chunk. It stops when that function asks for it.
  - A canceled context stops the overwrite between chunks.
  - It reports a write error with the bytes written.
- Disk erase method and erase folder in the manager:
  - The webhook rejects `zero` on a block disk, and accepts it on a filesystem disk.
  - The webhook accepts the empty value and a missing field on every disk. No mutator adds the field.
  - The default disks configuration annotation sets `eraseMethod` on a new disk.
  - `DiskEraserReady`: `True` for spec `zero` with the folder. `False` with `EraseFolderCreationFailed` or `EraseFolderRemovalFailed` after each failed step, and the next reconcile tries again. No condition for the empty value when no folder exists. `False` for the empty value while the folder is still there.
  - Each reconcile creates or removes the folder from the current spec value. The spec changes from `""` to `zero` and back before the next run of the disk monitor. The result is no folder.
  - With `zero`, the controller creates a missing folder again.
  - The disk monitor reports whether the folder exists.
- Engine helper:
  - With an erase folder, four releases move the `.img` file to `erase/<replica directory>/<UUIDv7>-<file name>`. They are a leaf removal, a coalesce, a revert, and the forced removal of an extra file in a rebuild. The coalesce moves the old file of the child. They remove the `.img.meta` and checksum files.
  - Without an erase folder, `mkdir` fails with `ENOENT`, the releases remove the file as today without a log, and no folder is created.
  - A rename that fails for a reason other than `ENOENT` removes the file and logs an unerased release.
  - Two names do not move into the erase folder. One is the name that a coalesce removes from the merged file. The other is the old head name after a snapshot.
  - Two releases of the same snapshot name get different item names.
  - After a failed local rebuild sync, the sync agent moves each handled `.img` file and removes each handled `.img.meta` file. A handled file that does not exist gives no item and no log.
- Erase scanner:
  - It sorts the items of a disk across all subdirectories by the UUIDv7 of the name, oldest first.
  - A file with one name and no other open descriptor is ready.
  - A file that another process holds open is blocked, and counts in `blockedItemCount`. It is ready at the next scan after the descriptor is closed.
  - A file with a name in a replica directory is blocked. Its content stays readable through the other name.
  - The answer has at most 10 ready items for each disk, the oldest ones.
  - The summary of the disk is zeros without the erase folder.
  - A disk whose first scan has not ended has no summary.
  - `itemSize` counts an inode with two names under the erase folder once.
  - It removes an empty `erase/<replica directory>/` only when the replica directory no longer exists.
  - It sends an event on InstanceWatch when a scan or a report changes the state, and none when nothing changed.
  - It scans a disk again after an end report of the eraser whose removals succeeded. A start notification sends an event and starts no scan.
  - The end of the first scan of a disk sends an event, also with a summary of zeros.
  - An item that is gone between the listing and the open of step 4 is skipped, and is not ready.
  - An open that fails with an error other than `ENOENT` gives a blocked item and a log line.
  - Without a call for 5 minutes, it stops scanning.
- Eraser:
  - `DiskEraseItemStart` for a ready item answers `started`. The eraser overwrites the file, removes it, and reports the success.
  - A second `DiskEraseItemStart` on the same disk during an overwrite answers `busy`.
  - An item that does not exist, and a disk that the scanner does not know, answer `notFound`.
  - Two items of one inode without a name in a replica directory: the inode is overwritten once, and both names are removed.
  - A live name of an inode in a replica directory, and two erase items of the same inode. The test removes one erase item before the open and the other after the open, before the `fstat`. `st_nlink` (1) is smaller than the count (2), and the answer is `notReady`.
  - A process opens the file after the scan: the lease is refused again, and the answer is `notReady`.
  - A lease refused with `EINVAL` answers `started`. The eraser removes the file without an overwrite, logs an unerased release, and reports the failure.
  - A failed overwrite removes the file, logs an unerased release, and reports the failure.
  - A removal of a name that fails at the end, for example with `EROFS`: the eraser logs it and reports the failed removal. The manager gets no ready item for that inode in the next poll.
  - An open that fails with an error other than `ENOENT`: the answer is `notReady`, and the eraser logs the error.
  - `started` comes after the start notification to the scanner, and the scanner sends an event without a scan.
  - Two concurrent `DiskEraseItemStart` calls on one disk give one `started` and one `busy`.
  - After a `notReady` or `notFound` answer of steps 2 to 4, and after each end, the next `DiskEraseItemStart` on the disk does not answer `busy`.
  - A lease refused with `EINVAL` goes through step 5. The disk is busy, and the start notification goes to the scanner. Then the failure end runs without a call of `EraseFile`.
  - A removal of the file during the overwrite stops the overwrite after the current write. The eraser closes the file, logs nothing, and reports nothing.
  - A canceled context during an overwrite: the eraser closes the file, removes no name, and logs nothing. After a restart, the file is overwritten from the beginning.
  - `currentFileBlockCount` is the count of allocated 4 KiB blocks, and `currentFileErasedBlockCount` grows after each write.
- Manager:
  - The monitor calls `DiskEraseStatus` only on the default instance manager. The request names the filesystem disks that have a disk UUID and whose disk condition `Ready` is `True`.
  - The monitor writes `eraseStatus` of the default v1 instance manager in the same status update as the instance list. A disk without a summary in the answer has no key. A change of `eraseStatus` alone also gives a status update. The ready items are not in the status.
  - Next erase: for a disk set to `zero` with no current file, the monitor calls `DiskEraseItemStart` for the oldest ready item. On `busy` it sends no other request for the disk in this poll. On `notReady` and on `notFound` it tries the next ready item. A disk with a current file, and a disk set to the empty value, get no request.
  - A poll in which `im.Status` does not change, for example after `busy` or after a restart of the manager. The monitor still calls `DiskEraseItemStart` for the ready item.
  - An RPC error of `DiskEraseItemStart` for one disk. The monitor logs it, sends the requests for the other disks, and tries again at the next poll.
  - An InstanceWatch message from the scanner makes the monitor poll at its next tick of 1 second.
  - The instance manager controller removes `eraseStatus` with the instance list in the states `stopped`, `error`, `starting`, and `upgrading`.
  - In the state `unknown`, `eraseStatus` keeps its last value, as the instance list does.
  - A new default instance manager starts without `eraseStatus`.
  - `DiskEraseStatus` returns `Unimplemented` or another error: `eraseStatus` does not change.
  - `GetDiskSchedulingInfo` fills `StorageErasing` from `itemSize` of the instance manager that `instanceManagerName` of the disk names.
  - It gives 0 for an empty name, a missing resource, and an instance manager that is not `running`, also `unknown`. It gives 0 for a disk without an entry, and for a failed read, with no error.
  - `IsSchedulableToDisk` fails the scheduling space condition when `size + StorageScheduled + StorageErasing` is above the limit. The same disk passes with `StorageErasing` at 0.
  - `IsSchedulableToDiskConsiderDiskPressure` adds `StorageErasing` to its usage percentage. A disk whose erase backlog puts the percentage at or above `diskPressurePercentage` fails the check.
  - Replica deletion, with a fake host namespace:
    - a disk with an erase folder: each replica image file moves to `erase/<replica directory>/<UUIDv7>-<file name>`. Then the rest of the directory is removed;
    - a disk without an erase folder: `mkdir` fails with `ENOENT`, and the deletion of today runs. The controller does not create the erase folder;
    - a move that fails for a reason other than `ENOENT`: that file is removed, and an unerased release is logged;
    - a step that fails after some files moved: the finalizer stays, and the next reconcile moves the files that are left.

The Go tests cover the crash and error cases. This proposal adds no fault-injection hook to a production binary.

#### Engine integration tests

These tests run on a replica directory on a dedicated loop device, with an erase folder at the disk root. The instance manager is not part of them. They check the erase item that a whole-file release creates. The tests of the instance manager and the end-to-end tests check the overwrite.

- Remove a leaf snapshot, coalesce a snapshot, revert: the released file is an erase item, and its content is intact. The volume and the kept snapshots read back unchanged.
- A backup or an export of snapshot `X` runs while the parent of `X` is coalesced. The released file is the old inode of `X`, which the reader holds open. The item is created, and the reader gets the content of `X`.
- Rebuild preparation that removes extra files in a reused directory: each removed file becomes an erase item.
- A local rebuild from a source replica on the same node fails in the local sync after it handled some files. Each handled replica image file becomes an erase item, and the handled `.img.meta` files are removed. Then the remote sync runs, and the rebuild completes.

Without an erase folder, the same releases remove the files as today.

#### Integration and end-to-end tests

- Disk erase method: a change of `eraseMethod` in the Node spec to `zero` creates the erase folder. A change back to the empty value removes the folder.
- Volume deletion with the disks set to `zero`: the Volume and Replica resources are gone without a wait for the overwrite. `itemCount` rises within about one minute and then goes back to `0`. The next item starts about one second after the end of an overwrite. After that, the marker written to the volume cannot be found on the disk of any replica node.
- Replica deletion and eviction on a disk set to `zero`.
- Snapshot delete and purge, and a snapshot revert followed at once by a detach. The marker in the released files is gone when `itemCount` is `0`.
- A volume has replicas on a disk set to `zero` and on a disk set to empty. Releases on the first disk become erase items. Releases on the second disk remove the files as today. The replicas stay healthy, and their data is the same.
- A change from the empty value to `zero` is not retroactive.
- Erase cancellation: a disk with an overwrite in progress and other waiting items is set to empty. The eraser stops the overwrite, the erase folder is removed, and `itemCount` becomes `0`. No unerased release is logged.
- A file is blocked while a process on the host holds it open. Open the snapshot file before the purge (`exec 3< volume-snap-X.img`), and purge the snapshot. `blockedItemCount` is `1` while the descriptor is open. After `exec 3<&-`, the file is overwritten.
- A backup of snapshot `X` runs while the parent of `X` is coalesced. The released file is blocked while the backup runs, the backup is intact, and the file is overwritten after the backup ends.
- `fs.leases-enable=0` on a node: an item on that node is removed without an overwrite, and the instance manager logs an unerased release.
- Volume deletion while one replica node is down, with that replica on a disk set to `zero`: the volume is deleted. Its directory later appears as orphaned replica data. While the node is down, its default instance manager is `unknown`, and no disk of the node shows as clear.
- Restart of the default instance manager during an overwrite: the file is overwritten from the beginning. While the instance manager is `starting`, its status has no `eraseStatus`.
- Instance manager upgrade during an overwrite: the previous instance manager finishes the current file, and the new default instance manager overwrites the other items. The new scanner finds the current file blocked while the previous eraser has it open.
- Live engine upgrade and live migration on a disk set to `zero`. An inactive Replica resource refers to the same directory as the active one. Deleting the inactive one does not move or remove anything, as today. Deleting the active one moves the image files into the erase folder.
- The write lease check, with the reader in another pod. Run it on the filesystems that Longhorn supports for replica disks (ext4, XFS), and on the oldest supported kernel.

### Upgrade strategy

- Every existing disk has the empty disk erase method. A missing field in the Node spec is the same as the empty value. Thus no Node spec needs a conversion. No release changes after an upgrade until an administrator sets a disk to `zero`. Only `eraseStatus` appears in the status of the new default instance manager.
- No component adds the field to an existing disk spec, and no mutator sets a default. Thus an unrelated update of a Node still passes the webhook. This includes a Node with a block disk while the v2 data engine is disabled, and a scheduling-only update after the Kubernetes Node was deleted.
- No volume, engine, or replica changes, and no data migration is necessary.
- An engine image without this feature does not use the erase folder. Its replicas release files as today, also on a disk set to `zero`. See [Limitations](#limitations).
- The default instance manager of the release has `DiskEraseStatus` and `DiskEraseItemStart`. The disk service API version stays 1, and an older instance manager answers `Unimplemented`. Until the new instance manager runs, erase items wait, and `eraseStatus` is missing. Replica deletions do not wait. The proto of the InstanceWatch stream does not change.
- The Node disk spec field, the InstanceManager status field, and the disk condition type `DiskEraserReady` are new. Until the default instance manager of the release runs, the scheduler counts the erase folder as 0, and scheduling behaves as today. This proposal adds no new CRD.
- A downgrade is not supported, as for Longhorn in general. Erase items that exist at that time stay on the disk.

## Note

- Secure erase never blocks a data release. This prevents a deadlock in which Longhorn cannot reclaim space, for example on a full or failing disk. On a filesystem that overwrites in place, an overwrite of allocated extents needs no new space. On copy-on-write or thin-provisioned storage, it can.
- Prior art: OpenStack Cinder offers `volume_clear` (`zero`) for thick LVM volumes only, and stopped using `shred` in 2016. Its [security documentation](https://docs.openstack.org/cinder/latest/admin/security.html) states that writing over a volume "does not ensure that the data will be actually erased on the physical disks, as the storage solution could be doing copy-on-write or other optimizations".
- The follow-up about orphaned replica data (https://github.com/longhorn/longhorn/issues/14626) can move the image files of an orphaned replica directory into the erase folder of its disk.
- The v2 data engine uses block disks. Its proposal (https://github.com/longhorn/longhorn/issues/14621) can allow `eraseMethod` values on block disks.
- An erase item name starts with a UUIDv7, before the name of its snapshot file. A snapshot name can occur again in one replica directory while an earlier item of that name still waits. The REST API passes the name that the user gives to the engine ([`snapshot.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/api/snapshot.go#L46)), and so does a Snapshot resource ([`snapshot_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/snapshot_controller.go#L799)). The engine generates a UUID only for an empty name ([`control.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/controller/control.go#L229-L233)). A replica rejects only a name that is in its chain now ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L975-L978)).
- Some filesystems can move a range of blocks from one file to another without a copy (reflink on XFS). There, range releases can also become erase items. This is for a later proposal, because ext4 cannot do it.

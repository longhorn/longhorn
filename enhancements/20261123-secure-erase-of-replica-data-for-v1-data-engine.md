# Secure Erase of Replica Data for V1 Data Engine

## Summary

Longhorn never overwrites v1 replica data when it lets go of it. Deleting a volume, a replica, or a snapshot unlinks files. Trimming a filesystem punches holes. In both cases the old blocks go back to the free space of the node's filesystem with their content intact. Until something else uses them again, they can be read back from the raw device.

This proposal adds an optional data erase method for v1 volumes. The user chooses it when the volume is created. For a volume that has a method:

- A replica deletion, a snapshot purge, a snapshot revert, or a rebuild moves each replica image file that it lets go of into an erase folder on its disk. The instance manager overwrites the file there and then removes it.
- A filesystem trim reports success and releases nothing, and a purge does not prune a snapshot.
- The default instance manager of each node keeps the list of files that wait for their overwrite. Its InstanceManager resource shows the list. The instance manager controller of longhorn-manager decides which file the instance manager overwrites next.

Two methods are available: one pass of zeros, and a three-pass method (zeros, ones, random) for users whose audit checklist requires it.

The result is a NIST SP 800-88 Rev. 2 "Clear" on a best-effort basis. It is not a "Purge". It is not related to device-level commands such as ATA Secure Erase or NVMe Sanitize.

### Related Issues

- https://github.com/longhorn/longhorn/issues/7699
- https://github.com/longhorn/longhorn/issues/7700 (test)
- https://github.com/longhorn/longhorn/issues/14621 (v2 data engine counterpart, out of scope here)
- https://github.com/longhorn/longhorn/issues/14626 (orphaned replica data, out of scope here)

## Motivation

Users who must follow a data sanitization policy must show that volume data is not left readable on a node disk after it is removed. The request behind this feature came from an auditor. The auditor asked for a three-round wipe (zeros, ones, random) of the files under the replica directory, with DoD and NIST as the reference.

Two facts shape the design:

- The current standard does not ask for multiple passes. [NIST SP 800-88 Rev. 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r2.pdf) (September 2025, supersedes Rev. 1) states in its change log that the "clear" method "was clarified such that multi-pass overwrite is not needed". It calls the pass-count language of DoD 5220.22-M obsolete, and it notes that DoD removed overwriting specifications from NISPOM in 2006. Thus one pass is the default here. The three-pass method is only for users bound to an older checklist.
- Data that has been released cannot be found again. After a file is unlinked or a hole is punched, the file no longer addresses its blocks. An overwrite of the remaining files at volume deletion does not reach blocks that an earlier snapshot deletion or trim released. Thus a volume must be covered from its creation and for every release, not once at the end.

### Terms

- **Replica image file**: a file in a replica's data directory that holds volume data. It is the volume head or a snapshot (`volume-head-*.img`, `volume-snap-*.img`), or a temporary data file that a backup restore left behind (`volume-delta-*.img`, `*.img.snap_tmp`).
- **Data release**: the event in which replica data blocks leave Longhorn's control and return to the free space of the node's storage. The last name of a replica image file is unlinked, the file is truncated, or a hole is punched in it.
- **Whole-file release**: a data release that lets go of an entire replica image file. Examples: a snapshot file that a purge removes, the old volume head after a revert, every file of a deleted replica.
- **Range release**: a data release that lets go of part of a replica image file that stays in use, by punching a hole in it. Examples: a filesystem trim, the pruning of a snapshot.
- **Secure erase**: an overwrite of replica data before its data release.
- **Erase folder**: the directory `erase` at the root of a node disk, with one subdirectory for each replica directory. The erase items of that disk wait there until they are overwritten and removed.
- **Erase item**: one replica image file of a whole-file release in the erase folder, together with its erase metadata. Both files are named by a new unique erase ID.
- **Erase metadata**: the `.meta` file of an erase item. It is the snapshot `.meta` file that the release made free, usually the one of the released file, with an added part. That part holds the original path of the file, the data erase method, the state of the item, and its eraser.
- **Eraser**: the instance manager that overwrites an erase item.
- **Reachable replica**: a replica whose data directory the Longhorn components on its node can access, whether or not its replica process runs.
- **Unerased release**: a data release, or data left behind on a disk, of a volume that has a data erase method, without a completed overwrite.

### Goals

- Let a user choose a data erase method for a volume when it is created, with a StorageClass parameter and a global default.
- For a volume that has a method, overwrite every whole-file release of a reachable v1 replica before the file is removed:
  - replica deletion, which includes volume deletion, eviction, and cleanup of failed replicas;
  - snapshot purge (leaf removal and coalesce);
  - snapshot revert (the discarded volume head);
  - removal of extra files when a rebuild prepares a reused replica directory.
- For such a volume, trim and the pruning of a snapshot release nothing.
- Show the files that wait for their overwrite, with their state and progress, in the status of the InstanceManager resource.
- Do not let secure erase fail or hold up a volume operation. Do not keep data on a disk because an overwrite failed. There are two exceptions, because no other component can do this part of the work:
  - A replica deletion waits while the default instance manager of the node does not run or does not support this feature.
  - A replica deletion waits while the disk of the replica is in the node spec but not ready.
- Never overwrite a replica image file that a replica still uses or that a process still has open.
- Do not lose a pending overwrite when a replica process, an instance manager, or a node restarts.
- Log every unerased release that Longhorn can detect, and raise a Warning event when the manager learns of one.
- Record the erase method in the replica data directory, so that a later feature can use it for orphaned replica data.
- Keep the API data-engine neutral, so that the v2 data engine can adopt it without an API change.

### Non-goals

- NIST SP 800-88 "Purge" or "Destroy". An in-place overwrite of a file on a host filesystem cannot make sure that the original physical blocks are overwritten. See [Limitations](#limitations).
- The v2 data engine. Tracked in https://github.com/longhorn/longhorn/issues/14621.
- Orphaned replica data: no overwrite when the orphan is deleted, and no record of that deletion as an unerased release. Tracked in https://github.com/longhorn/longhorn/issues/14626. This proposal only records the method on disk for it.
- Replicas whose node is down when they are removed, and a node or disk that leaves the cluster unexpectedly. Their data stays on the disk, as today. A disk that is in the node spec but not ready makes the replica deletion wait (see Goals).
- A change of the method of an existing volume, which includes turning it on for a volume that was created without one.
- Space reclaim by trim or prune on a volume that has a method. An overwrite of ranges that are released from a file in use is left to a later proposal.
- Control of single erase items through Kubernetes resources, for example to skip or to retry an overwrite.
- Ranges that the receiver of a rebuild punches in a reused replica directory, and files that a backup restore removes or replaces itself. They are logged, not overwritten. See [Limitations](#limitations).
- Data outside the replica data directory: backing image files, temporary files of the backing image manager, and backups in the backupstore.
- Detection or blocking of storage on which the overwrite has no effect.
- Read-back verification of the overwrite.

## Proposal

Add a data erase method to the volume. Its value is empty (no overwrite, the default), `zero`, or `three-pass`. It is set when the volume is created and cannot change afterwards. A new global setting gives the value of a new volume when nothing else specifies one.

A volume with a method is different from other volumes in two ways:

- A whole-file release does not remove the file. The file becomes an erase item in the erase folder of its disk, and the operation continues at once. The erase item keeps the file on the disk until the overwrite is done, so the work continues after a restart. The overwrite works on the replica image file, below the block device of the volume. Writes through the block device only reach the volume head, cannot touch snapshot files, allocate new blocks, and are not possible after the volume is detached.
- Trim and prune release nothing. The engine reports success for an unmap and passes nothing on. A purge does not prune the snapshot under the volume head. The data stays in the replica image files until a whole-file release lets go of the file.

The default v1 instance manager of each node tracks the erase items of the node's disks, and longhorn-manager decides which item the instance manager overwrites next:

- The replica moves a released file and its snapshot `.meta` file into `erase/<replica directory>/`, under a new erase ID. The `.meta` file becomes the erase metadata.
- A scanner in the default instance manager finds the erase items and keeps their list in memory. It decides whether an item is ready. No other name of the file must be left in a replica directory, and the kernel must confirm that no process has the file open. A file that a process can still read waits. This is not a failure.
- The instance manager monitor of longhorn-manager gets the list and keeps it in memory. It writes the oldest items into the InstanceManager status. The instance manager controller picks the oldest ready item of each disk and asks the default instance manager to overwrite it.
- After the overwrite, the instance manager removes the erase item, and the item leaves the list.

The method is fixed at creation. Thus the engine and replica processes get the method when they start, and need no new requests to learn it.

Secure erase is best-effort. If an overwrite cannot be done or fails, the data is released, and Longhorn records an unerased release.

### User Stories

#### Story 1: deleting a volume under a sanitization policy

An operator must show that the data of an application that is no longer used is not left on the node disks.

- **Before**: Deleting the volume unlinks the replica files. The operator logs in to every node that held a replica and overwrites the files by hand before the deletion. The operator cannot do this for snapshots that were deleted or blocks that were trimmed earlier.
- **After**: The volume is created from a StorageClass with `dataEraseMethod: "zero"`. Snapshot deletions, reverts, and finally the volume deletion let go of files. Longhorn overwrites each such file before it removes it. Apart from the rebuild and restore releases in [Limitations](#limitations), nothing leaves the files of the volume in between. The operator watches the `instanceErase` status of the default instance managers until no item of the volume is left. Then the operator checks the Longhorn logs and events for unerased releases.

#### Story 2: an audit checklist that requires three passes

An auditor requires three rounds: zeros, ones, random.

- **Before**: Not possible in Longhorn.
- **After**: The operator sets `dataEraseMethod: "three-pass"` on the related volumes. The documentation states that this adds no protection over one pass on current media, and that it costs three times the I/O.

#### Story 3: trimming a filesystem

A large table of a database volume is dropped, and the filesystem is trimmed.

- **Before**: The engine punches the trimmed ranges out of the volume head, and out of removed snapshots directly under the head. The blocks of the dropped table return to the node filesystem unchanged.
- **After**: The volume has a method, so the trim releases nothing. The blocks stay in the replica image files, and the filesystem in the volume uses them again for new data. Longhorn overwrites them when it releases the files that hold them, at the latest when the volume is deleted. The volume does not become smaller on the node disk.

#### Story 4: an overwrite that takes too long

A large volume on a slow disk is deleted. The operator needs the space back before the overwrite can finish.

- **Before**: Not applicable.
- **After**: Longhorn has no action for this. The documentation tells the operator how to remove the erase items of the volume by hand on the node, while they are not in the state `erasing`. Each item that the operator removes this way is an unerased release, and the operator records it.

### User Experience In Detail

#### Enabling

Global default, for a volume that is created without a method of its own:

```yaml
apiVersion: longhorn.io/v1beta2
kind: Setting
metadata:
  name: data-erase-method
  namespace: longhorn-system
value: '{"v1":"zero"}'
```

Per StorageClass:

```yaml
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: longhorn-erase
provisioner: driver.longhorn.io
parameters:
  numberOfReplicas: "3"
  dataEraseMethod: "zero"
```

Per volume: in the create request of the Longhorn UI or API, or in `spec.dataEraseMethod` of a new Volume resource. An empty value means no overwrite.

The global setting is only a default for new volumes. An empty value means "no overwrite" and cannot also mean "not given". Thus each entry point applies the setting differently:

- CSI: when the StorageClass has no `dataEraseMethod` parameter, the CSI driver uses the setting. A StorageClass with `dataEraseMethod: ""` gives no method, also when the setting has one.
- Longhorn REST API: when the create input has no `dataEraseMethod` field, the manager uses the setting. An empty field gives no method.
- Volume resource created directly: the admission webhook does not apply the setting. A resource without the field has no method.

A change of the setting does not change existing volumes.

The method cannot change after the volume is created. To put existing data under secure erase, create a new volume with a method and move the data to it.

#### What the user observes

- Deleting a volume or a replica, purging snapshots, and reverting to a snapshot take as long as they do without a method. The replica image files that they let go of become erase items. Longhorn overwrites them afterwards.
- The default instance manager of each node shows its erase items in `status.instanceErase`, grouped by disk UUID and replica directory:

  ```yaml
  status:
    instanceErase:
      7d6c5b4a-1f2e-4d3c-9b8a-0e1f2a3b4c5d:
        pvc-1a-3f2b9c1d:
          01a253aa-4f00-7e5f-8a9b-0c1d2e3f4a5b:
            originalFile: replicas/pvc-1a-3f2b9c1d/volume-snap-s1.img
            creationTimestamp: "1796700000"
            state: erasing
            inode: "1310723"
            size: "21474836480"
            erasedBy: instance-manager-0a1b2c3d
            erasedSize: "8804682752"
          01a253aa-9d20-7f60-9b0c-1d2e3f4a5b6c:
            originalFile: replicas/pvc-1a-3f2b9c1d/volume-snap-s2.img
            creationTimestamp: "1796700020"
            state: blocked
            inode: "1310725"
            size: "1073741824"
  ```

  A replica directory without items has no key. Only the default instance manager of the node has the field.
- The disk space of an erase item stays in use until the item is overwritten and removed. Thus space comes back later than the operation reports. During an overwrite, the instance manager logs its progress once a minute, with the write rate and an estimate of the time left.
- An erase item that a process can still read is `blocked`. The instance manager overwrites it after the file is closed. An example is a backup that started before a purge.
- A failed overwrite leaves its item in the state `error` for 3 hours, with the reason. The file itself is already removed.
- A filesystem trim succeeds and frees nothing. Longhorn rejects its trim action for the volume with a message that tells why. A recurring `filesystem-trim` job skips the volume.
- The actual size of the volume on the node disks only increases, up to its nominal size. A snapshot that is deleted while it is directly under the volume head keeps its space. A later purge merges it after a newer snapshot exists.
- The Node resource of every node has a condition `FileLeasesEnabled`, also when no volume has a method. Longhorn requires the host sysctl `fs.leases-enable` to be `1`, and the condition is `False` for any other value. With leases disabled (`0`), every erase item on that node fails.
- An unerased release is written to the log of the component that detected it. When the manager learns of one, it raises a Warning event. Examples: the node of the replica was down when the replica was removed, or the overwrite returned an I/O error.

#### Limitations

The documentation must state these clearly.

- Secure erase is a best-effort "Clear". Through the filesystem, it overwrites the blocks that the replica image file currently maps. It protects against reading released blocks back from the node disk with ordinary tools.
- It has no effect when the storage under the replica directory does not overwrite in place. In these cases the old content can stay after the overwrite:
  - copy-on-write filesystems such as Btrfs and ZFS, and XFS files that share extents through reflink: the overwrite goes to new blocks, and the old blocks are released unchanged;
  - ext4 mounted with `data=journal`: a copy of the data is also in the journal;
  - thin-provisioned LVM with snapshots, or a snapshot taken below the filesystem;
  - flash storage: the flash translation layer can keep old content in blocks that are no longer mapped.
  Longhorn does not detect or block these configurations.
- For a "Purge", use an encrypted volume and make its passphrase unrecoverable. The LUKS2 header with the wrapped volume key is stored in the volume data, and thus in every replica, snapshot, and backup. Deleting the Kubernetes Secret alone does not remove those copies.
- The method is fixed when the volume is created. A volume that was created without a method cannot get one. This includes every volume that exists before the upgrade. Its data must move to a new volume.
- A volume with a method does not give space back through trim or prune. Its replicas grow up to the nominal size of the volume. They stay there until snapshots or the volume are removed. Do not use a method for workloads that use trim to keep thin-provisioned volumes small.
- The volume option `unmapMarkSnapChainRemoved` has no effect on a volume with a method, because the engine passes no unmap on.
- The overwrite never blocks a release. The log is the complete record of the unerased releases that Longhorn detects. A Warning event is a notification, not an archive. The manager raises it only when it learns of the unerased release. Kubernetes keeps events for a limited time: one hour by default, the [`--event-ttl`](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/) of the API server. For an audit, collect the logs.
- The instance manager overwrites an erase item only after every process has closed the file. A process that keeps the file open keeps the file and its space in the erase folder.
- The overwrite needs file leases. When leases are disabled on the host (`fs.leases-enable` is `0`), every erase item fails. The instance manager removes the file without an overwrite and records an unerased release. The Node condition `FileLeasesEnabled` shows this before it occurs.
- A slow or failing disk delays the overwrite of its erase items for as long as necessary. There is no time limit. The instance manager does not try again after an overwrite returns an error. It removes the file and records an unerased release.
- A crash during a write of the erase metadata can leave a `.meta` file that cannot be read. The scanner then replaces it, logs it, and uses the method `zero`. An item of a `three-pass` volume then gets one pass only.
- The status shows the oldest 100 erase items of each disk. When a disk has more, the condition `EraseItemListTruncated` of the InstanceManager resource gives the real count. When the list answer is truncated (see the next item), the status shows the oldest items of the answer.
- One list answer holds at most 10000 erase items of a node, and at most 3 MiB. When a node has more, the manager sees the ready items first, and the other items when the list becomes shorter.
- A replica deletion waits while the default instance manager of the node does not run or does not support this feature. It also waits while the disk of the replica is in the node spec but not ready. The volume deletion then waits too. To release such a replica without an overwrite, disable scheduling on the disk and remove the disk from the node.
- Deleting a volume or an instance manager does not wait for the erase items. Before a disk is removed from Longhorn, its replicas must be evicted, which turns their files into erase items. Make sure that the status shows no item of the disk before the removal. Longhorn does not block the removal, so that a user can still force it with full knowledge. Files that stay in the `erase` directory of a removed disk must be overwritten and removed by hand.
- Uninstalling Longhorn and deleting a Node resource do not wait for erase items. The files stay in the `erase` directory of each disk. A replica deletion that does not complete within the grace period of the uninstall leaves its replica directory on the disk. Each of these cases is an unerased release. To keep the guarantee, wait until the status shows no erase item before the uninstall.
- [A downgrade of Longhorn is not supported](https://longhorn.io/docs/latest/deploy/upgrade/). Erase items that exist at that time stay on the disk, and nothing processes them.
- A replica that cannot move a file into the erase folder during a purge, a revert, or a rebuild removes it as today. Only its own log records it.
- A replica that is not reachable when it is removed is not overwritten. Its data stays on the disk and later appears as orphaned replica data. Deleting that orphan does not overwrite it and does not record anything until https://github.com/longhorn/longhorn/issues/14626 is implemented.
- A rebuild into a reused replica directory punches holes in files where the source has holes. A backup restore removes and replaces some files itself. Longhorn does not overwrite these releases. The sync agent logs one unerased release per file for a punch over allocated data, and for each file that a restore removes or replaces.
- Data outside the replica directory (backing images, backups) is not covered.
- Encrypted volumes are treated like other volumes.
- The engine image of the volume must support secure erase. Longhorn does not check this when the volume is created. On an engine image that does not know the start parameter, the engine and replica processes of a volume with a method fail to start. The volume then cannot be attached.

### API changes

#### Setting

`data-erase-method`: data-engine-specific, string, default `{"v1":""}`. Allowed values: empty (no overwrite), `zero`, `three-pass`. Only the `v1` key exists. The v2 data engine adds its key in its own proposal. The setting is the method of a new v1 volume that is created without one. Existing volumes do not use it. The Helm chart exposes it as `defaultSettings.dataEraseMethod`.

#### CRD

- `Volume.spec.dataEraseMethod`: empty (default, no overwrite), `zero`, `three-pass`. Immutable: the admission webhook rejects a change.
- `Engine.spec.dataEraseMethod` and `Replica.spec.dataEraseMethod`: the method of the volume. The volume controller writes it when it creates the resource. Immutable.
- New condition type `FileLeasesEnabled` in `Node.status.conditions`.
- New field `InstanceManager.status.instanceErase`: a map from disk UUID to replica directory name to erase ID. Only the default v1 instance manager of the node has it. The instance manager monitor writes it. The instance manager controller removes it from an instance manager that is no longer the default. Each item has these fields, all strings:

  | Field | Content |
  | --- | --- |
  | `originalFile` | path of the data file before the move, relative to the disk root |
  | `creationTimestamp` | UNIX time in seconds when the item was created |
  | `state` | `initializing`, `pending`, `blocked`, `erasing`, or `error` |
  | `inode` | inode number of the data file |
  | `size` | size of the data file in bytes |
  | `erasedBy` | name of the eraser; set while `erasing` |
  | `erasedSize` | bytes written by the overwrite so far; set while `erasing` |
  | `failedAt` | UNIX time in seconds of the failure; set in `error` |
  | `errorReason` | why the overwrite failed; set in `error` |

- New condition type `EraseItemListTruncated` in `InstanceManager.status.conditions`. It is `True` when a disk has more than 100 erase items. Its message gives the real count of each such disk.

The same three method values apply everywhere. The admission webhook, and the CSI driver for a StorageClass parameter, reject a value that is not empty for a v2 volume with an explicit "not supported by the v2 data engine" error.

#### StorageClass parameter

`dataEraseMethod`: the same values as the volume field. See [Enabling](#enabling) for a StorageClass without the parameter.

#### Longhorn REST API

- `dataEraseMethod` in the volume model and in the volume create input. In the create input, an absent field and an empty field are different. There is no action to change it.
- The volume action that trims the filesystem returns an error for a volume that has a method.

#### Instance manager disk service (`longhorn/types`, `imrpc`)

New RPCs for filesystem-type disks. Block-type disks are not supported. The API version of the instance manager disk service increases from 1 to 2. The manager calls them only on the default v1 instance manager of the node.

| RPC | Purpose |
| --- | --- |
| `DiskEraseItemList` | The request names the filesystem disks of the node, each with its UUID and path. The answer lists the erase items of these disks with the fields of the status, at most 10000 items and 3 MiB, and the real count of each disk. The call also keeps the scanner of the instance manager running (see [Instance manager](#instance-manager-longhornlonghorn-instance-manager)). |
| `DiskEraseItemStart` | The request names the disk UUID and path, the replica directory, and the erase ID. The instance manager overwrites this item. Answers: `ok` when it starts the overwrite or already overwrites this item; `busy` when it overwrites another item of the same disk; `notFound` when the item does not exist; `notReady` when the item is not ready. |
| `DiskReplicaDirectoryErase` | The request names the disk UUID and path, the replica directory, and the method. The instance manager turns every replica image file of the replica directory into an erase item, then removes the directory. The answer lists the files that it could not move. |

#### Engine (`longhorn/longhorn-engine`)

No RPC of the engine, the replica, the sync agent, or the instance manager proxy changes.

- The engine controller and the replica take the method as a new start parameter, `--data-erase-method`. Without it, or with an empty value, they behave as today. The replica passes the method on to its sync agent.
- The manager passes the parameter whenever the method is not empty, without a check of the engine image. An engine image that does not know the parameter refuses to start the process with an unknown parameter error. Thus a volume with a method on such an image cannot attach, and does not run without secure erase. No version gate is added.
- New optional field `DataEraseMethod` in the `volume.meta` of the replica. The replica writes it from its start parameter. Nothing in this proposal reads the field. It is for the follow-up about orphaned replica data.

## Design

### Implementation Overview

#### Erase primitive (`longhorn/sparse-tools`)

One implementation overwrites a file. Only the instance manager uses it.

- `EraseFile(ctx, file, method)` overwrites the allocated extents of an open file.
- The caller gives an open file. The primitive opens the same inode again through `/proc/self/fd/<fd>` with `O_WRONLY|O_DIRECT`, and does not change the descriptor of the caller. FIEMAP, which sparse-tools already uses with the sync flag, lists the allocated extents, so delayed allocations have extents. The primitive skips holes and unwritten (preallocated, never written) extents. They hold no volume data, and an overwrite of a hole allocates new blocks and can fill the disk.
- The overwrite never writes after the end of the file. Offsets and lengths are aligned to 4 KiB, the direct I/O alignment of sparse-tools. Sometimes a part that holds allocated data cannot be written at that alignment. Then the primitive does not change that part and reports the overwrite as incomplete.
- Each pass writes its pattern over the extents in chunks of 1 MiB or less, and ends with `fdatasync`. `zero` is one pass of `0x00`. `three-pass` is `0x00`, then `0xFF`, then random data.
- The primitive stops between two chunks when its context is cancelled. It reports its progress while it writes. It returns the number of bytes written, as a sum over all passes: a three-pass overwrite of 4 MiB reports 12 MiB. It also returns whether it completed. After a write error, it syncs what it wrote and returns the error with the bytes written. It never releases anything itself.

Only replica image files are overwritten. Metadata files (`*.meta`, `volume.meta`, `revision.counter`, `*.checksum`) hold no volume data. They are removed as today.

#### Erase folder and erase items

The erase folder of a disk is the directory `<disk path>/erase`. It is next to `<disk path>/replicas` and on the same filesystem, so a rename moves a file into it. It has one subdirectory for each replica directory, with the same name, for example `erase/pvc-1a-3f2b9c1d/`. A replica directory name is the volume name, a dash, and a random ID of 8 characters ([`replica_scheduler.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/scheduler/replica_scheduler.go#L748)). Thus the manager gets the volume name of an item from the name of its subdirectory. Two replica instances that share one directory during a live engine upgrade or a migration also share its subdirectory.

Each disk of a replica chain, a snapshot or the volume head, is two files today: `<name>.img` and `<name>.img.meta`, for example `volume-snap-s1.img` and `volume-snap-s1.img.meta`. The replica builds its chain only from the `.meta` files ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L1137-L1163) `readMetadata`). An erase item is two files with a new erase ID, a UUIDv7:

- `<erase ID>.data`: the replica image file.
- `<erase ID>.meta`: the erase metadata. It is the `.img.meta` file of the image file, which keeps its snapshot fields and gets a new object `erase`.

A UUIDv7 starts with its creation time, so the names sort by creation time. The names never collide. A snapshot name is not unique enough for this, because a user can give the same name again while an earlier item of that name still waits (see [Note](#note)).

```json
{
  "Name": "volume-snap-s1.img",
  "Parent": "volume-snap-s0.img",
  "Removed": true,
  "UserCreated": true,
  "Created": "2026-12-01T08:00:00Z",
  "Labels": null,
  "erase": {
    "eraseID": "01a253aa-4f00-7e5f-8a9b-0c1d2e3f4a5b",
    "originalFile": "replicas/pvc-1a-3f2b9c1d/volume-snap-s1.img",
    "method": "zero",
    "state": "pending",
    "creationTimestamp": "1796700000",
    "erasedBy": "",
    "erasedSize": "",
    "failedAt": "",
    "errorReason": ""
  }
}
```

`originalFile` is the path that the data file had before the move, relative to the disk root. The snapshot fields keep the snapshot of the `.meta` file. In a coalesce these two differ (see [Snapshot purge](#snapshot-purge-longhornlonghorn-engine)). The replica decodes the `.meta` files of its own directory only, and ignores fields that it does not know. After the move, no replica reads the file again.

Some image files have no `.meta` file of their own: the delta file of an incremental restore (`volume-delta-<backup>.img`), and files that a crash left behind. The full restore file `volume-snap-<name>.img.snap_tmp` has its own `.snap_tmp.meta`. These files only become erase items in a replica deletion. Then the instance manager writes a `.meta` file that holds only the `erase` object.

A shared Go package in `longhorn/longhorn-engine`, which the instance manager already vendors, reads and writes erase items. Thus the replica and the instance manager use one format.

**Writers of the erase metadata.** After the move, a writer opens the `.meta` file and holds a `flock` on it while it reads and changes it. After it gets the lock, it checks with `fstat` that the file still has a link. If not, another component removed the item, and the writer stops. A component that removes an item also holds the lock. A writer changes the file in place: it truncates it, writes the new content, and syncs it. `flock` is a lock of the host kernel, so it works across pods on the same node. A crash during a write can leave metadata that cannot be read (see below).

**Lock of the eraser.** The eraser also holds a `flock` on the data file, from the start of the overwrite until it has removed the files or written `error`. No other component locks a data file for long. The engine uses `flock` only on lock files of its own, the snapshot hash lock ([`hash.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/hash.go#L74-L97)) and the iSCSI lock, not on replica image files. The kernel releases a `flock` when every descriptor of the lock is closed, thus when the process that holds it ends. The eraser opens the data file with close-on-exec, so that no process that the instance manager starts inherits the lock. Thus the lock shows whether an eraser still works on the item, and two erasers can never overwrite one file at the same time.

**Creation.** The replica makes an erase item in three steps:

1. It writes the `erase` object into the `.img.meta` file in the replica directory, with its normal write of metadata. The object holds a new erase ID, the original path, the method, the state `initializing`, and the creation time.
2. It creates `erase/<replica directory>/` if necessary, and moves the `.img` file to `<erase ID>.data` there.
3. It moves the `.img.meta` file to `<erase ID>.meta`.

Both moves use `renameat2` with `RENAME_NOREPLACE`. The flag needs Linux 3.15 for ext4 and Linux 4.0 for XFS ([`rename(2)`](https://man7.org/linux/man-pages/man2/rename.2.html)). The erase ID is unique, so the flag stops no move in normal operation. It is a free safety check, because a plain rename replaces an existing target without an error. If a move fails with `ENOENT` because the instance manager removed an empty subdirectory at that time, the replica creates the subdirectory again and tries once more. If the replica cannot complete step 1 or step 2, it removes the file as today and records an unerased release.

This order is the order of the removal today. `rmDisk` removes the `.img` file first and the `.meta` file after it ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L886-L909)). Thus a crash between steps 2 and 3 leaves the replica directory as a crash inside `rmDisk` leaves it today. The `.img.meta` file that stays in the replica directory holds the erase ID. A later purge of the same snapshot reads it, finds no `.img` file, and does step 3 with that erase ID. A purge after a crash before step 2 also keeps the erase ID of step 1.

**An erase ID whose data file already exists.** A component can find an erase ID `E` in a `.img.meta` file while `E.data` already exists. It then completes `E` first:

- If the `.img` file is gone, as after a crash in a leaf removal or a revert, it moves the `.img.meta` file to `E.meta`. The release is then complete.
- If the `.img` file is still there, as in a coalesce that it does again, it writes `E.meta` as a copy of the `.img.meta` file, with `O_CREAT|O_EXCL`. If `E.meta` already exists, an earlier attempt made the copy, and the copy is done. Then it writes a new erase ID and the `originalFile` of the file that it moves next into the `.img.meta` file, and continues with the new erase ID. It cannot move the `.img.meta` file, because the chain still needs it.

**States.** The state of an erase item is one of:

| State | Meaning | Set by |
| --- | --- | --- |
| `initializing` | the item is not complete, or a name of its file is still in a replica directory | the replica (step 1); the instance manager in `DiskReplicaDirectoryErase`; the scanner for a `.meta` file that it replaces; a data file without `.meta` has this state without a file that records it |
| `pending` | ready for the overwrite | the scanner of the default instance manager |
| `blocked` | a process has the data file open | the scanner of the default instance manager |
| `erasing` | an overwrite is in progress; `erasedBy` names the eraser | the eraser |
| `error` | the overwrite failed; the data file is removed | the eraser, or the scanner for a refused lease |

**A data file without `.meta`** is `initializing`. The scanner never writes a `.meta` file for it. A later purge or `DiskReplicaDirectoryErase` completes it with the erase ID in the `.img.meta` file. Until then, the creation time of the item is the time in its UUIDv7.

**A `.meta` file without a data file** in the state `error` is a failed item. The default instance manager removes it 3 hours after `failedAt`. In any other state, it is what a crash leaves between the removal of the data file and the removal of the metadata. The scanner removes it.

**An item in `error` that still has its data file** is what a crash leaves inside the failure path, between the write of `error` and the removal of the data file. When the scanner gets the lock of the data file without a wait, it removes the data file. The 3 hours count from `failedAt`.

**A `.meta` file that cannot be read**: the scanner replaces it. It writes a `.meta` file that holds only the `erase` object, with the method `zero` and the state `initializing`, and logs it. The item then goes through the normal flow.

#### Keeping the overwrite away from data in use

An overwrite changes the content of an inode in place. Today a file can be unlinked while a process still has it open, and that reader finishes with the old content. With an overwrite, it reads the pattern instead. After a file is moved into the erase folder, no process can open it by its old path. Only a descriptor that was opened before the move matters.

Each process that reads a replica image file is the replica process that uses the replica directory, or its sync agent. The readers are: the frontend I/O of the replica, a backup, a rebuild file send, the source of a clone, an export to a backing image, a snapshot hash, and a coalesce or a prune. The replica process starts the sync agent as a child process, and the kernel kills the child when the replica process ends. Both run in an instance manager pod on the node of the disk. The state in Kubernetes cannot prove that a descriptor is closed. For example, a backup reports completion before it closes the snapshot chain that it reads. The source of a clone shows only on the Engine of the target volume.

The scanner of the default instance manager makes two checks when an item in `initializing` has both its data file and its `.meta` file. Every minute it takes the lease again for an item in `blocked` (see below). It does not check items in `pending`, `erasing`, or `error` again.

**A file that has a name in a replica directory is never overwritten.** One inode can have two names. When a snapshot is created, the replica links the head file under the new snapshot name and then removes the head name. When a coalesce replaces the child, the replica links the merged file under the name of the child and then removes its own name. If such an operation stops between the two steps, both names stay. While a name of the inode is in a replica directory, a replica can still use the file. This is also true when no process has it open, for example while the volume is detached. The scanner counts the names. It takes `st_nlink` of the data file and subtracts the names of the same inode on the same device that other erase items hold. Its list has the inode of each item.

- If the result is more than 1, a name is left in a replica directory. The item stays `initializing`. [Snapshot purge](#snapshot-purge-longhornlonghorn-engine) shows how such an item can occur.
- If the result is 1 and other erase items hold the same inode, all names are erase items. The scanner keeps the item with the oldest erase ID, and removes the other names and their `.meta` files. It continues with the item that it keeps.
- If the result is 1, the scanner continues with the second check.

An erase item cannot get a new name later. The replica creates links only from names in its own directory ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L407-L424) `hardlinkDisk`, [`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L814-L867) `linkDisk`). After this check, the inode of the item has no such name. Thus the overwrite does not check the link count again.

**The kernel confirms that no descriptor is open.** The scanner takes a write lease (`fcntl` with `F_SETLEASE` and `F_WRLCK`) on the data file, and releases it at once. The kernel grants it only when no other descriptor of the inode is open, in any process or pod.

- Granted: the item becomes `pending`.
- Refused because the file is open: the item becomes `blocked`. Every minute, the scanner takes the lease again for each `blocked` item. It sets `pending` when the kernel grants the lease.
- Refused with `EINVAL`: the item fails. This occurs when leases are disabled on the host ([`leases-enable`](https://github.com/torvalds/linux/blob/v6.12/fs/locks.c#L96-L124), checked at [`fs/locks.c:1852`](https://github.com/torvalds/linux/blob/v6.12/fs/locks.c#L1852)) or on a filesystem without lease support. The scanner sets `error` with the reason and removes the data file without an overwrite.

After the move, no process can open the data file by a path in a replica directory. Thus a file that was `pending` stays without readers. The overwrite takes no lease. Its only lock is the lock of the eraser on the data file, which keeps a second eraser away.

**No range release.** A filesystem trim and the pruning of a snapshot punch holes in a file that stays in use. Such a file is always open, so the checks above do not apply to it. The hole must be punched during the operation, so it cannot wait as an erase item. Thus a volume with a method does not trim and does not prune. See [Filesystem trim and prune](#filesystem-trim-and-prune).

#### Instance manager (`longhorn/longhorn-instance-manager`)

An instance manager knows its own name from the environment variable `POD_NAME`. The instance manager controller sets it in the v1 instance manager pod with the downward API (`metadata.name`). The name of the pod is the name of the InstanceManager resource ([`instance_manager_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/instance_manager_controller.go#L2209-L2211)). An instance manager does not know whether it is the default one, and it does not know the disks of its node. Today the manager builds each replica path and passes it to the replica binary ([`instance_manager.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/engineapi/instance_manager.go#L393-L395)). The disk service does not implement `DiskCreate` for the filesystem disk type ([`disk.go`](https://github.com/longhorn/longhorn-instance-manager/blob/2bb1f53df8/pkg/disk/disk.go#L147-L149)). The manager tells the instance manager both facts through the calls below.

**Scanner.** The scanner runs only while the instance manager gets `DiskEraseItemList` calls:

- Each call names the filesystem disks of the node. For each disk, the instance manager compares the disk UUID with the disk configuration file at the path. It scans a disk only when they match, so it does not scan an empty mount point. It skips a disk whose path it cannot read until the next call.
- At the first call, and for each new disk, it reads every erase item of the disk and loads its metadata. Then it watches the erase folder with inotify. inotify does not watch subdirectories ([`inotify(7)`](https://man7.org/linux/man-pages/man7/inotify.7.html)). Thus it adds a watch for each new replica subdirectory and then reads that subdirectory again. When the inotify queue overflows, it reads all items again. It also reads all items again every minute, together with the check of the `blocked` items.
- It removes an empty replica subdirectory when the replica directory of the same name no longer exists.
- When it gets no call for 5 minutes, it stops the scanner, and drops its list and its watches. An overwrite in progress continues.
- When an item is added or removed, or its state changes, it sends a message on the existing InstanceWatch stream. A change of `erasedSize` alone sends no message.
- An item in the state `erasing` whose data file nobody locks has no eraser any more, for example after a restart of the eraser. The scanner takes the `flock` of the erase metadata, tries the lock of the data file without a wait, and releases it again. When it gets the lock, it sets the item to `pending`, and the overwrite starts again from the beginning.

The manager calls `DiskEraseItemList` only on the default instance manager. Thus a previous default instance manager stops its scanner within 5 minutes of a change of the default, and no request has to tell it.

**`DiskEraseItemList`.** It answers from the list of the scanner: every item of the named disks, and the real count of each disk. An answer holds at most 10000 items and at most 3 MiB of encoded size (`proto.Size`), whichever comes first. This keeps it below the default receive limit of a gRPC client (4 MiB), also when snapshot names are long. With more items, it gives the `pending` and `erasing` items first, oldest first, and then the other items.

**Disk check.** `DiskEraseItemStart` and `DiskReplicaDirectoryErase` also name the disk UUID and path. Before it does anything, the instance manager compares the UUID with the disk configuration file at the path. On a mismatch, for example an empty mount point, it returns an error and changes nothing. The manager then tries again, and a replica deletion keeps its finalizer.

**`DiskEraseItemStart`.** The manager has decided that the instance manager overwrites this item now. The instance manager checks its own work and the item:

1. If it overwrites another item of the same disk, it answers `busy`.
2. If it overwrites this item, it answers `ok`.
3. If the data file or the erase metadata does not exist, it answers `notFound`.
4. It tries the `flock` of the data file without a wait. If another eraser holds it, it answers `notReady`. If the data file or the erase metadata is gone at this point, it answers `notFound`.
5. It takes the `flock` of the erase metadata. If the state is not `pending`, it releases both locks and answers `notReady`.
6. Otherwise it sets the state `erasing` and `erasedBy` to its own name, and releases the lock of the erase metadata. It keeps the lock of the data file. It answers `ok` and overwrites the data file with the recorded method in the background.

In steps 3 to 5 it changes nothing.

During the overwrite, it writes `erasedSize` into the erase metadata once a minute. Thus the scanner of the default instance manager sees the progress through inotify, also when the eraser is a previous default instance manager. It logs the start, the progress once a minute with the write rate and an estimate of the time left, and the result with the bytes written and the duration. The overwrite ends in one of three ways:

- Completed: it removes the data file and then the erase metadata.
- Failed, which includes an unknown method and an allocated part that the primitive cannot write: it first sets the state `error` with `failedAt` and `errorReason`. Then it removes the data file without more overwrite. It does not try again.
- Stopped because the instance manager ends: it does not change the item, which stays `erasing`. The kernel releases the lock of the data file, and the scanner sets the item to `pending`. If no default instance manager comes back, no component can reach the disk.

**`DiskReplicaDirectoryErase`.** It turns every replica image file of the directory into an erase item, then removes the directory:

1. For each `.img.meta` file of the directory, it writes the `erase` object. The object holds a new erase ID, the `originalFile` of the `.img` file, and the method of the request. A `.img.meta` file that already has an erase ID keeps it. When that erase ID already has a data file, it applies the rule in [Erase folder and erase items](#erase-folder-and-erase-items) first.
2. It creates `erase/<replica directory>/` if necessary, and moves each replica image file to `<erase ID>.data` there.
3. It moves each `.img.meta` file to its `<erase ID>.meta`. This also completes an item whose data file a crashed replica moved earlier. For a data file without a `.meta` file, it writes a new `.meta` file that holds only the `erase` object.
4. It removes the directory.
5. It syncs the erase subdirectory and the `replicas` directory, so that the moves and the removal survive a power loss. Then it answers.

The manager calls it only after the replica instance is stopped. Several names of one inode in the directory are all moved, and the scanner keeps one item for the inode. It removes a file that it cannot move, and reports it as an unerased release. Calls for one directory run one at a time. A directory or a file that is already gone counts as success. Another Replica resource of the same directory that is also being deleted can still have a running process. The write lease of the scanner keeps its open files from an overwrite.

#### InstanceManager status and the next erase (`longhorn/longhorn-manager`)

The instance manager monitor already polls each instance manager: once at its start, after each InstanceWatch message, and every 60 seconds ([`instance_manager_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/instance_manager_controller.go#L2961-L3048)). The default v1 instance manager of the node can report disk service API version 2 or later through `VersionGet` of its disk service ([`disk.go`](https://github.com/longhorn/longhorn-instance-manager/blob/2bb1f53df8/pkg/disk/disk.go#L113-L122)). For such an instance manager, each poll also calls `DiskEraseItemList`. An instance manager that does not answer `VersionGet` of the disk service counts as an older one. The call names the filesystem disks in the Node spec that have a disk UUID in the Node status, ready or not. Thus a disk change reaches the instance manager within 60 seconds, and the 60-second poll also keeps its scanner running.

The monitor keeps the complete answer in the memory of the manager. It writes the oldest 100 items of each disk to `status.instanceErase`, and sets the condition `EraseItemListTruncated`. After a restart of the manager, the instance manager controller sends no erase request until the first poll is done.

When the default instance manager of a node changes, the instance manager controller removes `status.instanceErase` from the previous one. An overwrite in progress in the previous one continues. Longhorn sends no request to cancel it. When the previous instance manager has no running instance, the node controller removes it ([`node_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/node_controller.go#L1302-L1325)), and its overwrite stops. The kernel releases the lock of the data file, the scanner sets the item to `pending`, and the default instance manager overwrites it again.

When the instance manager controller reconciles the default instance manager, it picks the next item of each disk from the complete list in memory:

1. It lists the items in the states `pending` and `erasing`, oldest creation time first.
2. It skips the `erasing` items of other instance managers. An `erasing` item without an eraser becomes `pending` through the scanner within a minute.
3. If the first item left is `erasing` in the default instance manager, the eraser of that disk is busy. Otherwise it calls `DiskEraseItemStart` for the first item.
4. On `notFound` or `notReady`, it calls `DiskEraseItemStart` for the next item. On `busy`, it tries again at the next reconcile.

An item can be in the state `error` in a new answer of `DiskEraseItemList` and not in `error` in the previous answer, which the monitor keeps in memory. Then the manager raises a Warning event `UnerasedRelease`. For the first answer after a restart of the manager, it compares with the status of the same InstanceManager. The event is on the Volume, or on the Node when the Volume does not exist. After a restart of the manager, a change of the default instance manager, or a truncated list answer, the manager can raise a second event for the same item.

#### Node condition (`longhorn/longhorn-manager`)

In every sync, the node controller reads `/proc/sys/fs/leases-enable` on its node. It does this on every node, also when no volume has a method. The sysctl is one global value of the kernel and is not namespaced ([`fs/locks.c`](https://github.com/torvalds/linux/blob/v6.12/fs/locks.c#L96-L124)), so the manager pod reads the host value. The controller sets the condition `FileLeasesEnabled` to `True` for `1`. For any other value, or when it cannot read the file, it sets `False` with a message that tells the administrator to set `fs.leases-enable=1`.

#### Setting and distributing the method (`longhorn/longhorn-manager`)

- A volume gets its method when it is created, as described in [Enabling](#enabling). The webhook rejects a later change. The volume controller copies the method to the specs of the engines and replicas of the volume when it creates them.
- For a v2 volume, the method is always empty.
- When the manager starts an engine or a replica process, it adds `--data-erase-method` with the value from the Engine or Replica spec, when that value is not empty. It does not check the engine image first. A replica that a rebuild adds, and the processes of a live engine upgrade, get it the same way.
- The instance manager controller adds `POD_NAME` (downward API) to the v1 instance manager pod.
- Snapshot purge and revert need nothing from the manager. The replica that lets go of a file knows its method. This also applies to a purge or a revert that Longhorn starts internally, for example in a backup restore or a clone, and to one that starts from the engine command line.
- The manager rejects the trim action for a volume with a method. The recurring `filesystem-trim` job skips such a volume and logs it.

#### Replica deletion

Today the manager pod on the node of the replica stops the replica process and removes the data directory itself. It does so when the Replica resource is the active one, or when no other Replica resource of the volume refers to the same directory. The first half of that condition lets the directory go while an inactive Replica resource still refers to it. Live engine upgrade and migration create such inactive resources.

The new flow, when `Replica.spec.dataEraseMethod` is not empty:

1. The replica controller stops the replica process, as today. It waits until the instance state is `stopped` or `error`, as it already does for a v2 replica. Both states mean that no replica process of this instance runs. If the replica was never scheduled (empty `spec.nodeID` or `spec.dataDirectoryName`), the controller releases the finalizer, as today.
2. Another Replica resource of the volume can refer to the same node, disk, and data directory and not be in deletion. Then the controller does not move or remove anything, and releases the finalizer. The last Replica resource that refers to the directory does the rest. This condition is stricter than today's, and applies only when a method is set.
3. If the disk is no longer in the node spec, or has a different disk UUID, the controller releases the finalizer and records an unerased release. If the disk is in the node spec but not ready, it keeps the finalizer and tries again.
4. Otherwise, it calls `DiskReplicaDirectoryErase` on the default v1 instance manager of the node. The controller does not wait for the overwrite.
5. When the call succeeds, the controller releases the finalizer. It records an unerased release for each file that the instance manager reports as not moved.
6. The default instance manager can be not running, below disk service API version 2, or the call can fail. Then the controller keeps the finalizer and tries again. A volume deletion waits for this.

Volume deletion, eviction, and the cleanup of a failed replica all delete Replica resources, so they use the same flow. This includes the leftovers of a failed rebuild.

A replica whose node is down is handled as today. The manager that takes over cannot reach the directory, logs this, and releases the finalizer. With a method set, it also records an unerased release.

#### Snapshot purge (`longhorn/longhorn-engine`)

A purge handles a removed snapshot in one of three ways. The way depends on the position of the snapshot in the chain:

- Remove (the snapshot is a leaf): the replica process turns the snapshot file into an erase item.
- Coalesce and replace (the snapshot has one child that is not the head): the sync agent copies the data of the child into the snapshot file, as today. That copy overwrites in place the data of the removed snapshot that the child shadowed. The replica process then replaces the child with the merged file, as today. The difference: it turns the old child file into an erase item instead of removing it, with the `.img.meta` file of the removed snapshot as its erase metadata. Then it opens its disk chain again on the merged file.
- Prune (the snapshot is directly under the head): today the sync agent punches the ranges of the snapshot that the head shadows. With a method it does nothing. See [Filesystem trim and prune](#filesystem-trim-and-prune).

Leaf removal and coalesce take as long as they do today. Their requests keep their timeouts. Purge progress reporting does not change.

The coalesce of a removed snapshot `A` with its child `B`, with a method, step by step. `P` is the inode of the file of `A`, and `C` is the inode of the file of `B`. `E` is a new erase ID. Today `ReplaceDisk` links only the `.img` file of `A` under the name of `B`. It removes the `.img.meta` file of `A` with the name of `A` ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L426-L473)). Thus the `.img.meta` file of `A` is free to become the erase metadata. Its `originalFile` is the path of `volume-snap-B.img`. The columns show the inode of each name after the step.

| Step | Done by | `volume-snap-A.img` | `volume-snap-B.img` | `erase/<dir>/E.data` |
| --- | --- | --- | --- | --- |
| Start | | `P` | `C` | |
| 1. Copy the data of `B` into the file of `A` | sync agent | `P`, now merged | `C` | |
| 2. Write the `erase` object with `E` into `volume-snap-A.img.meta` | replica | `P` | `C` | |
| 3. Move the file of `B` to `E.data` (today: remove it) | replica | `P` | none | `C` |
| 4. Link the file of `A` under the name of `B` | replica | `P` | `P` | `C` |
| 5. Remove the name of `A` from the chain and the directory, and open the disk chain again on the name of `B` | replica | none | `P` | `C` |
| 6. Move `volume-snap-A.img.meta` to `E.meta` (today: remove it) | replica | none | `P` | `C` |
| 7. Overwrite `C` and remove the item, when it is ready | instance manager | none | `P` | none |

Steps 2, 3, and 6 are different from today, and step 7 is new. Between steps 3 and 4, the name of `B` does not exist, as today. Between steps 4 and 5, the inode `P` has two names. The name that step 5 removes is not a data release.

The replica process can end between steps 4 and 5. Then both names stay and refer to `P`, and `volume-snap-A.img.meta` stays in the replica directory with `E`. A later purge does the coalesce again. Its step 2 finds `E` in `volume-snap-A.img.meta` while `E.data` exists, and `volume-snap-A.img` is still there. Thus it writes `E.meta` as a copy, which completes the first item, and writes a new erase ID into `volume-snap-A.img.meta`. Its step 3 moves `volume-snap-B.img`, now a name of `P`, into the erase folder as a second item. After its steps 5 and 6, `volume-snap-B.img` and the data file of that item both name `P`. The item holds a second name of a file that is in use. The link count rule of the scanner is for this case. A name is left in a replica directory, so the item stays `initializing`. The write lease alone does not catch it, because no process has the file open while the volume is detached. When the replica releases `B` later, `P` becomes another erase item. Then all names of `P` are erase items, and the scanner keeps one item and overwrites `P` once.

#### Snapshot revert

A revert creates a new head and removes the old one. With a method, the replica process turns the old head and its `.img.meta` file into an erase item instead of removing them. The revert takes as long as it does today.

#### Rebuild

When a rebuild prepares a reused replica directory, the replica removes the files that the source does not have. It uses `DiskRemove` with `force` ([`rebuild.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/controller/rebuild.go#L211-L238)). With a method, the replica turns these files into erase items instead.

The receiver of the rebuild then syncs each file in place. Where the source has a hole, it punches a hole in the target file without a check of the target content ([`handlers.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/vendor/github.com/longhorn/sparse-tools/sparse/rest/handlers.go#L190-L203)). This is a range release that cannot wait as an erase item. With a method, the sync agent asks FIEMAP before each punch whether the range holds allocated data. It logs one unerased release per file, with the count and the bytes of the punches over allocated data. A punch over a hole releases nothing, and the sync agent does not log it. sparse-tools gets a callback in `SyncFileOperations` for this. A backup restore also removes and replaces files itself. With a method, the sync agent logs these as unerased releases too.

#### Filesystem trim and prune

A volume with a method does neither of the two range releases.

- Trim. An unmap comes from the workload through the volume frontend, not from the manager, so the engine handles it. An engine controller that started with a method does not pass an unmap on to its replicas. It does nothing and reports success, as it does today for an unmap during a replica rebuild. The request is not an error, so a filesystem mounted with the `discard` option continues to work. The blocks stay in the volume head, and the filesystem in the volume uses them again for new data.
- Prune. A sync agent whose replica started with a method skips the prune of a snapshot that is directly under the head. The snapshot stays marked as removed, with all of its data. Before Longhorn v1.3.0, a removed snapshot under the head stayed in the same way. Then longhorn/longhorn-engine commit [38928fec](https://github.com/longhorn/longhorn-engine/commit/38928fec) added the prune. After a newer snapshot exists, the next purge can coalesce it, and its file becomes an erase item then.

Neither is logged as an unerased release, because nothing is released. The cost is space: the replicas of the volume do not become smaller.

Without a method, both paths do not change.

#### Recording unerased releases

The component that detects an unerased release writes it to its log, with the operation, the replica, the file, and the reason. The log is the complete record.

The manager raises a Warning event with the reason `UnerasedRelease` when it learns of an unerased release. It uses the event recorder that Longhorn uses elsewhere.

- An erase item changes to the state `error`: the event is on the Volume, or on the Node when the Volume does not exist.
- Replica deletion: the instance manager reports a file that it could not move, or the node or disk of the replica is not available. The event is on the Volume, or on the Replica when the Volume is not found.

A replica process or a sync agent that detects an unerased release during a purge, a revert, a rebuild, or a restore only logs it. No request of the engine carries a result for this. The instance manager logs a `.meta` file that it replaced because it could not read it.

An erase item that waits is not an unerased release.

#### Uninstall

The uninstall controller deletes nothing new, because this feature adds no resource for it. Erase items stay in the `erase` directory of each disk. One change: before the controller removes a finalizer after its grace period, it logs an unerased release for each Replica whose deletion did not complete.

#### Failure handling summary

| Situation | Behavior |
| --- | --- |
| Overwrite returns an error (for example I/O error, no space) | Data file removed; state `error` with the reason; unerased release recorded; no retry |
| Allocated part that the primitive cannot write at the alignment | Same as an overwrite error |
| Write lease refused with `EINVAL` | State `error` with the reason; data file removed without an overwrite; the Node condition `FileLeasesEnabled` is `False` when leases are disabled on the host |
| Data file still open in a process | State `blocked`; the scanner checks it again every minute; not an unerased release |
| Data file has a name in a replica directory | State `initializing`; nothing overwritten and nothing released |
| All names of one inode are erase items | One item kept; the other names removed; the inode overwritten once |
| Item in `error` | Its `.meta` file removed 3 hours after `failedAt` |
| A user gives a snapshot name again while an item of that name waits | No effect; each item has its own erase ID |
| Replica ends between the move of the data file and the move of the `.meta` file | Item stays `initializing`; a later purge or the replica deletion completes it with the erase ID in the `.img.meta` file |
| Crash leaves a `.meta` file that cannot be read | Replaced with a `.meta` file with the method `zero`; logged |
| Crash between removal of the data file and of the `.meta` file | `.meta` file removed |
| Erase request for an item that is gone or not ready | `notFound` or `notReady`; the manager tries the next item |
| Eraser ends during an overwrite | Item stays `erasing`; the kernel releases the lock of the data file; the scanner sets the item back to `pending`; the file is overwritten again from the beginning |
| Coalesce done again after a crash between its link and unlink | The first item is completed with a copy of the `.img.meta` file; the second item gets a new erase ID and stays `initializing` while its file has a name in the replica directory |
| Second erase request for an item in `erasing` | The lock of the data file is held; `notReady`; nothing changed |
| Default instance manager changes | Previous one stops its scanner within 5 minutes; its status field is removed; its overwrite in progress continues |
| Disk is slow | Items wait; no time limit; no operation waits for them |
| More than 100 items on a disk | Oldest 100 in the status; condition `EraseItemListTruncated` with the real count |
| More than 10000 items, or more than 3 MiB of items, on a node | The list answer stops at the first limit, ready items first |
| Replica cannot move a file into the erase folder during a purge, a revert, or a rebuild | Removed as today; unerased release in the replica log only |
| Default instance manager does not run, or does not support this feature, during a replica deletion | Finalizer kept; the controller tries again; the volume deletion waits |
| Disk UUID of a request does not match the disk at the path | Error; nothing changed; the manager tries again |
| Disk of the replica no longer in the node spec at removal | Finalizer released; data stays; unerased release recorded |
| Disk of the replica in the node spec but not ready at removal | Finalizer kept; the controller tries again; the operator can disable scheduling and remove the disk from the node |
| Instance manager cannot move a file during a replica deletion | File removed; unerased release recorded |
| Node of the replica down at removal | Finalizer released as today; data stays; unerased release recorded |
| Replica directory referred to by another Replica resource that is not in deletion | Nothing moved and nothing removed until the last one is deleted |
| Node down while erase items exist | Items wait until the node is back |
| Node resource deleted, disk removed from Longhorn, Longhorn uninstalled or downgraded, while erase items exist | Files stay on the disk; the operator overwrites and removes them by hand |
| Unmap reaches an engine that has a method | Ignored; success reported; nothing released |
| Snapshot directly under the head purged on a volume that has a method | Not pruned; kept until a later purge can coalesce it |
| Rebuild receiver punches a hole over allocated data, or a restore replaces a file, on a volume with a method | Done as today; one unerased release per file in the sync agent log |
| Volume with a method on an engine image that does not know the start parameter | Engine and replica processes fail to start with an unknown parameter error; the volume cannot be attached |

### Test plan

#### Unit tests

- Erase primitive:
  - It writes only allocated extents. Holes stay holes, and the allocated size does not increase.
  - Each method leaves the expected pattern.
  - It reports progress during the write.
  - A cancelled context stops the overwrite between chunks.
  - It reports a write error with the bytes written, and an unaligned allocated part as incomplete.
- Erase items:
  - The three creation steps in order, with a new erase ID, the original path, and the creation time in the `erase` object.
  - Two items of the same snapshot name get different erase IDs.
  - The replica creates a missing subdirectory, and tries once more after `ENOENT`.
  - An in-place change under `flock`, with two writers that contend for the lock.
  - A writer that waits for the lock while another component removes the `.meta` file stops without a write. It does not create the file again.
  - The snapshot fields of the `.meta` file stay unchanged when the `erase` object is written.
  - A failed overwrite writes `error` before it removes the data file.
  - A data file without `.meta`, a `.meta` file without a data file in each state, and a `.meta` file that cannot be read.
- Erase items in the replica:
  - With a method, these create an erase item with the correct metadata: a leaf removal, the replacement of the child in a coalesce, a revert, and the forced removal of an extra file in a rebuild.
  - In a coalesce, the item holds the old file of the child, the `.img.meta` file of the removed snapshot, and the original path of the child.
  - The name that a coalesce removes from the merged file does not become an item.
  - A purge after a crash between the two moves completes the item with the erase ID of the `.img.meta` file.
  - A file that cannot be moved is removed and logged.
  - Without a method, no item and no `erase` directory are created.
- No range release:
  - An engine started with a method reports success for an unmap and does not change any replica file.
  - A sync agent whose replica has a method does not prune a snapshot under the head. A later purge coalesces it.
- Instance manager scanner:
  - An item with one name and no other open descriptor becomes `pending`.
  - An item whose data file another process holds open becomes `blocked`. It becomes `pending` at the next check after the descriptor is closed.
  - An item whose data file has a name in a replica directory stays `initializing`. Its content stays readable through the other name.
  - Two items of one inode without a name in a replica directory: the item with the oldest erase ID stays, and the other is removed.
  - A lease refused with `EINVAL` gives `error` and removes the data file.
  - An `erasing` item whose data file nobody locks becomes `pending`. An `erasing` item whose data file an eraser locks and holds open stays `erasing`, and the scanner does not take a lease on it.
  - An `error` item that still has its data file and whose lock is free loses its data file. Its `.meta` file stays until 3 hours after `failedAt`.
  - An `error` item is removed 3 hours after `failedAt`.
  - It does not scan a disk whose UUID does not match the disk configuration file at the path.
  - It finds a new replica subdirectory, and files that arrive in it before its watch exists.
  - It removes an empty subdirectory only when the replica directory does not exist.
  - It stops 5 minutes after the last `DiskEraseItemList` call, and an overwrite in progress continues.
  - It sends a message on InstanceWatch for an added or removed item and for a change of state. It sends none for a change of `erasedSize` alone.
- Instance manager requests:
  - `DiskEraseItemStart` answers `busy` while another item of the same disk is overwritten. It answers `ok` for the item in progress, and starts an idle disk.
  - `DiskEraseItemStart` answers `notFound` for an item without its data file or its erase metadata, and `notReady` for an item in `initializing`, `blocked`, or `error`. It changes nothing in both cases.
  - A successful overwrite removes the data file and then the `.meta` file. The eraser writes `erasedSize` once a minute.
  - An overwrite that stops because the instance manager ends leaves the item `erasing`.
  - A second `DiskEraseItemStart` for an item in `erasing` answers `notReady` while the eraser holds the lock of the data file.
  - A coalesce done again after a crash between its link and unlink: the first item gets its `.meta` file as a copy, and the second item gets a new erase ID.
  - `DiskReplicaDirectoryErase` in the same state gives the same result.
  - A crash after the copy and before the new erase ID: the next attempt finds `E.meta`, takes the copy as done, and records no unerased release.
  - `DiskEraseItemList` reports every item and the real count of each disk. It stops at 10000 items or at 3 MiB, whichever comes first, with the `pending` and `erasing` items first.
  - `DiskReplicaDirectoryErase` moves every image file and writes a `.meta` file for a file without one. It completes the items of the replica that have only a data file, removes the directory, and two calls for one directory report no false failures.
  - `DiskEraseItemStart` and `DiskReplicaDirectoryErase` with a disk UUID that does not match the disk configuration file at the path return an error and change nothing.
- Manager:
  - The monitor calls `DiskEraseItemList` only on the default instance manager with disk service API version 2. The call names the filesystem disks that have a disk UUID.
  - The monitor keeps the complete answer. `status.instanceErase` holds the oldest 100 items of each disk, and the condition `EraseItemListTruncated` follows the counts.
  - The field is removed from the previous default instance manager.
  - The next item of each disk is the oldest `pending` item. The `erasing` items of other instance managers are skipped. No request goes out while the default instance manager erases on that disk.
  - On `notFound` or `notReady`, the controller requests the next item.
  - After a restart of the manager, no request goes out before the first poll.
  - One Warning event for an item that changes to `error`, and none for an item that was already in `error`.
  - The replica deletion flow, with a fake disk service client:
    - an instance state of `stopped`, and of `error`;
    - a replica that was never scheduled;
    - another Replica resource of the same directory;
    - a disk that is no longer in the node spec, and a disk that is not ready;
    - a default instance manager below disk service API version 2;
    - files that the instance manager reports as not moved.
  - The uninstall controller logs an unerased release for each Replica whose finalizer it removes after the grace period.
- Node condition: `FileLeasesEnabled` is `True` for `1`. It is `False` for `0`, for `2`, and when the file cannot be read.
- Method:
  - A volume created through CSI or the REST API without a method gets the global setting. A StorageClass parameter or a create field, also an empty one, overrides the setting.
  - A Volume resource created without the field has no method.
  - A change of the setting does not change an existing volume.
  - The webhook rejects a change of the method of an existing volume, engine, or replica, and a method on a v2 volume.
- Start parameter: the manager adds it for a method that is not empty, and not for an empty one.
- Trim action and recurring trim job on a volume with a method: rejected and skipped.

The repositories cover crash and error cases with Go tests. The production binaries have no fault-injection hook, and this proposal adds none.

#### Engine integration tests

These tests run on a replica directory on a dedicated loop device. The instance manager is not part of them. They check the erase item that a whole-file release creates. The tests of the instance manager and the end-to-end tests check the overwrite. For each method:

- Create a snapshot: the snapshot content is intact after the old head name is removed, and no item is created.
- Remove a leaf snapshot, coalesce a snapshot, revert: the released file is an erase item with the correct metadata, and its content is intact. The volume and the kept snapshots read back unchanged.
- Create a snapshot with the name of a snapshot whose erase item still exists, and purge it. The second item has its own erase ID, and the first item is unchanged.
- A backup, an export, or a snapshot hash runs on the replica while a snapshot is removed or coalesced. The item is created, and the reader finishes with the old content. A rebuild file send is tested through the sync agent directly, because the engine refuses snapshot delete and purge during a rebuild.
- Purge with the removed snapshot directly under the head: nothing is punched and no item is created. After another snapshot, the next purge coalesces it, and the old child becomes an item.
- Unmap: success is reported, the allocated size of the head does not change, and the data reads back unchanged.
- Rebuild preparation that removes extra files in a reused directory: each removed file becomes an erase item. A punch over allocated data is logged once per file. A punch over a hole is not logged.
- `volume.meta` holds the method.

#### Integration and end-to-end tests

- Volume deletion with each method: the Volume and Replica resources are gone without a wait for the overwrite. The items appear in `status.instanceErase` and then disappear. After that, the marker written to the volume cannot be found on the disk of any replica node.
- Replica deletion and eviction with a method.
- Snapshot delete and purge, and a snapshot revert followed at once by a detach: the marker in the released files is gone when no item of the volume is left.
- `fstrim` on a volume with a method, and the recurring `filesystem-trim` job: nothing is released, and the actual size does not decrease. After the volume is deleted, the data that was deleted in the filesystem is gone from the node disks.
- A backup still runs when the snapshot that it reads is purged. The backup is intact, the item is `blocked` while the backup runs, and the file is overwritten after the backup ends.
- `fs.leases-enable=0` on a node: the Node condition is `False`, and an item on that node ends in `error` with the reason.
- StorageClass parameter and global setting, which includes a StorageClass with an empty parameter while the setting has a method. An attempt to change the method of a volume is rejected.
- Volume deletion while one replica node is down: the volume is deleted. A Warning event and a log entry name the replica that was not overwritten. Its directory later appears as orphaned replica data.
- Replica deletion while the default instance manager on the node does not run: the Replica resource keeps its finalizer until the instance manager runs. Then the files are overwritten.
- Restart of the default instance manager during an overwrite: the item goes back to `pending` and is overwritten from the beginning.
- Instance manager upgrade during an overwrite:
  - The previous instance manager continues the overwrite, and its progress shows on the new default instance manager.
  - The previous one stops its scanner.
  - When the previous one is removed, the default instance manager overwrites the item again.
- More than 100 items on one disk: the status shows 100, and the condition gives the real count.
- Live engine upgrade and live migration with a method:
  - The new processes have the method.
  - Deleting the active Replica resource while an inactive one refers to the same directory does not move or remove anything.
  - The items are created, and the directory is removed, with the last Replica resource.
- Backup restore and clone into a volume with a method: the purges and reverts that they run create erase items.
- The write lease check on the filesystems that Longhorn supports for replica disks (ext4, XFS) and on the oldest supported kernel, with the reader in another pod.
- Regression: without a method, deletion, purge, revert, rebuild, and trim behave and perform as before, and no `erase` directory is created.

### Upgrade strategy

- The setting has an empty default. Existing volumes, engines, and replicas have an empty method, which means no overwrite. Nothing changes after an upgrade, and the upgrade does not have to change any resource.
- An existing volume cannot get a method.
- A volume with a method needs an engine image that knows the start parameter. The default engine image of the release does. On an older engine image, its processes fail to start. See [Limitations](#limitations).
- Erase items are created only by a replica that started with a method, or by an instance manager at the request of the manager. Only a manager with this feature does either.
- An instance manager pod gets `POD_NAME` when it is created. The default instance manager of the release has disk service API version 2. Until it runs, erase items wait, and replica deletions of volumes with a method wait.
- The InstanceManager status field, the InstanceManager condition, and the Node condition are new. No new CRD is added. The Node condition appears on every node after the upgrade.
- `volume.meta` gets an optional field. An older engine ignores it when it reads the file. If an older engine writes `volume.meta` again, the field is dropped.
- No data migration is necessary.
- A downgrade is not supported, as for Longhorn in general. Erase items that exist at that time stay on the disk.

## Note

- The decision that secure erase never blocks a data release prevents a deadlock in which space cannot be reclaimed, for example on a full or failing disk. On a filesystem that overwrites in place, an overwrite of allocated extents needs no new space. On copy-on-write or thin-provisioned storage, it can.
- Prior art: OpenStack Cinder offers `volume_clear` (`zero`) for thick LVM volumes only, and stopped using `shred` in 2016. Its [security documentation](https://docs.openstack.org/cinder/latest/admin/security.html) states that writing over a volume "does not ensure that the data will be actually erased on the physical disks, as the storage solution could be doing copy-on-write or other optimizations".
- The follow-up about orphaned replica data (https://github.com/longhorn/longhorn/issues/14626) reads the method from `volume.meta`. When the record is missing, it uses the global setting.
- When the v2 data engine adds its key to `data-erase-method`, the upgrade must add that key to the stored setting value of existing clusters.
- An erase item has a UUID name, not the name of its snapshot file. A snapshot name can occur again in one replica directory while an earlier item of that name still waits. The REST API passes the name that the user gives to the engine ([`snapshot.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/api/snapshot.go#L46)), and so does a Snapshot resource ([`snapshot_controller.go`](https://github.com/longhorn/longhorn-manager/blob/c3cb90f103/controller/snapshot_controller.go#L799)). The engine generates a UUID only for an empty name ([`control.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/controller/control.go#L229-L233)). A replica rejects only a name that is in its chain now ([`replica.go`](https://github.com/longhorn/longhorn-engine/blob/39a8e1a1ee/pkg/replica/replica.go#L975-L978)). A coalesce that a crash stopped is also done again under the same snapshot name. With the file name as the item name, every lookup by name needed an extra rule.
- The first revision of this proposal overwrote whole files inside the operation, after it removed the file name. A snapshot revert, a purge, and a replica deletion then had to wait for the overwrite. A process that ended during the overwrite released the rest of the file without an overwrite. For these reasons it was replaced.
- The second and third revisions moved files into an erase queue, `erase/<replica directory>/<method>/<UUID>`. The default instance manager of the node processed the queue on its own. One periodic call assigned and polled it, a status file held its state, and the InstanceManager resource showed counts.
- The fourth revision showed each erase item as an `Erase` custom resource. An erase monitor created the resources, and an erase controller requested the overwrite. A user could skip an overwrite by deleting the resource. Each item recorded the instance managers that created, owned, and erased it, each with its pod UID. It was replaced because the `Erase` resource needs its own controller, which is too complex for this feature. The InstanceManager status and the instance manager controller now do the same work with less code.
- The fourth revision also checked readers at three levels: the state in Kubernetes, a count of reader references that readers registered over a gRPC stream, and a write lease at each start. The state in Kubernetes cannot prove that a descriptor is closed, and no reader used the references yet. One write lease when an item is complete gives the same protection without changes in the readers. The scanner takes it again every minute while the item is `blocked`.
- An earlier revision also covered filesystem trim and the pruning of a snapshot. It overwrote each range in place before it punched the hole. That needed time budgets against the engine-replica and SCSI timeouts, and a split of each unmap into segments. It also needed a change to the locking of the engine so that other I/O could run in between, and a check for known readers that could only skip the overwrite. Not doing range releases on a volume with a method replaced it.
- On a filesystem that can move a range of blocks from one file to another without a copy (reflink on XFS), range releases can also become erase items. That is left to a later proposal, because ext4 cannot do it.
- The method is fixed at creation. Thus the engine and replica processes get it at start, and no request has to carry it.

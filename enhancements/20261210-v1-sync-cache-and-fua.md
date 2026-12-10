# V1 Data Engine Sync-on-Request (`SYNCHRONIZE_CACHE` / FUA and `WCE=1`)

## Summary

Longhorn V1 replicas currently open backing files with `O_DIRECT` (without `O_DSYNC`), `go-iscsi-helper` disables the SCSI write cache (`WCE=0`), and `rancher/tgt`'s `bs_longhorn` backend silently completes `SYNCHRONIZE_CACHE` / `SYNCHRONIZE_CACHE_16` without contacting the engine or replicas. Because `O_DIRECT` bypasses the host page cache without flushing filesystem allocation/size metadata or volatile device write caches, and `WCE=0` causes Linux's `sd` driver (`sd_set_flush_flag`) to drop flush and FUA requests before they leave the initiator, `fsync()`, `O_DSYNC`, and filesystem journal commits return success before data is durable on replica disks. A correlated whole-cluster power loss can therefore lose already-acknowledged synced writes (or break filesystem write ordering).

This proposal adds an end-to-end, opt-in sync-on-request path for the V1 data engine (`rancher/liblonghorn`, `rancher/tgt`, `longhorn/go-iscsi-helper`, `longhorn/sparse-tools`, and `longhorn/longhorn-engine`) that:

1. Negotiates flush capability across both hops (controller-to-replica via `TypePing`, and engine-to-`tgtd` via a new `sync_cache=1` LUN parameter).
2. Advertises `WCE=1` (allowing Linux to also enable `fua=1` via the existing `DPOFUA=1` mode sense header) **only** when every active replica and `tgtd` advertise sync support; otherwise falls back cleanly to `WCE=0`.
3. Forwards `SYNCHRONIZE_CACHE`, `SYNCHRONIZE_CACHE_16`, and FUA writes (`scb[1] & 0x08`) over a new `TypeSync` data-plane message to every writable replica, which executes `fsync` on the active volume head file (and `revision.counter` when enabled).
4. Leaves unsynced `O_DIRECT` writes free of per-write `fsync` overhead.

### Related Issues

- https://github.com/longhorn/longhorn/issues/8662
- https://github.com/longhorn/longhorn/issues/8663
- https://github.com/longhorn/longhorn/issues/4504

## Motivation

### Goals

- Ensure writes followed by `fsync()` / `fdatasync()`, `O_SYNC` / `O_DSYNC`, or filesystem journal commits are flushed to stable storage on every writable replica before acknowledgement.
- Avoid the throughput and latency penalty of unconditional `O_DSYNC` on workloads issuing unsynced writes.
- Fail safe during rolling and live upgrades: never advertise a write-back cache (`WCE=1`) unless both `tgtd` and all active replicas support flushing it, and never transmit `TypeSync` to an older peer that ignores unknown message types.
- Preserve existing compatibility surfaces (no changes to `longhorn/types` gRPC protobufs, on-disk replica layout, or `dataconn` `MagicVersion`).

### Non-goals

- Changing replica open flags to unconditional `O_DSYNC`.
- Implementing flush/write-cache support for the V2 (SPDK) data engine. V2 has an analogous gap (`vbdev_lvol` flush reporting / RAID write-cache advertisement) and should be tracked separately.
- Introducing a combined write-and-sync wire message (`TypeWriteSync`) in the initial implementation; this is noted as a possible follow-up optimization.
- Changing replica metadata file persistence or auto-salvage selection policy (tracked and submitted in separate PRs).

## Proposal

### User Stories

#### Story 1: Crash-consistent stateful workloads after whole-cluster power loss
Previously, an application or filesystem on a V1 Longhorn volume could complete `fsync()` or a journal commit and still lose those acknowledged blocks (read back as zeros) if all nodes holding replicas lost power before the backing XFS/ext4 journal flushed on its periodic interval. With this enhancement, Linux sees a write-back SCSI device with FUA support (`write_cache = write back`, `fua = 1`), emits flushes and FUA writes when durability is requested, and Longhorn flushes every replica's volume head (and revision counter file when enabled) before returning success.

#### Story 2: Unsynced workloads retain near-stock throughput
Previously, forcing durability via `O_DSYNC` on replica files penalized every unallocated small write regardless of whether the application asked for durability. With sync-on-request, replicas continue writing with plain `O_DIRECT` and pay `fsync` cost only when the guest issues a cache flush or FUA write.

### User Experience In Detail

No new settings, StorageClass parameters, or manual steps are required for newly attached volumes once both the engine image and instance-manager (`tgtd`) image include this change:

- On the host where a V1 volume is attached, `/sys/block/sdX/queue/write_cache` reports `write back` and `/sys/block/sdX/queue/fua` reports `1` (kernel log reports `Write cache: enabled, read cache: enabled, supports DPO and FUA`).
- Volumes running on an older engine image, attached through an older `tgtd`, or containing any replica that does not advertise sync capability automatically remain at `write through` / `fua = 0`.
- Volumes attached with `WCE=1` reject live addition of a non-sync-capable replica and refuse `EXCHANGE_MEDIUM` target reconnects to a non-sync-capable controller socket.

### API changes

- No Kubernetes CRD, REST API, CSI, or `longhorn/types` gRPC changes.
- Data-plane wire protocol (`MagicVersion = 0x1b01`, unchanged):
  - Add message type `TypeSync = 9` in both `rancher/liblonghorn` and `longhorn/longhorn-engine/pkg/dataconn`.
  - Reuse the existing `TypePing` response `Size` field (previously always `0` and ignored by clients) as a 32-bit capability bitmask, defining bit `0` as `CapSync` / `LH_CAP_SYNC = 1`.
- `rancher/tgt` management interface:
  - Add optional logical-unit attribute `sync_cache` (`0` default, `1` opt-in) via `tgtadm --op update --mode logicalunit --params sync_cache=1`.
- `longhorn/go-iscsi-helper` Go API:
  - Add `iscsi.EnableWriteCache(tid, lun int) error`.
  - Add `WriteCacheSync bool` on `iscsidev.Device` (default `false`).
  - Add `SetWriteCacheSync(enabled bool)` to `longhorndev.DeviceService` and `*longhorndev.LonghornDevice`.
- `longhorn/sparse-tools` Go API:
  - Add `OpSync` constant to `stats.SampleOp`.

## Design

### Implementation Overview

1. **`rancher/liblonghorn`**:
   - Define `TypeSync = 9` and `LH_CAP_SYNC = 1`.
   - Split request helper internally so `lh_client_ping(conn, &caps)` returns the `TypePing` response `Size` field.
   - Add `lh_client_sync(conn)` issuing `TypeSync`.
2. **`rancher/tgt` (`longhorn_oct2019` branch)**:
   - Add `sync_cache` flag on `struct scsi_lu` (parsed in `usr/spc.c`, default `0`).
   - In `usr/bs_longhorn.c`, probe capabilities with `lh_client_ping()` in `bs_longhorn_open()` and on `EXCHANGE_MEDIUM` reconnect; if `sync_cache=1` and the peer lacks `LH_CAP_SYNC`, refuse the reconnect.
   - When `sync_cache=1`:
     - Handle `SYNCHRONIZE_CACHE` and `SYNCHRONIZE_CACHE_16` by rejecting `IMMED=1` (`ILLEGAL_REQUEST` / `ASC_INVALID_FIELD_IN_CDB`, matching `bs_rdwr.c`) and otherwise calling `lh_client_sync()`.
     - After `WRITE_10`, `WRITE_12`, and `WRITE_16`, call `lh_client_sync()` when the FUA bit (`scb[1] & 0x08`) is set, or if an initiator explicitly cleared `WCE` via `MODE SELECT` while `sync_cache=1`.
     - Map `-ENOSPC` to `ASC_SPACE_ALLOC_FAILED` and other errors to `MEDIUM_ERROR`.
3. **`longhorn/go-iscsi-helper`**:
   - `iscsi.EnableWriteCache()` updates `sync_cache=1` first and only then writes Caching Mode Page (`08h`) with `WCE=1` (`0x14`).
   - In `iscsidev.(*Device).CreateTarget()`, when `dev.WriteCacheSync` is true, call `EnableWriteCache()`; if it fails (for example `tgtadm: invalid request`, exit 22 on an older `tgtd`), log a warning and fall back to `DisableWriteCache()` (`WCE=0`).
4. **`longhorn/sparse-tools`**:
   - Add `stats.OpSync` for pending-operation journaling in `dataconn.Client`.
5. **`longhorn/longhorn-engine`**:
   - `pkg/dataconn`: handle `TypeSync` on `Server`, return `CapSync` in `handlePing` when the processor supports sync, cache peer capability bits atomically in `Client.Ping()`, count `TypeSync` as in-flight I/O for R/W timeout tracking, and fail `Client.Sync()` immediately without sending `TypeSync` when the peer did not advertise `CapSync`.
   - `pkg/backend/remote`: perform an initial `dataConnClient.Ping()` during backend creation before starting the periodic ping monitor so replica capability bits are populated before frontend startup.
   - `pkg/controller`: track aggregate `supportsSync` across active non-`ERR` backends as an `atomic.Bool` in `replicator` (updated in `buildReaderWriterUnmappers` / `reset`) so `Controller.SupportsSync()` is lock-free—required because `Controller.Start()` / `StartFrontend()` holds `Controller.Lock()` while calling `frontend.Startup(c)`. Fan out `Sync()` concurrently via `MultiSyncer`. In `Controller.handleSyncError()`, mark every failing replica `ERR` and return an error if any `RW` replica fails; if only a rebuilding `WO` replica fails while all `RW` replicas succeed, mark the `WO` replica `ERR` and return success. When `writeCacheSyncEnabled` is true, reject adding a replica whose `SupportsSync()` is false.
   - `pkg/frontend/socket` & `pkg/frontend/tgt`: forward `Sync()` and `SupportsSync()` in `DataProcessorWrapper`, and call `t.dev.SetWriteCacheSync(sc.SupportsSync())` before `t.dev.Start()`.
   - `pkg/replica`: implement `diffDisk.Sync()` (calling `Sync()` on the active head layer file) and `Replica.Sync()` (acquiring `r.RLock()`, calling `r.volume.Sync()`, and calling `r.revisionFile.Sync()` when the revision counter is enabled).
6. **Dependency bump / image packaging** (follow-up after component PRs merge):
   - Update `liblonghorn` and `tgt` pins in `longhorn/dep-versions` / `longhorn-instance-manager` / `longhorn-engine`.
   - Update `go-iscsi-helper` and `sparse-tools` module versions in `longhorn/longhorn-engine`.

#### Open design decision for maintainers: partial flush failure semantics
The proposed `Controller.handleSyncError()` returns an error to the initiator if **any** `RW` replica fails `Sync()` (after marking the failing replica `ERR`), rather than succeeding as long as at least one `RW` replica flushed. Returning an error guarantees a failed flush is never acknowledged before `longhorn-manager` persists the replica's `FailedAt` timestamp (closing a narrow whole-cluster power-cut window where the replica whose `fsync` failed could still participate in auto-salvage). The trade-off is that a single-replica `fsync` timeout or I/O error surfaces to the host filesystem/application (which matches stricter flush durability semantics, though it differs from `WriteAt`, which succeeds if at least one `RW` replica succeeds). If maintainers prefer matching `WriteAt` availability semantics instead, that policy change is localized to `Controller.handleSyncError()`.

### Test plan

- **Unit tests (`longhorn-engine`)**:
  - `pkg/dataconn`: capability advertisement in `TypePing`, `TypeSync` success and error round-trips, and immediate failure without emitting `TypeSync` against a peer returning `Size=0`.
  - `pkg/controller`: `Sync()` fan-out across replicas, single `RW` replica failure marked `ERR` and returned as error, `WO` replica failure marked `ERR` without failing healthy `RW` sync, mixed-capability `SupportsSync() == false`, rejection of adding a non-sync replica when `writeCacheSyncEnabled` is true, and calling `SupportsSync()` while `Controller.Lock()` is held.
  - `pkg/replica`: `Replica.Sync()` with revision counter both disabled and enabled.
- **C-to-Go and `tgtd` integration tests**:
  - `liblonghorn` C client calling `lh_client_ping` / `lh_client_sync` against a real Go `dataconn.Server` + `Replica` (sync-capable success, old peer `caps=0x0`, injected sync failure returning error).
  - Patched `tgtd` accepting `sync_cache=1` followed by `WCE=1`; unpatched `tgtd` rejecting `sync_cache=1` (exit 22) and accepting `WCE=0`.
- **Cluster validation (already executed on Longhorn v1.13.0 prototype images on a 3-node Linux cluster, kernel 5.14, XFS replica disks with default mount options and `xfssyncd_centisecs=3000`)**:
  - Mixed-version matrix: new engine + unpatched instance-manager stayed `write through` / `fua = 0` (exit 22 fallback); unpatched engine + patched instance-manager stayed `write through` / `fua = 0`; patched engine + patched instance-manager enabled `write back` / `fua = 1`.
  - End-to-end flush accounting: replica heads remained open with `O_DIRECT` (`02140002`, no `O_DSYNC`); over a test run issuing `80,962` flushes/FUA writes (`55,297` `SYNCHRONIZE_CACHE` + `25,665` FUA in `tgtd`), each of the 3 replicas recorded exactly `80,962` `Sync` calls, while unsynced runs recorded `0` block-layer flushes.
  - Power-cut durability: 6 simultaneous hard resets of all 3 nodes (two 3-cut chains spanning healthy, mid-rebuild, and end-of-rebuild states) alongside an isolated stock v1.13.0 control volume (separate XFS loop filesystem so flushes on test volumes do not force the control journal). Across the 6 cuts, the stock control lost 8,556 of 125,465 confirmed 4 KiB raw synced writes (losses in every cut), while the patched 3-replica volumes lost 0 of 124,041 confirmed raw writes (revision counter off), 0 of 122,911 confirmed raw writes (revision counter on), and 0 of 56,063 `fsync`'d pod ext4 files (with a concurrent unsynced file writer on the same ext4 volume losing 7,684 of 17,396 unsynced files to empty/zeros and ext4 remounting cleanly).
  - 60-second single-stream raw block-device benchmark (12 GiB 3-replica volumes, `O_DIRECT`, fresh offsets):
    - Synced 4 KiB (`write` + `fsync`): 493.8 writes/s (`flush=29,630`), vs. 717.0/s with unconditional `O_DSYNC`, vs. 1,190.9/s stock (unsafe, `flush=0`).
    - Synced 4 KiB FUA (`O_DSYNC`): 427.7 writes/s (`flush=25,664`; kernel issues pre-flush plus FUA write).
    - Unsynced 4 KiB (no sync): 1,075.7 writes/s on fresh blocks (`flush=0`), vs. ~696/s fresh with unconditional `O_DSYNC`, vs. 1,180.9/s stock (`flush=0`).
    - Unsynced 1 MiB sequential: 128.2 MiB/s (`flush=0`), vs. 123.6 MiB/s with unconditional `O_DSYNC`, vs. 129.3 MiB/s stock (`flush=0`).
- **E2E tests**: to be added in `longhorn/longhorn-tests` under https://github.com/longhorn/longhorn/issues/8663.

### Upgrade strategy

| Engine controller | Replicas | Instance-manager (`tgtd`) | Effective mode |
|---|---|---|---|
| Old | Old | Old | `WCE=0`, `fua=0` (unchanged) |
| Old | Old | New | `WCE=0`, `fua=0` (`sync_cache` defaults to `0`) |
| New | Old or mixed | New | `WCE=0`, `fua=0` (`CapSync` absent on >=1 replica; `TypeSync` never sent) |
| New | New | Old | `WCE=0`, `fua=0` (`sync_cache=1` rejected; `go-iscsi-helper` falls back to `WCE=0`) |
| New | New | New | `WCE=1`, `fua=1` (`SYNCHRONIZE_CACHE`/`16` and FUA forwarded to replica `fsync`) |

During live upgrade:
- An engine upgraded to the new version while attached to an existing `WCE=0` `tgtd` LUN keeps `WCE=0` until the volume is reattached onto a patched instance-manager.
- An engine serving a `WCE=1` LUN refuses live downgrade (`EXCHANGE_MEDIUM` to a controller without `LH_CAP_SYNC`) and refuses attaching a replica without `CapSync`, so cache durability guarantees cannot silently drop mid-mount.
- Rollback is safe once volumes are detached and reattached on the previous engine and instance-manager images.

## Note

The synced 4 KiB `O_DSYNC` (FUA) rate (427.7 writes/s vs. 717.0/s with `O_DSYNC` on replica head files) reflects extra wire round-trips (`SYNCHRONIZE_CACHE` pre-flush + `TypeWrite` + `TypeSync`). A follow-up `TypeWriteSync` wire operation (gated on a separate capability bit) can collapse the FUA write and sync into a single round-trip without changing the semantics proposed here.

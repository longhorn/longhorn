# SPDK Batched Dirty Recovery

## Summary

Batched recovery aims to reduce Longhorn V2 lvstore recovery time by scanning SPDK blobstore metadata in larger reads and replaying blob metadata chains concurrently. It rebuilds allocation masks serially, preserves the existing on-disk format, and allows failed loads to be retried.

### Related Issues

[longhorn/longhorn#12837](https://github.com/longhorn/longhorn/issues/12837)

## Motivation

Serial recovery scans metadata one page at a time. A large lvstore can reserve a large metadata region even when it contains few blobs, so recovery spends substantial time issuing small reads. Chunk reads and concurrent chain replay reduce this I/O overhead.

### Goals

- Reduce recovery time with larger metadata reads and concurrent replay.
- Preserve data correctness through page validation and serial allocation accounting.
- Support safe fallback when batched recovery cannot allocate its working state.

### Non-goals

- Change the blobstore format or parallelize global mask updates.
- Introduce a Longhorn setting or redesign recovery memory management.

## Proposal

### User Stories

As a Longhorn operator, I want V2 lvstores to recover faster after an instance-manager crash while preserving persisted data. If recovery encounters unreadable or corrupted metadata, I want the load to fail so it can be retried after the problem is resolved. A blob left half-deleted by the crash must not prevent the other blobs from loading.

### User Experience In Detail

Recovery runs automatically after an unclean shutdown. It also runs when `force_recover` is requested or an older format lacks a persisted blobid mask. Normal clean loads continue reading the persisted masks. No new Longhorn user configuration is required.

### API changes

Add `recovery_qd` to `spdk_bs_opts`. The blobstore default is `0`, which keeps serial recovery for existing blobstore users; lvstore loads set it to `16`. Values greater than `1` enable batched scan and replay; `0` or `1` selects serial recovery. Developers can use `1` for comparison or rollback; for lvstores, the value is a compile-time constant (`SPDK_LVOL_BLOB_OPTS_RECOVERY_QD`), so changing it requires rebuilding SPDK.

## Design

### Object Model

The validated superblock locates the blob metadata region `[md_start, md_start + md_len)`, which excludes the superblock and persisted masks. Each blob has a root and optional continuation pages. Their descriptors reference data clusters directly or through separate extent pages. The following example shows a blob using extent pages:

```text
+------------------------------+
| Blobstore                    |
| superblock + persisted masks |
+---------------+--------------+
                | metadata region
                v
          +-----------+  next  +--------------------+
          | Blob root |------->| Continuation pages |
          +-----------+        +---------+----------+
                                         | extent-table reference
                                         v
                                 +---------------+      +---------------+
                                 | Extent pages  |----->| Data clusters |
                                 +---------------+      +---------------+
```

### What Recovery Does

The blobstore tracks allocation with three bitmaps, called masks:

| Mask | One bit per | Meaning |
| --- | --- | --- |
| `used_md_pages` | Metadata page | The page belongs to a blob's metadata chain. |
| `used_blobids` | Blob ID, which maps to the root page index | The blob exists. |
| `used_clusters` | Cluster | The cluster holds blob data or metadata. |

The masks live in memory while the blobstore is loaded. A clean unload writes them to their persisted location and marks the superblock clean. The first metadata write after a load marks the superblock dirty, so after a crash the persisted masks may be stale. A load that finds a dirty superblock cannot trust them and runs recovery instead.

Recovery rebuilds the masks and the free-cluster count from blob metadata:

- **Read only metadata.** It reads the metadata region and the extent pages referenced by blobs, never data clusters.
- **Scan the whole metadata region.** Neither the existing blob IDs nor the pages used by each chain are known, because those masks are the ones being rebuilt, and continuation pages can be anywhere in the region. Recovery cannot load a single blob either: the masks are global, so every blob must be found. The scan cost therefore depends on `md_len`, not on the number of blobs or how much data they hold. By default the blobstore reserves one metadata page per cluster, so with 1 MiB clusters and 4 KiB metadata pages the region is about 1/256 of the disk: about 4 GiB, or 1,048,576 pages, for a 1 TiB disk.
- **Write only the masks.** After all metadata is validated, it writes `used_md_pages`, `used_blobids`, and `used_clusters`. Blob metadata pages, extent pages, and data are not modified. The superblock stays dirty until the next clean unload, so a crash while writing the masks makes the next load recover again.

Batched recovery changes only how metadata is read. It produces the same masks as serial recovery and shares the same final checks and write order.

### Implementation Overview

```text
                         [recovery_qd > 1 ?]
                     yes /                     \ no
                        v                       v
[Chunk scan: roots + optional summaries]     [Serial recovery]
                        |                       ^        |
                        v                       |        |
            [Prepare summary replay]            |        |
               /                \               |        |
           ready            unavailable         |        |
             v                   v              |        |
    [Range replay]  [Standard batched replay]   |        |
               \                /               |        |
                v              v       resource |        |
            [Serial mask rebuild] -------------+         |
                        |              failure           |
                        v                                |
            [Final allocation checks] <------------------+
                        |
                        v
            [Write dirty marker if needed]
                        |
                        v
            [Write masks -> Blob iteration]
```

A resource failure at any batched step falls back to serial recovery from the beginning; the single fallback arrow in the chart stands for all of them. The exception is summary replay preparation: if it fails, recovery uses standard batched replay instead (see [Fallback and Error Handling](#fallback-and-error-handling)). Unreadable or invalid referenced metadata fails the load before any mask is written and never falls back, except for a metadata chain broken by an interrupted delete (see [Fallback and Error Handling](#fallback-and-error-handling)). A failed scan batch is first retried one page at a time.

1. **Discover roots.** Read up to 1 MiB of consecutive metadata pages per I/O, and at least one page, with `scan_qd = min(recovery_qd, number_of_chunks)`. A root must have a valid CRC, sequence number zero, and a blob ID matching its page index; extent pages are excluded. Invalid discovery candidates are skipped because the region also contains unused and stale pages. Optional summaries record each valid non-extent page's blob ID, sequence number, and next-page pointer.
2. **Replay chains.** Prefer deriving complete chain page lists from summaries, then read consecutive pages together, up to the scan I/O size per range and `scan_qd` ranges per batch. Revalidate each page's CRC, blob ID, sequence, and next link; a page that no longer matches its summary fails the load. If summary preparation fails before replay reads begin, including when a chain cannot be completed from the summaries, follow `page->next` with one read per active chain and at most `min(recovery_qd, chain_count)` active chains. Standard replay ends a chain at an invalid continuation page and marks it broken, unless discovery saw that page valid for the chain, in which case the load fails. Both paths retain validated chain pages for commit.
3. **Rebuild and persist masks.** Process chains in root-page order, rejecting duplicate blob IDs or chain pages. Read and validate referenced extent pages in a batch per chain; these reads are not capped by `recovery_qd`. A broken chain keeps the pages and clusters of its replayed prefix allocated, but its blob ID is not marked as used and its extent pages are not read. Before writing masks, validate allocation accounting, including that blob data does not occupy metadata-reserved clusters.

Interrupted snapshot operations can legitimately leave roots sharing extent pages or physical clusters. Recovery counts shared storage once, then the existing blob iteration examines snapshot markers and relationships to perform repair.

No recovery masks are written until all discovered chains and their extent pages pass recovery validation. If the superblock is clean, write `clean = 0` and wait for successful completion before submitting the mask writes. Write the page, blobid, and cluster masks in sequence, omitting the blobid mask for pre-v3 formats. A later mask-write failure does not mark the store clean; a dirty superblock on the next load triggers recovery again. This follows the existing blobstore assumptions about backend persistence and atomic writes.

Recovery validates discovered chains and allocation metadata. Discovery keeps serial recovery's treatment of unused or invalid candidates; referenced pages must pass replay validation, except for the continuation page that ends a broken chain. Full blob loading and snapshot repair follow mask reconstruction through the existing load path.

I/O sizes and DMA buffer offsets use the on-disk `md_page_size`. The 1 MiB cap keeps the scan buffer independent of the page size: a full chunk holds 256 pages with 4 KiB pages or 64 pages with 16 KiB pages.

### Why Parallel Reads Are Safe

Parallelism means multiple outstanding asynchronous reads. Recovery uses the metadata channel created on the thread calling `spdk_bs_load()`. The existing SPDK bdev completion mechanism returns callbacks to that thread, so recovery callbacks and bookkeeping execute serially even while device reads overlap.

In the normal Longhorn startup and restart flow, blobstore recovery finishes before the lvstore exposes its lvol bdevs and the RAID bdevs built on them begin serving I/O. These upper layers therefore do not modify the recovering metadata during scan and replay. The existing bdev thread model and lvstore load sequence already provide the conditions needed for parallel reads; batched recovery requires no additional application synchronization.

- **Scan ranges are known upfront.** The superblock provides the metadata region boundaries, so reading one chunk does not depend on the contents of another chunk.
- **Chains can be read independently.** Standard batched replay keeps the dependent `page->next` traversal serial within each chain while reading different chains concurrently. Summary replay already knows each chain's page list, so it can also submit multiple ranges from the same chain together. Every page is still revalidated after reading.
- **Read buffers are separate.** Each outstanding batched read has its own DMA buffer slot. Recovery processes successful batches in slot order only after the batch is closed and all reads have completed. Failed scan batches are then retried one page at a time. Buffers are never reused while their reads remain outstanding.

Scan and replay only collect temporary state. Global allocation masks and cluster counts are rebuilt later in root-page order, rejecting duplicate chain pages and counting shared extent pages or physical clusters once.

### Fallback and Error Handling

| Scenario | Behavior |
| --- | --- |
| Summaries are unavailable, chain lists cannot be built, or summary replay setup allocation fails | Use standard batched replay with the same discovered roots, before summary replay reads begin. |
| A scan chunk read fails | Retry every page in the current scan batch with single-page reads using `md_page_size`. Resume scanning if all retries succeed; otherwise fail the load. |
| Other batched working-state allocation fails or its buffer size cannot be represented | Release batched state and restart serial recovery from the beginning. Clear partial masks, reset cluster accounting, and release extent scratch buffers first. |
| A continuation page fails validation in serial or standard batched replay, or is already claimed in serial replay | End the chain there and do not expose the blob; the load continues. If discovery saw that page valid for the same chain, fail the load instead. |
| Replay/extent read fails, any other referenced page fails validation, or commit detects invalid metadata/accounting | Fail the load without writing recovery masks. Validation errors do not trigger serial fallback. |
| Serial recovery or finalization allocation/write fails | Return an error. If writing the dirty marker fails, no masks are submitted and the superblock stays clean, so the next load trusts the existing masks unless `force_recover` is requested again or the format lacks a blobid mask. If a mask write fails, the superblock stays dirty and the next load triggers recovery again. |

Deleting a blob zeroes its root and continuation pages in one batch, so a crash can leave a valid root linked to a zeroed page, which another blob may later reuse. Recovery therefore ends a chain at a continuation page that fails validation or is already claimed, instead of failing the load. The blob ID is not marked as used, so the blob cannot be opened; its replayed pages and clusters stay allocated, as in the existing serial recovery. Other invalid metadata still fails the load.

Serial recovery also validates referenced chain and extent pages and shares the final allocation checks and mask-write ordering. Fallback is a one-way switch for that load attempt; serial failure does not restart batched recovery.

Fallback from a batch completion callback runs only after the batch is closed and all its reads have completed. The caller returns immediately after fallback without accessing released contexts or buffers. This remains safe when serial callbacks execute inline.

### Memory Tradeoff

Scan buffers use `scan_qd * pages_per_io * md_page_size` bytes, where `pages_per_io` is the number of pages in a 1 MiB chunk (at least one, at most `md_len`), so they stay within 16 MiB at the lvstore default QD unless a single metadata page exceeds 1 MiB. They are reused for summary range reads. The optional summary map scales with `md_len`. Saved chain pages retain the 4 KiB metadata payload per page, plus indexes and allocation overhead, even when the on-disk stride is larger.

Total memory is not bounded by QD: all replayed chain pages remain allocated until the batched context is released. This is an accepted tradeoff between memory use and recovery speed. Performance depends on metadata layout and device behavior; fewer scan I/Os do not imply a fixed end-to-end speedup.

### Test plan

#### Unit tests

- Compare recovered allocation masks, free-cluster counts, blob cluster counts, and the `length` xattr between serial and batched recovery, including 4 KiB/16 KiB metadata pages. Run the snapshot power-failure tests under both paths, and verify recovered data on blobs with multiple extent pages.
- Inject scan/replay read failures, invalid referenced pages, and allocation failures. Verify the expected retry, fallback, or load failure and that failed validation does not write masks.
- Simulate an interrupted delete by zeroing a continuation page, and link a root back to an already claimed page. Verify in serial, batched, and fallback modes that the load succeeds, the broken blob cannot be opened, other blobs open normally, and the free-cluster count matches. Verify that a continuation page of another blob that changes between discovery and standard replay fails the load without writing masks.
- Interrupt forced recovery during mask writes and verify that a subsequent normal load repeats recovery successfully.

#### Integration tests

- On each of the three worker nodes, create and attach a V2 strict-local volume with one replica, so a recovery error cannot be hidden by rebuilding the replica from another node.
- Write data to the volume device, create a snapshot, overwrite part of the data, and record the device checksum. Reading the device then covers clusters of both the snapshot and the volume head.
- On each worker node, create another strict-local volume and keep writing to it, so writes are in flight during the power loss.
- Power off all worker nodes at the same time without a graceful shutdown and power them on. This requires the AWS host provider, which force-stops all instances at once; other providers reboot gracefully or one node at a time. A graceful shutdown can unload the store cleanly and may not exercise recovery.
- Wait for each volume device to be recreated before checking the volume, because the volume status reported before the managers reconcile again is stale.
- Verify that the checksum of every idle volume matches the recorded checksum and that its snapshot is still the parent of the volume head.
- Verify that every busy volume still works.
- Verify that every V2 instance-manager log shows `Batched blobstore recovery completed` and does not show `Falling back to serial blobstore recovery` after the power loss. A fallback is not an error, but the recovered state would then come from serial recovery, so batched recovery would not be verified.

#### Benchmark

The benchmark compares the dirty recovery time of the current serial recovery and batched recovery on the same lvstore.

Environment:

| Item | Value |
| --- | --- |
| Instance | AWS EC2 `c5d.xlarge` (4 vCPU Intel Xeon Platinum 8223CL, 7.7 GiB memory), single node |
| OS / Kubernetes | Amazon Linux 2023, kernel 6.18.65, k3s v1.37.3 |
| Longhorn | master branch |
| Baseline | Instance manager with the current SPDK (serial recovery) |
| Batched | Instance manager with SPDK built from this change |
| Disk | 500 GiB EBS volume added as a block disk with the `aio` driver |
| Lvstore | 1 MiB clusters, 4 KiB metadata pages, `md_len` = 512,000 pages (about 2000 MiB of metadata) |
| Settings | V1 disabled, V2 enabled, `data-engine-cpu-mask` `0x1`, dedicated main core and CPU isolation disabled, 2 GiB hugepages, `recovery_qd` 16 |

Procedure:

1. Create V2 volumes of 10 GiB with one replica. For each volume, five times: write 200 MiB of random data at a distinct 1 GiB offset with direct I/O, then create a snapshot. Record the device checksum and detach the volume.
2. For each run, create and delete a 4 MiB lvol through the SPDK JSON-RPC socket, then `kill -9` `spdk_tgt` in the instance-manager pod. SPDK marks the superblock dirty only on the first metadata write after load, and switching images shuts the instance manager down cleanly, so the lvol keeps every run a dirty load. Longhorn recreates the instance-manager pod and adds the disk again.
3. Measure from the SPDK log line `Performing recovery on blobstore` to the instance-manager log line `Creating lvstore ebs-v2`, which follows the aio bdev creation and the lvstore load. This includes opening the recovered blobs, which is the same work for both images.
4. Run three times per case. Switch images by changing `--instance-manager-image` of `longhorn-manager` while all volumes are detached. Both images recover the same on-disk lvstore.
5. Every run must log `Performing recovery on blobstore`. Batched runs must also log `Batched blobstore recovery completed` and must not log `Falling back to serial blobstore recovery`.

Results:

| Case | Blobs recovered (roots) | Serial (s) | Batched (s) | Serial median (s) | Batched median (s) | Speedup |
| --- | --- | --- | --- | --- | --- | --- |
| 1 volume, 5 snapshots | 7 | 290.5, 291.2, 291.3 | 15.04, 15.04, 15.04 | 291.2 | 15.04 | 19.4x |
| 10 volumes, 50 snapshots | 61 | 291.3, 291.6, 291.7 | 15.32, 15.36, 15.33 | 291.6 | 15.33 | 19.0x |

After a final batched recovery, all 10 volumes were attached; their checksums matched the recorded values and all 50 snapshots remained.

Analysis:

- Scanning the metadata region dominates recovery time. Serial recovery reads it one 4 KiB page at a time, about 0.57 ms per page for 512,000 pages. Batched recovery reads the same 2000 MiB in 1 MiB chunks with 16 outstanding reads, about 130 MiB/s.
- The number of volumes and snapshots has little effect: going from 7 to 61 blobs adds about 0.3 s to batched and 0.4 s to serial recovery. Recovery time mainly scales with the metadata region size, which is proportional to the disk size.
- The speedup depends on the device. On devices with lower per-I/O latency or higher throughput limits, both paths change and the ratio may differ.

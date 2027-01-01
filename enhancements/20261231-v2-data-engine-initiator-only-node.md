# V2 Data Engine Initiator-Only Nodes

## Summary

This enhancement adds initiator-only nodes. A node label marks a node that consumes v2 volumes but never hosts v2 targets. Longhorn keeps v2 engines, replicas and v2 disks off the node, and when a volume attaches to it, runs the engine on a node that holds a replica of the volume. The v2 instance manager of the node runs without `spdk_tgt`, so the node needs no SPDK CPUs and no HugePages.

The engine frontend of an initiator-only node connects its NVMe/TCP path from the host network namespace, and while its instance manager is away Longhorn marks the frontend unknown instead of failing it, as it marks local data engine instances. I/O continues while that instance manager restarts or upgrades.

### Related Issues

- https://github.com/longhorn/longhorn/issues/13649

## Motivation

In a disaggregated cluster, a few storage nodes hold the disks and many compute nodes only consume volumes. Every compute node still runs a full v2 instance manager, which causes two problems:

- **An instance manager restart breaks I/O.** When the instance manager process dies, Longhorn creates a new pod. The engine, which runs in the old pod by default, stops with it, and so do the NVMe/TCP connections of the engine frontend, which live in the network namespace of that pod. Every v2 volume attached on the node faults until it is attached again. Only a live upgrade, which replaces the image within the same pod, keeps the frontends today. Compute nodes run the workloads, so this is where a restart hurts most.
- **Every compute node needs `spdk_tgt`.** Today the engine runs on the attach node, so the compute node starts `spdk_tgt` with its SPDK CPUs and, unless `data-engine-hugepage-enabled` is turned off for the whole cluster, HugePages. `spec.engineNodeID` can already put the engine on a replica node, but the instance manager of the compute node still starts `spdk_tgt`.

Resource use is a smaller concern: in interrupt mode, the default, our idle `spdk_tgt` used about 0.01 core with 16 attached volumes, but still about 400 MiB of memory. In polling mode it keeps a core busy.

### Goals

- A node can attach and use v2 volumes without `spdk_tgt`, SPDK CPUs or HugePages.
- Longhorn places the engine automatically when the attach node cannot run it.
- I/O on an initiator-only node continues while its instance manager restarts or upgrades.

### Non-goals

- The ublk frontend on initiator-only nodes. It needs `spdk_tgt` on the attach node.
- Running the engine on a replica node when the attach node can run it. A per-volume policy can be added later.
- Moving the engine when replicas move during an attachment. The engine keeps working with remote replicas, and the next attachment places it again.
- Sizing the SPDK resources of storage nodes, covered by https://github.com/longhorn/longhorn/issues/13844.

## Proposal

### Changes for existing clusters

Clusters without the label keep their placement. These behaviors change for them:

- Longhorn sets `spec.engineNodeID` at the start of every v2 attachment and leaves it empty unless the attach node is initiator-only, so that a value left by an earlier attachment does not place the engine on an unrelated node. A value the user set before the attachment is replaced too, while the temporary node of a running live upgrade is kept, and the upgrade still restores the value it recorded. Setting it on an attached volume still moves the engine.
- When a v2 live migration completes, Longhorn clears `spec.engineNodeID`, so the engine stays on the destination node.

### User Stories

#### Story 1: compute nodes without SPDK

A cluster has three storage nodes with NVMe disks and twenty compute nodes. The operator labels the compute nodes initiator-only when provisioning them, and their instance managers run without `spdk_tgt`. A pod on a compute node attaches its volume as usual, and Longhorn runs the engine on the storage node that holds the replica.

#### Story 2: instance manager restart on a compute node

The instance manager pod on a compute node restarts. Its volumes keep their I/O while the pod is away, and the restarted instance manager takes their frontends over, as long as it reaches the engines at that moment.

### User Experience In Detail

1. Label the compute node before Longhorn creates its instance manager, for example when the node is provisioned.

    ```shell
    kubectl label node <node> node.longhorn.io/v2-data-engine-initiator-only=true
    ```

2. Prepare storage nodes as usual, with the v2 data engine and block disks.

3. Use v2 volumes as usual. When a volume attaches to an initiator-only node, `spec.engineNodeID` names the node that runs its engine.

4. The admission webhook rejects, with the reason, an attachment to an initiator-only node of:
    - a volume with the ublk frontend;
    - an EC volume (`dataLayout.type: sharded`), which has no replica node for the engine;
    - a `strict-local` volume, or a `best-effort` volume with no replica on a node that can run the engine. Volumes consumed on initiator-only nodes should use `dataLocality: disabled`;
    - a live migration whose destination is the initiator-only node.

    An RWX volume served by a share manager on another node mounts as usual, because the node only runs the NFS client.

5. Labeling a node does not move the replicas already on it. If all replicas of a volume are on such nodes, an attachment to an initiator-only node waits, with a `WaitForEngineNode` warning event that lists the replica nodes, until a replica is on a node that can run the engine. The same event appears while the replica nodes are down, and for a ublk or EC attachment created before the node became initiator-only.

6. A node that already holds v2 targets can be labeled too. Its targets keep working while their volumes stay attached, and the node condition `V2InitiatorOnly` reports them (`V2TargetsRemaining`). Move them off while the volumes are attached, by evicting the disks, then remove the block disks. The instance manager switches only once it has no instance at all, including the engine frontends of volumes attached on the node.

7. Removing the label makes the node a full node again once its instance manager has no instance.

### API changes

- Kubernetes node label `node.longhorn.io/v2-data-engine-initiator-only=true`.
- `InstanceManager` `spec.dataEngineSpec.v2.initiatorOnly` (the mode it is set to run in) and `status.dataEngineStatus.v2.initiatorOnly` (the mode its pod runs in).
- Longhorn node condition `V2InitiatorOnly`, present while the label is set: `False` with reason `V2TargetsRemaining` while block disks, v2 replicas or v2 engines remain, `True` otherwise. It does not report the mode of the instance manager.
- Volume event `WaitForEngineNode`.
- EngineFrontend condition `WaitingForInstanceManager`, `True` while the frontend is `Unknown` because its initiator-only instance manager is away. A frontend unknown because its node is down does not carry it and is handled as before.
- Validation:
    - Node: a labeled node rejects adding a block disk and enabling scheduling on one. Disabling and removing are allowed, so disks from before the label can be drained.
    - VolumeAttachment: the rejections in step 4 above.
    - Volume: an update cannot move the engine to a node whose instance manager runs, or is set to run, in initiator-only mode. It reads the instance manager, not the label, so live upgrade can still move an engine back to a labeled node that keeps a full instance manager.
- Helm value `networkPolicies.v2DataEngineInitiatorSourceCIDRs`, empty by default.
- No new setting.

## Design

### Implementation Overview

The proposal has three parts:

1. **Placement.** A volume attached to an initiator-only node runs its engine on a replica node.
2. **Initiator-only instance manager.** The instance manager of the node runs without `spdk_tgt` and serves engine frontends only. It needs part 1, because the engine cannot run on the node. Parts 1 and 2 remove `spdk_tgt` from the node.
3. **Keeping I/O across instance manager restarts.** The engine frontend connects from the host network namespace, and Longhorn marks it unknown instead of failing it while its instance manager is away. It needs part 2: on a full node, a restart removes the targets anyway.

The code spans go-common-libs and go-spdk-helper (host network namespace executor), longhorn-spdk-engine (server split and frontend connection), longhorn-instance-manager (initiator-only mode) and longhorn-manager, merged in that order, plus the chart value in longhorn.

#### Placement

`CanHostV2Target` decides whether a node can host v2 targets (engines, replicas and v2 disks). It is false when the v2 data engine is disabled on the node, or the node has the label or still runs an initiator-only instance manager pod. The replica scheduler, engine placement and the live upgrade temporary node use it. Restore and clone pick their attach node themselves, and avoid such nodes for a volume that needs a target node to attach. Default disk creation skips block disks on labeled nodes.

The VolumeAttachment controller sets `spec.nodeID` when an attachment starts. For a v2 volume, it now sets `spec.engineNodeID` at the same time:

1. If the attach node is not initiator-only, the value is empty and the engine runs on the attach node, as today.
2. If it is, the value is a node that holds a replica of the volume and can host targets. A node with a healthy replica comes first, then a node with a scheduled replica, which covers the first attachment. Nodes whose v2 instance manager runs and nodes with fewer engines are preferred. Failed and deleting replicas, down nodes and nodes in a live upgrade are skipped.
3. If no node qualifies, the attachment waits and the controller checks again periodically.

While a live upgrade keeps the engine of the volume on a temporary node, that node is kept in both cases as long as it can run the engine. The upgrade moves the engine only after the attachment is done.

Engine creation, switchover and the live upgrade checks already follow `spec.engineNodeID`. Three places change. An engine with the frontend disabled, as internal attachments such as snapshot and backup use, exposes no target port, and the engine frontend takes it to be in its own pod; when the engine runs on another node, the manager now gives the frontend the address of the engine service there. When a v2 live migration completes, the controller clears `spec.engineNodeID`, because a value chosen for the old node would switch the engine over right after the migration. When a live upgrade restores the engine and the volume has moved to another, initiator-only node meanwhile, the engine stays on its current node if the recorded value would place it on the initiator-only node.

#### Initiator-only instance manager

The node controller sets the mode in the instance manager spec: initiator-only when the node has the label and no block disk, because `spdk_tgt` serves block disks and their replicas even while volumes are detached. It changes the spec only while the instance manager is running and has no instance, and, to initiator-only, while no attachment places an engine frontend or an engine on the node that is not created yet, and not while an upgrade of the node is pending or running, since the upgrade may move an engine away and back. The instance manager controller recreates the pod when the spec and the pod differ. An engine frontend therefore never moves between modes.

An initiator-only pod has no `spdk_tgt`, no HugePages and no SPDK CPU pinning. The instance manager starts with the new flag `--spdk-initiator-only` and serves engine frontends only: it rejects engines, replicas and block disks with `FailedPrecondition`. longhorn-spdk-engine splits its server into a frontend service and a target service; a full instance manager runs both, an initiator-only one runs the frontend service only. The HugePages check of the v2 data engine skips initiator-only nodes, as it skips nodes with the v2 data engine disabled.

#### Keeping I/O across instance manager restarts

A kernel NVMe/TCP connection lives in the network namespace it was created in. On an initiator-only instance manager, the engine frontend runs `nvme discover` and `nvme connect` in the host network namespace, with the mount and IPC namespaces of the container, so `nvme-cli`, the host NQN and the host ID do not change. The reachability probe of the recovery also dials from the host. A new pod then finds the path up. Keeping the frontend alone is not enough: a path made in the pod drops with the old pod before the kernel reconnects it from the host, and in our tests the recovery found the path still reconnecting and removed it.

For an initiator-only instance manager, judged by its status and not by the label, the instance handler marks a started engine frontend `Unknown`, with the condition `WaitingForInstanceManager`, while the instance manager is not running, like a local data engine instance, until one of these happens:

- the restarted instance manager reports the frontend;
- the instance manager answers that it does not have the frontend, including after a failed recovery;
- the node goes down, the instance manager is deleted, or the volume detaches. Unlike a local instance, the frontend then goes through the usual handling, since its engine runs on a replica node and the volume can attach elsewhere.

A restarted instance manager registers the frontends from the host record before it serves requests and reports them `pending` until recovered, so a frontend it does not report has not been recovered. Meanwhile the volume stays attached with robustness `unknown`, as a local volume during an instance manager restart, unless its replicas are degraded or faulted. The engine and the replicas keep running elsewhere, so replica failures are still marked, while rebuilding, which goes through the frontend, waits; the frontend keeps its target and any switchover phase, and a switchover waits instead of reverting or cleaning up. Operations that need a running frontend or a healthy volume, such as a snapshot, wait. There is no time limit: an instance manager can be away for minutes under the pod recreate backoff or on a cordoned node, and faulting the volume then only cuts a working path, since reattaching needs the same instance manager anyway. The node controller also keeps the instance manager CR while such a frontend refers to it.

Live upgrade replaces the image of an initiator-only instance manager in place, because the node holds no engine or replica.

### Test plan

Unit tests cover the placement rule, the webhook rejections, the node condition, the mode switch, the pod spec, the frontend handling during restarts and the frontend service.

E2E tests (robot, v2) cover the instance manager mode and its switch, engine placement and the rejections, a maintenance attachment that takes a snapshot, I/O while the instance manager restarts, stays away past the recreate backoff or on a cordoned node, and instance manager upgrades with and without live upgrade. The existing v2 regression tests run unchanged on clusters without the label.

### Upgrade strategy

No migration is needed. The new fields default to `false`. Upgrade longhorn-manager and the instance manager image together, because an older image does not know `--spdk-initiator-only`, and label a node only after its instance manager runs the new image.

## Note

### Label or per-node setting

The mode could also be a per-node setting through node groups (https://github.com/longhorn/longhorn/pull/14393). A label fits better: it decides which v2 components run on the node, like `node.longhorn.io/disable-v2-data-engine`, and it must be known when the node joins, before Longhorn creates default disks or a full instance manager. Per-node settings fit sizing values such as CPU and memory. The label is not enforced at admission, because Longhorn does not validate Kubernetes node updates (https://github.com/longhorn/longhorn/issues/12578). It only steers placement, and the node condition reports what is left.

### Network prerequisite

The host network namespace of an initiator-only node must reach instance manager pod IPs on the engine nodes, and there is no fallback to the pod network namespace. A CNI that enforces the instance manager NetworkPolicy of the chart blocks this, so the chart gets a value for the source CIDRs to allow, as the CNI sees them, `networkPolicies.v2DataEngineInitiatorSourceCIDRs`, like the existing one for the v1 iSCSI target. A storage network through Multus may have no route from the host. Both setups already break the kernel reconnect of a split frontend today, so this makes an existing dependency visible at attach time. We have not tested a CNI that enforces NetworkPolicy.

### Limitations

- While the instance manager of an initiator-only node is away, its frontends keep their I/O but take no requests, and the volumes show robustness `unknown` unless their replicas are degraded or faulted. Snapshots, expansion and switchover of those volumes wait until it returns, and a live upgrade of their engine node cannot move those engines meanwhile.
- A restarted instance manager recovers a frontend only if it reaches the engine at that moment. Otherwise the volume faults and is attached again, as for any v2 frontend today.
- A share manager pod can land on an initiator-only node, and an RWX volume that cannot attach there does not attach. `shareManagerNodeSelector` matches label values only, so label the full nodes and select that label.
- An instance manager that is not running does not switch mode. Label a node before Longhorn creates its instance manager, or fix or delete the instance manager CR.
- A detached volume whose replicas are only on initiator-only nodes cannot attach to an initiator-only node to evict them. Attach it to a full node and evict, or remove the label from the node that holds the replicas first.
- A live migration to the node that runs the engine of the volume does not start, because a second engine of the volume there would cut the I/O of the first. Migrate to another node, or move the engine first with `spec.engineNodeID`. A volume with one replica has its engine on the replica node, so it cannot migrate there.
- `kubectl drain` of a storage node does not finish while the node runs the engine of a volume attached to an initiator-only node, because draining does not detach that volume. Move the engine to another replica node with `spec.engineNodeID` first; with one replica, move the replica first.
- A snapshot or backup of a detached ublk or EC volume is rejected while an initiator-only node owns the volume, because the volume would be attached to its owner node.
- Smaller gaps: the environment check reports `HugePagesAvailable` as `False` on these nodes without blocking them; a kept instance manager whose image can no longer run needs its CR deleted; the restore of a `strict-local` volume owned by an initiator-only node does not try another target node.

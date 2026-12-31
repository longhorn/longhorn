# Per-Volume Endpoint Network for RWX Volumes

## Summary

The `endpoint-network-for-rwx-volume` setting puts the NFS endpoint of every RWX (ReadWriteMany) volume on one Multus NetworkAttachmentDefinition (NAD). This proposal lets each RWX volume select its own endpoint NAD instead. The network is chosen when the volume is created, through a new `endpointNetwork` StorageClass parameter, and is stored in a new `spec.endpointNetwork` field of the Volume. Longhorn creates the volume's Share Manager pod on that network and writes the pod's address on that network into the volume's Kubernetes Endpoints object. The volume reports the network it serves on in `status.endpointNetwork`, and whether the Share Manager pod has reached that network in an `EndpointNetworkReady` condition.

A volume with its own endpoint network is served to clients that are already on that network, such as a Harvester guest cluster. The Longhorn CSI plugin is not on that network and refuses to attach such a volume. Volumes that do not select a network keep today's behavior: the global setting applies, and the Longhorn CSI plugin mounts them.

### Related Issues

- https://github.com/longhorn/longhorn/issues/13695
- https://github.com/longhorn/longhorn/issues/10269 (the global endpoint network setting)
- https://github.com/harvester/harvester/issues/11378
- https://github.com/harvester/harvester/issues/7218

## Motivation

The global setting puts every RWX volume on the same endpoint network. A platform that serves Longhorn RWX volumes to several downstream clusters, each on its own isolated network, such as Harvester, needs one volume on network `net-a` and another on network `net-b`, with no connection between the two networks. That is not possible today.

### Goals

- Let an RWX volume select its own endpoint NAD when it is created.
- Create the volume's Share Manager pod on that NAD, and write the pod's address on that NAD into the volume's Endpoints object.
- Keep the selection across Share Manager recreation and node failover.
- Let volumes on different networks run at the same time without affecting each other.
- Selecting a network for a new volume must not restart or reconfigure the Share Manager of any other volume.
- Keep `endpoint-network-for-rwx-volume` as the default for volumes without a selection, with unchanged behavior.
- Report on the Volume which network applies and whether it is ready.
- Define which clients can mount such a volume.

### Non-goals

- Attaching every Share Manager to every network. It connects networks that are meant to stay isolated, and each new network would recreate every Share Manager pod and cut off the volumes they serve.
- Mounting a volume that has its own endpoint network through the Longhorn CSI plugin. The plugin has one extra interface, on the global endpoint network. Adding every selected network to the plugin would restart the plugin pods each time a new network appears, which breaks the NFS mounts held in their network namespace, and would connect networks that are meant to stay isolated.
- Keeping the address of a volume with its own network stable across Share Manager pod restarts, or remounting its clients.
    - The address in the Endpoints object is the Share Manager pod's, and a new pod gets a new one. Longhorn writes the new address and sets `EndpointNetworkReady` back to `True`.
    - A client that mounted the pod's address directly does not move to the new address. Its mount still points at the old one. With a hard NFS mount, which is the default, I/O blocks and so does unmounting. With a soft mount, I/O fails with an error after the timeout and the mount can be removed. Either way, the client has to mount the new address and clean up the old mount itself.
    - A stable address and client recovery are the platform's job. Harvester does this today on the global network: it gives each volume a VIP, points it at the new pod, and the guest's NFS mount reconnects without remounting. Doing the same per network is Harvester's work, see [Harvester integration](#harvester-integration).
- Changing the endpoint network of an existing volume.
- Checking that the selected NAD exists.
- Making the NFS server listen only on the selected network. It listens on every interface of the Share Manager pod, as it does today with the global setting. Longhorn decides which address is advertised, not which addresses accept connections; isolation relies on the platform's networks. This can be a later improvement in the share manager.
- Deciding who may use which NAD. That is the job of the platform that creates the StorageClass.

## Proposal

### User Stories

#### Story 1: One RWX volume per network

As a platform operator, I run several downstream clusters, each on its own isolated network, and want each cluster's RWX volumes advertised on its own network.

- Before: all RWX volumes share one endpoint network. I cannot isolate the clusters from each other.
- After: I create one NAD and one Longhorn StorageClass per network. A volume created from a cluster's StorageClass is advertised on that cluster's network. The networks themselves keep the clusters apart.

#### Story 2: Existing RWX volumes keep working

As a Longhorn user with RWX volumes on the global endpoint network, or on the cluster network, I upgrade Longhorn.

- Nothing changes for my volumes. They have no network selected, so the global setting still applies, and the Longhorn CSI plugin still mounts them.

### User Experience In Detail

1. The operator creates a NAD for each network, for example `cluster-a/rwx-net`.

2. The operator creates a Longhorn StorageClass per network with the `endpointNetwork` parameter:

   ```yaml
   apiVersion: storage.k8s.io/v1
   kind: StorageClass
   metadata:
     name: longhorn-rwx-cluster-a
   provisioner: driver.longhorn.io
   parameters:
     numberOfReplicas: "3"
     staleReplicaTimeout: "30"
     endpointNetwork: cluster-a/rwx-net
   ```

3. A ReadWriteMany PVC from that StorageClass produces a Volume with `spec.endpointNetwork: cluster-a/rwx-net`. If the volume webhook rejects the field, the PVC stays `Pending` with the reason in its events.

4. When the volume is attached, Longhorn creates the Share Manager pod with a Multus annotation for `cluster-a/rwx-net`, a headless Service, and an Endpoints object that holds the pod's address on that network.

5. The volume then shows:

   ```yaml
   spec:
     accessMode: rwx
     endpointNetwork: cluster-a/rwx-net
   status:
     shareState: running
     shareEndpoint: nfs://pvc-1234.longhorn-system.svc.cluster.local/pvc-1234
     endpointNetwork: cluster-a/rwx-net
     conditions:
     - type: EndpointNetworkReady
       status: "True"
   ```

   The address to mount is in the Endpoints object named after the volume in the `longhorn-system` namespace. A client on `cluster-a/rwx-net` mounts `<address>:/<volume name>` over NFS.

6. If a pod in the host cluster uses the PVC directly, the Longhorn CSI plugin refuses the attach. The pod stays in `ContainerCreating`, and its `FailedAttachVolume` event says that the volume uses endpoint network `cluster-a/rwx-net` and cannot be mounted by the Longhorn CSI driver.

7. If the Share Manager pod cannot join the network, for example because the NAD does not exist, the volume reports `EndpointNetworkReady: False`, and the condition message says where to look.

#### Longhorn UI

The volume page shows the endpoint network selected for the volume, and the endpoint network that currently applies to it. The REST API returns these as `endpointNetwork` and `currentEndpointNetwork`.

### API changes

| Surface | Change |
|---|---|
| Volume CRD | New optional `spec.endpointNetwork` (string, `<namespace>/<name>`, cannot be changed after creation). New `status.endpointNetwork`. New condition `EndpointNetworkReady` with reasons `ShareManagerNotRunning`, `NetworkAttachmentFailed` and `EndpointNetworkSettingNotApplied`. |
| REST API | `Volume.endpointNetwork` is accepted on create and returned on read. `Volume.currentEndpointNetwork` returns `status.endpointNetwork` and is read-only. |
| CSI | New StorageClass parameter `endpointNetwork`, passed to the volume as given. |
| CSI | `ControllerPublishVolume` returns `FailedPrecondition` for a volume with its own endpoint network. |
| Settings | None. `endpoint-network-for-rwx-volume` keeps its meaning as the default. |
| ShareManager CRD | None. |

## Design

### Where the network is stored

The selection is stored in `spec.endpointNetwork` on the Volume. The Volume is written once, and it is the object the volume controller creates the ShareManager from, so the selection survives Share Manager recreation and node failover without extra work.

The issue lists three other places. None of them works on its own.

| Place | Why not |
|---|---|
| ShareManager `spec` | The volume controller creates the ShareManager from the Volume, so the Volume would have to carry the value anyway for the ShareManager to be recreated. |
| Attachment ticket | A ticket exists only for one attach. The Service kind and the pod annotation must be decided before any ticket exists, and two tickets could disagree. |
| StorageClass parameter only | The Share Manager controller cannot see it. The parameter is the way to set the Volume field, not a place to store it. |

The field cannot be changed after creation. The Service kind (headless or ClusterIP), the pod's Multus annotation and the address in the Endpoints object all follow from it. Changing it on a live volume would need the pod and the Service to be recreated and would cut clients off. A volume created before this feature therefore keeps using the global setting for its lifetime.

A restored, cloned or DR volume gets `spec.endpointNetwork` from the StorageClass or API request it is created with, like any new volume. It does not inherit the source volume's network, and a backup does not store one. Restoring into a different network is a matter of choosing the destination StorageClass.

Selecting a network for a new volume changes no setting, no DaemonSet and no other volume's Share Manager, so it cannot disturb volumes that are already running.

### Which network a volume's NFS server is on

An RWX volume's NFS server runs in its Share Manager pod. Where the pod, its Service and the address in the volume's Endpoints object end up depends on the volume:

| Volume | Share Manager pod | Service | Address in the volume's Endpoints object |
|---|---|---|---|
| `spec.endpointNetwork` is set | Joins that network | Headless | The Share Manager pod's IP on that network, read from the pod's network-status annotation. Empty until the pod has one, and `EndpointNetworkReady` says why. |
| Field empty, setting set | Joins the setting's network | Headless | The Share Manager pod's address on that network, or its cluster address if there is none. Unchanged. |
| Both empty | Cluster network only | ClusterIP | The Share Manager pod's cluster address. Unchanged. |

Longhorn writes the Endpoints object. Kubernetes mirrors it into an EndpointSlice, so clients can read either. The Endpoints controller takes the network from the Share Manager pod's `k8s.v1.cni.cncf.io/networks` annotation, not from the setting, so the address stays on the network the pod was created with while a change of the setting is pending.

When the Share Manager pod of a volume with its own network has no IP on that network yet, the Endpoints object is left empty rather than given the cluster address, because the volume's clients are on that network and cannot reach the cluster network.

### Flow for a volume with its own network

```mermaid
sequenceDiagram
    participant U as User or platform
    participant CSI as Longhorn CSI controller
    participant API as Longhorn API and webhook
    participant VC as Volume controller
    participant SMC as Share Manager controller
    participant EC as Kubernetes Endpoints controller
    participant C as Client on the network

    U->>CSI: PVC from a StorageClass with endpointNetwork
    CSI->>API: Create the volume with endpointNetwork
    API->>API: Validate format, ReadWriteMany, not migratable
    API->>VC: Volume created
    VC->>SMC: ShareManager created
    U->>SMC: Attachment ticket
    SMC->>SMC: Headless Service and empty Endpoints object
    SMC->>SMC: Pod with the Multus annotation for the volume network
    EC->>EC: Read the pod address on that network
    EC->>EC: Write it into the Endpoints object
    VC->>VC: status.endpointNetwork and EndpointNetworkReady
    C->>C: Read the Endpoints object and mount over NFS
```

### Volume status

`status.endpointNetwork` is the network the volume's Share Manager pod is on, or will be on when it starts. It is set for every RWX volume that is not migratable, so a volume on the global setting shows the global NAD, and a volume on the cluster network shows an empty value. A platform can read this field to find the network, where Harvester's VIP controller [reads the global setting today](https://github.com/harvester/harvester/blob/067d743a6fc6509b6890aa4cd7db5eecb297c085/pkg/controller/master/rwxnetwork/sharemanager.go#L509-L519).

`EndpointNetworkReady` is present only when the volume serves on a NAD. It reports whether the Share Manager pod has joined that network and its NFS server is ready. It does not establish that a client on the network can reach the server; nothing in Longhorn connects to the published address.

| Situation | Condition |
|---|---|
| The global setting was changed but is not applied yet. Only volumes on the global setting. | `Unknown`, reason `EndpointNetworkSettingNotApplied`. `status.endpointNetwork` shows the network the Share Manager pod was created with, read from the pod's `k8s.v1.cni.cncf.io/networks` annotation. Without a pod it shows the setting's value, because the next pod is created with it. The message names both networks. |
| The Share Manager pod is starting | `False`, reason `ShareManagerNotRunning`. A pod that cannot join its network stays pending. The cause is in the pod events, and the message says so. |
| The pod is running, ready, and has an IP on the network | `True` |
| The pod is running but has no IP on the network | `False`, reason `NetworkAttachmentFailed`. The message carries the error from reading the pod's network status. |
| The pod is running and on the network, but its readiness probe fails | `False`, reason `ShareManagerNotRunning`. The ShareManager state stays `running` in this case, so the pod's own `Ready` condition is what reports the stalled NFS server. |
| Anything else | `Unknown` |

When the Share Manager pod is replaced, the ShareManager passes through `error` and `starting`, so the condition becomes `Unknown` and then `False` with reason `ShareManagerNotRunning` until the new pod is ready on the network. The address clients mount is in the Endpoints object, which the Endpoints controller updates on its own. The condition does not wait for that update, and the two usually settle within one reconcile of each other.

The status does not carry the address to mount. The issue asks for it, but the Endpoints object already holds the address with its port, so the clients that need it should read that object or its EndpointSlice.

### Validation

The volume webhook checks on create and on update:

- `spec.endpointNetwork` must be in `<namespace>/<name>` format, using the same check as the global setting. The namespace must be a valid DNS label and the name a valid DNS subdomain. The field cannot be changed later, so a name that could never match an object is rejected up front. The global setting does not check this, because it can be corrected.
- It is only allowed on a ReadWriteMany volume that is not migratable. A migratable RWX volume is a block device and has no Share Manager. The check runs on update too, because the access mode can still be changed.
- It cannot be changed after creation.

The webhook does not check that the NAD exists. The issue asks for this check. It is left out because it would need read access to NetworkAttachmentDefinitions across the cluster, which Longhorn does not have, and the global setting is not checked either. A wrong name shows up as a pending pod and an `EndpointNetworkReady: False` condition.

Because the field cannot be changed, a wrong name is recovered without touching the volume's data:

- Create the NAD under the name the volume references. The Share Manager pod is still pending and the kubelet keeps retrying it, so it starts once the NAD exists, and `EndpointNetworkReady` becomes `True`. Nothing on the volume has to change. The same applies when a NAD is deleted after the volume was created.
- If a NAD under that name is not wanted, move the data rather than the volume. Back up the volume and restore it from a corrected StorageClass, or clone it into one. Both go through the engine, so the stuck Share Manager does not matter. A restored or cloned volume already holds data before its first mount, so this is the path for it.
- Delete and recreate from a corrected StorageClass only a volume that was created empty and never started.

### The Longhorn CSI plugin

Two kinds of clients mount an RWX volume today. A pod in the Longhorn cluster mounts it through the Longhorn CSI plugin. A Harvester guest VM mounts it through `networkfs-manager`, which does not use the plugin. Only the first path changes.

The plugin mounts NFS from inside its own pod, which has one extra interface on the global endpoint network. It cannot reach a Share Manager on another network. `ControllerPublishVolume` therefore returns `FailedPrecondition` for a volume with its own network. The driver advertises `PUBLISH_UNPUBLISH_VOLUME`, so the kubelet stops before `NodeStageVolume` for such a volume. The error appears as a `FailedAttachVolume` event on the pod.

A volume with its own network is mounted only from inside that network. The client reads the Share Manager address from the volume's Endpoints object and mounts it over NFS.

Harvester's guest mount path does not use the plugin, so the refusal does not affect it. Today `networkfs-manager` attaches the volume by [adding `csi-attacher` and `share-manager-controller` tickets](https://github.com/harvester/networkfs-manager/blob/80f8edb979f5af6560d21acc1bc89cb620f92d92/pkg/controller/networkfilesystem/controller.go#L271-L317) to the Longhorn VolumeAttachment. It then [copies the endpoint address](https://github.com/harvester/networkfs-manager/blob/80f8edb979f5af6560d21acc1bc89cb620f92d92/pkg/controller/networkfilesystem/controller.go#L215-L241) into the `NetworkFilesystem` status, taking it from a Harvester VIP Service when one is labeled for the volume, otherwise from the headless Service's EndpointSlice. The guest cluster's CSI driver [mounts that address over NFS](https://github.com/harvester/harvester-csi-driver/blob/8ed7b10577cb282f9d631d4dfe577e1e5d4b4ba3/pkg/csi/node_server.go#L84-L138) in the VM. How this path handles several networks is part of [Harvester integration](#harvester-integration).

### Harvester integration

This proposal covers only the Longhorn side. Harvester needs its own changes to serve volumes on several networks. That work is a separate dependency, tracked in https://github.com/harvester/harvester/issues/11378.

Longhorn gives Harvester three things to build on:

- The `endpointNetwork` StorageClass parameter, to select the network.
- `status.endpointNetwork` and `EndpointNetworkReady`, to report the network and whether it is ready.
- The Share Manager pod's address on that network, in the volume's Endpoints object.

### The global setting

Changing `endpoint-network-for-rwx-volume` restarts the Longhorn CSI plugin DaemonSet, so the setting controller only applies it once all RWX volumes on the global setting are detached. A volume with its own network never uses the plugin and never uses the global setting, so it must not block the change. The detachment check skips volumes with `spec.endpointNetwork` set.

### Test plan

Integration tests in `longhorn-tests`, with Multus and two NADs on separate subnets.

1. **Regression:** Volumes on the global setting behave as before.
    - Volumes without a selection keep working through the Longhorn CSI plugin, with and without the global setting.
    - Changing the global setting is applied once the volumes on the setting are detached. A volume with its own network must not block it.
1. **Feature:** A volume with its own network is served on that network only.
    - Creating a volume from a StorageClass with `endpointNetwork`, and the webhook rejections: wrong access mode, migratable volume, bad format, and any later change including a change of access mode.
    - The Share Manager pod, Service and Endpoints object of a volume with its own network, and a client on that network mounting, writing and reading from more than one node. The Endpoints object must hold the address on the network and never the pod IP.
    - The Longhorn CSI plugin refusing to attach such a volume, with no Share Manager pod started.
    - A NAD that does not exist: the pod stays pending, the Endpoints object stays empty, and the volume reports `EndpointNetworkReady: False`. Creating the NAD afterwards lets the pod start, and the volume reports `EndpointNetworkReady: True`.
    - Share Manager pod deletion and node drain: the new pod is on the same network, and the Endpoints object follows it.
    - Two volumes on different networks at the same time. Creating or deleting one does not restart or change the other's Share Manager pod or Endpoints object.

### Upgrade strategy

No migration is needed. The new field is optional and empty on every existing volume, so the global setting keeps applying.

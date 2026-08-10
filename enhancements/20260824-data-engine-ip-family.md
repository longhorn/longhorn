# Dual-Stack Data Plane IP Family

## Summary

This enhancement adds the Danger Zone setting `data-plane-ip-family` for issue 13050. Its values are `ipv4`, `ipv6`, and the empty value. The empty value is the default. On a dual-stack cluster, an operator can use the setting to select one IP family for data-engine traffic and for Backing Image (BI) transfers. The empty value keeps the address selection of the current release.

With an explicit family, a new address selection uses only usable addresses of that family. If there is no such address, the selection fails. "Address selection" lists the exceptions.

The Longhorn manager applies a new value only when all volumes are detached. It does not change a running process. It gives the family to each component when the component starts:

- Instance Manager (IM) Pod of the V1 or V2 data engine: the manager adds the daemon argument `--ip-family ipv4` or `--ip-family ipv6`. The IM daemon gives the family only to its SPDK (Storage Performance Development Kit) server. Thus the argument controls the V2 data engine. The IM Pod of the local data engine gets no argument.
- V1 engine process: the manager adds the engine argument `--ip-family` on create and on live upgrade, with the family of the IM Pod. The engine uses it only to select a `tgt-blockdev` iSCSI portal when it cannot reuse the portal of an existing session. For an explicit family, the engine image must report the command-line interface (CLI) API version 13 or later.
- Backing Image Manager (BIM) and Backing Image Data Source (BIDS) Pods: the manager adds the argument `--ip-family`. The BIM or BIDS process uses the family for its internal transfer addresses.

The manager also uses the family when it selects the addresses that it writes into the status of Longhorn resources. These include the control addresses `InstanceManager.status.ip` and `BackingImageManager.status.ip`, and the storage addresses of instances. The manager records the family of each IM Pod in the new field `InstanceManager.status.ipFamily`.

V1 and V2 keep their network roles. Engine-replica traffic uses the storage network when it is configured. The V1 frontend uses the IM Pod network. The listeners do not change: the V1 `PortArgs` listeners, the BIM and BIDS listeners, and the IM and SPDK gRPC listeners. The IM and SPDK gRPC contracts and the persisted metadata of replicas and engine frontends also do not change.

This enhancement also adds a Service policy that does not depend on the setting. The manager sets `ipFamilyPolicy: PreferDualStack` on every Share Manager Service of a ReadWriteMany (RWX) volume. On a dual-stack cluster, a selector Service then gets a ClusterIP of each family. The published NFS endpoint does not change.

### Related Issues

- https://github.com/longhorn/longhorn/issues/13050
- https://github.com/longhorn/longhorn/issues/13864

## Motivation

Longhorn can use the Kubernetes Pod network and an optional Multus storage network. Each network can be dual-stack. Before this enhancement, the operator could not select one IP family for data-engine traffic. The address that Longhorn used depended on the order of the addresses, or on a string sort of the addresses. The result can be different on each node.

Issue 13864 is done in the current release. It added automatic storage-first address selection for internal BI transfers. It kept the primary Pod IP for the BI download proxy. This enhancement adds an explicit family to the same selection. It does not change the automatic selection for the empty value.

## Goals

- Add the setting `data-plane-ip-family` with the values `ipv4`, `ipv6`, and the empty value. The empty value is the default.
- Keep the address selection of the current release for the empty value.
- With `ipv4` or `ipv6`, select only usable addresses of that family for new data-engine and BI transfer addresses. Fail the selection when there is no such address.
- Apply a changed value only when all volumes are detached. Apply it through the normal Pod lifecycle, not through a change in a running process.
- Show the family of each IM Pod in `InstanceManager.status.ipFamily`.
- Show a mismatch between the IM Pod and the setting in the `SettingSynced` condition of the Instance Manager.
- Keep the V1 frontend on the IM Pod network and the engine-replica traffic on the storage network.
- Keep the persisted formats of replicas and engine frontends.
- Keep the BI download proxy on the primary Pod IP.
- Let clients of both families reach a Share Manager selector Service on a dual-stack cluster.

## Non-goals

- A family field in an IM or SPDK gRPC create request, in the custom resource definition (CRD) of an instance, or in SPDK metadata.
- A gRPC method that changes the family of a running process.
- A new IM or SPDK gRPC capability version.
- Family metadata in replica xattrs, replica head metadata, or the persisted engine frontend record.
- A change of `endpoint-network-for-rwx-volume`, or a selection of the NFS client family from this setting.
- A change of BI CRs, UUIDs, or file maps.
- A fallback from an explicit family to the other family or to another network, for data-engine traffic and BI transfers.
- Manager lifecycles for V2 backing images, shards, or shard groups.
- Configuration of Kubernetes, kubelet, CNI, Multus, routes, or firewall rules.
- A change of the static Kubernetes Services of the Longhorn control plane, such as `longhorn-backend` and `longhorn-frontend`, or a Helm value for them.

## Terminology and Network Boundaries

### Abbreviations

- BI: Backing Image. A BI copy is one stored copy of a BI on one disk.
- BIDS: Backing Image Data Source.
- BIM: Backing Image Manager.
- CLI: command-line interface.
- CNI: Container Network Interface.
- CRD: custom resource definition.
- EC: erasure coding. An EC volume is a V2 volume with the `erasureCoding` data layout mode. Its data is on shards, and a shard group connects them.
- FQDN: fully qualified domain name.
- IM: Instance Manager.
- NFS: Network File System.
- NVMe-oF: NVMe over Fabrics. NVMe/TCP is its TCP transport.
- RWX: ReadWriteMany.
- SPDK: Storage Performance Development Kit.

### Setting family

The family that the value of `data-plane-ip-family` selects: `ipv4`, `ipv6`, or none for the empty value. The manager reads it when it creates a Pod, and when it compares a Pod argument with the setting.

### Pod family

The family of the `--ip-family` argument of an IM, BIM, or BIDS Pod. The manager writes this argument when it creates the Pod. For the empty value, the manager does not write the argument. The Pod family does not change while the Pod runs. After a setting change, the Pod family and the setting family can be different until the manager creates the Pod again. For an IM, the manager records the Pod family in `InstanceManager.status.ipFamily`, and the consumers of the IM read this field, not the setting.

### Primary Pod IP

The address in `pod.status.podIP`. In the container, the environment variable `POD_IP` holds the same address.

### Pod network address of a family

An address of the family on the Kubernetes Pod network:

- Manager: the first usable address of the family in `pod.status.podIPs`.
- Process: `POD_IP` in canonical form, if it has the family. If not, the first usable address of the family on the interface that holds `POD_IP`.

A usable address is a global unicast address.

### Storage network

The optional Multus network that the setting `storage-network` configures. Its interface in the Pod is `lhnet1`. The storage network carries engine-replica traffic and internal BI transfers. It does not carry V1 frontend traffic.

### Storage-first runtime selection

A Longhorn process uses this selection at run time, with `GetIPForPodByNetworkAndFamily` of `longhorn/go-common-libs`. Issue 13864 uses it with no family. It examines the network interfaces of the Pod:

1. If `lhnet1` has a usable address of the family, it returns the first one.
2. If `lhnet1` is absent, it returns the Pod network address of the family.
3. If `lhnet1` is present but Longhorn cannot read it, or it has no usable address of the family, it returns an error.

With no family, step 2 returns `POD_IP` in canonical form. The SPDK server, BIM, and BIDS use this selection.

### Manager status selection

The manager uses this selection when it writes a storage address into a status. It reads the Pod status and the CNI annotation, not the network interfaces.

- With no family, the manager keeps `GetIPFromPodByCNISetting` of the current release. It sorts the addresses of the storage network in the CNI annotation as strings, and it returns the first one. It returns the primary Pod IP if there is no storage network, or if it cannot read the annotation.
- With a family, the manager uses the first entry of the storage network in the CNI annotation that has addresses. It sorts the addresses of that entry as strings. It returns the first usable address of the family. It does not examine a later entry with the same network name.
- With a family and without a storage network, it returns the Pod network address of the family.
- With a family, the selection fails if the selected network has no usable address of the family. With a storage network, it also fails if the manager cannot read the CNI annotation.

### Control address

An address that the manager uses for management requests to a Longhorn Pod. The manager uses gRPC to `InstanceManager.status.ip` and `BackingImageManager.status.ip`, and HTTP to `BackingImageDataSource.status.ip`. The setting changes these addresses. It does not change the static Kubernetes Services of the control plane.

### BI download address

The address that the BIM function `PrepareDownload` returns for the manager HTTP proxy. `GetBackingImageDownloadAddress` builds it from the primary Pod IP. The setting does not change it.

### Applied setting and SettingSynced

The setting field `status.applied` keeps its meaning for Danger Zone settings. It is `true` when the setting controller synchronizes the setting without an error. It does not show that the IM Pods use the new family.

The `SettingSynced` condition of an Instance Manager is the combined result of the setting checks for the IM Pod, including the hugepage check. If the Pod argument is not equal to this setting, the condition is `False`, and its message names `data-plane-ip-family`. The IM of the local data engine always passes this check. The manager updates the condition only for a running Instance Manager with no running or starting instance. In other cases, the condition keeps its last value. The condition does not show that an address of the family is available.

The check for a running or starting instance counts only engines, engine frontends, and replicas. It does not count shards and shard groups. "Synchronization and Pod recreation" gives the risk for EC volumes.

## Proposal

### Runtime setting contract

`Setting/data-plane-ip-family` is a Danger Zone string setting:

- Default: the empty value.
- Choices: the empty value, `ipv4`, and `ipv6`, in lower case.
- The setting mutator removes leading and trailing spaces from the value of each setting before the validation. The Longhorn API already removes them. Thus a direct Setting CR request gets the same result, and the stored value is the value that the validator checks.
- The runtime setting validation rejects other values.
- The operator changes the setting through the Setting CR or the Longhorn API. The chart has the Helm value `defaultSettings.dataPlaneIPFamily`. It has no value by default, so the manager default applies.

### Detached-volume gate

The manager rejects a change of the effective value while a volume is not detached. Volumes of all data engines count, also volumes of the local data engine. Then the manager does not change the setting, the Pod arguments, or the Pods.

The gate is part of `DataStore.ValidateSetting`. Thus it applies when an operator or the manager creates or updates the setting. The gate compares the proposed value with the effective value in the manager cache. If the setting does not exist, the effective value is the default of the setting definition. An unchanged value always passes.

The manager also uses `ValidateSetting` for a customized value in the `longhorn-default-setting` ConfigMap. Thus a customized value cannot bypass the gate. If a customized value changes the effective family while a volume is not detached, the manager logs a warning and skips the value. A new setting then starts with the empty value. An existing setting keeps its value.

### Instance Manager Pods

The manager adds `--ip-family ipv4` or `--ip-family ipv6` to the daemon arguments of each new IM Pod of the V1 and V2 data engines. For the empty value, it adds no argument. The daemon parses the value at startup. It accepts an empty value, `ipv4`, and `ipv6` in any letter case. It stops with an error for other values.

The manager never adds `--ip-family` to the IM Pod of the local data engine (`--local-data-engine-enabled`). The family applies to the data plane, and local instances have no network data path. Its `status.ipFamily` stays empty, so its instances keep the address selection of the current release.

The daemon gives the family only to its SPDK server. Thus the argument has an effect in the process only for the V2 data engine. The listeners of the IM gRPC services do not change. For a V1 IM Pod, the manager uses the Pod family for the V1 engine argument and when it selects status addresses (see "V1 data engine" and "Address selection").

### Observed family

The manager writes the Pod family into `InstanceManager.status.ipFamily` when it synchronizes the status with the Pod. The field is a string: the value after the first `--ip-family` argument of the `instance-manager` container. The manager copies this value without a change. It is empty in these cases:

- The Pod has no `--ip-family` argument (the empty value, or the local data engine).
- The argument is the last argument, so it has no value.
- The Pod has no `instance-manager` container.
- The Pod does not exist.

The manager does not copy the setting into this field. The consumers of the field use the selection for no family when the field is empty. These are the consumers of the field:

- The Instance Manager controller, for the control address of the IM.
- The instance handler.
- The V1 engine create and live upgrade.
- The shard group controller, for shards and shard groups.
- The Backing Image controller, for the source IM address of a V2 backing image copy that it syncs from another V2 copy. The first V2 copy uses the BI download address of the BIM.

### Synchronization and Pod recreation

The manager compares the Pod argument with the setting in the same check as the other Danger Zone settings. The check compares the two strings. An absent argument is equal to the empty value. Any other difference is a mismatch, for example `IPv6` in the Pod and `ipv6` in the setting. On a mismatch, the `SettingSynced` condition of the Instance Manager is `False`, and its message names `data-plane-ip-family`. The IM of the local data engine is always synchronized for this setting.

The manager compares the values only when the Instance Manager is running and has no running or starting instance. The existing `handlePod` function then deletes the Pod and creates it again with the new argument. Its existing checks can stop the deletion. An example is the hugepage capacity check of a V2 Instance Manager.

The check for a running or starting instance counts only the engines, engine frontends, and replicas in the Instance Manager status. It does not count shards and shard groups. Thus the manager can delete an IM Pod that runs the shard or shard group processes of an EC volume, and these processes stop. This also applies to a detached EC volume. Its shard group process continues to run after the detach. Thus the detached-volume gate does not prevent the deletion.

Before you change the setting on a cluster with EC volumes, stop the workloads of the EC volumes. Then make sure that no Instance Manager has entries in `status.instanceShards` or `status.instanceShardGroups`. If entries stay, do not change the setting, because the change can stop these processes. If you cannot confirm that the Instance Manager status is current, do not change the setting.

This check decreases the risk, but it does not remove it. The shard group controller can start a process again after the check.

### Backing Image Manager and Backing Image Data Source Pods

The manager adds `--ip-family` to new BIM and BIDS Pods, as for IM Pods. The listen arguments do not change: `--listen` and `--sync-listen` stay `:<port>`, as in the current release. On Linux with dual-stack socket support, a wildcard TCP listener can accept connections of both families.

The BIM controller watches the setting. If the argument of a BIM Pod is not equal to the setting family, the controller sets the BIM state to `error`. The existing restart path then deletes the Pod and creates it again. The new BIM Pod reuses the completed BI copies and their UUIDs. If the Pod deletion fails, the controller returns the error and does not write the new state.

For a running BIM, the controller selects `status.storageIP` and `status.ip` with the setting family, which is the Pod family after the check above. If a selection fails, the controller also sets the BIM state to `error`. The sender selection reads the cached BIM state. It does not use a BIM when the cached state is `error`. Until the cache shows the new state, the manager can still select the BIM as a sender. The sender selection does not examine the family itself.

A BIDS Pod takes the setting family when the manager creates it. A setting change does not delete or restart a running BIDS Pod, and the BIDS controller does not watch the setting. Longhorn does not create an upload, clone, or restore BIDS Pod again. If Longhorn restarts such a Pod for the family, the backing image fails. The detached-volume gate does not stop these transfers.

For a running BIDS Pod, the controller selects `status.storageIP` and `status.ip` with the family of the Pod argument, not with the setting. If a selection fails, the controller stops the monitor of the BIDS and clears the two addresses. A failed BIDS does not need the addresses, so the controller still cleans it up and deletes its Pod.

### V1 data engine

The V1 data engine gets the family from the manager, not from the IM daemon.

For an explicit family, the manager adds `--ip-family ipv4` or `--ip-family ipv6` to the engine command on create and on live upgrade. For the empty value, it adds no argument, and the version gate below does not apply. The existing engine image checks still apply. With an explicit family, the engine image must report CLI API version 13 or later. Otherwise, the manager stops before the IM create or replace request.

The error names the setting, the family, the image, its CLI API version, and the necessary version. It also gives two remedies: upgrade the engine image, or detach all volumes and clear the setting. The error text is: `data-plane-ip-family=<family> requires engine CLI API version 13 or later, but engine image <image> reports CLI API version <version>; upgrade the engine image, or detach all volumes and clear data-plane-ip-family`.

The manager reads the family for this argument from `status.ipFamily` of the Instance Manager that runs the engine, not from the setting. Thus the engine and its IM Pod always use the same family, also after a setting change before the manager recreates the IM Pod (see "Risks and Limitations").

The V1 engine uses the family only to select a `tgt-blockdev` iSCSI portal (see "V1 frontend" and "Existing sessions"). Other frontends ignore it. The replica command gets no new argument. The V1 engine and replica processes keep the `PortArgs` of the manager, `--listen,:`, which is a wildcard listener.

The manager selects the storage addresses of V1 engines and replicas with the Pod family of their Instance Manager (see "Address selection").

### V2 data engine

The V2 data engine gets the family from the IM daemon argument. The SPDK server keeps the family for the life of the process. The IM and SPDK create requests have no family field.

The server gives its family to each engine, replica, shard, and shard group that it creates or recovers, and to each backup. These objects select their own address with the storage-first runtime selection and the server family. In the current release, they use the same selection with no family. Thus the empty value does not change the V2 address selection, and an explicit family makes it strict.

SPDK backing image objects do not get the family. They always use the selection with no family, because V2 backing images are deprecated (longhorn/longhorn#12237).

The SPDK server formats the NVMe-oF endpoint with `net.JoinHostPort`. Thus an IPv6 endpoint has the form `nvmf://[<address>]:<port>/<nqn>`. In the current release, the IPv6 address had no brackets.

### V2 engine frontend

An engine frontend has no family field. The manager gives it the target address of the backend engine (`TargetAddress`). If the manager has no complete target host and port, it sends an empty target address. An example is a disabled frontend, which has no NVMe-oF listener.

`EngineFrontendCreate` uses the server family at the request boundary:

- If the request has a target address and the server family is explicit, the server compares the two families. On a mismatch, it returns `InvalidArgument`.
- If the request has no target address, the server builds a local address with the storage-first runtime selection and the server family. If the selection fails, it returns `Internal`. In the current release, it returned `InvalidArgument` for this case.

For a replica add, the server builds its local callback address with the same selection. `EngineFrontendSwitchOver` checks the format of its target address, but not its family.

On recovery, the server reads the persisted target address and path addresses. If the server family is explicit, it examines each nonempty address. If an address has another family or the server cannot parse it, the server logs a warning and continues the recovery. It does not add a new rejection or a new cleanup. The normal recovery errors do not change. The persisted record has no family field.

### Backup and restore

The server gives its family to `NewBackup`. The backup selects its own address with this family. It does not read the family from the replica. The server method `ReplicaBackupCreate` requires a replica. `NewBackup` also accepts no replica, so only a unit test of the constructor can examine that case.

A restore uses the address of its replica. The replica has the server family.

### V1 frontend

Both V1 frontends stay on the IM Pod network. Neither frontend uses `lhnet1` or `status.storageIP`.

- `tgt-blockdev`: the engine selects the portal of a new iSCSI login. For the empty value, the portal is the primary Pod IP in canonical form. For an explicit family, it is the Pod network address of the family, from `GetClusterNetworkIPByFamily`. If there is no such address, the login fails. Without `POD_IP`, only the empty value uses the host address discovery of the current release.
- `tgt-iscsi`: the advertised endpoint uses `engine.status.ip`, as in the current release. This is the control address of the Instance Manager, which the manager selects with the Pod family (see "Address selection"). Thus, for an explicit family, the endpoint has the Pod network address of the family. If the IM Pod has no such address, the endpoint has the primary Pod IP, as the control address does. This is an exception to the strict selection.

The `tgt-blockdev` initiator runs in the host network namespace. The host initiator cannot reach a Multus storage network that is local to the Pod. The V2 NVMe/TCP initiator runs in the IM Pod network namespace, and it keeps its storage network endpoint.

### Address selection

| Address | Selector and family | Empty value | Explicit family |
| --- | --- | --- | --- |
| `InstanceManager.status.ip` | Manager, `status.ipFamily` of the IM | Primary Pod IP | Pod network address of the family. If none, the primary Pod IP. |
| Instance `status.storageIP` (engine, replica, engine frontend) | Manager, `status.ipFamily` of the IM | Manager status selection with no family | Strict manager status selection |
| Shard and shard group storage address | Manager, `status.ipFamily` of the IM | Manager status selection with no family | Strict manager status selection |
| `status.storageIP` and `status.ip` of a BIM | Manager, setting family (equal to the Pod family) | Manager status selection with no family; primary Pod IP | Strict manager status selection; Pod network address of the family |
| `status.storageIP` and `status.ip` of a BIDS | Manager, Pod family | Manager status selection with no family; primary Pod IP | Strict manager status selection; Pod network address of the family |
| V2 engine, replica, shard, shard group, backup | SPDK server family | Storage-first runtime selection with no family | Strict storage-first runtime selection |
| V2 engine frontend local fallback and callback address | SPDK server family | Storage-first runtime selection with no family | Strict storage-first runtime selection |
| BIM `Sync` receiver, BIDS volume export receiver | BIM or BIDS process family | Storage-first runtime selection with no family | Strict storage-first runtime selection |
| BIM `Send` target | Request | `req.ToAddress` from the receiving BIM | `req.ToAddress` from the receiving BIM |
| V1 `tgt-blockdev` portal of a new login | Engine argument | Primary Pod IP | Pod network address of the family |
| V1 `tgt-iscsi` endpoint | Manager, `engine.status.ip` | Primary Pod IP | Same as `InstanceManager.status.ip` |
| BI download address | BIM process | Primary Pod IP | Primary Pod IP |
| BIDS upload proxy address | Manager | Primary Pod IP | Primary Pod IP |
| Source IM address of a V2 backing image copy that the manager syncs from another V2 copy | Manager, `status.ipFamily` of the source IM | Manager status selection with no family | Strict manager status selection |

For an explicit family, each selector that gets the family skips the candidates that are not usable addresses of the family. If no candidate is left, the selection fails. Such a selector does not use an address of the other family. Each selector examines one network:

- The manager status selection examines the configured storage network. If that network is missing in the CNI annotation, the selection fails.
- The storage-first runtime selection does not read the `storage-network` setting. It examines `lhnet1` if the interface is present, and the Pod network if it is absent.

The exceptions to the strict selection are:

- The control address of an Instance Manager, and thus the V1 `tgt-iscsi` endpoint. The manager uses the primary Pod IP so that it can still reach the IM. It logs a warning when the IM becomes running or when its recorded address changes.
- The portal of an existing V1 session (see "Existing sessions").
- The persisted addresses of a recovered engine frontend (see "V2 engine frontend").
- The BI download address and the BIDS upload proxy address. They do not use the family. They are always the primary Pod IP.

The error "present but unusable `lhnet1`" comes only from the storage-first runtime selection. The manager status selection reads the CNI annotation and not the interface.

The V1 iSCSI endpoint and the SPDK endpoints join a host and a port with `net.JoinHostPort`. Thus an IPv6 address has brackets. In the manager, the target and shard addresses of the V2 data engine already put an IPv6 host in brackets (`util.BuildTargetAddress` and `GetURL` of the Instance Manager utilities, longhorn/longhorn-manager upstream). This enhancement does not change them. A wildcard listener is not IPv4-only: Go `net.Listen("tcp", ...)` can accept both families on Linux.

### Share Manager Services

This is a new policy. The current release does not set an IP family policy on Share Manager Services.

The manager sets `ipFamilyPolicy: PreferDualStack` when it creates a Share Manager Service. It updates an existing Service with another policy when it synchronizes the Service of a running Share Manager. The update keeps the Service UID and the primary ClusterIP. The policy applies to all Share Manager Services, also on a single-stack cluster. There, Kubernetes assigns one family, so the Service does not change in practice.

The reason is reachability on a dual-stack cluster. A selector Service with one family has no ClusterIP of the other family. With `PreferDualStack`, it gets a ClusterIP of each family, and an NFS client of either family can reach it. The manager still publishes the primary ClusterIP as the endpoint. Thus the published endpoint does not change.

The endpoint network of an RWX volume is `Volume.spec.endpointNetwork` if it is set. Otherwise, it is the setting `endpoint-network-for-rwx-volume`. With an endpoint network, the Service is headless (`clusterIP: None`), and the policy gives no ClusterIP. As in the current release, the manager publishes the FQDN. The Endpoints controller reads the network from the Pod annotation, and it selects the address with `GetPodIPOnNetwork`. This enhancement does not change that selection.

The policy applies only to Share Manager Services. `DataStore.CreateService` does not set a policy. Thus the system rollout controller does not set it when it restores a Service from a system backup.

## Compatibility and Upgrade Strategy

### Default compatibility

The setting default is the empty value. With the empty value, the manager writes no new Pod argument and no new engine argument. The address selectors are the selectors of the current release. These changes apply also with the empty value:

- The Share Manager Services get `PreferDualStack`.
- The setting mutator removes leading and trailing spaces from the value of each setting, not only of this setting.
- An IPv6 NVMe-oF endpoint has brackets.
- `EngineFrontendCreate` returns `Internal` when it cannot select a local address for an empty target.
- BIM `Sync` resolves the receiver address before it starts the receiver. If the selection fails, `Sync` fails before the receiver examines the disk for a usable BI copy. The manager `Fetch` path for a BI copy does not change.

The detached-volume gate also applies when the manager creates the setting. On an upgrade, the `longhorn-default-setting` ConfigMap can hold a customized `ipv4` or `ipv6` value. If this value changes the effective family while a volume is not detached, the manager logs a warning and skips the value. A new setting then starts with the empty value. An existing setting keeps its value. To apply the value, follow the steps in "Safe rollout".

### V1 engine image compatibility

An explicit family for V1 volumes requires an engine image with CLI API version 13 or later. The manager rejects an older image on create and on live upgrade. It does not silently omit the argument. With the empty value, the engine arguments do not change, so an older image works. This is a gate of the engine CLI, not of an IM or SPDK gRPC capability.

Admission does not apply this gate. The existing engine image checks of admission still apply.

### Existing sessions

An existing V1 session keeps its portal through reload, live upgrade, and rescan, if the engine can read the portal of the session. If the lookup fails or gives no address, the engine selects a new portal with its family. It logs a warning only when the lookup fails. After you detach and attach the volume, the engine selects a new portal.

### Safe rollout

On a cluster with EC volumes, step 3 does not stop the shard group processes. Before step 4, check the Instance Manager status as "Synchronization and Pod recreation" describes.

1. Upgrade Longhorn and the engine images. Keep the setting empty.
2. Stop the workloads that use Longhorn volumes. Suspend the recurring jobs and the other operations that can attach a detached volume. Wait until the active operations finish.
3. Detach all volumes.
4. Set the setting to `ipv4` or `ipv6`.
5. Wait until each running V1 and V2 Instance Manager has the new `status.ipFamily`. Then wait until its `SettingSynced` condition is `True`. An Instance Manager of the local data engine keeps an empty `status.ipFamily`.
6. Wait until each BIM Pod has the new `--ip-family` argument. Then wait until the state of each BIM is `running`.
7. Start the workloads again. Resume the suspended jobs and operations.

A running IM, BIM, or BIDS Pod does not get a new family through an API request. The family changes only when the manager creates the Pod again.

## Failure Modes

| Failure | Behavior |
| --- | --- |
| Value that is not valid | The runtime validation rejects it. The manager does not apply it. |
| Setting change while a volume is not detached | Admission rejects it. The setting, Pod arguments, and Pods do not change. |
| Customized ConfigMap value that changes the effective family while a volume is not detached | The manager logs a warning and does not apply the value. A new setting starts with the empty value. An existing setting keeps its value. |
| IM Pod argument not equal to the setting | For a running V1 or V2 IM with no running or starting instance, `SettingSynced` is `False`. Then `handlePod` recreates the Pod, unless one of its existing checks stops the deletion. If the IM is not running, or if it has a running or starting instance, the condition keeps its last value. The IM of the local data engine always passes the family check. See "Synchronization and Pod recreation" for the risk for EC volumes. |
| BIM Pod argument not equal to the setting | The controller sets the BIM state to `error` and starts the restart path. If the Pod deletion fails, the controller returns the error and does not write the state. |
| Running BIDS Pod after a setting change | No change. The Pod keeps its family until it finishes. |
| No IM Pod address of the explicit family | `InstanceManager.status.ip` is the primary Pod IP. The manager logs a warning when the IM becomes running or its address changes. The V1 `tgt-iscsi` endpoint then also has the primary Pod IP of the IM. |
| No storage address of the explicit family for an engine, replica, or engine frontend (manager) | The manager logs a warning and does not change the stored addresses. A new engine does not start. A replica that is not yet running does not become running: its status update fails the existing replica check, and the controller tries again. The engine does not use the replica until the manager resolves its storage address. |
| No storage address of the explicit family for a shard or shard group (manager) | The manager clears the storage address of the shard. A shard group refresh can clear its address and keeps its process identity. |
| No storage address of the explicit family for the SPDK connection of a shard group (manager) | The controller logs a warning and skips the operations that need the SPDK connection in this reconciliation. A later reconciliation tries again. |
| No storage address of the explicit family for the source IM of a V2 backing image copy (manager) | The controller returns the error, and the reconciliation tries again. |
| No address of the explicit family for a running BIM | The controller sets the BIM state to `error` and starts the restart path. Until the cache shows the `error` state, the manager can still select the BIM as a sender. |
| No address of the explicit family for a running BIDS | The manager stops the monitor, clears the BIDS addresses, and tries again. For a failed BIDS, the manager cleans it up and deletes its Pod without the addresses. |
| No address of the explicit family in an SPDK object, BIM, or BIDS process | The operation fails. There is no fallback to the other family or to another network. |
| `lhnet1` present but not usable, at run time | The storage-first runtime selection fails. It does not use `POD_IP`. |
| `lhnet1` absent and `POD_IP` not valid, at run time | The storage-first runtime selection fails. |
| V1 `tgt-blockdev` with no Pod network address of the family | The iSCSI login fails, also when the storage network has an address of the family. |
| Explicit family with an engine image older than CLI API version 13 | The manager rejects the engine create or live upgrade before the IM create or replace request. |
| `EngineFrontendCreate` with a target of another family | The server returns `InvalidArgument`. |
| `EngineFrontendCreate` without a target, and no local address | The server returns `Internal`. |
| Persisted engine frontend address of another family, or an address that the server cannot parse | The server logs a warning and continues the recovery. This applies only to a nonempty address and an explicit server family. |
| Recovered replica | It gets the server family. Longhorn adds no family xattr or head metadata. |
| `PrepareDownload` | The BI download address is the primary Pod IP. |
| Existing Share Manager Service | The manager updates it to `PreferDualStack`. The UID and the primary ClusterIP do not change. |

## API Changes

The public changes are:

- The setting `data-plane-ip-family`.
- The field `InstanceManager.status.ipFamily`, a string with no enum. For a Pod that Longhorn creates, the value is `""`, `ipv4`, or `ipv6`. The manager copies the Pod argument without a validation or a change. See "Observed family" for the cases in which the field is empty.

This enhancement adds no family field to the Engine, EngineFrontend, Replica, or Backup CRDs, and no field to the IM or SPDK gRPC messages.

These process arguments are new:

- IM daemon: `--ip-family` (empty, `ipv4`, or `ipv6`).
- V1 engine controller: `--ip-family` (empty, `ipv4`, or `ipv6`). Engine CLI API version 13 added this argument.
- BIM daemon and BIDS: `--ip-family` (empty, `ipv4`, or `ipv6`).

The status addresses keep their roles. `status.ip` is a control address, and `status.storageIP` is a data address. With an explicit family, `status.ip` can be different from the primary Pod IP.

## Implementation

### longhorn/longhorn-manager

- Register the setting in `types/setting.go`.
- Check the volume detachment in `DataStore.ValidateSetting`.
- Remove leading and trailing spaces from each setting value in the setting mutator.
- Add the family arguments to new V1 and V2 IM Pods, and to new BIM and BIDS Pods. Add no argument to the IM Pod of the local data engine.
- Write `InstanceManager.status.ipFamily` from the Pod arguments.
- Compare the IM Pod argument with the setting in the Danger Zone check.
- Report a mismatch in `SettingSynced`. The IM of the local data engine always passes the family check.
- If the BIM Pod argument is not equal to the setting, set the BIM state to `error`. Do the same if the manager cannot select the BIM addresses.
- Select the control and storage addresses with the Pod family, as the "Address selection" table shows.
- Add `--ip-family` to V1 engine create and live upgrade. Use the family of the IM. Require CLI API version 13 or later for an explicit family.
- Keep the V1 `PortArgs`.
- Set `PreferDualStack` on Share Manager Services.

### longhorn/longhorn-instance-manager

- Parse `--ip-family` at daemon startup.
- Give the family to the SPDK server.
- Keep the listeners and the V1 process port allocation.

### longhorn/longhorn-spdk-engine

- Keep the family in the server.
- Give the family to the constructors of engines, replicas, shards, shard groups, and backups.
- In `EngineFrontendCreate`, examine the target address against the server family. Use the server family for the local fallback and callback addresses.
- Log a warning for a persisted engine frontend address of another family.
- Format the NVMe-oF endpoint with `net.JoinHostPort`.
- Keep SPDK backing images on the selection with no family.

### longhorn/longhorn-engine and longhorn/go-iscsi-helper

- Add the controller argument `--ip-family` in CLI API version 13.
- Use the family to select a new `tgt-blockdev` iSCSI portal. Keep the portal of an existing session.

### longhorn/backing-image-manager

- Add `--ip-family` to the daemon and data source commands.
- Use the family for the `Sync` receiver address and the volume export receiver address. Resolve the `Sync` receiver address before the receiver starts.
- Keep `GetBackingImageDownloadAddress` on the primary Pod IP.

### longhorn/go-common-libs

- Add `GetClusterNetworkIPByFamily`, which selects the Pod network address of a family. It never returns a storage network address.

### longhorn/longhorn (this repository)

- Add `status.ipFamily` to the generated InstanceManager CRD in the chart and in the manifests.
- Add the Helm value `defaultSettings.dataPlaneIPFamily` with no value.
- Add its `longhorn-default-setting` entry, its Rancher question, and its row in the chart README, as for the other settings.
- Do not change the static Service templates.

## Test Plan

Run the tests on a disposable cluster. A test must examine an observable contract, not only a flag.

### Setting and lifecycle

1. Set a value that is not valid, such as `IPv6`. Make sure that the validation rejects it.
2. Set `ipv4` with a leading and a trailing space. Make sure that the stored value is `ipv4`.
3. Attach a volume. Then change the setting. Make sure that admission rejects the change. Make sure that the Pod UIDs and arguments do not change. Repeat with only an attached volume of the local data engine.
4. Keep a volume attached during each upgrade. Before each upgrade, set `ipv6` in the `longhorn-default-setting` ConfigMap. Upgrade from a release without `data-plane-ip-family`. Make sure that the new setting has the empty value. Repeat the upgrade from a release with `data-plane-ip-family` set to `ipv4`. Make sure that the setting keeps `ipv4`.
5. Detach all volumes. Make sure that each V1 and V2 IM is running and idle, with an empty family. Set `ipv4`. Make sure that the `SettingSynced` condition of these IMs is `False` with the setting name. Make sure that it is `True` after the Pod recreation.
6. Make sure that `status.ipFamily` of these IMs is `ipv4`. Change the setting back to the empty value. Make sure that the field is `""` after the Pod recreation. A setting change alone must not change the field.
7. Enable the local data engine. On a node with an LVM disk, wait until the local IM is running. Set `ipv4`. Make sure that its Pod has no `--ip-family` argument. Make sure that its `status.ipFamily` is `""`. Make sure that the family does not cause a `SettingSynced` mismatch.
8. Make sure that the manager recreates each BIM Pod with the new argument. Make sure that the new Pod reuses its BI copies.
9. Start a BIDS transfer. Then change the setting. Make sure that the manager does not delete the BIDS Pod. Make sure that the BIDS addresses keep the family of the Pod. Make sure that a new BIDS Pod has the new argument.

### V1 data engine

1. For the empty value, `ipv4`, and `ipv6`, attach a V1 volume with `tgt-blockdev`. Make sure that the iSCSI session portal is the expected Pod address.
2. Repeat with `tgt-iscsi`. Make sure that `engine.status.endpoint` has the expected Pod address, with brackets for IPv6.
3. Use an engine image with CLI API version 12. With the empty value, create an engine. Live upgrade a running engine from a CLI API version 13 image of another commit to this image. Make sure that both pass.
4. With the empty value and CLI API version 13, create an engine. Then live upgrade it. Make sure that the engine command has no `--ip-family`.
5. Set an explicit family. Create an engine with the CLI API version 12 image. Make sure that the manager does not create the engine, and that it reports the stated error.
6. Set an explicit family. Live upgrade a running engine with CLI API version 13 to the CLI API version 12 image. Make sure that the upgrade fails with the stated error.
7. With CLI API version 13 and an explicit family, create an engine. Then live upgrade it to a CLI API version 13 image of another commit. Make sure that the engine command has the expected `--ip-family`.
8. Give the IM Pod network only IPv4 and the storage network IPv6. Set `ipv6`. Make sure that the `tgt-blockdev` login fails. Make sure that the `tgt-iscsi` endpoint has the primary Pod IP. Make sure that the manager logs a warning for the IM address.
9. Detach all volumes. Set `ipv4`. Wait for the IM Pod recreation. Change the setting to `ipv6`. Then attach a V1 volume before the manager recreates its IM Pod. Make sure that the engine command has `--ip-family ipv4`, the family of `status.ipFamily` of the IM.
10. Live upgrade an attached V1 volume. Make sure that the session portal does not change.
11. Make sure that the V1 engine and replica processes still listen on the wildcard address with `PortArgs`.
12. Make sure that the engine uses `status.storageIP` of the replicas.

### V2 data engine

1. For the empty value, attach a V2 volume. Make sure that the engine and replica addresses are the addresses of the selection of the current release. Repeat with `ipv4` and `ipv6`. Make sure that the addresses have the family on the storage network.
2. With `ipv6` and the `nvmf` frontend, make sure that the endpoint has the form `nvmf://[<address>]:<port>/<nqn>`. Connect an external initiator to this endpoint.
3. With `ipv6` and the `blockdev` frontend, make sure that the frontend connects to the manager-supplied target address.
4. Send `EngineFrontendCreate` with a target of the other family. Make sure that the server returns `InvalidArgument`.
5. Disable the frontend. Make sure that the frontend uses a local address of the server family for its gRPC commands. Repeat with `lhnet1` present and no usable address of the server family on it. Send `EngineFrontendCreate` with an empty target address. Make sure that it returns `Internal`.
6. Set a family that the storage network does not have. Make sure that the volume does not attach, and that no component uses an address of the other family.
7. Restart an IM Pod with a persisted engine frontend of another family. Make sure that the server logs a warning and continues the recovery. Make sure that the persisted record has no new field.
8. Restart a replica. Make sure that its new address has the server family.
9. Make sure that the replica xattrs and head metadata have no family.
10. Create a backup and a restore with an explicit family. Make sure that the backup address has the server family.

### Backing images

1. For the empty value, run a BI sync between two BIM Pods with a dual-stack `lhnet1`. Make sure that the receiver address is on `lhnet1`.
2. For an explicit family, make sure that the sync uses an address of that family.
3. Make `lhnet1` present but not usable. Make sure that `Sync` fails and does not use `POD_IP`.
4. Run `PrepareDownload`. Make sure that the manager proxy downloads the BI through the primary Pod IP for each setting value.
5. Attach a V1 volume with a BI. Make sure that the data in the BI is correct.

### Services

1. On a dual-stack cluster, leave `endpoint-network-for-rwx-volume` empty. Create an RWX volume with an empty `spec.endpointNetwork`. Mount the volume in a workload. Make sure that its Service has `PreferDualStack` and two ClusterIPs.
2. Upgrade while an RWX workload runs. Make sure that the Service gets `PreferDualStack` and keeps its UID and primary ClusterIP.
3. With `endpoint-network-for-rwx-volume`, make sure that the Service is headless and has `PreferDualStack`. Make sure that the endpoint is the FQDN and that the Endpoints address is on the configured network.
4. Create a non-migratable RWX volume with `spec.endpointNetwork` set to a network that is not the network of `endpoint-network-for-rwx-volume`. Mount the volume. Make sure that the Endpoints address is on the network of the volume.
5. On a single-stack cluster, make sure that the RWX volume works.
6. Make sure that the static Services `longhorn-backend` and `longhorn-frontend` do not change.

### Data integrity

1. Before and after each setting change, write data to V1 and V2 volumes. Make sure that the data is correct after each attach.
2. Use dual-stack nodes with a different order of Pod IPs. Make sure that the empty value keeps the selection of the current release. Make sure that an explicit family selects the same family on each node.

## Risks and Limitations

- A family change requires detached volumes and a Pod restart. This can delay the rollout.
- A correct family does not prove that an address is reachable. Routes, CNI, and kube-proxy stay requirements of the environment.
- The detached-volume gate does not stop an attach after the setting change. A workload can attach a volume before the manager recreates all its IM Pods. The manager does not recreate a Pod while an engine, engine frontend, or replica on it is running or starting.
- The V1 engine argument uses the family of the IM Pod of the engine. The `tgt-iscsi` endpoint uses `engine.status.ip`, which can be the primary Pod IP of the other family. Each replica address uses the family of the IM Pod of the replica. During the rollout, one volume can thus use IM Pods with different families. To prevent this, follow the steps in "Safe rollout".
- `PreferDualStack` gives two ClusterIPs only to a selector Service on a dual-stack cluster.
- The manager status selection examines only the first CNI entry of the storage network that has addresses. In that entry, it uses the first usable address of the family in string order. The operator cannot select another address of the same family.
- An IM Pod with an argument that is not a lower-case family, such as `IPv6`, has this value in `status.ipFamily`. The manager selects no address of such a family: the control address is the primary Pod IP, and the strict storage address selection fails. "Failure Modes" shows how each caller handles it. The `SettingSynced` check shows a mismatch, so the manager recreates an idle IM Pod with the correct argument. Longhorn writes only lower-case values.
- Manager lifecycles for V2 backing images, shards, and shard groups stay out of scope.

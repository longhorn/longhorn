# API Attachment Lifecycle and Recovery

## Summary

A Longhorn API attachment persists until it is explicitly detached. This is useful for intentional manual attachments, but it leaves cleanup to the caller when an attachment is only needed temporarily. If that caller disappears before detaching, its saved attachment ticket can prevent a later incompatible CSI attachment, even when the volume is healthy.

This proposal asks for agreement on the recovery contract for temporary API attachments. The suggested direction is an opt-in temporary lifecycle, preserving existing persistent attachments. Snapshot revert is one possible consumer, not the boundary of the problem. Diagnostics and a controller-owned revert operation are compared as alternatives with different coverage. Renewable sessions are not assumed to be the accepted implementation.

Automatic cleanup requires proof that protected work has completed or stopped safely. Expiry alone is insufficient. This discussion proposal does not implement new behavior; the operation-safety mechanism, API representation, and initial supported callers remain open decisions.

### Related Issues

- [Issue #13633](https://github.com/longhorn/longhorn/issues/13633)
- [Existing VolumeAttachment design](./20221024-longhorn-volumeattachment.md)
- [Existing RWX fast-failover lease design](./20240325-nfs-server-ha.md)

## Motivation

An attachment ticket is a saved request to keep a volume connected to a node with specified parameters. In the inspected manager code, `VolumeManager.Attach` creates a ticket, defaulting its type to `longhorn-api` when no attacher type is supplied. `VolumeManager.Detach` removes the identified ticket. The attachment controller continues reconciling saved attachment intent after manager restart.

The reported snapshot-revert procedure creates an API attachment with `disableFrontend: true`, performs the revert, and detaches. If detach never happens, a subsequent CSI ticket requesting `disableFrontend: false` can remain unsatisfied with `AttachedWithIncompatibleParameters`. An API ticket can also conflict with a request for another node. A remaining compatible API ticket does not necessarily block a pod, but it can keep the volume attached after the pod stops.

```mermaid
sequenceDiagram
    participant Caller as API caller
    participant API as Longhorn API
    participant VA as Saved attachment tickets
    participant Controller as Attachment controller
    participant CSI as CSI driver

    Caller->>API: Attach for temporary work
    API->>VA: Save persistent API ticket
    Note over Caller,API: Caller disappears before sending detach
    CSI->>API: Request attachment for a pod
    API->>VA: Save CSI ticket
    Controller->>VA: Read both requests
    Note over Controller,VA: Existing API intent remains authoritative
    Controller->>VA: Record CSI ticket unsatisfied if requests conflict
    Note over CSI: Pod waits for its volume
```

The issue reporter describes a [real-cluster incident](https://github.com/longhorn/longhorn/issues/13633#issuecomment-5142047251), and a Longhorn contributor [confirmed the failure mechanism](https://github.com/longhorn/longhorn/issues/13633#issuecomment-5164088134). These accounts do not establish production frequency. The code also does not promise that a persistent manual attachment expires when its caller disappears. The design question is how explicitly temporary workflows should recover, rather than whether every remaining ticket is an orphan.

### Investigation results

| Scenario | Observation | Validation |
| --- | --- | --- |
| API disables frontend; CSI requests enabled frontend on the same node | CSI attachment is blocked by incompatible parameters | Live single-node lab and controller test |
| API enables frontend; CSI requests enabled frontend on the same node | Both tickets are satisfied and the pod starts | Live lab and controller test |
| Pod stops after the compatible case | CSI ticket disappears; API ticket keeps the volume attached | Live lab |
| API remains on one node; CSI requests another | CSI ticket remains unsatisfied with either frontend setting | Controller test only |
| Manager restarts with the conflicting API ticket present | The blocking ticket survives | Earlier live reproduction |
| Matching API detach removes the conflicting ticket | Application attachment recovers | Live lab |

The compatibility lab used one k3s node (`v1.35.0+k3s1`), V1 data engine, and one replica. Its manager image was `docker.io/library/longhorn-manager:repro-150fb88`; the observed image ID was `sha256:6d7a12c615bf2317d40df791df9477ef8b31e3629c09b752fe70ba41f072fec2`. The volume referenced engine image `docker.io/longhornio/longhorn-engine:master-head`. Controller tests were compiled from manager revision `150fb88a83c20b342e93c148477ad9518313776e`. A probe file's checksum matched before and after recovery. The disposable compatibility volume and namespace were removed afterward.

These tests did not execute a snapshot revert, move a workload between actual nodes, or validate a proposed cleanup implementation. They do not claim named-release or V2 coverage. For independent reproduction, the compatible and incompatible same-node checks are:

1. Provision a disposable RWO PVC, start a pod, write a probe file, and record its checksum.
2. Stop the pod and wait for its CSI attachment to be released and the volume to detach.
3. Call the API attach action for that node with `disableFrontend: false`, leaving the matching detach unsent.
4. Restart the pod; verify both attachment tickets are satisfied and the probe is unchanged.
5. Stop the pod again; verify its CSI ticket disappears while the API ticket keeps the volume attached. Explicitly detach the API ticket.
6. Repeat with `disableFrontend: true`; verify the CSI ticket reports incompatible parameters. Remove only the API ticket, verify recovery and the probe, then remove the disposable resources.

### Other workflows and limits

The same manual API path is used by UI attach and bulk attach. It can also be used for temporary inspection, [filesystem repair](https://longhorn.io/kb/troubleshooting-volume-filesystem-corruption/), and [manual data copying during recovery](https://longhorn.io/kb/troubleshooting-unexpected-expansion-leads-to-degradation-or-attach-failure/). Those are exposure paths if final detach is omitted, not separately reproduced incidents from this investigation. Filesystem repair and copying need the block device exposed; they do not use frontend-disabled attachment in the same way as revert.

Work performed in a node's shell may be invisible to Longhorn. An expired client heartbeat or an idle engine API does not prove that a filesystem repair, mounted filesystem, or copy process has stopped. Such workflows cannot inherit automatic cleanup without an explicit safety contract. Built-in snapshot, backup, restore, and expansion controllers use distinct ticket types and have cleanup paths; this issue does not establish a defect in each of them.

### Goals

- Agree on the intended recovery guarantee for temporary API attachments.
- If automatic recovery is required, support it through a shared lifecycle rather than a snapshot-specific ticket timeout.
- Release expired, idle temporary intent without requiring the original client, while preserving protection for running or uncertain work.
- Survive manager restart and ownership transfer without losing session or operation identity.
- Preserve intentional persistent attachments, compatible access, and unrelated ticket types.
- Give operators actionable information about attachment conflicts and blocked cleanup.

### Non-goals

- Infer abandonment or delete legacy API tickets based only on age.
- Change global attachment priorities or always let CSI override manual attachment.
- Promise safe automatic cleanup of arbitrary mounted volumes or untracked host processes.
- Change every API, replace CSI semantics, or add a general job framework.
- Treat a snapshot-only improvement as a complete generic lifecycle solution.

## Proposal

First agree on the required outcome and scope. The alternatives below separate operator diagnosis, recovery of one operation, and recovery for multiple participating API clients.

| Approach | Benefit | Coverage and cost |
| --- | --- | --- |
| Improve conflict diagnosis and recovery guidance | Helps an operator identify and resolve the blocking attachment | No automatic cleanup; first verify the visibility gap because the inspected controller already has an incompatible-parameters warning |
| Improve client cleanup and retries | Handles ordinary error returns and transient detach failures | Cannot guarantee cleanup when the caller dies |
| Controller-owned snapshot revert | Persist and reconcile attach, revert, and cleanup independently of the external client | Covers that operation; still requires safe in-flight recovery and leaves generic manual API attachments persistent |
| Opt-in temporary attachment lifecycle | Reusable recovery contract for participating callers and protected operations | Requires session/API semantics, operation coordination, compatibility handling, and client adoption |

For the generic problem, the suggested direction is the last option **if maintainers require automatic recovery across participating API workflows**. Start with operations for which Longhorn can establish safe completion. A snapshot-revert integration can demonstrate that lifecycle end to end, but generic session behavior must also be tested without invoking snapshots. If maintainers prefer a narrower outcome, explicitly scope delivery to diagnosis or an operation-owned workflow and record the remaining generic limitation.

### User Stories

#### Story 1 — temporary automation disappears before cleanup

Before: automation attaches through the API, finishes its work, and exits before detach. A remaining incompatible attachment requires operator investigation.

After a temporary lifecycle is implemented: the caller explicitly acquires a temporary session, renews it while needed, and releases it normally. If it disappears between protected operations, the controller closes the expired session after safety checks and removes only its attachment intent. CSI can proceed when otherwise eligible.

#### Story 2 — maintenance is still running when contact is lost

Before: a persistent ticket protects attachment but has no durable relationship to the caller's remaining cleanup responsibility.

After: expiry prevents new session work but does not interrupt an operation just because the caller stopped renewing. Longhorn retains protection until work is known to have completed or stopped safely. Unknown operation state is reported as blocked cleanup, not treated as idle.

#### Story 3 — an operator intentionally leaves a volume attached

Existing persistent manual attachments keep their contract. Upgrading, closing a browser, or seeing a waiting CSI ticket does not automatically withdraw an operator's attachment request.

### User Experience In Detail

The following illustrates the temporary-lifecycle alternative, not an existing API:

1. Stop the workload and wait for attachment release when the operation requires exclusive access.
2. Acquire a temporary session for a volume, node, and attachment parameters; receive a unique identity.
3. Wait for the ticket to be satisfied, then run a supported protected operation associated with that session.
4. Renew while the session is needed. Release explicitly after work reaches a settled state; expiry is a fallback.
5. Wait for safe cleanup before restarting the workload where required.

If the caller disappears, Longhorn resumes the lifecycle from persisted state. Report whether the session is active, closing, blocked by work, or released. For legacy persistent tickets, show the conflicting ticket and recovery guidance without guessing that it should expire.

```mermaid
flowchart TD
    Request["API attachment request"] --> Policy{"Explicit temporary lifecycle?"}
    Policy -->|No| Persistent["Persistent attachment: explicit detach required"]
    Policy -->|Yes| Active["Active session"]
    Active -->|Valid renewal| Active
    Active -->|Release or expiry| Closing["Closing: stop admitting new work"]
    Closing --> Safety{"Protected work safely settled?"}
    Safety -->|Running| Wait["Keep attachment protected and recheck"]
    Safety -->|Unknown| Report["Keep protection and report blocked cleanup"]
    Wait --> Safety
    Report --> Safety
    Safety -->|Confirmed safe| Remove["Remove only this session's ticket"]
    Remove --> Reconcile["Normal attachment reconciliation continues"]
```

Removing a session's ticket does not guarantee immediate volume detachment: other legitimate tickets may still require attachment. It also does not guarantee recovery within a fixed wall-clock interval during control-plane outages.

### API changes

No endpoint names, schema, duration, or feature setting are finalized. Under the temporary-lifecycle alternative, the API needs the following capabilities:

| Capability | Required contract |
| --- | --- |
| Acquire | Explicit temporary intent, unique session/ticket identity tied to the volume UID, idempotent retries after a lost response |
| Renew | Renew only the identified active session; reject old identities and attempts to reopen closing sessions |
| Inspect | Expose lifecycle, deadline/renewal information, protected operation identity, and blocked-cleanup reason |
| Release | Begin safe, idempotent closure of this session without removing unrelated tickets |
| Protected operation | Coordinate operation admission with session closure and reject expired or superseded session work |

Unrelated APIs remain unchanged. Calls without temporary intent retain persistent semantics. Supported operations and clients need integration; adding an unused optional field does not repair existing workflows. Existing authorization remains necessary: a session ID is not a replacement for API authorization.

While a temporary session is active, an unscoped legacy maintenance call must be coordinated with the same protection mechanism or rejected explicitly. It must not bypass cleanup safety. Existing force-detach semantics also need an explicit decision.

## Design

### Implementation Overview

#### Shared responsibility and persistence

The desired ownership model is:

```mermaid
flowchart LR
    Client["Participating API client"] -->|Acquire, renew, release| API["Longhorn attachment API"]
    API --> Record["Authoritative persisted session and operation state"]
    Record --> Controller["Responsible controller resumes reconciliation"]
    Controller --> Safety["Confirm operation safety"]
    Safety -->|Only when safe| Ticket["Remove matching attachment intent"]
    Legacy["Existing manual caller"] --> Persistent["Persistent attachment contract"]
```

Reuse Longhorn's datastore/informer infrastructure, responsible-controller pattern, and existing lease/operation cleanup precedents where appropriate. Choose representation after agreement on the contract: additive ticket/session fields or an associated Kubernetes Lease-backed session. A new CRD is not assumed. Ticket entries cannot individually receive Kubernetes owner references.

Renewal, closure, and operation admission need one authoritative lifecycle. Separate Lease and VolumeAttachment objects do not create a transaction automatically. Define conflict-checked transitions and idempotent recovery from partial acquisition or cleanup. A read-then-delete expiry check is insufficient if renewal or a new operation can race with it.

Persist closing intent before removing the exact session's ticket, and prevent delayed cleanup from deleting a replacement session. Define how long completed identities are retained for retries so bookkeeping remains bounded. Schedule expiry checks without relying on unrelated watch events and resume scheduling after restart. Account for stale cache reads, API outages, and clock differences.

#### Operation safety is a prerequisite

The current revert handler checks frontend settings and then invokes the engine. The inspected attachment ticket does not durably record whether that operation is still running. An HTTP timeout, a lost response, or manager restart does not prove engine completion.

Before automatic cleanup can be enabled:

1. Coordinate operation admission with closure across managers. A cleanup decision cannot race with new work starting.
2. Preserve operation identity and protection across manager restart and ownership transfer.
3. Establish completion or a verified safe stop for already dispatched work. Checking a session only at the HTTP handler cannot exclude a delayed engine operation.
4. Keep protection when work is running or uncertain; explain the reason and continue reconciliation.
5. Remove only the matching temporary intent after safety is established, leaving normal attachment reconciliation to perform the required transitions.

A feasibility prototype must interrupt a real revert while its engine RPC is in flight. Determine the existing V1/V2 completion or safe-stop guarantees before prescribing a mechanism. If they are inadequate, engine or instance-manager coordination is a dependency; a timeout or an in-memory busy flag is not an acceptable substitute. External host work requires its own completion/exclusion contract and is outside initial automatic-cleanup scope unless that contract is defined.

#### Review and implementation boundaries

1. Agree on the required recovery scope and investigate operation-safety feasibility.
2. Address a demonstrated diagnostic gap independently if useful; do not describe diagnostics as automatic recovery.
3. Implement the selected lifecycle or operation workflow with persistence, coordination, and regression coverage together.
4. Integrate the supported callers and qualify actual behavior in `longhorn-tests` before claiming workflow recovery. Review timing, compatibility, engine dependencies, and backport scope explicitly.

### Test plan

This PR adds only a design document. Diagram rendering, Markdown links, spelling, and whitespace are checked locally. The investigation results above characterize current behavior; the following are acceptance tests for a future implementation, not tests already passed by a fix.

| Future scenario | Required outcome |
| --- | --- |
| Acquire retries after a lost response | One intended session/ticket; no leaked duplicate reservation |
| Client disappears between operations, with no snapshot operation involved | Safe cleanup after expiry; CSI can proceed when otherwise eligible |
| Real revert completes before the caller disappears | Operation state settles and cleanup completes without the original caller |
| Client or manager disappears during revert | Preserve protection until completion or verified safe stop; unknown is not idle |
| Delayed engine request or lost response | No operation executes after its protection has been released |
| Renewal, operation admission, and cleanup race | No deletion of a renewed/replacement session and no work admitted after closure |
| Crash between persistence writes or controller ownership change | Idempotent recovery; no lost protection or permanent partial session |
| Same-node compatible and incompatible requests; actual two-node rescheduling | Preserve compatibility and exclusivity; recover only when closure permits |
| Persistent API tickets and unrelated controller tickets | No new expiry, priority change, or unintended removal |
| Legacy unscoped operation during an active temporary session | Coordinate safely or reject; no bypass of protection |
| Upgrade, mixed versions, feature disablement, and applicable engine versions | Do not admit a lifecycle that any responsible component cannot protect |

Use fake clocks for lifecycle tests and multi-node integration tests for node movement. Test real snapshot contents after revert, followed by application read/write validation. Engine changes require V1/V2 integration coverage for the supported scope. Record environment, image identifiers, steps, results, and omitted tests. Define idle recovery relative to lease expiry and reconciliation while the control plane is available.

### Upgrade strategy

- Treat existing and unspecified API attachment lifecycles as persistent. Do not assign expiry times to existing empty-ID or UI tickets based on age.
- Preserve legacy IDs and detach behavior unless a separate reviewed migration changes them.
- Make any schema additions compatible and regenerate affected CRDs/clients. Do not require a new resource before the representation decision.
- Admit temporary sessions only when the participating manager, engine, and client versions can enforce the agreed safety contract. Define rolling-upgrade behavior before enabling acquisition.
- Existing clients retain explicit-detach responsibility until updated. Document this adoption boundary and legacy recovery guidance.
- Settle active protected operations and sessions before disabling their handling or attempting a supported downgrade. Follow Longhorn's downgrade policy; do not assume older controllers safely understand new state.
- Decide release and backport scope after the mechanism and dependencies are known. Diagnostics may have a different backport scope from lifecycle changes.

## Note

### Decisions requested from maintainers

| Question | Starting point for discussion |
| --- | --- |
| **What outcome should #13633 deliver?** | Better diagnosis, recovery for one server-owned workflow, or a generic temporary attachment contract? The latter two have different scope and cost. |
| **Should persistent API behavior remain the default?** | Yes. Intentional manual attachments must not disappear when a browser or script exits. |
| **If generic recovery is required, are temporary sessions the right abstraction?** | A shared opt-in lifecycle avoids snapshot-specific expiry logic, but requires participating clients and operations. |
| **What proves protected work is safe to release?** | Identify existing V1/V2 guarantees or the necessary engine/instance-manager changes. This blocks automatic cleanup. |
| **Which callers and operations are initially supported?** | Test the generic mechanism independently; a revert client may be the first integration. Do not automatically include untracked filesystem repair or copying. |
| **Where is authoritative state stored?** | Prefer existing resource infrastructure, with explicit atomic transitions for renewal, operation admission, and closure. Choose ticket/session fields versus a Lease-backed representation. |
| **What compatibility and rollout policy applies?** | Define legacy calls during active sessions, force detach, duration/renewal controls, mixed versions, diagnostics, and release/backport expectations. |

### References

- [Manager attach/detach implementation inspected](https://github.com/longhorn/longhorn-manager/blob/150fb88a83c20b342e93c148477ad9518313776e/manager/volume.go)
- [Snapshot-revert API inspected](https://github.com/longhorn/longhorn-manager/blob/150fb88a83c20b342e93c148477ad9518313776e/api/snapshot.go)
- [Manager-to-engine revert path inspected](https://github.com/longhorn/longhorn-manager/blob/150fb88a83c20b342e93c148477ad9518313776e/manager/engine.go)
- [Attachment controller inspected](https://github.com/longhorn/longhorn-manager/blob/150fb88a83c20b342e93c148477ad9518313776e/controller/volume_attachment_controller.go)
- [Share-manager lease implementation inspected](https://github.com/longhorn/longhorn-manager/blob/150fb88a83c20b342e93c148477ad9518313776e/controller/share_manager_controller.go)

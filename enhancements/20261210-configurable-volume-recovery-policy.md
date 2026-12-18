# Configurable Volume Recovery Policy

## Summary

Longhorn's existing auto-salvage mechanism attempts to recover faulted volumes by selecting usable replicas. Under certain storage network failures, its current replica eligibility rules can exclude a reachable, previously healthy replica while the remaining candidates are inaccessible, leaving the volume unavailable.

This proposal extends the existing auto-salvage mechanism with an opt-in, per-volume mode that allows controlled expansion of the auto-salvage candidate set when the existing path is blocked, initially limited to replicas excluded solely by the Manager's one-minute `FailedAt` window. Existing volumes retain their current behavior by default. Both modes may recover a state that does not contain all previously acknowledged durable writes; the difference is the scope of automatic recovery, not a guarantee of lossless versus lossy recovery.

The initial implementation focuses on V1 RWO volumes and a single-node storage-network partition with reachable management RPCs and verifiable exclusion of the old write path. The first prototype uses two replicas and a single qualified additional candidate; broader support depends on validation, not on this prototype topology alone. Only one eligibility rule is relaxed, but limited lifecycle and cross-component coordination changes may be necessary. The proposal seeks community feedback on the behavior, scope and candidate implementation. It does not request approval of a production implementation or public API before feasibility and safety have been validated.

### Related Issues

- [#14668: Support configurable per-volume recovery policies for balancing data consistency and availability](https://github.com/longhorn/longhorn/issues/14668)
- [#14662: Auto-salvage may exclude the only reachable replica after a single-node storage network partition](https://github.com/longhorn/longhorn/issues/14662)

## Motivation

Different workloads have different requirements for data protection and service availability. For example, an industrial application may tolerate loss of reconstructable runtime state but not loss of critical configuration. An unattended edge deployment may prefer automatic recovery to waiting indefinitely for manual intervention.

In #14662, the engine and replica C reside on node C, and replica A resides on node A. When node C loses its dedicated storage network, the engine may lose access to A while continuing to write to C. After workload failover to node B, A is reachable from the recovery target but C remains inaccessible. The relative `FailedAt` timestamps may exclude A from auto-salvage even though A contains potentially usable data.

```mermaid
flowchart LR
    subgraph C[Node C: storage network isolated]
        E[Old engine] --> RC[Replica C]
    end
    subgraph A[Node A]
        RA[Replica A]
    end
    subgraph B[Node B]
        T[Recovery target]
    end
    E -. inaccessible .-> RA
    T -. inaccessible .-> RC
    T -->|Reachable candidate| RA
```

### Existing Behavior and Its Limitations

For a previously used V1 volume, the Manager initiates auto-salvage when no healthy and active replicas remain and at least one replica is marked failed. Automatic salvage requires the global setting to be enabled, the volume to be detached, and applicable restore/standby checks to pass.

The Manager filters replicas using metadata including `HealthyAt`, node and disk conditions and `FailedAt`. Among candidates that pass the initial checks, it permits those whose failure timestamps differ from the latest candidate's `FailedAt` by less than one minute. The Engine subsequently attempts to connect to the selected replicas and applies its existing checks and selection rules. With revision counters enabled, it retains replicas with the maximum counter among the usable backends; with counters disabled and salvage requested, it selects one replica based on a five-second modification-time window and head file size.

These are heuristic rules. `FailedAt` is a recorded failure time, not a durable-write boundary. Neither the one-minute window nor the Engine's selection heuristics establish a data loss bound. A candidate outside the window is not necessarily older, and a candidate inside it is not necessarily complete with respect to all acknowledged writes.

The following examples assume A and C pass the Manager's other checks, A is a valid reachable recovery source, C is inaccessible from the recovery target, and any necessary safety and authorization conditions can be met. The data states are illustrative, not measured test results.

| Failure time difference | Data on A compared with C | Existing path | Extended path |
| --- | --- | --- | --- |
| 40 seconds | A may lack acknowledged writes | A can already be admitted | Use existing path |
| 100 seconds | A may lack acknowledged writes | A excluded by time window | May admit A if qualified |
| 100 seconds | A contains the same data | A excluded by time window | May admit A if qualified |

The first and third cases show why data loss is not a defining distinction between the two modes. The second illustrates the additional risk that an opt-in extension may permit compared with waiting for C.

Fixing incorrect failure classification, retry behavior or candidate exclusion without expanding data-loss authorization should benefit all volumes. The need for a separate opt-in mode should be evaluated against such fixes. The remaining product choice is whether to permit automatic recovery when the existing rules exclude a usable source whose data freshness cannot be established sufficiently to justify changing the default for everyone.

### Goals

- Extend the Manager's auto-salvage candidate eligibility on a per-volume, explicit opt-in basis while preserving default behavior; relax only the one-minute `FailedAt` window in the initial increment.
- Recover service from a valid, complete and reachable source when ordinary recovery is currently blocked and expanded eligibility is authorized.
- Prefer ordinary recovery where feasible and avoid unnecessary indefinite waiting for a potentially better source.
- Prevent conflicting writers, destructive source reuse and reintroduction of abandoned data; preserve existing normal I/O durability semantics.
- Reuse existing recovery, attachment and rebuild mechanisms wherever sufficient, and make recovery outcomes and blockers observable.

### Non-goals

- A second recovery controller or an independent recovery framework alongside auto-salvage.
- A new lossless recovery guarantee, quantitative data loss limit, RPO or RTO guarantee in this increment.
- General fencing without reliable isolation evidence, a new replication protocol or an on-disk format unless shown necessary.
- New proactive protection/checkpoint mechanisms, automatic merging of divergent data, application-level consistency or cross-cluster disaster recovery.
- V2 or migratable RWX support. Regular RWX is not required for the initial V1 RWO implementation; its inclusion depends on separate safety validation and community agreement.

## Proposal

### Normal Recovery and Salvage

Distinguish recovery through ordinary attachment, failover and replica repair from salvage, which re-evaluates failed replicas when normal recovery is blocked. Auto-salvage and manual salvage are execution mechanisms, not data-protection guarantees. This distinction is conceptual: it does not assert that existing Longhorn normal recovery has a verified lossless guarantee.

This proposal relaxes only one auto-salvage eligibility rule; it also requires the supporting safety and lifecycle changes needed to make that relaxation safe. Default and Extended are modes of that same mechanism, not independent recovery systems. Acknowledged durable data means writes covered by successful durability operations under the advertised end-to-end persistence contract (for example, `fsync()`), not every successful buffered write. A complete source means a valid, recoverable replica state, not necessarily a state retaining every such write.

### Initial Increment: Configurable Auto-salvage Modes

The initial increment extends the existing mechanism with the following candidate modes:

| Mode | Behavior |
| --- | --- |
| `default` | Preserve existing auto-salvage behavior, including the existing eligibility rules and selection algorithms. |
| `extended` | Prefer the existing recovery path. When that path is blocked, permit controlled consideration of additional candidates excluded solely by the Manager's one-minute `FailedAt` window, subject to the same administrative authorization and the required safety checks. |

Default is a compatibility mode, not a promise to freeze the current algorithm; independently justified fixes can improve both modes.

The opt-in authorizes expansion of automatic salvage eligibility, not intentional violation of the normal I/O durability contract. Both modes may incur loss of acknowledged durable data during salvage; the extension may increase the risk or extent of loss relative to waiting for a potentially more up-to-date source. It does not necessarily cause additional loss. There is no numerical loss guarantee in either mode.

The global `auto-salvage` setting remains authoritative. A volume mode cannot override a disabled setting. Existing manual salvage remains an explicit operator operation and ordinary attachment and repair are not disabled by this mode. After an extended salvage, however, all subsequent paths, including manual salvage, must respect any established exclusions of abandoned data.

### User Stories

- An industrial workload opts into extended auto-salvage for reconstructable runtime-state volumes, while critical configuration volumes retain existing behavior.
- An unattended edge deployment can recover from a qualified reachable replica when existing auto-salvage candidates remain inaccessible, without requiring manual salvage.
- An administrator who does not accept expanded automatic salvage eligibility leaves the volume at the default mode. This does not imply a zero-loss guarantee.

### User Experience and Configuration

Administrators can opt in when provisioning a volume through a StorageClass. Use `extended` only for workloads that can tolerate rollback of acknowledged durable writes. Leave the mode unset to retain the existing auto-salvage policy.

Illustrative configuration for the two-replica prototype (not currently supported; not a permanent replica-count restriction):

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: longhorn-extended-salvage
provisioner: driver.longhorn.io
parameters:
  dataEngine: "v1"
  numberOfReplicas: "2"
  autoSalvageMode: "extended"
```

Use a finite system-defined wait, if needed, to prefer ordinary recovery before extending eligibility. A per-volume override is not required initially. The wait limits deliberate preference for a potentially better source, not total recovery time or required safety checks. Retries and pre-commit mode changes must not restart a full waiting period. Expiry alone never establishes that ordinary recovery is blocked or that another candidate is safe.

### API Changes

The proposed Volume field `spec.autoSalvageMode` and StorageClass parameter `autoSalvageMode` accept `default` and `extended`. An omitted value has the same behavior as `default`. The StorageClass parameter initializes the mode at provisioning time. Changing the StorageClass does not update existing volumes.

The global `auto-salvage` setting takes precedence over the volume mode. Reject unknown values and unsupported combinations explicitly. The field name and schema remain open for review. Expose the opt-in only after validating safety and compatibility.

Once mode transitions have been validated, allow administrators to change the mode on existing volumes, including faulted volumes. Re-evaluate the effective authorization before committing a recovery decision. A later mode change cannot revoke an established data authority or make abandoned data eligible again.

## Design

### Extend the Existing Recovery Path

Reuse the existing Volume Controller auto-salvage, attachment, engine/replica lifecycle and rebuild mechanisms. The following is a decision flow, not a new controller or prescribed CRD state machine.

```mermaid
flowchart TD
    D[Detect failure and protect needed sources] --> P{Legitimate recovery demand?}
    P -->|No| K[Keep existing behavior]
    P -->|Yes| T[Resolve target and preserve original eligibility before ordinary salvage mutates metadata]
    T --> O{Ordinary recovery outcome and current evidence}
    O -->|Feasible| N[Prefer ordinary recovery]
    N -->|Access restored| S[End attempt and resolve holds]
    N -->|Still blocked| O
    O -->|Unknown| W[Report blocker and reassess]
    O -->|Connectivity-blocked with evidence| E{Extended authorized?}
    E -->|No| K
    E -->|Yes| F[Wait if applicable and verify fencing and source]
    F --> R{Revalidate ordinary path and authorization}
    R -->|Ordinary path feasible| N
    R -->|Required evidence missing| W
    R -->|Expansion allowed and safe| C[Persist source and exclusion decision]
    C --> A[Confirm guards and salvage intent then release selected source]
    A --> B[Resume attach and rebuild redundancy]
    W --> P
```

Do not trigger expanded salvage merely because a replica is degraded or a volume is intentionally detached. Confirm legitimate service demand and a volume requiring recovery. A single failed RPC, elapsed timer or fixed retry count is insufficient. Reassess as evidence changes; no prediction of future connectivity is required. Before commit, prefer the existing path if it becomes feasible. After commit, do not silently switch to the formerly inaccessible data when connectivity returns.

**Failure classification.** For a previously used volume, `isAutoSalvageNeeded()` relies on healthy/active and failed replica metadata, not target-path reachability. Distinguish two cases:

- All relevant replicas have been marked failed, and the only qualified reachable source is excluded by the one-minute window. This is the first prototype's core case.
- A replica still considered healthy by metadata is inaccessible from the recovery target, and ordinary attachment or engine startup cannot restore access. This may prevent the existing salvage trigger. Investigate failure reporting and retry/classification separately; correct defects for both modes. A connectivity failure alone does not prove global replica failure, justify inventing `FailedAt`, or establish window eligibility. Until this case has a reliable classification and window reference, it remains unsupported for expansion. The first prototype does not claim to resolve every #14662 variant. This restriction applies to an independently encountered failure state without trustworthy original eligibility evidence, not a transition caused by ordinary salvage within the same attempt.

**Recovery context continuity.** For an Extended-enabled volume, persist and confirm the original candidate identities, window reference and eligibility results before ordinary auto-salvage clears failure metadata, binding them to the same recovery attempt. If ordinary salvage clears C's `FailedAt` but engine startup remains blocked by connectivity and writable service has not resumed, continue evaluating Extended within that attempt while the original eligibility and data-state evidence remains valid, even if the current CRs no longer satisfy `isAutoSalvageNeeded()`. Do not fabricate failure timestamps. If writable service has resumed, data state or authority has changed, or it is uncertain whether writes or mutations invalidated the evidence, stop relying on that evidence and reassess. Revalidate target-dependent evidence when the target changes. An aggregate Engine exit code (including `EHOSTUNREACH`) is only a hint: `isBackendServiceUnavailable()` may return true when any backend reports Unavailable, so it cannot alone establish that all relevant failures are connectivity-related. Mixed or unclassified errors must not authorize expansion on that basis.

**Recovery target.** Faulted volumes may have their desired node cleared, and CSI readiness checks may reject publication before a new Longhorn attachment ticket exists. Do not assume `Volume.spec.nodeID` is populated. Investigate a valid existing attachment ticket or Kubernetes VolumeAttachment (or an equivalent recovery-demand handoff) as a source of intended node identity. Require current, unambiguous attachment intent, not a stale ticket or arbitrary probe node. A stopped replica has no live data endpoint; evaluate a controlled non-writable validation path without granting recovery authority or mutating source data. Verify actual data-path connectivity from the intended node. Bind the evidence to target, source identity and relevant instance/configuration state; revalidate on changes. If demand, target or evidence is unresolved, do not expand eligibility.

### Candidate Evaluation and Selection

Use two tiers of candidate eligibility within the existing auto-salvage path:

| Tier | Eligibility and use |
| --- | --- |
| Existing candidates | Preserve the current Manager eligibility rules, including the one-minute `FailedAt` window, and existing Engine selection. Prefer this path whenever feasible. |
| Additional candidates | Consider only replicas that satisfy the other applicable Manager eligibility checks but were excluded by the one-minute window. Require Extended authorization, evidence that the existing path is blocked, and all additional safety checks before admitting a source. |

Do not remove the window globally, combine both tiers indiscriminately, or relax other eligibility rules in this increment. An inability to access an existing candidate is not by itself proof that another candidate is safe. Preserve original eligibility evidence across retries as required by recovery context continuity; do not broaden eligibility by clearing failure metadata or recalculating the window against a changed subset. The exact state representation and selection rules remain subject to validation.

Data authority and source eligibility take precedence over freshness. Distinguish physical identity, history eligibility, validity, completeness, reachability from the intended recovery node and data freshness. Extended may relax the specified freshness-related heuristic only; it must not relax writer exclusion, history eligibility, validity, completeness or actual reachability. A fresher replica from an abandoned history is not an eligible independent source. A previously healthy but failed replica may still be usable; an incomplete rebuilding replica or an abandoned history must not be an independent source. Unknown freshness is not necessarily disqualifying under extended salvage, but unknown validity or writer exclusion is. Prefer better-preserved data where evidence supports that choice. Existing counters and timestamps may inform ranking, but do not prove freshness or durability. Do not assume that Engine selection alone is sufficient for the expanded candidate set.

Protect recovery-relevant failed data before destructive reuse or cleanup, including during degraded operation where failure evidence warrants preservation. Evaluate #5536 independently; an early, limited protection interval is not a substitute for a hold on a source actively depended on during recovery. Prefer safe alternative replenishment where available; do not indefinitely freeze normal rebuild or preserve every failed replica. Release protection only when the dependency is safely resolved, a qualified alternative is established, or recovery is safely cancelled. Use a finite protective interval during degraded operation before an active recovery dependency exists; after expiry, permit safe reuse when reassessment confirms no dependency, including when no third storage node is available. Expiry cannot release an active recovery dependency or a committed authoritative source that is still needed. Allow normal rebuild once ordinary recovery succeeds and the dependency is safely resolved. Clearing metadata cannot make a destructively modified or incomplete source eligible again.

Limit the first prototype to candidates whose relation to the same supported failure episode can be established by trustworthy evidence; exclude longstanding failed replicas whose relation cannot be established. Broader historical eligibility requires separate discussion; do not introduce another arbitrary age threshold as a data loss bound, and do not promise a quantitative loss limit.

For the first prototype require a single qualified window-excluded source; multiple unresolved additional candidates must not be selected arbitrarily. This is a prototype restriction, not a permanent two-replica product constraint. Once committed, preserve the selected authority through retries and restore redundancy using existing rebuild mechanisms. A returning replica with abandoned data must not directly rejoin as RW merely because it is reachable again.

### Required Safety Properties

These are requirements for expanded salvage, not claims about the guarantees already provided by current auto-salvage.

| Property | Required behavior |
| --- | --- |
| Writer exclusion | Reliably exclude the old writer, conflicting outstanding I/O and delayed/retried activation, including stale RWO access paths, before new write authority is granted. |
| Source eligibility | Use a valid, complete, authorized source; preserve required physical data and dependencies. |
| Durable decision | Persist the selected source and authorization before irreversible dependent changes or writable activation; resolve ambiguous outcomes and retries against the durable decision. |
| History exclusion | Prevent abandoned data from becoming an independent recovery source or directly rejoining as RW; restore eligibility only through a validated rebuild or permitted transition. |
| Authorization ordering | Order the recovery commit against global setting and volume mode changes; revoked authorization cannot authorize a new commit, and an established authority cannot be undone by a later configuration change. |
| Normal durability | Do not weaken normal I/O persistence or error-reporting semantics. The selected recovery state may lack previously acknowledged durable writes, but expanded eligibility does not authorize normal-path durability violations. |

Missing or inconclusive required safety evidence blocks the affected operation. Retrying does not bypass these requirements.

### Candidate Implementation

Start with the management-reachable storage partition in #14662. Verify actual Instance Manager RPC reachability, not merely Kubernetes Node Ready. Investigate identity-bound old-engine termination, replica data-path quiescence and prevention of delayed or restarted writers. A successful delete RPC, NotFound, Pod deletion or stopped CR status alone does not prove fencing. For the first prototype, the management RPC path must be reachable and the old engine identity, actual termination, data-path quiescence and prevention of conflicting restart must all be established. A whole-node outage or inaccessible management path is outside this prototype; existing recovery behavior is unchanged where no expanded decision has been committed. Do not treat starting a single-backend engine as a read-only source check: `Controller.Start()` may invoke `ResetRebuild()` and change rebuild metadata. Ordinary backend creation and ReplicaOpen may also write volume metadata; independently verify target data-path reachability, data-chain and rebuild validity, and that validation itself does not modify source data or eligibility.

Prefer existing replica metadata, lifecycle guards and durable Volume updates. Add durable identity or eligibility state only where necessary. A candidate for the single-source prototype is a durable record of the selected physical source, recovery identity and exclusion scope, enforced before activation and across retries, mode changes, attach and manual/automatic salvage. Exclude abandoned copies from independent recovery; prefer rebuilding into a new data directory from the selected authority, rather than reusing abandoned data directly. This is an implementation hypothesis, not a proven membership protocol. Exclusion must survive re-creation of a CR referencing the same physical data, and remain effective until a qualified rebuild or permitted transition. Audit attach/restart and automatic/manual salvage, failed-replica reuse, rebuild/admission, live upgrade/migration, drain/eviction, replica/orphan cleanup, mode transition, rolling upgrade/downgrade, and snapshot/revert/restore/clone/expansion. Verify that each path preserves authority, protects needed data and excludes invalid or abandoned sources, including revocation before destructive rebuild and admission only after verified completion. Record each applicable path as verified, safely blocked or unresolved, with operational impact. Do not equate a CR name with physical data identity or RW status with independently eligible redundancy.

**Persistence ordering.** The existing V1 `syncVolume()` deferred updates persist Replica specs, then Engine specs, then Volume status. A recovery decision stored in Volume status must therefore not be assumed durable merely because all three objects are modified in one reconcile. One candidate is separate reconciles: persist and observe the authoritative source/exclusion decision; persist and observe the required `SalvageRequested` intent; only then release the selected replica by clearing `FailedAt`. Enforce the guards at dependent consumers as well; a reconcile boundary alone does not establish safety. Handle conflicts, stale caches/owners, lost responses and repeated execution by checking the durable decision and the actual instance state. Alternative persistence boundaries are acceptable if they enforce the same ordering. An already persisted salvage intent can be reused only when it applies to the same recovery decision. `SalvageExecuted` is not proof of restored writable volume service.

For authorization, existing controller ownership and resource persistence should be examined first. The proposed semantic boundary remains recovery commit: disablement or mode change before commit must be respected; a valid committed decision can finish safely and is not retroactively revoked. An earlier durable grant would change this boundary and is an alternative for community discussion, not an assumed simplification. Reading the global Setting followed by a separate Volume update, including repeated reads or watches, does not establish atomic ordering across resources. Candidate mechanisms include a shared authoritative CAS boundary or narrow durable serialization that handles stale grants, ownership changes and crashes; neither is a selected implementation. Select the smallest sufficient approach after validation, with no per-I/O Kubernetes coordination.

The initial prototype does not initiate expanded salvage during restore/standby or conflicting upgrade, migration or data-changing operations; previously committed authority must still be enforced. The initial failure model assumes non-Byzantine components and storage honoring its advertised durability contract. Silent corruption, loss of every usable source and undetectable external replacement of physical data are outside scope. If authority relies solely on control-plane metadata, document the limitation under metadata rollback and block unsafe activation when ambiguity is detectable.

### Observability and Compatibility

Report the effective mode, whether eligibility was extended, selected source and reason, possible data loss (unknown must not be reported as zero), and blockers such as disabled auto-salvage, no valid source or unconfirmed fencing. Distinguish service restored from redundancy restored: the latter requires verified complete, independently eligible replicas recognized durably by the chosen mechanism, not merely a successful mount or RW count.

Mode changes and mixed component versions must not bypass established exclusions. Avoid material regressions in normal I/O performance for volumes using the default mode. Where possible, fix defects in ordinary recovery independently.

### Test Plan

Use pinned mainline versions. No prototype or implementation test results are claimed in this LEP. The following are expected outcomes, not evidence that the existing code already provides them.

| Area | Required outcomes |
| --- | --- |
| Baseline and eligibility | Reproduce or re-evaluate #14662. With other conditions equal, 59 seconds is inside the existing window and 60 seconds is outside. At 120 seconds, Default must not extend; Extended may admit the qualified source only when ordinary recovery is blocked and all checks pass. Cover equal-data and potentially older sources. Preserve original eligibility evidence across retries. |
| Failure classification and target | For a non-failed but inaccessible replica, determine whether failure feedback and retry converge; do not fabricate failure metadata. Missing or stale target evidence, changed target without revalidation, and mixed connectivity/data errors must not authorize expansion. |
| Fencing | Unconfirmed exit, outstanding conflicting I/O or delayed restart must block activation. Cover lost responses, old-node return and controller restart. |
| Source protection and history | Protect needed sources before destructive reuse and through any active recovery dependency. Incomplete rebuilds remain ineligible. After A resumes writes, C cannot directly rejoin; if A fails and only abandoned C returns, do not restore C automatically or through ordinary manual salvage. Mode changes cannot bypass exclusion. |
| Authorization and retry | Disable or change mode before commit; test ownership transfer and lost response. Before a durable decision, no dependent source release; after commit, retry the same authority. If ordinary recovery becomes feasible before commit, prefer it. |
| Data and integration | Check append and overwrite workloads with an independent durability-acknowledgement record. Verify selected data, new writes, repeated faults and rebuild in an integrated flow. |
| Recovery context continuity | After ordinary salvage clears C.FailedAt and startup fails due to connectivity, Extended can still be evaluated while the original evidence is valid; after writable service or evidence invalidation/uncertainty, do not reuse it. Aggregate exit codes alone or mixed errors must not authorize expansion. |
| Historical candidate boundary and hold release | Exclude longstanding replicas without evidence linking them to the supported failure episode; when no third storage node exists and ordinary recovery succeeds with dependencies safely resolved, allow normal rebuild. Expiry must not destroy a still-needed source. |
| Positive recovery and readmission | In the supported failure model, if ordinary recovery remains blocked, the sole qualified additional source stays reachable, authorization, fencing and all other prerequisites remain satisfied, automatically restore volume access without manual salvage or waiting for the isolated node's storage network. Once C has completed a verified rebuild from A's authoritative data and regained independent eligibility, C must be able to restore service after A fails when applicable recovery conditions are met. |
| Non-destructive validation | Compare source data and relevant metadata before and after candidate validation; validation must not modify data or recovery eligibility. |
| Compatibility | Default regression, lifecycle audit, mixed versions, unsupported-path blocking and normal-I/O performance. |

Successful attachment is not proof of safe recovery. Record reproducible commands, topology, positive and negative results, integrated data checks and remaining limitations. Distinguish process/network faults from actual power loss. If evidence is insufficient, revise the candidate or restrict unsupported paths rather than enabling unsafe recovery.

### Upgrade Strategy

Existing volumes retain the default behavior on upgrade. No migration to `extended` is required or performed automatically.

During a rolling upgrade, keep new extended recovery decisions disabled until all components responsible for enforcing the safety checks support them. Any previously committed recovery decision and its exclusions must remain in force throughout the upgrade, even if the volume mode changes to `default`.

Block a downgrade if the target versions cannot enforce an existing recovery decision or its exclusions, unless a validated transition has first made the volume compatible with those versions. The prototype must establish how to check component compatibility and validate such transitions.

## Implementation Plan and Open Questions

1. Review the proposed semantics and scope with maintainers, including whether fixing existing recovery behavior alone is sufficient and whether an opt-in extension is justified.
2. Prototype the two-replica V1 RWO scenario, focusing on trigger classification, recovery target, early source protection, candidate eligibility, fencing, durable authority/exclusion and persistence/authorization ordering. Reuse existing mechanisms wherever the evidence supports them.
3. Implement the smallest qualified extension, add regression and fault-injection tests, and expose the API only after the applicable safety and compatibility requirements are validated.

Prototype code may remain on an experimental branch. Preparatory changes proposed for master require normal review and must not enable experimental recovery by default. Record source/protocol analysis, reproducible positive and negative tests, integrated data results and lifecycle audit findings in the related PR or #14668. Unresolved safety gaps cannot qualify a supported path.

Questions for community discussion:

- Which exclusions reflect defects that should be fixed for everyone, and which require explicit opt-in to expand recovery eligibility?
- Is `autoSalvageMode` an appropriate initial interface, or is a Boolean opt-in sufficient? How can the first-tier preference and window-only extension be preserved across retries?
- How can target intent and connectivity-blocked ordinary recovery be established without changing failure timestamps artificially or granting premature write access? How can source protection avoid blocking safe replenishment?
- What minimal fencing, durable source exclusion and authorization ordering are sufficient for the target scenario?
- What finite wait or retry behavior best balances ordinary recovery and extended eligibility?
- Can regular RWX reuse existing recovery and Share Manager mechanisms safely enough to be included without materially expanding the initial work?

### Future Work

Regular RWX requires validation of old Share Manager and NFS client access across a change of data history, without regressing ordinary Fast Failover. V2 and additional failure scenarios may be considered separately.

Long-term data protection policy should be distinct from automatic/manual execution and replica selection. Two policy categories are meaningful: lossless recovery, which requires evidence that no acknowledged durable data will be discarded within a defined failure model; and loss-tolerant recovery, which permits recovery without that proof, potentially subject to a verified quantitative acceptance limit or no numerical bound. Existing auto-salvage is heuristic and may lose data; compatibility mode is not a third protection guarantee. Disabling auto-salvage alone does not establish losslessness.

A recovery-time acceptance limit is not a guaranteed RPO: a guarantee requires maintaining credible recoverable protection points during normal operation within a defined failure model. `FailedAt` and recovery waiting time are not loss bounds. Future protection policy, including whether to restrict I/O or recovery to maintain a bound, requires separate design review; no future schema or delivery order is proposed.

### Related Designs

DRBD's configurable split-brain recovery illustrates explicit authorization of potentially lossy decisions; Ceph's peering illustrates the importance of establishing authoritative history before recovery; 3FS's chain membership and chunk versions illustrate separating service eligibility from data version. These are design references, not equivalent fault models or proposals to import their protocols into Longhorn.

## References

- [Manager Volume Controller](https://github.com/longhorn/longhorn-manager/blob/master/controller/volume_controller.go), [Engine Controller](https://github.com/longhorn/longhorn-manager/blob/master/controller/engine_controller.go), [Replica Controller](https://github.com/longhorn/longhorn-manager/blob/master/controller/replica_controller.go), [Volume Attachment Controller](https://github.com/longhorn/longhorn-manager/blob/master/controller/volume_attachment_controller.go)
- [Engine recovery and startup](https://github.com/longhorn/longhorn-engine/blob/master/pkg/controller/control.go), [Replica server](https://github.com/longhorn/longhorn-engine/blob/master/pkg/replica/server.go), [Instance Manager process lifecycle](https://github.com/longhorn/longhorn-instance-manager/blob/master/pkg/process/process_manager.go)
- Related fixes discussed in #14662: [manager#5535](https://github.com/longhorn/longhorn-manager/pull/5535), [manager#5536](https://github.com/longhorn/longhorn-manager/pull/5536), [engine#2172](https://github.com/longhorn/longhorn-engine/pull/2172), [manager#5537](https://github.com/longhorn/longhorn-manager/pull/5537).

- [DRBD 9 User Guide](https://linbit.com/drbd-user-guide/drbd-guide-9_0-en/) — configurable split-brain recovery.
- [Ceph Peering](https://docs.ceph.com/en/latest/dev/peering/) — authoritative history and recovery eligibility.
- [3FS Design Notes](https://github.com/deepseek-ai/3FS/blob/main/docs/design_notes.md) — chain membership and chunk versions.

- [Manager persistence ordering](https://github.com/longhorn/longhorn-manager/blob/9454a129c29ba12a9273ec08dbb3e40bfe479e8f/controller/volume_controller.go#L583-L624), [failed replica reuse](https://github.com/longhorn/longhorn-manager/blob/9454a129c29ba12a9273ec08dbb3e40bfe479e8f/controller/volume_controller.go#L3880-L3915), [faulted attachment guard](https://github.com/longhorn/longhorn-manager/blob/9454a129c29ba12a9273ec08dbb3e40bfe479e8f/controller/volume_attachment_controller.go#L719-L740), [CSI readiness check](https://github.com/longhorn/longhorn-manager/blob/9454a129c29ba12a9273ec08dbb3e40bfe479e8f/csi/controller_server.go#L610-L629).

- [Manager ordinary salvage metadata transition](https://github.com/longhorn/longhorn-manager/blob/9454a129c29ba12a9273ec08dbb3e40bfe479e8f/controller/volume_controller.go#L2143-L2164), [Engine aggregate error classification](https://github.com/longhorn/longhorn-engine/blob/71a1604e0cd07bd6a12dba63f05c2832d9be8cac/pkg/controller/control.go#L980-L987), [replica metadata construction](https://github.com/longhorn/longhorn-engine/blob/71a1604e0cd07bd6a12dba63f05c2832d9be8cac/pkg/replica/replica.go#L239-L265).

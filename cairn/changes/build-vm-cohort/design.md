## Context

A warm worker cohort starts many independent virtual machines from one initialized state. The shared base reduces repeated boot work, but it creates strict isolation and cleanup duties.

ChaosControl has complete snapshots, dirty-page overlays, and local multi-hypervisor execution. Its workers still own separate initialization lifecycles. SmolVM v1.7.7 shows that the retained checkpoint, coordinated rollout, bounded retry, and transactional recovery form one reusable mechanism.

## Goals

- Reuse one exact initialized checkpoint across many cohorts.
- Keep clone memory, disk, device, endpoint, and lifecycle state independent.
- Fail closed before effects when resources or compatibility facts are incomplete.
- Remove every partial clone after failed creation, cancellation, or teardown.
- Keep VM mechanics independent from agent, workflow, and CI semantics.

## Non-goals

- OCI, Docker, Compose, Kubernetes, or container-image intake.
- Hosted queues, cross-machine scheduling, or placement policy.
- Guest-image trust, workload authorization, or universal sandbox claims.
- CUDA-specific pool management in the first supported profile.
- macOS and Hypervisor Framework support in the first supported profile.

## Decisions

### Decision: Create a narrow shared repository

**Choice:** VM Cohort owns only reusable checkpoint and local fork-cohort mechanics.

**Rationale:** ChaosControl, Animus, Lattice, and Kiln have different domain authority. None should duplicate low-level VM cohort behavior.

### Decision: Use explicit lifecycle state

**Choice:** The core models golden checkpoints, cohort reservations, clone preparation, activation, cancellation, cleanup, and terminal outcomes.

**Rationale:** Explicit state prevents a valid plan from being mistaken for an executed or cleaned cohort.

### Decision: Retain the golden checkpoint

**Choice:** Successful clone creation never consumes or mutates the admitted golden checkpoint.

**Rationale:** Repeated forks are the main performance benefit. A consumed base would restore repeated initialization costs.

### Decision: Bind complete compatibility

**Choice:** Checkpoint admission binds architecture, VCPU state, memory layout, kernel, guest image, device model, disk base, runtime, and adapter identities.

**Rationale:** Memory equality alone cannot prove that a new VM can restore the checkpoint.

### Decision: Isolate every mutable clone surface

**Choice:** Each clone receives independent overlays and identities for memory, disk, devices, endpoints, outputs, and lifecycle state.

**Rationale:** Shared mutable state can corrupt workers and invalidate results.

### Decision: Reserve the full cohort before creation

**Choice:** The core admits all requested resources and emits one complete reservation before the shell creates any clone.

**Rationale:** Reserve-before-effect avoids avoidable partial cohorts and supports deterministic denial.

### Decision: Make creation transactional

**Choice:** The public cohort result is either fully activated or failed. Failure creates cleanup obligations for every prepared clone.

**Rationale:** Partial success is difficult for consumers to interpret and can leak host resources.

### Decision: Keep uncertain cleanup visible

**Choice:** A failed or unobserved cleanup remains an explicit uncertain terminal condition with retained obligations.

**Rationale:** Reporting clean state without teardown evidence can hide active VMs, mappings, disks, or endpoints.

### Decision: Retry only classified transient failures

**Choice:** Policy defines retryable classes, attempt limits, delay bounds, and cancellation checks. Unknown failures do not retry automatically.

**Rationale:** Generic retries can repeat unsafe effects or hide permanent incompatibility.

### Decision: Separate the functional core from effects

**Choice:** `vm-cohort-core` plans deterministic transitions. KVM adapters execute approved effect requests and return typed observations.

**Rationale:** The split permits model testing, adapter replacement, and fail-closed review without kernel access.

### Decision: Use BLAKE3 identities and bounded receipts

**Choice:** Plans, checkpoints, cohorts, clones, profiles, observations, and receipts use domain-separated BLAKE3 identities.

**Rationale:** Exact identities stop facts from different checkpoints or cohorts from composing accidentally.

### Decision: Use typed Nickel profiles

**Choice:** Human-authored limits and adapter profiles use Nickel contracts. Runtime Rust consumes checked generated data.

**Rationale:** Typed profiles expose bounds for review and reject malformed configuration before execution.

### Decision: Require independent conformance evidence

**Choice:** A fixture adapter and ChaosControl must pass the same positive and negative suite before stable publication.

**Rationale:** One consumer cannot show that the contract is product-neutral.

## Risks / Trade-offs

- Extracting too early can create an unstable API. The first release remains experimental until two adapters pass conformance.
- Copy-on-write memory does not isolate devices or disks. The contract therefore checks every mutable clone surface.
- Transactional creation cannot make teardown infallible. The lifecycle retains uncertain cleanup obligations.
- Exact compatibility can reject safe combinations. Explicit adapter profiles can add reviewed compatibility later.
- A warm checkpoint can contain stale secrets or network state. Consumers retain preparation and secret-rotation policy.

## Context

A warm worker cohort starts many independent virtual machines from one initialized state. The shared base reduces repeated boot work, but it creates strict isolation and cleanup duties.

ChaosControl has complete snapshots, dirty-page overlays, and local multi-hypervisor execution. Its workers still own separate initialization lifecycles. SmolVM v1.7.7 shows that the retained checkpoint, coordinated rollout, bounded retry, and transactional recovery form one reusable mechanism.

The reviewed extraction candidates are `crates/chaoscontrol-vmm/src/snapshot.rs`, `crates/chaoscontrol-vmm/src/devices/block.rs`, and their KVM composition paths. The planning reference is ChaosControl revision `e1dcf2552132221085967250cbc5cb00559e8757`. Implementation must record the final reviewed revision and exact imported scope.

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
- ChaosControl fault injection, deterministic scheduling, assertions, coverage, exploration, or replay policy.
- FUSE file-tree branching or host-process Landlock and seccomp policy.
- CUDA-specific pool management in the first supported profile.
- macOS and Hypervisor Framework support in the first supported profile.

## Decisions

### Decision: Create a narrow shared repository

**Choice:** VM Cohort owns only reusable checkpoint and local fork-cohort mechanics.

**Rationale:** ChaosControl, Animus, Lattice, and Kiln have different domain authority. None should duplicate low-level VM cohort behavior.

### Decision: Extract the mechanism, not ChaosControl policy

**Choice:** VM Cohort owns the product-neutral checkpoint inventory, immutable effective bases, private overlays, common KVM restore effects, and their conformance contract.

**Rationale:** ChaosControl fault, scheduler, assertion, coverage, exploration, and replay types have consumer meaning. Moving those types would transfer authority and create a monolithic API.

### Decision: Use explicit lifecycle state

**Choice:** The core models golden checkpoints, cohort reservations, clone preparation, activation, cancellation, cleanup, and terminal outcomes.

**Rationale:** Explicit state prevents a valid plan from being mistaken for an executed or cleaned cohort.

### Decision: Retain the golden checkpoint

**Choice:** Successful clone creation never consumes or mutates the admitted golden checkpoint.

**Rationale:** Repeated forks are the main performance benefit. A consumed base would restore repeated initialization costs.

### Decision: Seal the initialized effective state

**Choice:** Checkpoint admission promotes the effective initialized memory and disk views into immutable bases before any clone receives a private overlay.

**Rationale:** ChaosControl can retain initialized disk changes in a dirty map. Copying that map into every clone repeats memory cost and weakens the retained-base boundary.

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

### Decision: Compose ChaosControl over the shared mechanism

**Choice:** ChaosControl retains a narrow deterministic wrapper for faults, volatile writes, observations, and replay state. Its supported cohort path consumes an immutable VM Cohort revision.

**Rationale:** This dependency direction gives VM Cohort one real consumer while ChaosControl retains workload and evidence authority.

### Decision: Migrate with behavioral parity and rollback

**Choice:** The migration keeps the legacy ChaosControl path only as bounded comparison and rollback code until shared conformance, parity, and KVM smoke checks pass.

**Rationale:** A direct file move can hide changes in snapshot fidelity, dirty-page behavior, fault attribution, or cleanup.

### Decision: Reject BranchFS and Sandlock as shared dependencies

**Choice:** BranchFS and Sandlock remain external design references and are not required runtime dependencies.

**Rationale:** BranchFS owns file-level FUSE branching and base merges. Sandlock owns host-process confinement. Neither mechanism owns block-level VM checkpoint restoration.

### Decision: Require independent conformance evidence

**Choice:** A fixture adapter and ChaosControl must pass the same positive and negative suite before stable publication.

**Rationale:** One consumer cannot show that the contract is product-neutral.

## Risks / Trade-offs

- Extracting too early can create an unstable API. The first release remains experimental until two adapters pass conformance.
- The initial ChaosControl memory snapshot is a full value. VM Cohort needs a shared backing representation before concurrent clone activation.
- ChaosControl disk images are fully memory-resident. Large or persistent images need a bounded adapter without changing core semantics.
- Initialized dirty pages can become per-clone copies unless checkpoint admission seals one effective base.
- Copy-on-write memory does not isolate devices or disks. The contract therefore checks every mutable clone surface.
- Source adaptation can carry consumer types or contributor-owned material. Provenance and dependency-boundary gates block publication when ownership or scope is unclear.
- Transactional creation cannot make teardown infallible. The lifecycle retains uncertain cleanup obligations.
- Exact compatibility can reject safe combinations. Explicit adapter profiles can add reviewed compatibility later.
- A warm checkpoint can contain stale secrets or network state. Consumers retain preparation and secret-rotation policy.

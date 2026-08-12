# Risk analysis for build-vm-cohort

## Assets and hazards

### Golden checkpoint integrity

The golden checkpoint is a reusable authority-bearing runtime state. A clone must not mutate, consume, or replace it.

Hazards include incompatible restore inputs, stale identity facts, hidden mutable sharing, secret reuse, and checkpoint corruption.

### Clone isolation

Each clone needs independent memory changes, disks, device state, endpoints, outputs, and lifecycle state.

Hazards include cross-clone writes, endpoint collisions, shared random state, disk leakage, and output attribution errors.

### Extraction boundary

The reviewed ChaosControl files combine reusable copy-on-write and KVM mechanics with product-specific deterministic behavior.

Hazards include moving fault or replay authority into VM Cohort, importing hidden consumer types, changing snapshot fidelity, and carrying unclear contributor rights.

### Effective-base construction

ChaosControl captures initial memory as a full value and can retain initialized disk changes in dirty-page maps. Its incremental memory restore also assumes that the correct base already exists in guest memory.

Hazards include full memory copies per clone, repeated copies of initialized dirty pages, stale base mappings, crossed overlays, and concurrent writes to shared mutable storage.

### Migration safety

ChaosControl depends on exact fault attribution, deterministic device state, and replay-visible transitions.

Hazards include result drift, observation loss, unsupported cleanup, dual-path divergence, and accidental promotion of diagnostic rollback code.

### Host resources

Cohorts reserve VCPUs, memory, mappings, disk overlays, descriptors, threads, and endpoints.

Hazards include overcommit, arithmetic overflow, partial reservation, leaked resources, and cleanup races.

### Lifecycle truth

Consumers depend on exact facts about preparation, activation, failure, cancellation, and cleanup.

Hazards include reporting partial cohorts as active, treating planned work as enforced work, and claiming cleanup without observation.

### Retry safety

Transient KVM failures can justify retries. Permanent, unknown, or post-effect failures might not.

Hazards include duplicated effects, unbounded attempts, retry storms, and hidden uncertain outcomes.

## Mitigations and residual risks

- The source inventory binds the exact ChaosControl revision, files, licenses, contributor ownership, imported scope, and retained authority.
- Static dependency checks reject ChaosControl fault, scheduler, assertion, coverage, exploration, and replay types from shared crates.
- The core binds complete checkpoint, profile, adapter, resource, and cohort identities before effects.
- Checkpoint admission seals initialized memory and disk views into immutable effective bases before clone allocation.
- Each clone receives separate memory mappings and disk overlay state. The retained-base conformance profile rejects complete per-clone base copies.
- Reserve-before-effect admission rejects incomplete or overflowing cohorts.
- Clone plans contain distinct mutable-surface identities and reject duplicate assignments.
- Transactional activation requires every clone. Any creation failure creates cleanup obligations for all prepared clones.
- Cleanup observations are per resource. Missing observations leave an explicit uncertain state.
- Retry policy is bounded, class-based, cancellation-aware, and disabled for unknown outcomes.
- Positive tests prove normal planning, repeated checkpoint reuse, activation, cancellation, cleanup, shared-base reads, and divergent clone writes.
- Negative tests inject incompatibility, collision, overcommit, full-copy adapters, base mutation, crossed overlays, partial creation, retry exhaustion, stale observations, and failed cleanup.
- Migration tests compare typed ChaosControl results before and after adoption. The legacy path remains diagnostic until parity and KVM smoke evidence pass.
- KVM integration tests remain host-dependent. Fixture conformance does not prove kernel enforcement.
- VM isolation does not prove guest trust, secret safety, workload correctness, determinism, or release eligibility.
- BranchFS and Sandlock results do not establish VM Cohort overlay or KVM behavior because they operate at different isolation boundaries.
- The consumer must decide when a checkpoint is too old or contains data that must rotate before clone activation.

Risk owners are the VM Cohort maintainers for shared mechanics and each consumer for workload and authority policy.

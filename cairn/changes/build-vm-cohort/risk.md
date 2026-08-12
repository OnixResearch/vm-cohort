# Risk analysis for build-vm-cohort

## Assets and hazards

### Golden checkpoint integrity

The golden checkpoint is a reusable authority-bearing runtime state. A clone must not mutate, consume, or replace it.

Hazards include incompatible restore inputs, stale identity facts, hidden mutable sharing, secret reuse, and checkpoint corruption.

### Clone isolation

Each clone needs independent memory changes, disks, device state, endpoints, outputs, and lifecycle state.

Hazards include cross-clone writes, endpoint collisions, shared random state, disk leakage, and output attribution errors.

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

- The core binds complete checkpoint, profile, adapter, resource, and cohort identities before effects.
- Reserve-before-effect admission rejects incomplete or overflowing cohorts.
- Clone plans contain distinct mutable-surface identities and reject duplicate assignments.
- Transactional activation requires every clone. Any creation failure creates cleanup obligations for all prepared clones.
- Cleanup observations are per resource. Missing observations leave an explicit uncertain state.
- Retry policy is bounded, class-based, cancellation-aware, and disabled for unknown outcomes.
- Positive tests prove normal planning, repeated checkpoint reuse, activation, cancellation, and cleanup paths.
- Negative tests inject incompatibility, collision, overcommit, partial creation, retry exhaustion, stale observations, and failed cleanup.
- KVM integration tests remain host-dependent. Fixture conformance does not prove kernel enforcement.
- VM isolation does not prove guest trust, secret safety, workload correctness, determinism, or release eligibility.
- The consumer must decide when a checkpoint is too old or contains data that must rotate before clone activation.

Risk owners are the VM Cohort maintainers for shared mechanics and each consumer for workload and authority policy.

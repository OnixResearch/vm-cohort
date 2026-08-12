## Why

Several OnixResearch products need many isolated workers that begin from one initialized virtual machine. Rebooting and initializing every worker wastes time and can change its starting state.

ChaosControl already has snapshot and copy-on-write primitives. Animus and Lattice already have batch orchestration. No neutral component owns reusable initialized checkpoints and transactional VM-cohort creation.

## What Changes

- Create a product-neutral VM Cohort component with a pure lifecycle core and a Linux/KVM shell.
- Extract the product-neutral checkpoint, immutable-base, private-overlay, and KVM restore mechanisms from reviewed ChaosControl source.
- Keep ChaosControl fault injection, deterministic scheduling, assertions, coverage, and replay outside the shared API.
- Retain one admitted golden checkpoint across repeated cohort creation.
- Seal initialized memory and disk state into immutable effective bases before clone creation.
- Give every clone independent memory overlays, devices, disks, endpoints, and lifecycle identity.
- Admit cohorts against explicit CPU, memory, storage, worker, and in-flight limits.
- Make cohort creation transactional and clean every partial clone after failure or cancellation.
- Classify retryable KVM failures and apply a bounded policy without hiding uncertain outcomes.
- Emit BLAKE3-bound plans and receipts with clear non-claims.
- Add conformance suites and migrate ChaosControl to the published shared mechanism as the first consumer.
- Keep FUSE file branching, host-process sandbox policy, OCI, Kubernetes, hosted scheduling, and cross-machine fleet control outside this repository.

## Impact

- **New repository**: `vm-cohort`
- **Planned crates**: `vm-cohort-core`, `vm-cohort-kvm`, `vm-cohort-conformance`, and `vm-cohort-cli`
- **Consumers**: ChaosControl first through a pinned migration adapter, then Animus or Lattice through consumer-owned adapters
- **Configuration**: typed Nickel profiles with checked generated runtime values
- **Testing**: pure lifecycle tests, KVM integration tests, failure injection, conformance suites, Octet, Clippy, Cairn, and Nix gates

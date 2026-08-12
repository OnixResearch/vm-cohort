# VM Cohort

VM Cohort owns product-neutral planning and Linux/KVM mechanics for creating bounded worker cohorts from one retained, initialized virtual-machine checkpoint.

Its pure core defines checkpoint admission, cohort state, resource limits, retries, cancellation, cleanup, and evidence projections. A thin shell performs KVM, memory, device, disk, thread, and teardown effects.

## Status

This repository is incubating. It contains a Cairn assurance change package and no runtime implementation.

The first supported profile will run local Linux/KVM workers on one host. Stable publication requires positive and negative conformance suites plus a ChaosControl consumer pilot.

## Scope

VM Cohort owns:

- reusable initialized checkpoint identities and compatibility checks;
- independent clone plans for memory, device, disk, and endpoint state;
- bounded cohort admission and deterministic lifecycle transitions;
- transactional creation, cancellation, retry, and cleanup plans;
- KVM adapter conformance and bounded evidence records.

Consumers retain workload meaning, guest-image trust, authorization, scheduling, secrets, network policy, artifact retention, and release decisions.

VM Cohort does not provide OCI intake, Kubernetes integration, a hosted fleet scheduler, or universal sandbox and determinism claims.

## Architecture

The planned crate split is:

- `vm-cohort-core`: a `no_std + alloc` functional core;
- `vm-cohort-kvm`: the Linux/KVM imperative shell;
- `vm-cohort-conformance`: reusable positive and negative adapter tests;
- `vm-cohort-cli`: a bounded local operator shell.

Human-authored profiles will use typed Nickel. Runtime Rust will consume checked generated values.

## License

The planned reusable core and adapters use `MIT OR Apache-2.0`.

## References

- [SmolVM v1.7.7](https://github.com/smol-machines/smolvm/releases/tag/v1.7.7) — retained golden checkpoints, coordinated fork workers, bounded KVM retry, and transactional clone recovery reference.
- [ChaosControl](https://github.com/OnixResearch/chaoscontrol) — snapshot, dirty-page overlay, deterministic replay, and first consumer reference.
- [Trellis](https://github.com/OnixResearch/trellis) — copy-on-write isolation and lifecycle proof-pattern reference.

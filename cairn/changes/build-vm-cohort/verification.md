# Verification plan for build-vm-cohort

## Positive checks

The implementation phase will collect these checks:

- `nix develop -c cargo test --workspace --all-features` passes all pure and adapter tests.
- `nix develop -c cargo test -p vm-cohort-conformance` passes the fixture adapter and ChaosControl adapter suites.
- A retained-base test proves that initialized memory and disk changes enter one immutable effective base instead of every clone overlay.
- A concurrent isolation test makes two clones write different bytes to the same memory and disk pages without changing either base.
- A dependency-boundary check finds no ChaosControl fault, scheduler, assertion, coverage, exploration, or replay types in shared crate APIs.
- A bounded migration corpus produces matching typed read, write, snapshot, restore, divergence, and error results on legacy and shared ChaosControl paths.
- A KVM smoke test creates a complete cohort, runs independent writes, cleans all clones, and reuses the same golden checkpoint.
- `nix develop -c cargo clippy --workspace --all-targets --all-features -- -D warnings` passes.
- The pinned full Octet deny-all gate passes for the workspace, all targets, and compatible features.
- Nickel profile export and freshness checks pass.
- `cairn validate --root .` and all `build-vm-cohort` gates pass.
- `nix flake check -L` runs the maintained local acceptance rail.

Expected evidence includes test output, conformance receipts, KVM smoke receipts, Octet results, and a Cairn release-readiness receipt.

## Negative checks and gaps

The test suite will reject or expose:

- an incompatible checkpoint, runtime, architecture, device model, disk base, or adapter;
- a shared API that leaks ChaosControl fault, scheduler, assertion, coverage, exploration, or replay types;
- a retained-base adapter that makes one complete memory or disk copy for each clone;
- initialized dirty pages copied into every clone-private overlay;
- duplicate memory, disk, device, endpoint, output, or clone identities;
- crossed overlays, base mutation, or divergent clone writes visible to another clone;
- zero, overflowing, or over-budget resource requests;
- partial clone creation and partial activation;
- cancellation during reservation, creation, activation, and cleanup;
- retry of permanent or unknown failures;
- retry exhaustion and stale retry observations;
- cleanup observations for another cohort or clone;
- missing cleanup evidence and uncertain teardown;
- golden checkpoint mutation or consumption after a fork;
- a moving or mismatched VM Cohort revision in the ChaosControl consumer;
- migration result drift, lost ChaosControl observations, or legacy diagnostic code selected as the supported path;
- receipt identity mismatch and raw secret leakage.

KVM checks require a compatible Linux host and access to `/dev/kvm`. When unavailable, fixture tests can pass, but KVM support remains unverified.

A passing suite proves only the listed profiles and observations. Migration parity does not prove universal VM isolation, guest correctness, secret safety, determinism, or release eligibility.

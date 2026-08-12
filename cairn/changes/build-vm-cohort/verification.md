# Verification plan for build-vm-cohort

## Positive checks

The implementation phase will collect these checks:

- `nix develop -c cargo test --workspace --all-features` passes all pure and adapter tests.
- `nix develop -c cargo test -p vm-cohort-conformance` passes the fixture adapter and ChaosControl adapter suites.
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
- duplicate memory, disk, device, endpoint, output, or clone identities;
- zero, overflowing, or over-budget resource requests;
- partial clone creation and partial activation;
- cancellation during reservation, creation, activation, and cleanup;
- retry of permanent or unknown failures;
- retry exhaustion and stale retry observations;
- cleanup observations for another cohort or clone;
- missing cleanup evidence and uncertain teardown;
- golden checkpoint mutation or consumption after a fork;
- receipt identity mismatch and raw secret leakage.

KVM checks require a compatible Linux host and access to `/dev/kvm`. When unavailable, fixture tests can pass, but KVM support remains unverified.

A passing suite proves only the listed profiles and observations. It does not prove universal VM isolation, guest correctness, secret safety, determinism, or release eligibility.

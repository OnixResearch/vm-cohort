# Agent Notes

## Product boundary

VM Cohort owns reusable initialized-VM checkpoint and local fork-cohort mechanics. It does not own workload meaning, agent orchestration, CI policy, fleet scheduling, guest trust, or release authority.

Do not add OCI, Docker, Compose, Kubernetes, hosted scheduling, or cross-machine control-plane behavior.

## Architecture

Use a functional core and imperative shell.

- `vm-cohort-core` owns deterministic admission, state transitions, effect plans, identities, and receipt projections.
- Linux/KVM adapters own files, KVM descriptors, memory maps, devices, disks, threads, clocks, waits, retries, and teardown.
- Application-owned ports must describe real external capabilities. Do not create ports for internal pure functions.
- Keep framework, kernel, and vendor types outside the core.

Prefer narrow components and explicit composition roots. Search OnixResearch projects before adding a shared mechanism.

## Configuration and identity

Use typed Nickel for human-authored profiles. Runtime Rust consumes checked generated values.

Use BLAKE3 for repository-owned identities and receipts. Preserve another algorithm only when an external format requires it.

Do not hard-code unexplained numeric values. Give every bound, timeout, retry limit, page size, capacity, and threshold a named owner.

## Rust quality gate

When Rust implementation starts, pin one reviewed immutable `OnixResearch/octet` revision through Nix. Enable its full lint catalog and official deny-all hook.

Run workspace, all-target, and compatible all-feature positive and negative checks. Run Clippy with `-D warnings` and make `nix flake check -L` enforce the full gate.

## Lifecycle and version control

Use `.cairn/` for accepted specs, active changes, and archives. Write normative EARS requirements with positive and negative scenarios.

Use `jj` for version control. Do not open pull requests or force-push.

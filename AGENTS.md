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

## Cross-Repo Rising-Tide Mandate

- **Never work around upstream bugs locally — fix them upstream:** Whenever an experiment, workflow, or integration uncovers a bug, missing primitive, performance bottleneck, or ergonomic gap in any of our repositories (`OnixResearch/*`, `onixcomputer/*`, `brittonr/*` — including `lattice`, `kiln`, `mneme`, `cairn`, `vein`, `octet`, `noble-lang`, `onix-core`, `OnixOS`, `rsi-lab`, and all `*-lab` repos), spawn a dedicated swarm worker (with a narrow Kiln claim) to fix it upstream in that repository with regression tests and merge to `main`, then immediately update the consuming repository and verify end-to-end.
- **No silent local workarounds:** Do not leave permanent monkey-patches or copy-pasted fallbacks in one repo for defects that belong in another owned repo; every improvement compounds across the entire ecosystem (*rising tides raise all ships*).

## Lattice-First Orchestration Mandate

- **Orchestrate multi-step & multi-lab workflows in Lattice (`*.ncl`), not Python or Bash glue:** Whenever a workflow chains two or more stages, invokes multiple `OnixResearch/*-lab` or fleet binaries, fans out parallel checks/arms, or branches on pass/fail/promotion gates, author and run it as a typed **Lattice Nickel DAG (`*.ncl`)** via `lattice` (calling compiled Rust CLIs directly from Lattice nodes, using native `Condition`, `Merge(All)`, and `Merge(First)` edges) rather than writing sequential Python or Bash orchestrator scripts.
- **Keep leaf helpers thin and atomic:** Python or shell scripts are strictly for single-node atomic compute/adapters (e.g., thin JSON formatting, GPU worker kernels, or single-stage unit logic), never for multi-stage pipeline orchestration, ad-hoc retry loops, or stringing together multiple lab tools.
- **Fix Lattice upstream when orchestration hits a gap:** If a workflow cannot be expressed cleanly in Lattice (e.g., missing node policy, timeout/resume behavior, or conditional merge edge case), apply the **Cross-Repo Rising-Tide Mandate** — fix it upstream in `OnixResearch/lattice` with regression tests and merge to `main` instead of falling back to Python/Bash orchestration.

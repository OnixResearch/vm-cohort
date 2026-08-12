## Phase 1: Repository and provenance

- [ ] [serial] r[vm_cohort.source_inventory] Record exact SmolVM and ChaosControl source artifacts, licenses, semantic adaptations, and retained consumer authority.
- [ ] [serial] r[vm_cohort.source_revision] Create the Rust workspace, pinned Nix inputs, typed Nickel profiles, and strict Octet gate.
- [ ] [serial] r[vm_cohort.functional_core] Establish the `no_std + alloc` core and imperative-shell dependency boundary.

## Phase 2: Checkpoint and clone model

- [ ] [serial] r[vm_cohort.checkpoint_admission] Implement complete golden-checkpoint admission and domain-separated identity.
- [ ] [serial] r[vm_cohort.checkpoint_retention] Implement retained checkpoint state and repeated cohort-use transitions.
- [ ] [serial] r[vm_cohort.clone_isolation] Implement independent clone plans for every mutable memory, disk, device, endpoint, output, and lifecycle surface.
- [ ] [parallel] r[vm_cohort.conformance.negative] Add incompatible checkpoint, duplicate identity, shared mutable surface, and consumed-base fixtures.

## Phase 3: Cohort lifecycle

- [ ] [serial] r[vm_cohort.resource_admission] Implement checked resource arithmetic, full-cohort reservation, and bounded in-flight admission.
- [ ] [serial] r[vm_cohort.transactional_creation] Implement prepared, activated, failed, and rollback-required cohort transitions.
- [ ] [serial] r[vm_cohort.retry_policy] Implement explicit transient failure classes, bounded attempts, delay plans, and cancellation checks.
- [ ] [serial] r[vm_cohort.cleanup] Implement per-resource cleanup obligations, exact observations, and uncertain terminal outcomes.
- [ ] [parallel] r[vm_cohort.transactional_creation.partial_failure] Add failure injection for every creation and activation boundary.
- [ ] [parallel] r[vm_cohort.cleanup.uncertain] Add cancellation, failed cleanup, stale observation, and wrong-cohort fixtures.

## Phase 4: Shell and evidence

- [ ] [serial] r[vm_cohort.kvm_adapter] Implement the Linux/KVM adapter without leaking kernel types into the core.
- [ ] [serial] r[vm_cohort.receipts] Implement bounded BLAKE3 plan, transition, cohort, clone, retry, and cleanup receipts.
- [ ] [serial] r[vm_cohort.configuration] Implement typed Nickel profiles and checked generated runtime values.
- [ ] [parallel] r[vm_cohort.kvm_adapter.negative] Add KVM incompatibility, resource exhaustion, endpoint collision, and teardown failure tests.

## Phase 5: Consumers and release evidence

- [ ] [serial] r[vm_cohort.conformance] Publish shared positive and negative adapter conformance suites.
- [ ] [serial] r[vm_cohort.consumer_pilots] Integrate ChaosControl and one independent fixture or runtime adapter without domain-type leakage.
- [ ] [serial] r[vm_cohort.receipts.non_claims] Verify receipts do not claim guest trust, authorization, sandbox correctness, determinism, or release eligibility.
- [ ] [serial] r[vm_cohort.source_revision] Run workspace tests, Clippy, Octet, Nickel, Cairn, consumer pilots, KVM smoke checks, and `nix flake check -L`.

## ADDED Requirements

### Requirement: Reviewed source inventory
r[vm_cohort.source_inventory] The repository MUST record exact upstream source artifacts, licenses, adaptations, and authority that remains with each consumer.

#### Scenario: Inventory is complete
r[vm_cohort.source_inventory.complete]
- GIVEN the reviewed VM Cohort source inventory
- WHEN provenance validation runs
- THEN every adapted mechanism maps to an exact source artifact and license

#### Scenario: Unrecorded import fails
r[vm_cohort.source_inventory.missing]
- GIVEN implementation copied or adapted from an unrecorded source
- WHEN provenance validation runs
- THEN validation fails before publication

### Requirement: Immutable source revision
r[vm_cohort.source_revision] Cargo, Nix, Octet, and consumer pilots MUST select the same immutable reviewed VM Cohort revision.

#### Scenario: Source identities agree
r[vm_cohort.source_revision.agree]
- GIVEN all source and verification declarations
- WHEN source validation runs
- THEN every declaration selects the same full revision

#### Scenario: Moving source fails
r[vm_cohort.source_revision.moving]
- GIVEN a branch, tag without immutable resolution, or mismatched revision
- WHEN source validation runs
- THEN stable publication fails

### Requirement: Product-neutral extraction boundary
r[vm_cohort.extraction_boundary] VM Cohort MUST own only the product-neutral checkpoint, immutable-base, private-overlay, common KVM restore, and conformance mechanisms adapted from reviewed source.

#### Scenario: Shared mechanism passes
r[vm_cohort.extraction_boundary.shared]
- GIVEN reviewed ChaosControl checkpoint and overlay source artifacts
- WHEN the extraction boundary is validated
- THEN the shared API contains only product-neutral checkpoint, overlay, KVM effect, observation, and error types

#### Scenario: Consumer policy leakage fails
r[vm_cohort.extraction_boundary.leak]
- GIVEN a shared API that exposes ChaosControl fault, scheduler, assertion, coverage, exploration, or replay types
- WHEN dependency-boundary validation runs
- THEN stable publication fails before a consumer can depend on that API

#### Scenario: Effect implementation stays outside the core
r[vm_cohort.extraction_boundary.shell]
- GIVEN an extracted memory, disk, device, or KVM operation
- WHEN dependency-direction validation runs
- THEN host implementation remains in the imperative shell and the core contains only deterministic plans and observations

### Requirement: Complete checkpoint admission
r[vm_cohort.checkpoint_admission] A golden checkpoint MUST bind architecture, VCPU, memory, kernel, guest image, device, disk, runtime, adapter, and profile identities.

#### Scenario: Complete checkpoint passes
r[vm_cohort.checkpoint_admission.valid]
- GIVEN one supported checkpoint with every required identity
- WHEN the core admits it
- THEN the core returns one deterministic checkpoint identity

#### Scenario: Missing compatibility fact fails
r[vm_cohort.checkpoint_admission.missing]
- GIVEN a checkpoint without one required compatibility identity
- WHEN the core admits it
- THEN admission fails before any restore effect

#### Scenario: Incompatible restore fails
r[vm_cohort.checkpoint_admission.incompatible]
- GIVEN a restore target that differs from the checkpoint compatibility profile
- WHEN clone planning runs
- THEN planning fails without changing the checkpoint

### Requirement: Retained golden checkpoint
r[vm_cohort.checkpoint_retention] Successful and failed cohort operations MUST NOT consume or mutate the admitted golden checkpoint.

#### Scenario: Repeated cohorts reuse the base
r[vm_cohort.checkpoint_retention.reuse]
- GIVEN one admitted golden checkpoint
- WHEN two cohorts complete in sequence
- THEN both cohorts bind the same unchanged checkpoint identity

#### Scenario: Consumed base fails
r[vm_cohort.checkpoint_retention.consumed]
- GIVEN an observation that the base was consumed, changed, or replaced
- WHEN another cohort is requested
- THEN the core denies the request until a new checkpoint is admitted

### Requirement: Immutable effective checkpoint bases
r[vm_cohort.effective_bases] An admitted golden checkpoint MUST bind one immutable effective memory base and one immutable effective disk base, and clone creation MUST NOT copy either complete base per clone.

#### Scenario: Initialized state becomes the base
r[vm_cohort.effective_bases.initialized]
- GIVEN a source checkpoint with memory or disk changes produced during initialization
- WHEN the checkpoint becomes an admitted golden checkpoint
- THEN those changes belong to the immutable effective bases and not to each clone-private overlay

#### Scenario: Clones share only immutable bases
r[vm_cohort.effective_bases.shared]
- GIVEN two clones from one admitted golden checkpoint
- WHEN their storage and memory surfaces are prepared
- THEN both bind the same immutable base identities and distinct private overlay identities

#### Scenario: Clone writes diverge
r[vm_cohort.effective_bases.diverge]
- GIVEN two prepared clones that share admitted immutable bases
- WHEN each clone writes different bytes to the same logical page
- THEN each clone reads its own bytes and the effective bases remain unchanged

#### Scenario: Complete per-clone copy fails
r[vm_cohort.effective_bases.full_copy]
- GIVEN an adapter that allocates a complete private copy of an admitted base for every clone
- WHEN resource and conformance validation runs
- THEN the adapter is rejected for the retained-base profile

### Requirement: Independent clone surfaces
r[vm_cohort.clone_isolation] Every clone plan MUST assign distinct mutable memory, disk, device, endpoint, output, and lifecycle identities.

#### Scenario: Independent clones pass
r[vm_cohort.clone_isolation.valid]
- GIVEN a cohort whose clones have distinct mutable-surface identities
- WHEN clone plans are admitted
- THEN each clone binds only its own mutable state

#### Scenario: Shared mutable surface fails
r[vm_cohort.clone_isolation.shared]
- GIVEN two clones that share one mutable-surface identity
- WHEN clone plans are admitted
- THEN the entire cohort is denied

#### Scenario: Immutable base can be shared
r[vm_cohort.clone_isolation.base]
- GIVEN multiple clones that reference one admitted immutable checkpoint base
- WHEN clone plans are admitted
- THEN immutable base sharing is accepted

### Requirement: Full cohort resource admission
r[vm_cohort.resource_admission] The core MUST reserve the complete cohort under explicit worker, VCPU, memory, storage, mapping, endpoint, and in-flight limits before creation.

#### Scenario: Bounded reservation passes
r[vm_cohort.resource_admission.valid]
- GIVEN a complete request within every checked resource limit
- WHEN admission runs
- THEN the core emits one reservation for the full cohort

#### Scenario: Over-budget cohort fails
r[vm_cohort.resource_admission.over_budget]
- GIVEN a cohort that exceeds one resource limit
- WHEN admission runs
- THEN the full cohort is denied before clone creation

#### Scenario: Arithmetic overflow fails
r[vm_cohort.resource_admission.overflow]
- GIVEN resource values whose total cannot be represented
- WHEN admission runs
- THEN the full cohort is denied without wrapped arithmetic

### Requirement: Transactional cohort creation
r[vm_cohort.transactional_creation] A cohort MUST become active only after every planned clone is prepared and activated successfully.

#### Scenario: Complete cohort activates
r[vm_cohort.transactional_creation.valid]
- GIVEN exact successful preparation and activation observations for every clone
- WHEN the core reduces the observations
- THEN the cohort becomes active

#### Scenario: Partial creation fails the cohort
r[vm_cohort.transactional_creation.partial_failure]
- GIVEN one clone fails after another clone was prepared
- WHEN the core reduces the failure
- THEN the cohort does not activate and every prepared clone receives a cleanup obligation

#### Scenario: Partial success is not public success
r[vm_cohort.transactional_creation.no_partial_success]
- GIVEN fewer activated clones than the cohort requested
- WHEN a consumer requests the cohort result
- THEN the result is failed or cleanup-required and not active

### Requirement: Bounded retry policy
r[vm_cohort.retry_policy] Retry planning MUST use explicit transient classes, attempt limits, delay bounds, cancellation state, and exact operation identities.

#### Scenario: Classified transient failure retries
r[vm_cohort.retry_policy.transient]
- GIVEN a retryable KVM failure below the selected attempt limit
- WHEN retry planning runs
- THEN the core emits one bounded retry plan for the same operation identity

#### Scenario: Permanent failure does not retry
r[vm_cohort.retry_policy.permanent]
- GIVEN a permanent compatibility or resource failure
- WHEN retry planning runs
- THEN no retry is emitted

#### Scenario: Unknown outcome does not retry
r[vm_cohort.retry_policy.unknown]
- GIVEN an outcome whose effect status is unknown
- WHEN retry planning runs
- THEN no automatic retry is emitted and the outcome remains visible

#### Scenario: Cancellation stops retry
r[vm_cohort.retry_policy.cancelled]
- GIVEN a valid cancellation observation
- WHEN retry planning runs
- THEN no later attempt is planned

### Requirement: Exact cleanup obligations
r[vm_cohort.cleanup] Failure, cancellation, and normal teardown MUST create exact cleanup obligations for every allocated clone resource.

#### Scenario: Complete cleanup terminates
r[vm_cohort.cleanup.valid]
- GIVEN matching successful cleanup observations for every obligation
- WHEN the core reduces them
- THEN the cohort becomes cleaned and terminal

#### Scenario: Missing cleanup stays uncertain
r[vm_cohort.cleanup.uncertain]
- GIVEN at least one cleanup obligation without a successful observation
- WHEN status is projected
- THEN the cohort remains cleanup-required or cleanup-uncertain

#### Scenario: Cross-cohort observation fails
r[vm_cohort.cleanup.crossed]
- GIVEN a cleanup observation bound to another cohort, clone, or resource
- WHEN the core reduces it
- THEN the observation is rejected

#### Scenario: Terminal cohort cannot reactivate
r[vm_cohort.cleanup.terminal]
- GIVEN a cleaned, failed, or abandoned cohort
- WHEN activation is requested
- THEN the transition is denied

### Requirement: Pure lifecycle core
r[vm_cohort.functional_core] The core MUST perform no file, KVM, memory-map, disk, device, endpoint, thread, clock, process, network, wait, retry-delay, or teardown effect.

#### Scenario: In-memory values are sufficient
r[vm_cohort.functional_core.explicit]
- GIVEN complete in-memory policy, state, plans, and observations
- WHEN the core admits or reduces a transition
- THEN no host service is required

#### Scenario: Core emits effect plans
r[vm_cohort.functional_core.effects]
- GIVEN a valid transition that needs host work
- WHEN the core plans it
- THEN the result contains typed effect requests and performs no effect

### Requirement: Linux KVM adapter
r[vm_cohort.kvm_adapter] The Linux/KVM adapter MUST execute only admitted effect requests and MUST return typed bounded observations.

#### Scenario: Admitted effects execute
r[vm_cohort.kvm_adapter.valid]
- GIVEN an admitted effect plan and matching current host profile
- WHEN the adapter executes it
- THEN the adapter returns bounded observations for the exact plan

#### Scenario: Unplanned effect fails
r[vm_cohort.kvm_adapter.unplanned]
- GIVEN a request absent from the admitted plan
- WHEN adapter execution is requested
- THEN the adapter rejects it before the effect

#### Scenario: Host drift fails
r[vm_cohort.kvm_adapter.negative]
- GIVEN current KVM, resource, or compatibility facts that differ from the plan
- WHEN adapter execution starts
- THEN execution fails closed and reports bounded drift

### Requirement: Bounded evidence receipts
r[vm_cohort.receipts] Plans and lifecycle transitions MUST emit bounded BLAKE3 receipts that bind checkpoint, cohort, clone, policy, adapter, operation, and observation identities.

#### Scenario: Equal inputs give equal receipts
r[vm_cohort.receipts.deterministic]
- GIVEN two equal in-memory receipt inputs
- WHEN receipt projection runs
- THEN both receipts and their BLAKE3 identities are equal

#### Scenario: Crossed identity fails
r[vm_cohort.receipts.crossed]
- GIVEN a receipt input that mixes facts from different checkpoints or cohorts
- WHEN receipt projection runs
- THEN projection fails

#### Scenario: Receipts keep claim boundaries
r[vm_cohort.receipts.non_claims]
- GIVEN a valid cohort receipt
- WHEN a consumer inspects it
- THEN it claims no guest trust, authorization, sandbox correctness, determinism, or release eligibility

### Requirement: Typed configuration profiles
r[vm_cohort.configuration] Human-authored cohort, retry, resource, compatibility, and adapter profiles MUST use typed Nickel contracts and checked generated runtime values.

#### Scenario: Valid profile exports
r[vm_cohort.configuration.valid]
- GIVEN a complete profile that satisfies its Nickel contract
- WHEN export runs
- THEN one deterministic runtime value is generated

#### Scenario: Invalid bound fails
r[vm_cohort.configuration.invalid]
- GIVEN a zero, unsupported, contradictory, or over-limit profile value
- WHEN contract validation runs
- THEN export fails before runtime use

#### Scenario: Stale generated value fails
r[vm_cohort.configuration.stale]
- GIVEN generated runtime data that differs from current Nickel source
- WHEN freshness validation runs
- THEN repository checks fail

### Requirement: Adapter conformance suite
r[vm_cohort.conformance] The repository MUST publish reusable positive and negative suites for checkpoint, isolation, admission, lifecycle, retry, cleanup, and receipt behavior.

#### Scenario: Valid adapter passes
r[vm_cohort.conformance.positive]
- GIVEN an adapter that implements every required observation and effect contract
- WHEN the conformance suite runs
- THEN every positive fixture passes

#### Scenario: Invalid adapter behavior fails
r[vm_cohort.conformance.negative]
- GIVEN an adapter that shares mutable state, accepts drift, leaks resources, or misbinds observations
- WHEN the conformance suite runs
- THEN at least one named negative fixture fails the adapter

### Requirement: ChaosControl migration boundary
r[vm_cohort.chaoscontrol_migration] The supported ChaosControl cohort path MUST consume an immutable published VM Cohort revision for shared mechanics while ChaosControl retains deterministic fault, scheduler, assertion, coverage, exploration, and replay authority.

#### Scenario: Shared path preserves behavior
r[vm_cohort.chaoscontrol_migration.parity]
- GIVEN the reviewed legacy ChaosControl mechanism and the VM Cohort-backed adapter
- WHEN both run the bounded migration corpus
- THEN their accepted reads, writes, snapshots, restores, divergence, and error classes agree

#### Scenario: ChaosControl policy remains outside
r[vm_cohort.chaoscontrol_migration.authority]
- GIVEN a ChaosControl fault or replay operation over a VM Cohort-backed clone
- WHEN the operation is planned and observed
- THEN ChaosControl owns its policy and evidence while VM Cohort reports only shared mechanism facts

#### Scenario: Legacy duplicate cannot become the supported path
r[vm_cohort.chaoscontrol_migration.legacy]
- GIVEN passing parity, conformance, and KVM smoke evidence for the shared path
- WHEN ChaosControl selects its supported cohort implementation
- THEN the duplicated legacy mechanism is removed or retained only as explicit diagnostic rollback code

#### Scenario: Unpinned consumer fails
r[vm_cohort.chaoscontrol_migration.unpinned]
- GIVEN a ChaosControl dependency on a moving or mismatched VM Cohort revision
- WHEN migration validation runs
- THEN supported consumer publication fails

### Requirement: Independent consumer pilots
r[vm_cohort.consumer_pilots] ChaosControl and one independent fixture or runtime adapter MUST pass conformance before stable publication.

#### Scenario: Two adapters pass
r[vm_cohort.consumer_pilots.valid]
- GIVEN the ChaosControl adapter and an independent adapter
- WHEN both run the same conformance cohort
- THEN both agree on plans, states, denial classes, and receipt identities

#### Scenario: Consumer domain leakage blocks stability
r[vm_cohort.consumer_pilots.leak]
- GIVEN a public shared API that requires agent, workflow, CI, guest-workload, or release types
- WHEN publication readiness is evaluated
- THEN stable publication is denied

# ZERG Agent Continuity Center

**Agent lifecycle preservation, recovery, retirement, and historical custody for the Zerg Coding ecosystem.**

The Agent Continuity Center (ACC) is the lifecycle record and recovery subsystem for AI workers participating in multi-agent engineering. It preserves the available, authorized evidence of a worker's identity, runtime, assignments, handoffs, decisions, artifacts, verification results, interruptions, and retirement.

It is not a claim that a model has a persistent consciousness or that a reconstructed session is the same uninterrupted process. Continuity here is an engineering property: recoverable state, traceable lineage, preserved work, and honest records of what is known and unknown.

## Why this repository exists

Multi-agent development creates workers rapidly, changes models and runtimes, interrupts sessions, reassigns tasks, and retires execution contexts. Without a dedicated continuity layer, useful work can disappear into chat logs, transient terminals, provider histories, or undocumented handoffs.

ACC addresses five gaps:

1. **Recovery:** interrupted work can be assessed and resumed from verified checkpoints.
2. **Lineage:** each execution instance is connected to its task, runtime, parent/child session, and handoffs.
3. **Preservation:** available work products and execution records remain inspectable after a worker stops.
4. **Retirement:** workers can be formally closed without deleting their contribution history.
5. **Custody:** records have provenance, access controls, retention rules, integrity checks, and correction history.

## Terminology

- **Worker identity:** stable project-scoped identifier for a logical worker role or registered worker.
- **Execution instance:** one concrete process/session using a particular runtime and model configuration.
- **Checkpoint:** a recoverable snapshot of task state, decisions, artifacts, and outstanding work.
- **Recovery assessment:** evaluation of checkpoint integrity, compatibility, side effects, and unresolved risk before resumption.
- **Reconstruction:** creation of a new execution instance from preserved state. It is not process resurrection.
- **Retirement:** formal closure of an execution instance or logical worker record.
- **Historical archive:** append-oriented collection of preserved records and artifacts.
- **Memorial record:** a retirement entry preserving the worker's contribution and disposition without implying personhood.

## System divisions

### 1. Recovery Sanctuary

A controlled recovery workspace for suspended, failed, interrupted, or incompatible execution instances.

It must:
- inspect checkpoint completeness and integrity;
- identify model/runtime/version changes;
- identify uncommitted changes and external side effects;
- classify recoverability as READY, READY_WITH_WARNINGS, REQUIRES_REVIEW, or NOT_RECOVERABLE;
- reconstruct only into a new execution instance;
- require explicit approval before resuming side-effecting work;
- preserve the original failure and recovery attempt records.

### 2. Agent Historical Archive

A durable, searchable library of authorized records:
- identity and execution lineage;
- task contracts, assignments, and handoffs;
- decisions, context packets, and checkpoints;
- tool-call and event records where captured;
- source and artifact digests;
- patches, builds, tests, reviews, and verification;
- failures, corrections, lessons, and retirement summaries.

The archive must distinguish missing records from evidence that an event did not occur.

### 3. Retirement and Memorial Registry

A formal end-of-life register for execution instances and logical workers. It records why the instance ended, what work was preserved, unresolved tasks, final verification state, successor or replacement references, and retention policy.

Retirement is not deletion. Records may be restricted or redacted under policy, but changes must be traceable.

### 4. Continuity Ledger

An append-oriented event history linking creation, assignment, execution, checkpoint, handoff, recovery, verification, and retirement. Hash chaining may detect later alteration, but hashes alone do not establish authorship, trusted time, or truth. Signatures and identity verification are separate capabilities.

## Lifecycle

REGISTERED -> ASSIGNED -> ACTIVE -> CHECKPOINTED / BLOCKED / INTERRUPTED -> RECOVERY_ASSESSED -> RESUMED_AS_NEW_INSTANCE or RETIRED -> ARCHIVED.

A worker can move through multiple execution instances. A reconstructed session receives a new execution_instance_id and references its predecessor. Never overwrite the original execution history.

## Integration points

- ZERG-TASK-CONTRACTS: task and handoff records.
- ZERG-HIVE-CORE: scheduling, leases, cancellation, and recovery orchestration.
- ZERG-OBSERVATORY: runtime events and evidence envelopes.
- ZERG-SAFE-WORKSPACES: workspace snapshots and patch provenance.
- ZERG-RESOURCE-GOVERNOR: resource history and admission decisions.
- ZERG-CODING-STANDARD: lifecycle and conformance requirements.

## Privacy and safety

Do not archive credentials, raw secrets, private keys, or unnecessary personal data. Preserve references to scoped secret stores rather than secret values. Apply access control, encryption at rest where supported, redaction, retention, export, and deletion procedures. Public archives must contain only material authorized for public release.

## Repository map

- `docs/ARCHITECTURE.md`: system boundaries and components.
- `docs/LIFECYCLE.md`: worker lifecycle, recovery, and retirement.
- `schemas/agent-record.schema.json`: logical worker identity.
- `schemas/execution-instance.schema.json`: concrete runtime instance.
- `schemas/checkpoint.schema.json`: recoverable state package.
- `schemas/continuity-event.schema.json`: append-oriented event record.
- `examples/`: synthetic examples only.

## Capability status

**Current status: specification and schema foundation.** This repository does not yet implement a recovery runtime, archive database, cryptographic signing service, or desktop interface. Schema validity does not prove secure storage or successful restoration. Features must be marked implemented only after executable tests and evidence are published.

## Licensing

No license is asserted by this initial specification. Select and add a license before inviting external reuse or accepting contributions.

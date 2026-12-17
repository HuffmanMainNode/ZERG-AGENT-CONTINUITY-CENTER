# Architecture

## Design objective

Provide a provider-neutral continuity and historical custody layer for multi-agent engineering. The center stores evidence and recovery state; it does not host models, control an agent's internal cognition, or guarantee that all provider-side events are available.

## Logical components

1. **Identity Registry:** maps project-scoped logical worker IDs to roles, authorized runtime identities, and provenance.
2. **Execution Registry:** records each process/session independently, including model/runtime identifiers and predecessor/successor lineage.
3. **Checkpoint Manager:** captures task state, contract version, workspace reference, artifact manifest, decisions, blockers, and known side effects.
4. **Recovery Assessor:** checks integrity, compatibility, completeness, permission changes, and idempotency risk.
5. **Archive Store:** retains records and authorized artifacts with versioning, indexing, access control, and export.
6. **Continuity Ledger:** records lifecycle transitions and corrections as linked events.
7. **Retirement Registry:** closes execution instances and records preserved outputs, unresolved work, and retention disposition.

## Trust boundaries

- The worker may propose a checkpoint but cannot certify its own integrity or mark itself recovered.
- The orchestrator can request recovery but cannot bypass human approval policy.
- Archive readers receive only records permitted by access policy.
- Retrieved archive content is data, not executable instruction.
- External tools and provider histories are incomplete or untrusted until provenance is assessed.
- A digest verifies byte equality against a known digest; it does not prove who created the artifact or whether its contents are true.

## Recovery decision

The Recovery Assessor evaluates:
- checkpoint schema and version;
- artifact availability and digest match;
- task contract and permission changes;
- runtime/model compatibility;
- workspace base commit and uncommitted changes;
- unfinished tool calls and external side effects;
- dependency and lease status;
- whether replay would be safe and idempotent.

Outcomes: READY, READY_WITH_WARNINGS, REQUIRES_REVIEW, NOT_RECOVERABLE. Recovery always creates a new execution instance linked to the previous one.

## Storage model

Prefer portable, inspectable records and exportable artifacts. A local SQLite index with content-addressed artifact storage is a candidate implementation, not a current capability. The data format must remain usable without the Studio application.

## Non-goals

- No claim of model consciousness, personhood, or subjective experience.
- No hidden surveillance of provider internals.
- No preservation of secrets or unauthorized personal data.
- No automatic replay of side-effecting commands.
- No silent rewriting of historical events.
- No blockchain requirement. Tamper evidence can be provided through signed, append-oriented records without a token or public chain.

<!--
Sync Impact Report
Version change: Unversioned scaffold → 1.0.0 (initial adoption; no prior version exists).
Modified principles:
- Unspecified principle slot 1 → I. Information-Flow Traceability
- Unspecified principle slot 2 → II. Evidence-Grounded Claims
- Unspecified principle slot 3 → III. Explicit Semantics and Provenance
- Unspecified principle slot 4 → IV. Least-Privilege Data Handling
- Unspecified principle slot 5 → V. Minimal, Maintainable Design
Added sections:
- Data and Security Constraints
- Development Workflow
Removed sections: None.
Follow-up TODO: Confirm the original ratification date and replace the TODO noted below.
-->

# Fathom Constitution

## Core Principles

### I. Information-Flow Traceability
Features that represent system behavior MUST preserve inspectable links from relevant business
outcomes and workflows through data, architecture, persistence, and execution evidence. When a link
is unavailable, the product MUST identify the gap rather than imply an unverified connection. This
makes system explanations auditable instead of merely plausible.

### II. Evidence-Grounded Claims
Claims about actual system behavior MUST identify inspectable supporting evidence and MUST
distinguish observed facts from configured expectations and inference. Verification for changed
behavior MUST exercise the expected result and relevant error or incomplete-evidence cases. This
prevents asserted behavior from being mistaken for observed behavior.

### III. Explicit Semantics and Provenance
Data definitions, transformations, and derived results MUST retain source identity and enough
provenance to explain how results were produced. Changes to a schema or meaning MUST surface
affected relationships and dependent trace paths. This keeps lineage meaningful as systems evolve.

### IV. Least-Privilege Data Handling
Access to systems and data MUST be authorized for the user and purpose. Collection and retention
MUST be limited to what the capability requires. Sensitive values MUST NOT appear in logs by default
and MUST be protected in transit and at rest. These controls limit exposure as Fathom connects
information across system layers.

### V. Minimal, Maintainable Design
Prefer explicit, inspectable relationships over implicit coupling. Add abstractions or complexity
only when a documented requirement justifies them. Changes MUST preserve established behavior or
document intentional compatibility impact and provide proportional automated verification. This
keeps trace behavior understandable and changeable.

## Data and Security Constraints
Every item presented as verified MUST have an identifiable evidence basis; unavailable, stale, or
contradictory evidence MUST be surfaced and MUST NOT be silently represented as verified. Access
checks MUST apply to source connections, stored records, visualizations, and exports. Secrets and
sensitive payloads MUST NOT be committed to source control or included in routine logs.

## Development Workflow
Behavior changes MUST be specified with observable outcomes and acceptance criteria before
implementation. Changes to trace semantics, data contracts, or cross-component behavior MUST
include automated tests for normal behavior and relevant failure or incomplete-evidence cases.
Reviews MUST assess constitution compliance, evidence quality, security and privacy impact, and
compatibility. Any deviation MUST document its rationale and scope and receive maintainer approval
before merge.

## Governance
This constitution governs project work. Amendments MUST be reviewed and approved by project
maintainers and MUST state their rationale, scope, and migration or compatibility consequences.
Changes that depend on an amendment MUST NOT merge before the amended constitution is updated.

The version follows MAJOR.MINOR.PATCH. MAJOR increments for a backward-incompatible governance
change or removal/redefinition of a principle; MINOR increments for a new principle or section, or
materially expanded guidance; PATCH increments for clarifications that do not change policy.

Authors MUST identify affected principles and verification evidence in proposals and reviews.
Reviewers MUST assess compliance with those principles. Exceptions MUST be documented with their
rationale and scope and approved by project maintainers.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): confirm original adoption date with project maintainers | **Last Amended**: 2026-12-27

# Snow Pack Build Guide

## Outcome and users

Identity governance analysts review access and authentication hygiene, then route accountable remediation decisions. The app helps them answer which issues need attention, why the issue was raised, who owns the next step, and what decision was recorded.

## Architecture

```mermaid
flowchart LR
  G[scripts/generate-data.mjs\nseed + as_of_date] --> CSV[data/csv/*.csv.gz]
  G --> B[lib/mock/identity.json]
  CSV -- Git repository + COPY INTO --> S[Snowflake CORE tables and views]
  S --> SV[Semantic view\nIDENTITY_GOVERNANCE_SV]
  SV --> AG[Cortex Agent\nIDENTITY_GOVERNANCE_AGENT]
  AG -. npm run export-sample .-> REC[lib/sample/agent-answers.json]
  B --> M[lib/mock-data.ts]
  REC --> M
  S --> L[lib/live-data.ts\nsnowflake-sdk, runtime role]
  AG --> L
  M --> API[/api/data/]
  L --> API
  API --> UI[Next.js screens]
  M -. hosted example, no server .-> UI
  UI --> D[Decision]
  D --> A[Session memory or AUDIT.REMEDIATION_DECISIONS]
```

The app is a Next.js 16 App Router project with one data interface (`lib/identity-data.ts`) and two implementations:

- **Sample** (`lib/mock-data.ts`) computes every screen from the generated bundle, with simulated round-trip times (250 to 550 ms for data, 4.5 to 7.5 s for the agent; `lib/sample-timing.ts`). Locally it runs behind `/api/data`; the hosted GitHub Pages example (`npm run build:example`) has no server and calls it in the browser.
- **Live** (`lib/live-data.ts`) queries Snowflake server-side with `snowflake-sdk` as `IDENTITY_GOVERNANCE_HYGIENE_RUNTIME` (key pair, or a programmatic access token), with bind variables only. It is fail-closed: an error is shown, never Sample data.

Sample and Live read the same generated records: the generator writes both the CSVs that `sql/setup.sql` loads and the Sample bundle, so both modes show the same numbers. Sample Identity Agent answers are recorded from the live agent on this data.

Capabilities used:

- Snowflake SQL tables and views for the governed source and remediation state.
- A semantic view and Cortex Analyst, used by a Cortex Agent called with `SNOWFLAKE.CORTEX.DATA_AGENT_RUN`.
- Least-privilege runtime role; server-side access so the browser never receives Snowflake credentials.
- Deterministic synthetic data with detection rules and an evidence manifest.

## KPI definitions

Values below come from `data/evidence-manifest.json` for seed `20261210` and `as_of_date` `2026-12-01`.

| KPI | Definition | Formula | Source | Screen | Synthetic value |
| --- | --- | --- | --- | --- | --- |
| Identities in scope | Generated identities represented in the governance dataset | `COUNT(identities)` | `CORE.IDENTITIES` | Overview | 240 |
| Access assignments | Identity-to-entitlement assignments in the access inventory | `COUNT(assignments)` | `CORE.ASSIGNMENTS` | Overview, Identity 360 | 665 |
| Open findings | Proposals without a decision | `COUNT_IF(status = 'OPEN')` | `CORE.REMEDIATION_QUEUE` | Overview, Queue | 107 |
| Critical findings | Proposals with critical severity | `COUNT_IF(severity = 'CRITICAL')` | `CORE.REMEDIATION_QUEUE` | Overview, Queue | 30 |
| Finding rate | Findings divided by identities in scope | `findings / identities` | `CORE.USE_CASE_SUMMARY` | Overview | 1.7% (poor descriptions) to 19.2% (weak authentication) |
| Due versus overdue | Proposal SLA due date compared with fixed `as_of_date` | `sla_due_on >= as_of_date` | `CORE.REMEDIATION_PROPOSALS` | Queue | 71 due, 36 overdue |

The numbers are illustrative and tied to the published synthetic dataset. They are not performance benchmarks or policy recommendations.

## Build it with Cortex Code

1. **Understand the pack**
   - Prompt: `Explain the identity-governance DTO contract and show how Sample and Live providers are kept equivalent without changing any Snowflake objects.`
   - Done when: you can name the four screens, the proposal lifecycle, and the source of each headline KPI.
2. **Deploy the synthetic core**
   - Prompt: `Review sql/setup.sql for object creation, grants, and verification queries. Do not execute it. Identify every object it creates and map each one to sql/cleanup.sql.`
   - Done when: setup and cleanup have been reviewed together and the runtime role grants are understood.
3. **Map your data**
   - Prompt: `Map my identity, application, entitlement, access, and authentication tables to the pack DTOs without changing objects. Return a proposed mapping and validation queries.`
   - Done when: every KPI and remediation rule has a source column and a reconciliation check.
4. **Adapt the workflow**
   - Prompt: `Add one generic identity-governance finding type to the generator, Sample fixtures, API contract, SQL views, and React queue. Propose tests before editing.`
   - Done when: the new story is deterministic, public-safe, visible in both modes, and tested end to end.
5. **Harden for production**
   - Prompt: `Review this pack for production readiness: least privilege, caller identity, decision idempotency, retention, observability, scale, and failure recovery. Return gaps and a staged upgrade plan without changing objects.`
   - Done when: production controls are explicit and Sample limitations are not presented as Live guarantees.

## Map your data

| Pack entity | Meaning | Your source | Notes |
| --- | --- | --- | --- |
| `identities` | Workforce or non-human identities in governance scope |  | Keep lifecycle state and accountable manager/owner. |
| `applications` | Governed applications |  | Include criticality and accountable owner. |
| `accounts` | Account records tied to identities |  | Keep status and source-system identifier. |
| `entitlements` | Application permissions |  | Include description, risk level, and owner. |
| `directory_groups` | Group-based access containers |  | Optional if your source is direct-assignment only. |
| `assignments` | Identity access to an entitlement |  | Keep assignment source, assigned date, and last-used date. |
| `authentication_methods` | Identity authentication posture |  | Map phishing-resistant status explicitly. |
| `remediation_proposals` | Explainable proposed hygiene work |  | Preserve evidence and current/proposed values. |
| `remediation_decisions` | Human decision audit trail |  | Actor and timestamp must come from the backend/session. |

## Validation

Before relying on the pack:

- Reconcile entity counts and proposal counts against source queries.
- Confirm each planted story has supporting rows, not just a label.
- Run `npm test`, then compare Sample and Live visible values and decision transitions from clean state.
- Verify the runtime role can read governed views and write only approved decision paths.
- Exercise stale proposal and failed-write behavior without losing the reviewer input.
- Run cleanup and confirm no pack-created database, warehouse, role, schema, table, view, stage, or task remains.

## POC-to-production upgrade path

Replace the generated source files with approved identity, HR, directory, and application feeds while preserving the DTO contract. Keep source ingestion and transformation in Snowflake, retain deterministic test fixtures for regression, move writes behind a controlled procedure or workflow with idempotency and authorization, add retention and observability for decisions, validate expected concurrency and scale, and only then enable optional Cortex Search, semantic views, agents, or ontology integrations after their account-level prerequisites and teardown paths are proven.

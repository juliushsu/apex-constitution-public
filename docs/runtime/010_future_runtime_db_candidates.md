# Future Runtime DB Candidates

Status: Blueprint
Version: 0.1
Scope: Candidate future Runtime Layer database tables

## Purpose

This document lists future Runtime Layer database candidates without creating migrations.

The list helps future implementation planning while preserving the current documentation-only boundary.

## Scope

This document names candidate tables or collections and their likely responsibilities. It does not define final schemas, migrations, indexes, RLS, APIs, or production storage.

## Definitions

| Term | Meaning |
| --- | --- |
| DB Candidate | Possible future table, collection, or durable record type. |
| Runtime Persistence | Future storage for execution state, events, ledger, artifacts, feedback, and approvals. |
| Migration | Database change file or applied schema change. No migration is created in this phase. |

## Candidate Tables

Future DB candidates:

1. `runtime_missions`
2. `runtime_tasks`
3. `runtime_agent_runs`
4. `runtime_events`
5. `runtime_execution_ledger`
6. `runtime_artifacts`
7. `runtime_feedback`
8. `runtime_human_approvals`
9. `runtime_representation_requests`
10. `runtime_knowledge_update_proposals`
11. `runtime_fossil_candidates`

## Candidate Responsibilities

| Candidate | Possible responsibility |
| --- | --- |
| `runtime_missions` | Store mission package metadata and mission lifecycle state. |
| `runtime_tasks` | Store Runtime-created tasks derived from missions. |
| `runtime_agent_runs` | Store provider or agent execution attempts and lifecycle state. |
| `runtime_events` | Store event bus records and runtime state transitions. |
| `runtime_execution_ledger` | Store append-only execution audit records. |
| `runtime_artifacts` | Store artifact metadata, hashes, references, and review state. |
| `runtime_feedback` | Store Runtime-to-APEX feedback payloads. |
| `runtime_human_approvals` | Store approval requests, states, decisions, and rationale. |
| `runtime_representation_requests` | Store representation refresh requests and status. |
| `runtime_knowledge_update_proposals` | Store proposed Canonical Knowledge updates for APEX review. |
| `runtime_fossil_candidates` | Store proposed Knowledge Fossil candidates for APEX review. |

## Responsibilities

APEX OS must:

- Approve any future persistence model through governance
- Define which candidate records affect Canonical Knowledge
- Define review policy and retention expectations

Runtime Layer must:

- Own execution-state persistence if implementation is approved
- Keep execution state separate from Canonical Knowledge
- Preserve traceability across missions, tasks, runs, events, ledger, artifacts, feedback, and approvals

## Non-goals

This document does not:

- Create migrations
- Define final database schema
- Define indexes
- Define RLS
- Define APIs
- Define storage engine
- Grant implementation approval

## Relationship To APEX / Runtime / Domain Systems

APEX OS owns governance over whether these candidates become real schema.

Runtime Layer would own the future execution-state records.

Domain systems should not own Runtime persistence rules.

## Future Implementation Notes

Before any candidate becomes a migration, APEX should require:

- RFC
- Architecture review
- Security review
- Data classification
- RLS and permission design
- Retention policy
- Human approval
- Migration rollback plan

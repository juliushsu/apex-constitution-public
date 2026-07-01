# Runtime API Overview

Status: Phase 1B Draft
Version: 0.1
Scope: Runtime API Skeleton overview

## Purpose

The Runtime API Skeleton defines how future clients may interact with APEX Runtime Layer without implementing a server or connecting to a database.

Primary clients may include:

- Future AI project manager / Mission Control
- Codex
- Claude
- Readdy
- Runtime operator tools
- Human review tools

## API Lifecycle

```text
POST /runtime/missions
-> POST /runtime/tasks
-> POST /runtime/agent-runs
-> POST /runtime/events
-> POST /runtime/ledger
-> POST /runtime/artifacts
-> POST /runtime/approvals when required
-> POST /runtime/feedback
```

The API records Runtime state and feedback. It does not own Canonical Knowledge.

## Contract Sources

| API area | Source schema / contract | Future DB mapping |
| --- | --- | --- |
| Mission intake | `mission_package.schema.json` | `runtime_missions` |
| Task | `runtime_task.schema.json` | `runtime_tasks` |
| Agent run | `agent_run.schema.json` | `runtime_agent_runs` |
| Runtime event | `runtime_event.schema.json` | `runtime_events` |
| Execution ledger | `execution_ledger.schema.json` plus Phase 1A-R ledger design | `runtime_execution_ledger` |
| Artifact | `artifact_evidence.schema.json` | `runtime_artifacts` |
| Human approval | `human_approval.schema.json` | `runtime_human_approvals` |
| Feedback | `feedback_to_apex.schema.json` | `runtime_feedback` |

## Global Request Rules

- All POST endpoints must accept `Idempotency-Key`.
- Mutation PATCH endpoints should also accept `Idempotency-Key` when clients retry status or decision changes.
- All responses must include `request_id`.
- API validators must reject unknown enum values.
- API validators must reject direct Canonical Knowledge mutation attempts.
- API validators must require human approval for high-risk or critical mission intake.

## Append-only Rules

`runtime_events` and `runtime_execution_ledger` are append-only API surfaces.

Forbidden:

- `PATCH /runtime/events/{event_id}`
- `DELETE /runtime/events/{event_id}`
- `PATCH /runtime/ledger/{ledger_id}`
- `DELETE /runtime/ledger/{ledger_id}`

Redaction and correction must use:

- `POST /runtime/events` with `redaction.requested`
- `POST /runtime/events` with `redaction.applied`
- `POST /runtime/ledger` with correction or redaction ledger entry

## Mock-only Limitation

This API is a contract skeleton. It has no runtime server, persistence, queue, auth implementation, RLS, deployment, provider integration, or production DB connection.

## Forbidden Operations

The API must not expose operations to:

- Write Canonical Knowledge directly
- Apply DB migrations
- Deploy Runtime
- Publicly export private docs
- Mutate security policy without approval
- Rewrite append-only event or ledger rows
- Delete Runtime audit trace

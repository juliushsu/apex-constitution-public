# Agent Run API

Status: Phase 1B Draft
Version: 0.1
Scope: Agent run endpoint design

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/runtime/agent-runs` | Create an agent run record. |
| `PATCH` | `/runtime/agent-runs/{agent_run_id}/status` | Update agent run lifecycle status. |

## Schema Mapping

- Create request maps to `schemas/runtime/agent_run.schema.json`.
- Future DB table maps to `runtime_agent_runs`.

## POST Request Shape

Required:

- `Idempotency-Key` header
- Agent run body fields from `agent_run.schema.json`

Response:

- `request_id`
- `agent_run_id`
- `mission_id`
- `task_id`
- `state`
- `risk_level`
- `warnings`

## PATCH Status Shape

Request:

- `state`
- `reason`
- `reported_at`
- `completed_at`
- `event_refs`
- `ledger_refs`
- `artifact_refs`

Response:

- `request_id`
- `agent_run_id`
- `previous_state`
- `state`
- `accepted`

## Append-only Relationship

Status updates are allowed only for `runtime_agent_runs`.

Agent run status changes that affect auditability should also append:

- `runtime_event`
- `runtime_execution_ledger`

## Forbidden Operations

Agent Run API must not:

- Let agent providers write ledger entries directly
- Let agent providers mutate Canonical Knowledge
- Skip human approval for high-risk tasks
- Rewrite runtime events or ledger rows

## Mock-only Limitation

No provider is called in Phase 1B.

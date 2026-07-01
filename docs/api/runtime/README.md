# APEX Runtime API

Status: Phase 1B Draft
Version: 0.1
Scope: Runtime API Skeleton design only

## Purpose

This directory defines the mock-only API Skeleton for the future APEX Runtime Layer.

The API lets a future AI project manager or Runtime Layer receive missions, create tasks, create agent runs, append events, append ledger entries, register artifacts, route human approvals, and send feedback to APEX.

## Phase Boundary

Phase 1B is design only.

It does not:

- Connect to a database
- Apply a migration
- Deploy an API server
- Modify production code
- Touch production DB
- Call a CLI provider
- Mutate Canonical Knowledge

## Files

| File | Purpose |
| --- | --- |
| `001_runtime_api_overview.md` | Overall API shape, lifecycle, and guardrails. |
| `002_mission_intake_api.md` | `POST /runtime/missions` and `GET /runtime/missions/{mission_id}`. |
| `003_task_api.md` | `POST /runtime/tasks` and `GET /runtime/tasks/{task_id}`. |
| `004_agent_run_api.md` | `POST /runtime/agent-runs` and `PATCH /runtime/agent-runs/{agent_run_id}/status`. |
| `005_runtime_event_api.md` | `POST /runtime/events` and `GET /runtime/events/{event_id}`. |
| `006_execution_ledger_api.md` | `POST /runtime/ledger` and `GET /runtime/ledger/{ledger_id}`. |
| `007_artifact_api.md` | `POST /runtime/artifacts` and `GET /runtime/artifacts/{artifact_id}`. |
| `008_human_approval_api.md` | `POST /runtime/approvals` and `PATCH /runtime/approvals/{approval_id}/decision`. |
| `009_feedback_to_apex_api.md` | `POST /runtime/feedback` and `GET /runtime/feedback/{feedback_id}`. |
| `010_error_and_idempotency_model.md` | Error envelope, request IDs, idempotency, and conflict behavior. |
| `011_api_security_assumptions.md` | Security, auth, role, and forbidden operation assumptions. |
| `012_phase1c_contract_test_entry_criteria.md` | Entry criteria for Phase 1C contract tests. |

## OpenAPI Draft

OpenAPI draft:

- `openapi/runtime/apex_runtime_api.v0.yaml`

## Core API Rules

- API contracts align to `schemas/runtime`.
- All POST endpoints require `Idempotency-Key`.
- All responses include `request_id`.
- Runtime must not directly modify Canonical Knowledge.
- High-risk or critical missions require human approval.
- Runtime events and execution ledger entries are append-only.
- Redaction and correction must append events and ledger entries; they must not update original event or ledger rows.
- This API is mock-only until DB, RLS, implementation, and deployment are separately approved.

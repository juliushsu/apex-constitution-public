# Human Approval API

Status: Phase 1B Draft
Version: 0.1
Scope: Human approval endpoint design

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/runtime/approvals` | Request human approval. |
| `PATCH` | `/runtime/approvals/{approval_id}/decision` | Record approval decision. |

## Schema Mapping

- Request body maps to `schemas/runtime/human_approval.schema.json`.
- Future DB table maps to `runtime_human_approvals`.

## POST Request Shape

Required:

- `Idempotency-Key` header
- Approval request body fields from `human_approval.schema.json`

Response:

- `request_id`
- `approval_id`
- `mission_id`
- `task_id`
- `state`
- `risk_level`
- `requested`

## PATCH Decision Shape

Request:

- `decision`
- `decision_rationale`
- `reviewed_by_ref`
- `reviewed_at`
- `evidence_refs`

Response:

- `request_id`
- `approval_id`
- `previous_state`
- `state`
- `decision`

## Human Approval Gate

Human approval is required for:

- High-risk mission
- Critical mission
- Production mutation
- Canonical Knowledge update
- Security-sensitive change
- Permission change
- DB migration apply
- Public export
- Destructive redaction
- Owner-only governance change

## Forbidden Operations

Approval API must not:

- Auto-approve high-risk work
- Let agent providers approve their own high-risk work
- Apply migrations
- Mutate Canonical Knowledge
- Delete approval history

## Mock-only Limitation

This endpoint records contract shape only in Phase 1B.

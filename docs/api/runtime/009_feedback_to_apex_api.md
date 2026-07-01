# Feedback To APEX API

Status: Phase 1B Draft
Version: 0.1
Scope: Runtime feedback endpoint design

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/runtime/feedback` | Send Runtime feedback to APEX. |
| `GET` | `/runtime/feedback/{feedback_id}` | Fetch feedback by ID. |

## Schema Mapping

- Request body maps to `schemas/runtime/feedback_to_apex.schema.json`.
- Future DB table maps to `runtime_feedback`.

## POST Request Shape

Required:

- `Idempotency-Key` header
- Feedback body fields from `feedback_to_apex.schema.json`

Response:

- `request_id`
- `feedback_id`
- `mission_id`
- `feedback_type`
- `accepted`
- `representation_update_needed`
- `human_review_status`

## Feedback Semantics

Feedback may propose:

- Knowledge update proposal
- Fossil candidate
- Representation refresh request
- Human approval request
- Approval result
- No-op

Feedback is not Canonical Knowledge.

## Forbidden Operations

Feedback API must not:

- Directly overwrite Canonical Knowledge
- Create Knowledge Crystal records
- Publicly export private knowledge
- Bypass human approval

## Mock-only Limitation

This endpoint does not send feedback to a live APEX service in Phase 1B.

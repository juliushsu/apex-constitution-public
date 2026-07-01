# Runtime Event API

Status: Phase 1B Draft
Version: 0.1
Scope: Runtime event endpoint design

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/runtime/events` | Append a Runtime event. |
| `GET` | `/runtime/events/{event_id}` | Fetch an event by ID. |

## Schema Mapping

- Request body maps to `schemas/runtime/runtime_event.schema.json`.
- Future DB table maps to `runtime_events`.

## POST Request Shape

Required:

- `Idempotency-Key` header
- Runtime event body fields from `runtime_event.schema.json`

Response:

- `request_id`
- `event_id`
- `event_type`
- `event_status`
- `appended`
- `requires_human_review`

## Append-only Behavior

Events are append-only.

The API must not provide:

- `PATCH /runtime/events/{event_id}`
- `DELETE /runtime/events/{event_id}`

## Redaction And Correction

Post-facto redaction must be represented by new events:

- `redaction.requested`
- `redaction.applied`
- `correction.created`

The event payload must point to the original event or ledger using safe refs, such as:

- `redaction_target_event_id`
- `redaction_target_ledger_id`
- payload refs

The original event must not be updated or deleted.

## Human Review Gate

If `risk_signal` is `high` or `critical`, `requires_human_review` must be true.

Security, legal, and production-sensitive redactions should require human approval.

## Mock-only Limitation

This endpoint appends only in contract design. There is no event bus or DB connection in Phase 1B.

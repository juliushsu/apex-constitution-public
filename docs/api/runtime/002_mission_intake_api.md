# Mission Intake API

Status: Phase 1B Draft
Version: 0.1
Scope: Mission intake endpoint design

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/runtime/missions` | Receive an APEX Mission Package into Runtime. |
| `GET` | `/runtime/missions/{mission_id}` | Fetch a mission record by ID. |

## Schema Mapping

- Request body maps to `schemas/runtime/mission_package.schema.json`.
- Future DB table maps to `runtime_missions`.
- Full Mission Package details may remain in `metadata` until package versioning is hardened.

## POST Request Shape

Required:

- `Idempotency-Key` header
- Mission Package body fields from `mission_package.schema.json`

Response:

- `request_id`
- `mission_id`
- `mission_status`
- `approval_required`
- `approval_id`
- `accepted`
- `warnings`

## Human Approval Gate

If `risk_level` is `high` or `critical`, the request must have:

- `human_approval_required: true`
- an approval path through `runtime_human_approvals`
- no execution dispatch until approval is granted

If the payload attempts to bypass approval, return `approval_required`.

## Forbidden Operations

Mission intake must not:

- Mutate Canonical Knowledge
- Create Knowledge Crystal records
- Apply migrations
- Dispatch high-risk work without approval
- Accept forbidden actions that conflict with governance policy

## Idempotency Behavior

The same `Idempotency-Key` with the same mission payload returns the original response.

The same key with a different payload returns `conflict_error`.

## Mock-only Limitation

This endpoint is not connected to DB in Phase 1B.

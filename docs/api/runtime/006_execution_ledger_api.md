# Execution Ledger API

Status: Phase 1B Draft
Version: 0.1
Scope: Execution ledger endpoint design

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/runtime/ledger` | Append an execution ledger entry. |
| `GET` | `/runtime/ledger/{ledger_id}` | Fetch a ledger entry by ID. |

## Schema Mapping

- Request body aligns with `schemas/runtime/execution_ledger.schema.json`.
- Phase 1A DB draft maps to `runtime_execution_ledger`.
- API may expose `ledger_id` while schema currently uses `ledger_entry_id`; clients should treat these as the same logical identifier until schema hardening resolves naming.

## POST Request Shape

Required:

- `Idempotency-Key` header
- Ledger entry body

Response:

- `request_id`
- `ledger_id`
- `mission_id`
- `event_id`
- `appended`
- `correction_of_ledger_id`
- `correction_of_event_id`

## Append-only Behavior

Ledger entries are append-only.

The API must not provide:

- `PATCH /runtime/ledger/{ledger_id}`
- `DELETE /runtime/ledger/{ledger_id}`

## Redaction And Correction

Post-facto redaction must append a correction or redaction ledger entry.

The correction entry must point to the original:

- `correction_of_ledger_id`
- `correction_of_event_id`
- safe metadata refs

The original ledger entry must not be updated or deleted.

## Human Approval Gate

Ledger entries that correct high-risk, critical, security-sensitive, or audit-impacting records should include a human approval ref.

## Mock-only Limitation

This endpoint does not persist ledger entries in Phase 1B.

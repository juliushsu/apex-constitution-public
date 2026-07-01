# Task API

Status: Phase 1B Draft
Version: 0.1
Scope: Runtime task endpoint design

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/runtime/tasks` | Create a Runtime task from a mission. |
| `GET` | `/runtime/tasks/{task_id}` | Fetch a task by ID. |

## Schema Mapping

- Request body maps to `schemas/runtime/runtime_task.schema.json`.
- Future DB table maps to `runtime_tasks`.

## POST Request Shape

Required:

- `Idempotency-Key` header
- Task body fields from `runtime_task.schema.json`

Response:

- `request_id`
- `task_id`
- `mission_id`
- `task_status`
- `requires_human_approval`
- `approval_id`
- `warnings`

## Human Approval Gate

If `risk_level` is `high` or `critical`, the task must set:

- `requires_human_approval: true`
- `approval_id` when approval has been requested

Task dispatch must wait until approval is granted.

## Forbidden Operations

Task API must not:

- Dispatch providers directly
- Write Canonical Knowledge
- Override mission forbidden actions
- Create task dependencies that cannot be resolved
- Rewrite accepted or archived tasks without a future state transition API

## Future DB Mapping

Soft refs:

- `mission_id`
- `parent_task_id`
- `approval_id`
- `depends_on_task_ids`
- `output_artifact_refs`

## Mock-only Limitation

This endpoint validates contract shape only in Phase 1B.

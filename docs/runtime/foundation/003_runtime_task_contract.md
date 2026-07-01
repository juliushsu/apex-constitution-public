# Runtime Task Contract

Status: Foundation Contract
Version: 0.1
Scope: Runtime task contract and lifecycle

## Purpose

This document defines the Runtime Task contract that was missing from Phase 0.5 readiness audit.

A Runtime Task is the unit of execution created by Runtime from a Mission Package. It is not a domain-system business task and does not own Canonical Knowledge.

## Scope

This document defines task fields, lifecycle expectations, ownership, and boundaries. It does not create database tables, migrations, queues, APIs, or code.

## Runtime Task Fields

| Field | Meaning |
| --- | --- |
| `task_id` | Stable Runtime task ID. |
| `mission_id` | Mission that created the task. |
| `parent_task_id` | Parent task, if this is a subtask. Empty string when none. |
| `task_title` | Human-readable task name. |
| `task_goal` | Goal the task should accomplish. |
| `task_type` | Task category such as planning, review, security, QA, documentation, feedback, or representation. |
| `capability_required` | Capabilities required to execute the task. |
| `assigned_provider` | Provider or provider candidate assigned by Runtime. |
| `task_status` | Current lifecycle state. |
| `priority` | Relative priority. |
| `risk_level` | Risk level for the task. |
| `allowed_tools` | Tools allowed for task execution. |
| `forbidden_actions` | Actions forbidden for this task. |
| `input_refs` | Inputs the task may use. |
| `output_artifact_refs` | Artifact refs produced by the task. |
| `depends_on_task_ids` | Tasks that must complete first. |
| `requires_human_approval` | Whether this task is gated. |
| `approval_id` | Approval record if needed. |
| `created_at` | Creation timestamp. |
| `updated_at` | Last update timestamp. |

## Task Status Enum

Allowed values:

- `created`
- `queued`
- `dispatched`
- `running`
- `reported`
- `needs_review`
- `accepted`
- `rejected`
- `failed`
- `cancelled`
- `archived`

## Responsibilities

Runtime Layer may:

- Create task records from accepted missions.
- Queue tasks.
- Dispatch tasks to providers.
- Record task state.
- Link task outputs to artifacts, events, ledger entries, approvals, and feedback.

APEX OS may:

- Define task constraints through mission package and governance policy.
- Evaluate task feedback.
- Reject knowledge mutations that bypass review.

Agents may:

- Execute assigned task scope.
- Report outputs.
- Produce artifact refs.

Agents may not:

- Erase tasks.
- Reassign themselves outside Runtime.
- Mark gated tasks approved.
- Directly mutate Canonical Knowledge.

## Task Type Guidance

Suggested `task_type` values can begin as strings and later become enum values:

- `planning`
- `development`
- `review`
- `security_red_team`
- `security_blue_team`
- `qa`
- `documentation`
- `feedback`
- `knowledge_proposal`
- `fossil_candidate`
- `representation_refresh`
- `release_readiness`

## Relationship To Mission And Agent Run

```text
Mission Package
-> Runtime Task
-> Agent Run
-> Runtime Event
-> Execution Ledger
-> Artifact / Evidence
-> Feedback To APEX
```

## Phase 1A Requirement

Before DB Foundation migration design:

- `runtime_task.schema.json` must exist.
- `runtime_task.example.json` must validate.
- Task status transitions must be defined.
- `task_id` references must be included in the reference model.
- Task dependency semantics must be decided.

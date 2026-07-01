# Artifact And Evidence Contract

Status: Blueprint
Version: 0.1
Scope: Runtime artifact and evidence tracking

## Purpose

This document defines how Runtime Layer tracks artifacts and evidence produced during mission execution.

Artifacts and evidence allow APEX OS to evaluate mission outcomes, knowledge proposals, fossil candidates, approval requests, and representation refresh needs.

## Scope

This document defines artifact fields and evidence linkage. It does not implement storage, hashing, upload, retention, or access control.

## Definitions

| Term | Meaning |
| --- | --- |
| Artifact | File, report, diff, design, log, screenshot, checklist, or structured output produced during execution. |
| Evidence | Artifact or reference used to support review, approval, feedback, or knowledge evolution. |
| Content Hash | Future integrity value used to detect artifact changes. |
| Review Status | Review state of an artifact or evidence item. |

## Required Fields

| Field | Meaning |
| --- | --- |
| `artifact_id` | Stable identifier for artifact. |
| `mission_id` | Mission associated with artifact. |
| `task_id` | Task associated with artifact. |
| `agent_run_id` | Agent run associated with artifact. |
| `artifact_type` | Report, patch, log, screenshot, design, checklist, evidence, diff, or other type. |
| `path_or_ref` | Local path, object reference, URL, or logical reference. |
| `content_hash` | Hash or integrity reference, if available. |
| `created_by_provider` | Provider or agent that created artifact. |
| `created_at` | Creation timestamp. |
| `review_status` | Draft, pending, reviewed, accepted, rejected, superseded, or archived. |
| `linked_event_ids` | Runtime events associated with artifact. |
| `linked_knowledge_refs` | Canonical Knowledge references related to artifact. |
| `linked_fossil_refs` | Knowledge Fossil references related to artifact. |

## Responsibilities

Runtime Layer must:

- Register artifacts produced by providers or humans
- Link artifacts to mission, task, agent run, and events
- Track review status
- Preserve content integrity where possible
- Use artifacts as evidence in feedback and approvals
- Avoid storing secrets or production data dumps as artifacts

APEX OS must:

- Decide whether evidence supports Canonical Knowledge, Knowledge Fossil, representation refresh, or no-op
- Define artifact review requirements for governance and security decisions
- Govern which artifacts may become durable knowledge references

## Artifact Types

Suggested artifact types:

- `report`
- `patch`
- `log`
- `screenshot`
- `design`
- `checklist`
- `test_output`
- `security_finding`
- `review_note`
- `diff`
- `runtime_summary`
- `feedback_packet`

## Evidence Rules

- Evidence should link to source mission and run.
- Evidence should have review status.
- Evidence should not become Canonical Knowledge automatically.
- Evidence used for high-risk approval must remain traceable.
- Evidence containing sensitive data must be redacted or excluded.

## Non-goals

This contract does not:

- Define storage backend
- Define file upload implementation
- Preserve raw secrets
- Replace execution ledger
- Replace Runtime events
- Approve artifacts as Canonical Knowledge

## Relationship To APEX / Runtime / Domain Systems

Runtime Layer tracks artifacts and evidence.

APEX OS evaluates artifacts and evidence as part of knowledge evolution and approval workflow.

Domain systems may be the source or target of artifacts, but they do not define APEX artifact governance.

## Future Implementation Notes

Future implementation should define:

- Artifact registry storage
- Hashing strategy
- Access control
- Redaction pipeline
- Retention policy
- Evidence review UI
- Artifact-to-knowledge linkage model

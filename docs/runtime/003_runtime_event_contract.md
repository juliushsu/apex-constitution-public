# Runtime Event Contract

Status: Blueprint
Version: 0.1
Scope: Runtime event envelope and event taxonomy

## Purpose

This document defines the minimum Runtime event contract.

Runtime events make mission execution traceable, auditable, and eligible for feedback into APEX OS.

## Scope

This contract defines event fields and event types only. It does not implement an event bus, database table, queue, API, or telemetry system.

## Definitions

| Term | Meaning |
| --- | --- |
| Runtime Event | A structured record of a Runtime state transition, observation, or report. |
| Event Type | The semantic category of an event. |
| Event Status | The result state of an event. |
| Risk Signal | Runtime-observed risk that may require review or feedback. |

## Required Fields

| Field | Meaning |
| --- | --- |
| `event_id` | Stable identifier for this event. |
| `mission_id` | Mission that caused or owns the event. |
| `task_id` | Task associated with the event, if any. |
| `agent_run_id` | Agent run associated with the event, if any. |
| `event_type` | Semantic event category. |
| `event_status` | Observed status such as created, accepted, rejected, completed, failed, or pending. |
| `source` | Runtime component, provider, agent, or human action source. |
| `payload` | Structured event-specific data. |
| `artifact_refs` | Artifacts linked to the event. |
| `evidence_refs` | Evidence linked to the event. |
| `risk_signal` | Low, medium, high, critical, or none. |
| `requires_human_review` | Whether this event requires human review. |
| `created_at` | Event timestamp. |

## Required Event Types

Runtime must define at least:

| Event type | Meaning |
| --- | --- |
| `mission.received` | Runtime received an APEX mission package. |
| `mission.accepted` | Runtime accepted the mission into execution state. |
| `mission.rejected` | Runtime rejected the mission due to invalid scope, missing data, or policy conflict. |
| `task.created` | Runtime created a task from the mission. |
| `task.dispatched` | Runtime dispatched a task to an agent or provider. |
| `agent.started` | Agent run started. |
| `agent.reported` | Agent produced a report. |
| `artifact.created` | Artifact or evidence was created or registered. |
| `approval.requested` | Human approval was requested. |
| `approval.granted` | Human approval was granted. |
| `approval.rejected` | Human approval was rejected. |
| `feedback.sent_to_apex` | Runtime sent feedback to APEX OS. |
| `knowledge.proposal_created` | Runtime created a knowledge update proposal. |
| `fossil.candidate_created` | Runtime created a Knowledge Fossil candidate. |
| `representation.refresh_requested` | Runtime requested representation refresh. |
| `security.red_team_flagged` | Red Team flagged a risk. |
| `security.blue_team_reviewed` | Blue Team reviewed a risk or mitigation. |
| `redaction.requested` | Redaction was requested for an existing event, ledger entry, artifact, or evidence reference. |
| `redaction.applied` | Redaction was applied by appending a new trace, without updating or deleting the original append-only row. |
| `correction.created` | Correction was appended to clarify, supersede, or repair an earlier Runtime trace without rewriting it. |

## Responsibilities

Runtime Layer must:

- Emit events for mission, task, agent, approval, artifact, feedback, and security transitions
- Preserve links to mission, task, agent run, artifact, and evidence
- Mark risk signals
- Mark human review requirements
- Avoid hiding failed or rejected states
- Use `redaction.requested`, `redaction.applied`, and `correction.created` for post-facto redaction or correction on append-only records

APEX OS must:

- Consume feedback-relevant events
- Evaluate knowledge proposals and fossil candidates
- Maintain governance over event taxonomy changes

## Non-goals

Runtime events do not:

- Mutate Canonical Knowledge directly
- Replace execution ledger entries
- Replace human approval records
- Define provider-specific internal logs
- Require production event bus implementation in this phase

## Relationship To APEX / Runtime / Domain Systems

Runtime Layer emits events.

APEX OS evaluates events that affect governance, knowledge, representation, approval, or feedback.

Domain systems may be referenced by events but do not control event semantics.

## Future Implementation Notes

Future implementation should define:

- Runtime event JSON schema
- Event ID format
- Event ordering and idempotency
- Retention policy
- Event bus transport
- Redaction rules
- Event-to-ledger linkage
- Event-to-dashboard projections

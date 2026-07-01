# Feedback To APEX Contract

Status: Blueprint
Version: 0.1
Scope: Runtime-to-APEX feedback contract

## Purpose

This document defines how Runtime Layer sends feedback to APEX OS after mission execution, review, artifact collection, or approval events.

Feedback is the only path from Runtime execution state back into APEX knowledge evolution. Feedback does not directly mutate Canonical Knowledge.

## Scope

This contract defines feedback fields and allowed feedback actions. It does not implement APIs, queues, storage, or APEX evaluation workflow.

## Definitions

| Term | Meaning |
| --- | --- |
| Feedback | Runtime-to-APEX report that summarizes execution outcome and suggested next action. |
| Knowledge Update Candidate | Suggested change to Canonical Knowledge that APEX may review. |
| Fossil Candidate | Suggested Knowledge Fossil that APEX may review. |
| Representation Update Needed | Signal that a projection may be stale or incomplete. |
| No-op | Feedback classification where APEX records no knowledge change. |

## Required Fields

| Field | Meaning |
| --- | --- |
| `feedback_id` | Stable identifier for feedback item. |
| `mission_id` | Mission that produced the feedback. |
| `source_runtime_id` | Runtime instance or component that produced feedback. |
| `feedback_type` | Summary, risk, knowledge proposal, fossil candidate, representation request, approval result, or no-op. |
| `summary` | Human-readable feedback summary. |
| `evidence_refs` | Evidence supporting the feedback. |
| `suggested_action` | Runtime's recommendation to APEX. |
| `canonical_update_candidate` | Proposed Canonical Knowledge update, if any. |
| `fossil_candidate` | Proposed Knowledge Fossil, if any. |
| `representation_update_needed` | Whether a representation refresh is needed. |
| `risk_assessment` | Runtime's risk assessment. |
| `human_review_status` | Draft, pending, approved, rejected, needs revision, expired, or superseded. |
| `created_at` | Feedback timestamp. |

## Allowed Feedback Types

| Feedback type | Meaning |
| --- | --- |
| `execution_summary` | Runtime completed or failed a mission and reports outcome. |
| `risk_signal` | Runtime observed risk that APEX should evaluate. |
| `knowledge_update_proposal` | Runtime suggests Canonical Knowledge may need an update. |
| `fossil_candidate` | Runtime suggests rejected, deferred, failed, or obsolete knowledge should be preserved. |
| `representation_refresh_request` | Runtime believes a representation is stale or incomplete. |
| `human_approval_request` | Runtime requests human review. |
| `approval_result` | Runtime reports a human approval outcome. |
| `no_op` | Runtime reports no APEX knowledge change is needed. |

## Responsibilities

Runtime Layer must:

- Send feedback after meaningful mission outcomes
- Link feedback to evidence and ledger records
- Mark whether human review is pending or complete
- Separate summary from suggested Canonical Knowledge changes
- Avoid directly mutating APEX knowledge

APEX OS must:

- Evaluate feedback as Canonical Knowledge, Knowledge Fossil, representation refresh, or no-op
- Require human approval when feedback affects governance or Canonical Knowledge
- Record feedback decision in knowledge evolution history

## Non-goals

Feedback does not:

- Directly update Canonical Knowledge
- Directly publish Knowledge Fossils
- Replace human approval
- Replace the execution ledger
- Replace Runtime events
- Trigger deployment

## Relationship To APEX / Runtime / Domain Systems

Runtime Layer sends feedback.

APEX OS evaluates feedback and owns the resulting knowledge classification.

Domain systems may provide source evidence but do not decide whether feedback becomes Canonical Knowledge.

## Future Implementation Notes

Future implementation should define:

- Feedback JSON schema
- Feedback queue or API
- APEX feedback review UI
- Knowledge proposal workflow
- Fossil candidate workflow
- Representation refresh workflow
- Feedback retention and traceability rules

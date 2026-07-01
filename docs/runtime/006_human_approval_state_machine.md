# Human Approval State Machine

Status: Blueprint
Version: 0.1
Scope: Runtime human approval states

## Purpose

This document defines the minimum human approval state machine for the Runtime Layer.

Human approval makes high-risk mission execution, production mutation, Canonical Knowledge updates, and security-sensitive changes auditable and controllable.

## Scope

This document defines approval states, transitions, and trigger rules. It does not implement approval UI, storage, notifications, or access control.

## Definitions

| Term | Meaning |
| --- | --- |
| Human Approval | Recorded human decision about whether a mission, action, candidate, or update may proceed. |
| Approval Request | Runtime-generated request for human review. |
| High-risk Mission | Mission with high or critical risk, production impact, security sensitivity, or Canonical Knowledge impact. |
| Canonical Knowledge Update | Proposed change to APEX-owned source of truth. |

## States

| State | Meaning |
| --- | --- |
| `draft` | Approval request is being prepared and is not yet ready for human review. |
| `pending_human_review` | Human review is required and waiting. |
| `approved` | Human approved the request. |
| `rejected` | Human rejected the request. |
| `needs_revision` | Human requested changes before a decision. |
| `expired` | Approval request timed out or is no longer valid. |
| `superseded` | Approval request was replaced by a newer request. |

## Required Approval Triggers

Any of the following must enter human approval:

- High-risk mission
- Production mutation
- Canonical Knowledge update
- Security-sensitive change
- Auth, RLS, permission, or secret-handling change
- Deployment candidate
- Cross-project governance propagation
- High or critical residual risk acceptance
- Representation that will drive executive or release decisions

## Responsibilities

Runtime Layer must:

- Create approval requests when mission policy requires them
- Block execution or completion according to approval policy
- Record approval state transitions
- Link approvals to mission, task, agent run, event, artifact, and feedback records
- Send approval results back to APEX

APEX OS must:

- Define approval policy
- Evaluate approval results
- Require review before Canonical Knowledge changes
- Preserve decision rationale and evidence links

Human approver must:

- Approve, reject, request revision, or allow expiration
- Provide rationale for high-risk decisions
- Avoid approving without evidence

## Transition Rules

```text
draft
-> pending_human_review
-> approved
```

```text
draft
-> pending_human_review
-> rejected
```

```text
draft
-> pending_human_review
-> needs_revision
-> pending_human_review
```

```text
pending_human_review
-> expired
```

```text
draft or pending_human_review
-> superseded
```

## Approval Record Fields

Future approval records should include:

- `approval_id`
- `mission_id`
- `task_id`
- `agent_run_id`
- `requested_by`
- `approval_reason`
- `risk_level`
- `state`
- `decision`
- `decision_rationale`
- `evidence_refs`
- `created_at`
- `decided_at`
- `expires_at`

## Non-goals

This state machine does not:

- Grant Runtime authority to approve itself
- Replace APEX approval policy
- Define user authentication
- Implement notification workflows
- Automatically mutate Canonical Knowledge after approval

## Relationship To APEX / Runtime / Domain Systems

APEX OS owns approval policy.

Runtime Layer owns approval state tracking.

Domain systems are affected by approved missions but do not define APEX approval rules.

## Future Implementation Notes

Future implementation should define:

- Approval table or service
- Approver identity and authorization
- Expiration rules
- Conditional approval model
- Audit UI
- Approval-to-feedback mapping
- Policy checks that block unsafe transitions

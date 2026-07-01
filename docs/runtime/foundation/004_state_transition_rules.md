# State Transition Rules

Status: Foundation Contract
Version: 0.1
Scope: Runtime state machines for Phase 1A DB Foundation design

## Purpose

This document defines state transition rules for Runtime Foundation records.

State transitions keep Runtime traceable, prevent unsafe jumps, and define when human approval and Runtime events are required.

## Scope

This document defines allowed transitions, forbidden transitions, terminal states, transition authority, human approval requirements, and event emission expectations. It does not implement state machines.

## Universal Rules

- State values are strings from the enum registry.
- Every material state transition must emit a Runtime Event.
- Human-gated transitions must not complete until approval is granted.
- Terminal states must not transition except to `archived` where allowed or `superseded` where explicitly allowed.
- Agents may report state but Runtime owns state mutation.

## Mission Status State Machine

Allowed states:

- `created`
- `received`
- `accepted`
- `rejected`
- `queued`
- `running`
- `waiting_human_approval`
- `completed`
- `failed`
- `cancelled`
- `archived`
- `superseded`

| From | To | Who can transition | Human approval required | Must emit runtime_event |
| --- | --- | --- | --- | --- |
| `created` | `received` | Runtime Layer | No | Yes, `mission.received` |
| `received` | `accepted` | Runtime Layer | If high risk | Yes, `mission.accepted` |
| `received` | `rejected` | Runtime Layer | No | Yes, `mission.rejected` |
| `accepted` | `queued` | Runtime Layer | No | Yes |
| `queued` | `running` | Runtime Layer | If gated | Yes |
| `running` | `waiting_human_approval` | Runtime Layer | Yes | Yes, `approval.requested` |
| `waiting_human_approval` | `running` | Runtime Layer after approval | Yes | Yes, `approval.granted` |
| `waiting_human_approval` | `rejected` | Human reviewer / Runtime | Yes | Yes, `approval.rejected` |
| `running` | `completed` | Runtime Layer | If mission policy requires final approval | Yes |
| `running` | `failed` | Runtime Layer | No | Yes |
| `created`, `received`, `accepted`, `queued`, `running`, `waiting_human_approval` | `cancelled` | Owner / admin / Runtime operator | If high risk | Yes |
| `completed`, `failed`, `rejected`, `cancelled` | `archived` | Runtime operator | No | Yes |
| Any non-archived state | `superseded` | Owner | Yes for high-risk missions | Yes |

Forbidden transitions:

- `rejected` to `running`
- `failed` to `completed`
- `archived` to any active state
- `completed` to `running`

Terminal states:

- `completed`
- `failed`
- `rejected`
- `cancelled`
- `archived`
- `superseded`

## Task Status State Machine

Allowed states:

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

| From | To | Who can transition | Human approval required | Must emit runtime_event |
| --- | --- | --- | --- | --- |
| `created` | `queued` | Runtime Layer | No | Yes, `task.created` |
| `queued` | `dispatched` | Runtime Layer | If task gated | Yes, `task.dispatched` |
| `dispatched` | `running` | Runtime Layer / provider report | No | Yes, `agent.started` when run starts |
| `running` | `reported` | Agent provider through Runtime | No | Yes, `agent.reported` |
| `reported` | `needs_review` | Runtime Layer | If review policy applies | Yes |
| `needs_review` | `accepted` | Reviewer / Runtime after review | If high risk | Yes |
| `needs_review` | `rejected` | Reviewer / Runtime after review | No | Yes |
| `running`, `reported`, `needs_review` | `failed` | Runtime Layer | No | Yes |
| `created`, `queued`, `dispatched`, `running`, `reported`, `needs_review` | `cancelled` | Runtime operator / owner | If high risk | Yes |
| `accepted`, `rejected`, `failed`, `cancelled` | `archived` | Runtime operator | No | Yes |

Forbidden transitions:

- `created` directly to `running`
- `queued` directly to `reported`
- `accepted` to `running`
- `archived` to any active state

Terminal states:

- `accepted`
- `rejected`
- `failed`
- `cancelled`
- `archived`

## Agent Run Status State Machine

Uses same lifecycle values as task status.

Allowed transitions:

- `created` -> `queued`
- `queued` -> `dispatched`
- `dispatched` -> `running`
- `running` -> `reported`
- `reported` -> `needs_review`
- `needs_review` -> `accepted`
- `needs_review` -> `rejected`
- `running` -> `failed`
- `reported` -> `failed`
- `created`, `queued`, `dispatched`, `running`, `reported`, `needs_review` -> `cancelled`
- `accepted`, `rejected`, `failed`, `cancelled` -> `archived`

Forbidden transitions:

- `created` directly to `running`
- `queued` directly to `reported`
- `accepted` to `running`
- `failed` to `accepted`
- `archived` to any active state

Terminal states:

- `accepted`
- `rejected`
- `failed`
- `cancelled`
- `archived`

Who can transition:

- Runtime Layer may transition runs from `created` through `archived`.
- Agent providers may report progress and output through Runtime.
- Agent providers cannot directly set `accepted`, `rejected`, `cancelled`, or `archived`.
- Reviewer / Runtime may move `needs_review` to `accepted` or `rejected`.

Human approval required:

- Required when a high-risk run moves from `needs_review` to `accepted`.
- Required when run output affects Canonical Knowledge, security, production, or approval-gated representation.

Runtime Event requirement:

- Every transition from `dispatched`, `running`, `reported`, `needs_review`, `accepted`, `rejected`, `failed`, or `cancelled` must emit Runtime Event and ledger entry.

## Human Approval State Machine

Allowed states:

- `draft`
- `pending_human_review`
- `approved`
- `rejected`
- `needs_revision`
- `expired`
- `superseded`

Allowed transitions:

- `draft` -> `pending_human_review`
- `pending_human_review` -> `approved`
- `pending_human_review` -> `rejected`
- `pending_human_review` -> `needs_revision`
- `needs_revision` -> `pending_human_review`
- `pending_human_review` -> `expired`
- `draft` -> `superseded`
- `pending_human_review` -> `superseded`

Forbidden transitions:

- `approved` -> `pending_human_review`
- `rejected` -> `approved`
- `expired` -> `approved`
- `superseded` -> active states

Terminal states:

- `approved`
- `rejected`
- `expired`
- `superseded`

Who can transition:

- Runtime Layer creates draft and pending requests.
- Reviewer can approve, reject, or request revision.
- Owner can supersede.
- Runtime may expire based on policy.

Every transition must emit Runtime Event.

## Feedback Status State Machine

Allowed states:

- `draft`
- `ready_to_send`
- `sent_to_apex`
- `accepted_by_apex`
- `rejected_by_apex`
- `needs_revision`
- `no_op`
- `archived`
- `superseded`

Allowed transitions:

- `draft` -> `ready_to_send`
- `ready_to_send` -> `sent_to_apex`
- `sent_to_apex` -> `accepted_by_apex`
- `sent_to_apex` -> `rejected_by_apex`
- `sent_to_apex` -> `needs_revision`
- `needs_revision` -> `ready_to_send`
- `sent_to_apex` -> `no_op`
- `accepted_by_apex`, `rejected_by_apex`, `no_op` -> `archived`
- Any non-archived state -> `superseded`

Forbidden transitions:

- `draft` directly to `accepted_by_apex`
- `ready_to_send` directly to `accepted_by_apex`
- `rejected_by_apex` to `accepted_by_apex`
- `archived` to any active state

Who can transition:

- Runtime Layer may create `draft`, move to `ready_to_send`, and send feedback.
- APEX OS may classify feedback as accepted, rejected, needs revision, or no-op.
- Owner may supersede feedback.

Human approval required:

- Required before `sent_to_apex` when feedback proposes Canonical Knowledge, fossil durability, security risk acceptance, or representation changes used for decisions.

Runtime Event requirement:

- Every transition from `ready_to_send` onward must emit Runtime Event.

Terminal states:

- `accepted_by_apex`
- `rejected_by_apex`
- `no_op`
- `archived`
- `superseded`

## Fossil Candidate Status State Machine

Allowed states:

- `rejected`
- `deferred`
- `obsolete`
- `speculative`
- `superseded`
- `reactivation_candidate`

These are classification states, not workflow states. A future fossil review workflow should add separate review states.

Allowed transitions:

- `speculative` -> `deferred`
- `deferred` -> `reactivation_candidate`
- `reactivation_candidate` -> `superseded`
- `rejected` -> `reactivation_candidate` only with human approval
- `obsolete` -> `reactivation_candidate` only with human approval
- Any non-durable candidate -> `superseded`

Forbidden transitions:

- Any status directly to Canonical Knowledge
- `superseded` to active fossil statuses
- `reactivation_candidate` to accepted Canonical Knowledge without APEX review

Terminal states:

- `superseded`
- Durable fossil adoption should be represented by a future review workflow, not by these classification states.

Who can transition:

- Runtime Layer may propose initial classification.
- APEX OS may evaluate classification.
- Human reviewer must approve reactivation candidate classification and durable fossil adoption.

Human approval required:

- Required for `reactivation_candidate`.
- Required before any fossil becomes durable APEX knowledge.

Runtime Event requirement:

Every transition must emit Runtime Event and Knowledge Evolution feedback.

## Representation Request Status State Machine

Allowed states:

- `requested`
- `accepted`
- `rejected`
- `queued`
- `refreshing`
- `refreshed`
- `stale`
- `failed`
- `superseded`
- `archived`

Allowed transitions:

- `requested` -> `accepted`
- `requested` -> `rejected`
- `accepted` -> `queued`
- `queued` -> `refreshing`
- `refreshing` -> `refreshed`
- `refreshing` -> `failed`
- `refreshed` -> `stale`
- `stale` -> `requested`
- Any non-archived state -> `superseded`
- Terminal states -> `archived`

Forbidden transitions:

- `requested` directly to `refreshing`
- `rejected` to `refreshed`
- `failed` to `refreshed` without returning to `queued` or `refreshing`
- `archived` to any active state

Terminal states:

- `refreshed`
- `rejected`
- `failed`
- `superseded`
- `archived`

Who can transition:

- Runtime Layer may create `requested`.
- Representation Engine may accept, reject, queue, refresh, mark refreshed, mark stale, or fail.
- Owner may supersede.

Human approval required:

- Required when the representation drives executive, release, governance, or human-gate decisions.

Runtime Event requirement:

Every transition must emit Runtime Event.

## Phase 1A Requirement

Before DB Foundation migration design, these state machines must be reviewed for:

- DB representation
- API transition rules
- UI state chips and filters
- Runtime event emission
- Human approval gates

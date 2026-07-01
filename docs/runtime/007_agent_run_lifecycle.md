# Agent Run Lifecycle

Status: Blueprint
Version: 0.1
Scope: Runtime agent run lifecycle states

## Purpose

This document defines how Runtime Layer should track an agent run from creation through archival.

The lifecycle ensures every agent action is traceable to mission, task, event, ledger, artifact, approval, and feedback records.

## Scope

This document defines lifecycle states and transition expectations. It does not implement agent execution, providers, queues, or database tables.

## Definitions

| Term | Meaning |
| --- | --- |
| Agent Run | A single Runtime-managed execution attempt by an AI agent, provider, or human-assisted capability provider. |
| Provider | Tool, model, IDE, CLI, AI product, or human-assisted service that performs a capability. |
| Reported | State where an agent has returned output or status to Runtime. |
| Archived | Final retained state after completion, failure, rejection, or cancellation. |

## States

| State | Meaning |
| --- | --- |
| `created` | Runtime created an agent run record. |
| `queued` | Agent run is waiting for dispatch. |
| `dispatched` | Runtime dispatched the run to a provider or agent. |
| `running` | Provider or agent is actively working. |
| `reported` | Provider or agent returned output, status, or error. |
| `needs_review` | Output requires review before acceptance. |
| `accepted` | Output was accepted under policy. |
| `rejected` | Output was rejected. |
| `failed` | Run failed due to error or unmet execution condition. |
| `cancelled` | Run was stopped before completion. |
| `archived` | Run is retained as closed history. |

## Responsibilities

Runtime Layer must:

- Create an agent run only from an accepted mission or approved task
- Track lifecycle state
- Emit Runtime events for meaningful transitions
- Write execution ledger entries
- Link artifacts and evidence
- Request human approval when required
- Send feedback to APEX when run outcomes matter

APEX OS must:

- Define policy for allowed agents and providers
- Define capability requirements
- Evaluate feedback from agent run outcomes

Providers must:

- Execute within assigned scope
- Report output or failure
- Avoid changing Canonical Knowledge
- Avoid bypassing Runtime state tracking

## Suggested Transitions

```text
created
-> queued
-> dispatched
-> running
-> reported
-> needs_review
-> accepted
-> archived
```

Failure path:

```text
created
-> queued
-> dispatched
-> running
-> failed
-> archived
```

Rejected path:

```text
reported
-> needs_review
-> rejected
-> archived
```

Cancelled path:

```text
created / queued / dispatched / running
-> cancelled
-> archived
```

## Required Links

Each agent run should link to:

- `mission_id`
- `task_id`
- Runtime events
- Ledger entries
- Artifact references
- Evidence references
- Approval requests, if any
- Feedback records

## Non-goals

The lifecycle does not:

- Define provider-specific execution protocol
- Authorize unsafe work
- Replace task lifecycle
- Replace human approval
- Replace security review
- Store Canonical Knowledge

## Relationship To APEX / Runtime / Domain Systems

APEX OS defines capability and governance constraints.

Runtime Layer owns agent run lifecycle state.

Domain systems may be affected by outputs only through approved mission flow.

## Future Implementation Notes

Future implementation should define:

- Agent run table or service
- Provider adapter state mapping
- Retry and cancellation policy
- Timeout policy
- Error taxonomy
- Review routing
- Run archival and retention rules

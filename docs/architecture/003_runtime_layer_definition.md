# Runtime Layer Definition

Status: Blueprint
Version: 0.1
Scope: APEX Runtime Layer concept

## Purpose

This document defines the middle layer between APEX OS and tool-facing execution.

The existing AI project manager is not permanently named in this phase. Until naming is approved, it should be called the Runtime Layer or APEX Runtime Layer.

## Scope

This document defines runtime responsibilities and boundaries. It does not implement runtime services, database tables, APIs, queues, or UI.

## Definitions

| Term | Meaning |
| --- | --- |
| Runtime Layer | The middle layer that owns execution state and coordinates approved missions. |
| Mission Dispatch | Turning an approved APEX mission package into assigned executable work. |
| Execution Ledger | Append-only record of actions, inputs, outputs, tools, decisions, and status transitions. |
| Runtime State Machine | The allowed state transitions for missions, tasks, approvals, artifacts, and agent runs. |
| Event Bus | Future mechanism for moving state changes between runtime components and APEX OS. |

## Responsibilities

The Runtime Layer is responsible for:

1. Mission dispatch
2. Execution ledger
3. Agent status
4. Task queue
5. Observation
6. Telemetry
7. Execution report intake
8. Human approval state
9. Artifact tracking
10. Runtime state machine
11. Event bus
12. Feedback to APEX

## Runtime State Examples

Suggested runtime states:

- Draft mission
- Waiting approval
- Approved
- Queued
- Running
- Waiting provider
- Waiting human gate
- Review pending
- Security review pending
- QA pending
- Candidate
- Completed
- Failed
- Rejected
- Superseded

## Runtime Inputs

The Runtime Layer should receive:

- APEX mission package
- Approved task scope
- Capability requirements
- Human gate rules
- Security baseline
- Representation requirements
- Ledger requirements
- Domain system target

## Runtime Outputs

The Runtime Layer should return:

- Execution ledger entries
- Agent status
- Artifact references
- Execution report
- Approval state changes
- Telemetry summaries
- Provider results
- Feedback candidates

## Non-goals

The Runtime Layer does not:

- Own APEX governance
- Own Canonical Knowledge
- Decide product constitution changes
- Replace human approval
- Become a provider-specific wrapper
- Own domain business logic
- Directly bypass APEX policy

## Relationship To APEX / Runtime / Domain Systems

APEX OS sends approved missions and governance policy to the Runtime Layer.

The Runtime Layer tracks and coordinates execution state.

Providers perform scoped work through the Runtime Layer.

Domain systems receive governed changes or analysis only through approved workflows.

## Future Implementation Notes

Future Runtime Layer implementation will likely need:

- Mission package schema
- Task queue model
- Execution ledger schema
- Event bus protocol
- Artifact registry
- Approval state machine
- Provider adapter contracts
- Telemetry redaction policy
- Feedback event contract to APEX OS

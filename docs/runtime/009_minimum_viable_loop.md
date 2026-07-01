# Minimum Viable Loop

Status: Blueprint
Version: 0.1
Scope: Smallest governed APEX OS to Runtime Layer loop

## Purpose

This document defines the smallest closed loop needed for APEX OS and Runtime Layer to work together in a governed, traceable, reviewable way.

The loop turns human intent into a mission, mission into runtime execution, execution into evidence, and evidence into APEX evaluation.

## Scope

This document defines a process blueprint only. It does not implement workflow engines, queues, APIs, UI, provider calls, or database tables.

## Definitions

| Term | Meaning |
| --- | --- |
| Human Goal | Human intent that APEX OS converts into a governed mission. |
| APEX Mission Package | Contract payload from APEX OS to Runtime Layer. |
| Runtime Task | Runtime-created unit of execution derived from a mission. |
| Agent Run | Runtime-managed execution attempt by an agent or provider. |
| Feedback To APEX | Runtime report that APEX evaluates as Canonical Knowledge, Knowledge Fossil, representation refresh, approval request, or no-op. |

## Loop

```text
Human Goal
-> APEX Mission Package
-> Runtime Layer receives mission
-> Runtime creates task / agent run
-> Agent executes
-> Runtime records execution ledger
-> Runtime collects artifact / evidence
-> Human approval if required
-> Runtime sends feedback to APEX
-> APEX evaluates as Canonical Knowledge / Knowledge Fossil / no-op
```

## Step Responsibilities

| Step | Owner | Output |
| --- | --- | --- |
| Human Goal | Human | Intent, constraint, approval expectation. |
| APEX Mission Package | APEX OS | Governed mission package. |
| Runtime receives mission | Runtime Layer | `mission.received` event. |
| Runtime creates task / agent run | Runtime Layer | Task, agent run, `task.created`, possible `task.dispatched`. |
| Agent executes | Provider through Runtime Layer | Run output or failure. |
| Runtime records ledger | Runtime Layer | Execution ledger entries. |
| Runtime collects artifact / evidence | Runtime Layer | Artifact and evidence records. |
| Human approval if required | Human through Runtime state | Approval state and event. |
| Runtime sends feedback | Runtime Layer | Feedback payload to APEX OS. |
| APEX evaluates | APEX OS | Canonical update, fossil candidate acceptance, representation refresh, or no-op. |

## Minimum Required Records

The loop requires at least:

- Mission package
- Runtime event
- Task record candidate
- Agent run record candidate
- Execution ledger entry
- Artifact or evidence reference, when output exists
- Human approval state, when required
- Feedback to APEX record

## Human Approval In The Loop

Human approval is required when:

- Mission risk is high or critical
- Production mutation is involved
- Canonical Knowledge update is proposed
- Security-sensitive change is involved
- Approval policy requires review

Runtime tracks approval state. APEX owns approval policy.

## APEX Evaluation Outcomes

APEX may evaluate feedback as:

| Outcome | Meaning |
| --- | --- |
| Canonical Knowledge | Feedback supports an approved update to current source of truth. |
| Knowledge Fossil | Feedback should preserve rejected, deferred, obsolete, failed, or speculative knowledge. |
| Representation refresh | Feedback indicates a projection is stale or incomplete. |
| Human approval request | Feedback requires human decision before adoption. |
| No-op | Feedback requires no APEX knowledge change. |

## Non-goals

The minimum loop does not:

- Automate deployment
- Modify production systems
- Create migrations
- Connect live providers
- Approve its own work
- Mutate Canonical Knowledge from Runtime
- Replace future full workflow design

## Relationship To APEX / Runtime / Domain Systems

APEX OS governs the mission and evaluates feedback.

Runtime Layer manages execution state and traceability.

Domain systems may be affected only through approved, governed work.

## Future Implementation Notes

Future implementation should define:

- End-to-end sequence diagram
- Runtime API or queue handoff
- State persistence
- Approval UI
- Feedback review UI
- Error and retry handling
- Dashboard projection of loop state

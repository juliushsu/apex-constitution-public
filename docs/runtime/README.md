# APEX Runtime Bridge

Status: Blueprint
Version: 0.1
Scope: Minimum bridge contract between APEX OS and the Runtime Layer

## Purpose

This directory defines the minimum governed bridge between APEX OS and the Runtime Layer.

The goal is to let the current AI project manager evolve into the APEX Runtime Layer later, without changing application code, database schema, deployment, or production systems in this phase.

## Scope

These documents define contracts only:

- Mission package
- Runtime event
- Execution ledger
- Feedback to APEX
- Human approval state machine
- Agent run lifecycle
- Artifact and evidence records
- Minimum viable loop
- Future Runtime DB candidates

## Core Boundary

APEX OS owns:

- Governance
- Canonical Knowledge
- Knowledge Fossils
- Representation rules
- Capability registry
- Approval policy

Runtime Layer owns:

- Execution state
- Mission dispatch
- Task queue
- Agent runs
- Event bus
- Telemetry
- Execution ledger
- Artifact tracking
- Feedback reporting

Runtime Layer must not directly mutate Canonical Knowledge.

## Runtime Output Limits

Runtime Layer may produce only:

1. Feedback event
2. Knowledge update proposal
3. Fossil candidate
4. Representation refresh request
5. Human approval request

## Minimum Viable Loop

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

## Document Map

| Document | Purpose |
| --- | --- |
| `001_apex_runtime_bridge_overview.md` | Defines the bridge boundary and minimum closed loop. |
| `002_mission_package_contract.md` | Defines APEX-to-Runtime mission package fields. |
| `003_runtime_event_contract.md` | Defines Runtime event envelope and required event types. |
| `004_execution_ledger_contract.md` | Defines append-only execution ledger expectations. |
| `005_feedback_to_apex_contract.md` | Defines Runtime-to-APEX feedback payload. |
| `006_human_approval_state_machine.md` | Defines approval states and high-risk approval rules. |
| `007_agent_run_lifecycle.md` | Defines agent run lifecycle states and transitions. |
| `008_artifact_and_evidence_contract.md` | Defines artifact and evidence tracking contract. |
| `009_minimum_viable_loop.md` | Defines the smallest end-to-end governed loop. |
| `010_future_runtime_db_candidates.md` | Lists future DB candidates without creating migrations. |

## Non-goals

This phase does not:

- Implement Runtime Layer code
- Create database migrations
- Deploy a service
- Call a CLI
- Connect an AI provider
- Connect production systems
- Rename the AI project manager permanently
- Allow Runtime Layer to mutate Canonical Knowledge

## Future Implementation Notes

Future implementation requires a separate RFC, security review, human approval, and migration plan before any runtime database, API, UI, CLI, or provider integration work begins.

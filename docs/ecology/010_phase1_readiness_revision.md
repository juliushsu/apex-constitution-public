# Phase 1 Readiness Revision

Status: Readiness Revision
Version: 0.F
Scope: Phase 1 readiness after ecology canonicalization

## Purpose

This document revises Phase 1 readiness after defining APEX as an Adaptive AI Engineering Ecology.

## Readiness Judgment

APEX may still proceed to Phase 1A DB Foundation design.

However, Phase 1A should remain limited to foundational Runtime persistence and contract validation. Phase 0.F has drafted the first adaptive ecology schemas, but those schemas should be hardened and reviewed before adaptive loop implementation.

## Must Be DB First

The following should remain Phase 1A DB Foundation priorities:

- `runtime_missions`
- `runtime_tasks`
- `runtime_agent_runs`
- `runtime_events`
- `runtime_execution_ledger`
- `runtime_artifacts`
- `runtime_feedback`
- `runtime_human_approvals`
- `runtime_fossil_candidates`

These are needed to preserve Experience and traceability.

## Should Delay DB

Delay DB implementation for:

- Canonical Knowledge / Knowledge Crystal table
- Environment Snapshot table
- Self-Improvement Proposal table
- Representation projection artifacts
- Red/Blue dedicated findings tables
- Analysis Record table

Reason:

The ecology vocabulary is now defined, and first schema drafts exist for environment snapshots, observation events, crystal candidates, and self-improvement proposals. These still need review policy, state rules, retention policy, UI mental model, and Runtime workflow before persistence.

## Phase 0.F Schema Drafts

Drafted in Phase 0.F:

- `environment_snapshot.schema.json`
- `knowledge_crystal_candidate.schema.json`
- `self_improvement_proposal.schema.json`
- `observation_event.schema.json`

Also consider:

- `analysis_record.schema.json`
- `red_blue_review.schema.json`

## Should Do Docs Or Hardening First

Before adding DB tables or adaptive automation, harden docs and contracts for:

- Knowledge Crystal candidate review workflow
- Environment Snapshot model
- Observation Event model
- Self-Improvement proposal policy
- Red/Blue review record model
- Analysis record and confidence model
- Representation projection lifecycle

## Phase 1A Revision

Original Phase 1A DB Foundation remains valid if constrained:

- Build persistence foundation for Experience traceability.
- Do not implement Knowledge Crystal table yet.
- Do not implement adaptive self-improvement yet.
- Do not automate reactivation yet.
- Do not let Runtime mutate Canonical Knowledge.

## Future Schema Decision

| Future schema | Needed before Phase 1A? | Recommendation |
| --- | --- | --- |
| `environment_snapshot.schema.json` | No | Draft exists; harden before Observed Loop / Stage 4 persistence. |
| `knowledge_crystal_candidate.schema.json` | No | Draft exists; harden before Knowledge Crystal workflow persistence. |
| `self_improvement_proposal.schema.json` | No | Draft exists; harden before Adaptive Loop / Stage 5 persistence. |
| `observation_event.schema.json` | No | Draft exists; harden before Runtime observation intake expands beyond `runtime_event`. |

## Revised Implementation Order

Recommended:

```text
Phase 1A: DB Foundation for Experience traceability
-> Phase 1B: Runtime API Skeleton
-> Phase 1C: Contract Test Harness
-> Phase 1D: Mission Intake
-> Ecology schema hardening: observation, environment, crystal candidate, self-improvement
-> Phase 1E: Execution Ledger
-> Phase 1F: Human Approval
-> Phase 1G: Feedback to APEX
-> Phase 1H: Knowledge Fossil Candidate Flow
-> Phase 1I: Representation Request Flow
-> Phase 1J: Runtime Dashboard MVP
-> Later: Observed Loop and Adaptive Loop
```

## Remaining Guardrails

- No DB migration until Phase 1A design is approved.
- No application code in this phase.
- No deployment.
- No provider calls.
- Human approval remains required for restricted self-improvement.

## Final Recommendation

Proceed to Phase 1A DB Foundation design only after human approval.

Do not implement adaptive ecology automation until ecology schema drafts, docs, approvals, and Runtime observation contracts are reviewed and hardened.

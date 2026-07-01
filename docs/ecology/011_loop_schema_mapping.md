# Loop Schema Mapping

Status: Future Contract Mapping
Version: 0.F
Scope: Mapping Loop Engineering concepts to ecology schema drafts

## Purpose

This document maps the APEX Loop Engineering sequence to the Phase 0.F ecology schema drafts.

The loop remains:

```text
Observe
-> Record Experience
-> Analyze
-> Distill
-> Crystallize
-> Represent
-> Approve
-> Act
-> Observe again
```

## Required Ecology Mapping

| Schema | Ecology material | Loop role |
| --- | --- | --- |
| Observation Event | Experience | Captures observed signals before analysis. |
| Environment Snapshot | Environment | Records the conditions under which a judgment, mission, error, success, or fossil was valid. |
| Knowledge Crystal Candidate | Distillation / Crystallization | Converts analyzed Experience into a candidate for stable, governed knowledge. |
| Self Improvement Proposal | Adaptive Loop | Proposes bounded improvements without executing restricted actions. |

## Loop Stage To Schema

| Loop stage | Primary schema | Notes |
| --- | --- | --- |
| Observe | `observation_event` | Runtime, agents, Git, CI, deployment, UI, security, legal, business, representation, and humans may emit observations. |
| Record Experience | `observation_event`, Runtime `runtime_event`, Runtime `execution_ledger`, Runtime `artifact_evidence` | Observation Event does not replace Runtime Event; it normalizes ecology-facing signals. |
| Analyze | Runtime `feedback_to_apex`, future `analysis_record` | Analysis may cite observations and environment snapshots. |
| Distill | `knowledge_crystal_candidate`, Runtime `knowledge_update_proposal` | Distillation extracts reusable and governable knowledge candidates. |
| Crystallize | `knowledge_crystal_candidate` plus future Canonical Knowledge workflow | Acceptance requires governance review and human approval where required. |
| Represent | Runtime `representation_refresh_request` | Accepted candidates may trigger representation refresh. |
| Approve | Runtime `human_approval` | High-risk, canonical, production, security, export, or permission changes require human approval. |
| Act | Runtime mission/task/agent contracts | Runtime acts only inside approved scope. |
| Observe again | `observation_event`, `environment_snapshot` | Outcomes become new Experience and may update environment context. |

## Runtime Contract Relationship

The new ecology schemas complement the existing Runtime Bridge:

- `observation_event` extends Experience intake beyond mission events.
- `environment_snapshot` provides context for why a decision was valid at a given time.
- `knowledge_crystal_candidate` sits between analysis/distillation and Canonical Knowledge.
- `self_improvement_proposal` lets the adaptive loop propose changes while preserving approval boundaries.

## Message Flow

```text
observation_event
-> feedback_to_apex / analysis
-> knowledge_crystal_candidate or fossil_candidate
-> representation_refresh_request when accepted or changed
-> self_improvement_proposal when the loop itself should improve
-> human_approval before restricted action
```

## Guardrails

- Observation is not approval.
- Environment context is not permission.
- Crystal candidate is not Canonical Knowledge.
- Self-improvement proposal is not execution authority.
- Runtime may propose; APEX evaluates; humans approve restricted changes.

## Non-goals

This document does not define DB migrations, application code, deployment steps, or provider execution.

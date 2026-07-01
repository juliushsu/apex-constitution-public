# Ecology To Runtime Mapping

Status: Canonical Mapping
Version: 0.F
Scope: Mapping ecology materials to Runtime contracts and future schemas

## Purpose

This document maps APEX ecology materials to current Runtime contracts, Phase 0.F ecology schema drafts, and future schemas.

## Mapping Table

| Ecology material | Runtime / future mapping | Readiness |
| --- | --- | --- |
| Experience | `runtime_events`, `runtime_execution_ledger`, `runtime_artifacts`, `observation_event` | Current Runtime schemas exist; Phase 0.F ecology observation schema exists. |
| Analysis | `feedback_to_apex`, `human_review`, `red_blue_review` | Feedback and approval exist; Red/Blue dedicated schemas are future work. |
| Distillation | `knowledge_update_proposal`, `knowledge_crystal_candidate` | Current Runtime proposal schema exists; Phase 0.F crystal candidate schema exists. |
| Knowledge Crystal | Future `canonical_knowledge` table / docs | Candidate schema exists; canonical table remains future work. |
| Knowledge Fossil | `fossil_candidate` | Current schema exists. |
| Representation | `representation_refresh_request` | Current schema exists. |
| Environment | `environment_snapshot` | Phase 0.F ecology schema exists. |
| Self-Improvement | `self_improvement_proposal` | Phase 0.F ecology schema exists. |

## Required Phase 0.F Mapping

| Ecology schema | Required mapping |
| --- | --- |
| Observation Event | Observation Event -> Experience |
| Environment Snapshot | Environment Snapshot -> Environment |
| Knowledge Crystal Candidate | Knowledge Crystal Candidate -> Distillation / Crystallization |
| Self Improvement Proposal | Self Improvement Proposal -> Adaptive Loop |

## Current Schema Coverage

Covered now:

- `runtime_event.schema.json`
- `execution_ledger.schema.json`
- `artifact_evidence.schema.json`
- `feedback_to_apex.schema.json`
- `human_approval.schema.json`
- `knowledge_update_proposal.schema.json`
- `fossil_candidate.schema.json`
- `representation_refresh_request.schema.json`
- `runtime_task.schema.json`
- `environment_snapshot.schema.json`
- `observation_event.schema.json`
- `knowledge_crystal_candidate.schema.json`
- `self_improvement_proposal.schema.json`

## Additional Future Schema Candidates

Phase 0.F has drafted the first ecology loop schemas. Additional future schemas to consider:

- `analysis_record.schema.json`
- `red_blue_review.schema.json`
- `canonical_knowledge.schema.json`

## Mapping Rules

- Experience records are not Knowledge Crystals.
- Analysis records are not approval.
- Distillation creates candidates.
- Knowledge Crystals require validation and approval.
- Fossils preserve trace, not secrets.
- Representations project crystals and must not become independent truth.
- Environment changes can trigger reactivation.
- Self-improvement proposals require approval for restricted actions.

## Non-goals

This mapping does not:

- Create DB tables
- Implement Runtime observation
- Implement Representation Engine
- Implement self-improvement automation

## Future Implementation Notes

Phase 1A should continue with DB Foundation for existing Runtime records. Phase 0.F ecology schemas should inform later observation, environment, crystallization, and adaptive-loop implementation, but they do not authorize DB migration or automation.

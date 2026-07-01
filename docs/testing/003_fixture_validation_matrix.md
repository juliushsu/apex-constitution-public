# Fixture Validation Matrix

Status: Test Specification
Version: 0.1
Scope: Runtime fixture validation matrix

## Purpose

This document defines the expected validation relationship between each fixture and schema.

## Scope

This matrix is a test specification only. It does not implement validation.

## Matrix

| Fixture | Schema | Expected result | Future execution point | Notes |
| --- | --- | --- | --- | --- |
| `fixtures/runtime/mission_package.example.json` | `schemas/runtime/mission_package.schema.json` | Pass | CI and Runtime mission intake | High-risk mission should require human approval. |
| `fixtures/runtime/runtime_task.example.json` | `schemas/runtime/runtime_task.schema.json` | Pass | CI, Runtime mission intake, and task dispatch | Runtime task should preserve mission, approval, tool, dependency, and artifact refs. |
| `fixtures/runtime/runtime_event.example.json` | `schemas/runtime/runtime_event.schema.json` | Pass | CI and agent report intake | Event type must be known. |
| `fixtures/runtime/execution_ledger.example.json` | `schemas/runtime/execution_ledger.schema.json` | Pass | CI and agent report intake | Ledger must link mission, task, run, event, artifact, and approval refs. |
| `fixtures/runtime/feedback_to_apex.example.json` | `schemas/runtime/feedback_to_apex.schema.json` | Pass | CI and before feedback to APEX | Feedback must not directly mutate Canonical Knowledge. |
| `fixtures/runtime/human_approval.example.json` | `schemas/runtime/human_approval.schema.json` | Pass | CI and before human approval | Approval state and decision must be valid. |
| `fixtures/runtime/agent_run.example.json` | `schemas/runtime/agent_run.schema.json` | Pass | CI and agent report intake | Agent run lifecycle state must be valid. |
| `fixtures/runtime/artifact_evidence.example.json` | `schemas/runtime/artifact_evidence.schema.json` | Pass | CI and agent report intake | Review status must be valid. |
| `fixtures/runtime/knowledge_update_proposal.example.json` | `schemas/runtime/knowledge_update_proposal.schema.json` | Pass | CI and before feedback to APEX | Must require human review before Canonical Knowledge mutation. |
| `fixtures/runtime/fossil_candidate.example.json` | `schemas/runtime/fossil_candidate.schema.json` | Pass | CI and before feedback to APEX | Must include original idea, rejection reason, limitations, and reactivation condition. |
| `fixtures/runtime/representation_refresh_request.example.json` | `schemas/runtime/representation_refresh_request.schema.json` | Pass | CI and before feedback to APEX | Must link to Canonical Knowledge refs. |

## Cross-Fixture Traceability Checks

Future tests should verify:

- All fixtures in the same scenario share `mission_id`.
- `runtime_task.example.json` uses canonical task ID prefix and links back to mission input.
- `runtime_event.example.json` references the same mission and run as `agent_run.example.json`.
- `execution_ledger.example.json` references an event and artifact.
- `feedback_to_apex.example.json` references evidence.
- `knowledge_update_proposal.example.json` is referenced by feedback.
- `fossil_candidate.example.json` preserves a rejected idea rather than accepted truth.
- `representation_refresh_request.example.json` links to source Canonical Knowledge refs.

## Execution Point Summary

| Execution point | Fixtures used |
| --- | --- |
| CI | All fixtures. |
| Runtime mission intake | Mission package and Runtime task fixtures. |
| Agent report intake | Runtime event, agent run, execution ledger, artifact/evidence fixtures. |
| Before human approval | Human approval fixture plus evidence-bearing fixtures. |
| Before feedback to APEX | Feedback, knowledge proposal, fossil candidate, representation request fixtures. |

## Non-goals

This matrix does not:

- Define fixture generation
- Add negative fixtures
- Add test runner code
- Require Runtime persistence

## Future Implementation Notes

Future CI should fail if a fixture exists without a schema, a schema exists without fixture coverage, or `schema_index.md` loses the mapping.

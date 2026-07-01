# Knowledge Fossil Validation Tests

Status: Test Specification
Version: 0.1
Scope: Knowledge Fossil candidate validation tests

## Purpose

This document defines tests for Knowledge Fossil candidates.

Fossil tests ensure rejected, deferred, obsolete, speculative, superseded, and reactivation-candidate ideas are preserved with enough context to support future re-evaluation.

## Scope

This document defines future tests for `fossil_candidate.schema.json`. It does not implement fossil storage or review workflows.

## Required Completeness Tests

Future tests should verify each fossil candidate includes:

- `fossil_candidate_id`
- `mission_id`
- `source_event_ids`
- `original_idea`
- `status`
- `reason_not_adopted`
- `historical_context`
- `technical_limitation`
- `legal_limitation`
- `ethical_limitation`
- `business_limitation`
- `future_reactivation_condition`
- `related_canonical_knowledge_refs`
- `source_artifact_refs`
- `reviewed_by_human`
- `created_at`

## Status Tests

Valid statuses:

- `rejected`
- `deferred`
- `obsolete`
- `speculative`
- `superseded`
- `reactivation_candidate`

Invalid statuses should fail.

## Policy Tests

Future tests should assert:

- Fossil candidate does not become Canonical Knowledge automatically.
- Fossil candidate has at least one source event.
- Fossil candidate has a reason not adopted.
- Fossil candidate has a future reactivation condition.
- Fossil candidate links to source artifacts when available.
- Fossil candidate records `reviewed_by_human`.
- Fossil candidate does not contain secrets or production data dumps.

## Feedback Gate Tests

Before feedback to APEX, Runtime should verify:

- Fossil candidate validates against schema
- Source event refs are present
- Source artifact refs are present where evidence exists
- Status is valid
- Human review status is represented in the related feedback payload

## Negative Tests

Future negative tests should reject:

- Missing `reason_not_adopted`
- Missing `future_reactivation_condition`
- Missing `historical_context`
- Empty `source_event_ids`
- Status `accepted`
- Additional property `canonical_truth`
- `reviewed_by_human` as a string instead of boolean

## Non-goals

Fossil tests do not:

- Decide whether a fossil is important
- Approve fossil adoption
- Reactivate fossils automatically
- Replace APEX knowledge review

## Future Implementation Notes

Future CI should include fossil-specific negative fixtures because fossil completeness is a knowledge quality requirement, not only a JSON shape requirement.

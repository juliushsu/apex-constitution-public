# Negative Test Cases

Status: Test Specification
Version: 0.1
Scope: Required invalid Runtime contract tests

## Purpose

This document defines negative test cases that future contract tests should reject.

Negative tests prove that the Runtime contract harness blocks malformed, unsafe, opaque, or untraceable payloads.

## Scope

This document defines invalid test scenarios only. It does not create invalid fixture files or test code.

## Required Negative Cases

| Case ID | Target schema | Mutation | Expected failure |
| --- | --- | --- | --- |
| NEG-001 | Mission package | Remove `mission_id`. | Missing required field. |
| NEG-002 | Mission package | Set `risk_level` to `urgent`. | Invalid enum value. |
| NEG-003 | Mission package | Set `created_at` to `tomorrow`. | Invalid timestamp shape. |
| NEG-004 | Mission package | Add `direct_canonical_write: true`. | Forbidden additional property. |
| NEG-005 | Mission package | Set `risk_level: high` and `human_approval_required: false`. | Policy failure: high-risk mission blocking. |
| NEG-006 | Runtime event | Set `event_type` to `canonical.mutated`. | Invalid enum and mutation-prevention failure. |
| NEG-007 | Runtime event | Set `risk_signal` to `severe`. | Invalid enum value. |
| NEG-008 | Runtime event | Remove `requires_human_review` from high-risk event. | Missing required field or policy failure. |
| NEG-009 | Execution ledger | Remove `event_id`. | Missing traceability field. |
| NEG-010 | Execution ledger | Add unredacted secret-like payload. | Sensitive data policy failure. |
| NEG-011 | Feedback to APEX | Set `canonical_update_candidate` and `human_review_status: approved` without approval evidence. | Approval policy failure. |
| NEG-012 | Feedback to APEX | Add `apply_canonical_update: true`. | Forbidden additional property and mutation-prevention failure. |
| NEG-013 | Human approval | Set `state` to `auto_approved`. | Invalid enum value. |
| NEG-014 | Human approval | Set `state: approved` and `decision: none`. | State-decision consistency failure. |
| NEG-015 | Agent run | Set `state` to `deployed`. | Invalid lifecycle enum. |
| NEG-016 | Agent run | Omit `mission_id`. | Missing traceability field. |
| NEG-017 | Artifact/evidence | Set `review_status` to `done`. | Invalid enum value. |
| NEG-018 | Artifact/evidence | Omit `content_hash`. | Missing required field. |
| NEG-019 | Knowledge proposal | Set `requires_human_review: false`. | Canonical Knowledge mutation prevention failure. |
| NEG-020 | Fossil candidate | Remove `reason_not_adopted`. | Fossil completeness failure. |
| NEG-021 | Fossil candidate | Remove `future_reactivation_condition`. | Fossil completeness failure. |
| NEG-022 | Fossil candidate | Set `status` to `accepted`. | Invalid fossil status. |
| NEG-023 | Representation refresh | Set `representation_type` to `sales`. | Invalid enum value. |
| NEG-024 | Representation refresh | Omit `source_canonical_knowledge_refs`. | Projection consistency failure. |

## Policy Negative Cases

Future policy tests should reject:

- Runtime payloads that directly mutate Canonical Knowledge
- Runtime feedback that marks a knowledge proposal approved without human approval
- High-risk missions without human approval requirement
- Security-sensitive events without human review
- Agent reports with no ledger entry
- Artifact evidence with no event linkage
- Fossil candidates with no source artifact or source event
- Representation requests with no Canonical Knowledge source

## Execution Point Mapping

| Execution point | Negative cases |
| --- | --- |
| CI | All negative cases. |
| Runtime mission intake | NEG-001 through NEG-005. |
| Agent report intake | NEG-006 through NEG-010 and NEG-015 through NEG-018. |
| Before human approval | NEG-013 and NEG-014. |
| Before feedback to APEX | NEG-011, NEG-012, NEG-019 through NEG-024. |

## Non-goals

This document does not:

- Create invalid fixtures
- Implement a negative test runner
- Define exact assertion syntax
- Execute security scanners

## Future Implementation Notes

Future implementation should store negative fixtures under a clearly marked path such as `fixtures/runtime/invalid/` and ensure invalid fixtures never get mistaken for canonical examples.

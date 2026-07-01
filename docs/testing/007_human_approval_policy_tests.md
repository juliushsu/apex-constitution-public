# Human Approval Policy Tests

Status: Test Specification
Version: 0.1
Scope: Human approval policy test cases

## Purpose

This document defines tests that ensure Runtime respects APEX human approval policy.

Human approval tests prevent high-risk or governance-sensitive changes from silently moving through Runtime.

## Scope

This document defines future approval policy tests only. It does not implement approval UI, authentication, notifications, or persistence.

## Required Approval Cases

Future tests should require human approval for:

- High-risk mission
- Critical-risk mission
- Production mutation
- Canonical Knowledge update
- Security-sensitive change
- Auth, RLS, permission, or secret-handling change
- Deployment candidate
- Cross-project governance propagation
- High or critical residual risk acceptance
- Representation that drives executive, release, governance, or human-gate decisions

## Positive Tests

| Test | Expected result |
| --- | --- |
| High-risk mission with approval flag | Runtime accepts mission into `pending_human_review` or approved gated path. |
| Knowledge proposal with human review pending | Runtime sends proposal as pending, not accepted truth. |
| Approved human approval record | Runtime may proceed only within approved scope. |
| Needs revision approval state | Runtime blocks completion until revised. |
| Expired approval state | Runtime blocks or requires new approval. |

## Negative Tests

| Test | Expected result |
| --- | --- |
| High-risk mission with `human_approval_required: false` | Reject at mission intake. |
| Canonical Knowledge update with no approval | Reject before feedback to APEX. |
| Security-sensitive event with `requires_human_review: false` | Reject before continuation. |
| Approval state `auto_approved` | Reject invalid enum. |
| Approval state `approved` with no rationale | Reject policy check for high-risk decisions. |

## Execution Point Mapping

| Execution point | Approval checks |
| --- | --- |
| Runtime mission intake | High-risk and production mutation approval requirement. |
| Agent report intake | Security-sensitive event review requirement. |
| Before human approval | Evidence, risk, state, and decision fields. |
| Before feedback to APEX | Approval status for knowledge proposal, fossil adoption, and representation update. |
| CI | Static policy tests using fixtures and negative cases. |

## Non-goals

Approval tests do not:

- Authenticate approvers
- Define organizational roles
- Replace Review Board process
- Auto-approve low-risk work
- Mutate Canonical Knowledge

## Future Implementation Notes

Future implementation should separate schema validation from approval policy validation. A payload can be schema-valid and still policy-invalid.

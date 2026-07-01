# Representation Consistency Tests

Status: Test Specification
Version: 0.1
Scope: Representation refresh and projection consistency tests

## Purpose

This document defines tests that keep APEX representations synchronized with Canonical Knowledge.

Representations are projections, not independent sources of truth.

## Scope

This document defines future tests for representation refresh requests and projection consistency. It does not implement the Representation Engine or dashboard UI.

## Representation Types

Valid representation types:

- `machine`
- `developer`
- `human_manager`
- `executive`

## Required Tests

Future tests should verify:

- Representation refresh request validates against schema.
- `representation_type` is valid.
- `source_canonical_knowledge_refs` is present and non-empty.
- `reason` explains why refresh is needed.
- `target_audience` is present.
- `refresh_priority` is valid.
- Refresh requests do not create independent facts.
- Refresh requests do not mutate Canonical Knowledge.

## Projection Consistency Tests

Future projection tests should verify:

- Machine representation links to source Canonical Knowledge refs.
- Developer representation links to source Canonical Knowledge refs.
- Human / Manager representation links to source Canonical Knowledge refs.
- Executive representation links to source Canonical Knowledge refs.
- Representation metadata includes freshness or version in future implementations.
- Stale representation is marked stale or refresh requested.

## Execution Point Mapping

| Execution point | Representation checks |
| --- | --- |
| CI | Representation schema and fixture validation. |
| Runtime mission intake | Mission representation requirements use known representation types. |
| Agent report intake | Agent output that changes representation state must request refresh. |
| Before human approval | Decision-driving views must be sourced from Canonical Knowledge refs. |
| Before feedback to APEX | Refresh request must be valid and traceable. |

## Negative Tests

Future negative tests should reject:

- Unknown representation type
- Empty source Canonical Knowledge refs
- Refresh request with no reason
- Request that includes independent truth fields
- Executive representation update with no human review when used for decision gates

## Non-goals

Representation tests do not:

- Render UI
- Validate visual design quality
- Create dashboards
- Replace Visual Intelligence review
- Approve Canonical Knowledge updates

## Future Implementation Notes

When the Representation Engine exists, these tests should include source-to-projection consistency checks and stale-view invalidation checks.

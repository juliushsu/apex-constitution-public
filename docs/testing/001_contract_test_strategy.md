# Contract Test Strategy

Status: Test Specification
Version: 0.1
Scope: Runtime contract test strategy

## Purpose

This document defines the overall Runtime contract test strategy.

APEX contract tests should protect traceability, governance boundaries, schema conformance, approval policy, and Knowledge Evolution integrity.

## Scope

This strategy covers future test types and execution points. It does not implement a test runner, CI workflow, runtime validation code, or provider adapter code.

## Test Layers

| Layer | Purpose | Example checks |
| --- | --- | --- |
| Schema contract | Payload shape must match canonical JSON Schema. | Required fields, types, enums, additional properties. |
| Fixture contract | Example fixtures must remain valid examples. | Every fixture validates against its matching schema. |
| Policy contract | Runtime behavior must respect APEX governance. | Human approval required, high-risk blocking, mutation prevention. |
| Traceability contract | Runtime outputs must link to mission, task, event, run, artifact, evidence, approval, and feedback. | ID references present and consistent. |
| Adapter contract | Agent adapters must accept and return payloads that match Runtime schemas. | Mission input compatibility and report output compatibility. |
| Knowledge contract | Feedback must enter APEX as proposal, fossil candidate, representation request, approval request, or no-op. | No direct Canonical Knowledge mutation. |

## Required Coverage

The future harness should cover:

- Schema validation
- Fixture validation
- Missing required fields
- Invalid enum values
- Invalid timestamp shape
- Forbidden additional properties
- Human approval required cases
- High-risk mission blocking
- Canonical Knowledge mutation prevention
- Fossil candidate completeness
- Representation projection consistency
- Agent adapter input/output compatibility

## Execution Point Mapping

| Execution point | Required tests |
| --- | --- |
| CI | Schema validation, fixture validation, negative tests, schema index consistency, contract drift checks. |
| Runtime receives mission | Mission package schema, risk policy, allowed tools, forbidden actions, human approval requirement, Canonical Knowledge mutation prevention. |
| Agent reports | Runtime event schema, agent run lifecycle, execution ledger, artifact/evidence schema, adapter output shape. |
| Before human approval | Approval state schema, evidence references, high-risk gating, decision-state constraints. |
| Before feedback to APEX | Feedback schema, knowledge proposal schema, fossil candidate schema, representation refresh schema, traceability checks. |

## Pass Criteria

Contract tests pass when:

- All canonical fixtures validate against schemas
- Invalid payloads fail for the expected reason
- High-risk mission examples require approval
- Runtime outputs never directly mutate Canonical Knowledge
- Feedback payloads route knowledge changes as proposals
- Fossil candidates contain required historical and limitation context
- Representation refresh requests link to Canonical Knowledge refs
- Agent adapters preserve mission and run traceability

## Failure Handling

Failures should be classified as:

- Contract drift
- Schema violation
- Fixture regression
- Policy violation
- Traceability gap
- Approval gap
- Knowledge mutation risk
- Adapter incompatibility

## Non-goals

The contract strategy does not:

- Decide provider selection
- Execute provider calls
- Validate business correctness of domain systems
- Replace human approval
- Add database persistence
- Deploy Runtime

## Future Implementation Notes

Future implementation should make CI strict for schemas and fixtures first. Runtime policy tests should become blocking only after an approved Runtime implementation exists.

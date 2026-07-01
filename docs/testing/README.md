# Runtime Contract Testing

Status: Test Specification
Version: 0.1
Scope: APEX Runtime Contract test harness planning

## Purpose

This directory defines the test strategy for APEX Runtime contracts.

The goal is to give the APEX ecosphere an early immune system: not to block evolution, but to prevent non-contractual, opaque, or untraceable mutations from entering Runtime.

## Scope

This phase is documentation and test specification only. It does not add application code, test runner code, CI configuration, database migrations, deployment, or provider execution.

## Test Coverage

The Runtime contract test harness should cover:

1. Schema validation
2. Fixture validation
3. Missing required fields
4. Invalid enum values
5. Invalid timestamp shape
6. Forbidden additional properties
7. Human approval required cases
8. High-risk mission blocking
9. Canonical Knowledge mutation prevention
10. Fossil candidate completeness
11. Representation projection consistency
12. Agent adapter input/output compatibility

## Document Map

| Document | Purpose |
| --- | --- |
| `001_contract_test_strategy.md` | Overall testing strategy and responsibility split. |
| `002_runtime_schema_validation_plan.md` | How schemas and fixtures should be validated. |
| `003_fixture_validation_matrix.md` | Matrix mapping fixtures, schemas, expected result, and execution gate. |
| `004_negative_test_cases.md` | Required invalid payload tests. |
| `005_ci_contract_gate_design.md` | Future CI gate design. |
| `006_agent_adapter_contract_tests.md` | Provider and adapter input/output contract tests. |
| `007_human_approval_policy_tests.md` | Human approval policy test cases. |
| `008_knowledge_fossil_validation_tests.md` | Knowledge Fossil completeness and safety tests. |
| `009_representation_consistency_tests.md` | Representation projection consistency tests. |
| `010_future_implementation_notes.md` | Future implementation boundaries and sequence. |

## Execution Points

| Execution point | Test responsibility |
| --- | --- |
| CI | Validate schemas, fixtures, negative cases, schema index consistency, and contract drift. |
| Runtime mission intake | Validate mission package, risk policy, allowed tools, forbidden actions, and human approval requirement. |
| Agent report intake | Validate agent run, runtime event, artifact/evidence, execution ledger, and adapter output shape. |
| Before human approval | Validate evidence completeness, approval state, high-risk blocking, and mutation-prevention policy. |
| Before feedback to APEX | Validate feedback payload, knowledge proposal, fossil candidate, representation refresh request, and traceability. |

## Non-goals

This specification does not:

- Implement tests
- Add CI workflows
- Add runtime validators
- Add adapter code
- Create DB tables
- Create migrations
- Deploy anything
- Call AI, CLI, IDE, GitHub, Cloudflare, Supabase, or other providers

## Contract Sources

The test harness should treat these as canonical inputs:

- `schemas/runtime/*.schema.json`
- `fixtures/runtime/*.example.json`
- `docs/runtime/schema_index.md`
- `docs/runtime/*.md`
- `docs/architecture/*.md`

## Future Implementation Notes

Future implementation should start with a lightweight schema validator in CI, then add Runtime mission-intake validation, agent adapter validation, approval preflight validation, and feedback-to-APEX validation.

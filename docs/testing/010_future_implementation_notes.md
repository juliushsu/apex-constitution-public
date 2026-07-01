# Future Implementation Notes

Status: Test Specification
Version: 0.1
Scope: Future Runtime contract test implementation notes

## Purpose

This document describes how the Runtime contract test harness should be implemented later, after APEX approves moving beyond documentation.

## Scope

This document is planning only. It does not add test code, CI config, runtime code, database migrations, deployment, or provider calls.

## Implementation Sequence

Recommended future sequence:

1. Add local JSON Schema validation script.
2. Add CI gate for schema syntax and fixture validation.
3. Add schema index consistency test.
4. Add negative fixture suite.
5. Add policy validator for high-risk and approval cases.
6. Add Runtime mission-intake validator.
7. Add agent adapter fake-provider contract tests.
8. Add feedback-to-APEX preflight validator.
9. Add representation consistency checks.
10. Add Knowledge Fossil quality checks.

## Future Test Locations

Possible future locations:

- `tests/contracts/runtime/`
- `fixtures/runtime/invalid/`
- `scripts/validate_runtime_contracts.*`
- `.github/workflows/runtime-contracts.yml`

These paths are candidates only. This phase does not create them.

## Future CI Stages

Future CI may run:

- JSON parse check
- Schema syntax check
- Positive fixture validation
- Negative fixture validation
- Schema index mapping check
- Policy check
- Traceability check
- Sensitive string scan

## Runtime Integration Points

Future Runtime implementation should validate:

- Mission packages at receive time
- Agent reports at report intake time
- Human approval payloads before approval decision
- Feedback payloads before sending to APEX
- Knowledge proposals and fossil candidates before APEX review queue insertion
- Representation refresh requests before projection refresh

## Agent Adapter Integration Points

Future adapter implementation should validate:

- Input mission package
- Provider output envelope
- Runtime event output
- Ledger output
- Artifact/evidence output
- Feedback output
- Forbidden action handling

## Governance Requirements

Before implementation, APEX should require:

- RFC
- Architecture review
- Security review
- Human approval
- CI failure policy
- Runtime failure policy
- Secret redaction policy
- Invalid fixture quarantine policy

## Non-goals

Future implementation planning does not:

- Grant implementation approval
- Define final language or framework
- Define final CI provider
- Create DB schema
- Call live providers
- Deploy Runtime

## Acceptance Boundary

This Phase 0.4 deliverable is complete when the testing specification exists, covers required contract risks, and clearly states where future tests should run.

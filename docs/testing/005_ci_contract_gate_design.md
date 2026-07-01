# CI Contract Gate Design

Status: Test Specification
Version: 0.1
Scope: Future CI contract gate design

## Purpose

This document defines how future CI should enforce Runtime contract integrity.

CI should catch schema drift, fixture drift, malformed contracts, invalid examples, and missing test coverage before Runtime or agent adapters consume changes.

## Scope

This document describes future CI gates only. It does not add CI workflow files or run provider tools.

## CI Gates

| Gate | Purpose | Blocking |
| --- | --- | --- |
| JSON syntax gate | Ensure schemas and fixtures parse as JSON. | Yes |
| Schema syntax gate | Ensure schemas are valid JSON Schema documents. | Yes |
| Fixture validation gate | Ensure each canonical fixture validates against its schema. | Yes |
| Negative test gate | Ensure invalid payloads fail for expected reasons. | Yes |
| Schema index gate | Ensure every schema and fixture is mapped in `docs/runtime/schema_index.md`. | Yes |
| Enum drift gate | Ensure required enum values remain present. | Yes |
| Approval policy gate | Ensure high-risk and Canonical Knowledge mutation cases require approval. | Yes |
| Traceability gate | Ensure mission, task, run, event, ledger, artifact, approval, and feedback references are present where required. | Yes |
| Sensitive string gate | Ensure fixtures do not contain secrets, tokens, private keys, or production data. | Yes |

## Future CI Inputs

CI should inspect:

- `schemas/runtime/*.schema.json`
- `fixtures/runtime/*.example.json`
- Future invalid fixtures
- `docs/runtime/schema_index.md`
- `docs/testing/*.md`

## Required CI Assertions

CI should assert:

- Every schema has one canonical fixture
- Every fixture has one canonical schema
- Every schema is mapped in the schema index
- Every fixture is mapped in the schema index
- All positive fixtures pass validation
- All negative fixtures fail validation
- `risk_level` and `risk_signal` enums include `none`, `low`, `medium`, `high`, `critical`
- Human approval state enum includes all approved states
- Agent run lifecycle enum includes all approved states
- Fossil status enum includes all approved states
- Representation type enum includes `machine`, `developer`, `human_manager`, `executive`

## CI Exit Policy

Future CI should fail closed:

- Unknown schema: fail
- Unknown fixture: fail
- Invalid fixture: fail
- Missing schema index mapping: fail
- Missing approval rule on high-risk examples: fail
- Runtime direct Canonical Knowledge mutation field: fail

## Non-goals

CI contract gates do not:

- Run Runtime
- Deploy Runtime
- Call providers
- Validate domain business behavior
- Create database migrations
- Replace human approval

## Future Implementation Notes

The first CI implementation can be a local schema validation script plus fixture map check. Later gates can add cross-reference integrity, negative fixtures, and policy assertions.

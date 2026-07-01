# Phase 1C Contract Test Entry Criteria

Status: Phase 1B Draft
Version: 0.1
Scope: Entry criteria for Phase 1C Contract Test Harness

## Purpose

This document defines what must be true before Phase 1C contract tests are implemented.

## Entry Criteria

Phase 1C may begin when:

- Runtime API docs exist.
- OpenAPI draft exists.
- Every endpoint has request and response shape.
- Every POST endpoint has `Idempotency-Key`.
- Every response includes `request_id`.
- Error model includes all required codes.
- Append-only behavior is documented for events and ledger.
- Redaction/correction flow uses append-only events and ledger entries.
- Human approval gate is documented for high-risk and critical actions.
- Forbidden operations are listed.
- Future DB table mapping is documented.
- Mock-only limitation is explicit.

## Future Contract Tests

Future tests should verify:

- OpenAPI parses.
- Required headers exist on POST endpoints.
- Response schemas include `request_id`.
- Error envelope includes required codes.
- High-risk mission without human approval returns `approval_required`.
- Event/ledger patch/delete operations are absent.
- Redaction uses appended event and ledger contracts.
- Canonical Knowledge mutation endpoints are absent.

## Not Required Before Phase 1C

Phase 1C does not require:

- Applied migration
- Live database
- Runtime server
- Deployment
- Provider calls
- Production credentials

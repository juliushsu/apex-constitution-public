# Phase 1A DB Foundation Entry Criteria

Status: Foundation Gate
Version: 0.1
Scope: Entry criteria before Phase 1A DB Foundation design

## Purpose

This document defines what must be true before APEX enters Phase 1A DB Foundation design.

This is a readiness gate for design. It is not approval to create migrations.

## Entry Criteria

| Criterion | Required evidence | Status after Phase 0.6 |
| --- | --- | --- |
| Runtime task schema exists | `schemas/runtime/runtime_task.schema.json` | Expected complete after Phase 0.6. |
| Runtime task fixture exists | `fixtures/runtime/runtime_task.example.json` | Expected complete after Phase 0.6. |
| Enum registry complete | `docs/runtime/foundation/001_enum_registry.md` | Expected complete after Phase 0.6. |
| ID model defined | `docs/runtime/foundation/002_canonical_id_and_reference_model.md` | Expected complete after Phase 0.6. |
| Reference principles defined | `docs/runtime/foundation/002_canonical_id_and_reference_model.md` | Expected complete after Phase 0.6. |
| State transitions defined | `docs/runtime/foundation/004_state_transition_rules.md` | Expected complete after Phase 0.6. |
| Append-only policy defined | `docs/runtime/foundation/005_append_only_ledger_policy.md` | Expected complete after Phase 0.6. |
| Redaction policy defined | `docs/runtime/foundation/006_retention_and_redaction_policy.md` | Expected complete after Phase 0.6. |
| Permission assumptions defined | `docs/runtime/foundation/007_runtime_permission_and_rls_assumptions.md` | Expected complete after Phase 0.6. |
| Fixtures validate | Local schema-to-fixture validation evidence | Required before Phase 1A. |
| Sensitive string scan clean | Targeted scan over foundation docs, runtime schemas, and fixtures | Required before Phase 1A. |
| No DB migration yet | Git/file review confirms no migration was created | Required before Phase 1A. |

## Phase 1A May Start When

Phase 1A DB Foundation design may start when:

- The task contract closes the `runtime_tasks` blocker.
- Enum registry is accepted as the source of enum truth.
- ID and reference model is accepted as a design input.
- State transitions are accepted as design input.
- Append-only and redaction policies are accepted as design input.
- Permission and RLS assumptions are accepted as design input.
- All canonical fixtures validate.
- Sensitive string scan is clean.
- Human confirms DB design may begin.

## Phase 1A Must Not Do Yet

Phase 1A entry does not authorize:

- Creating migrations
- Applying migrations
- Writing application code
- Deploying Runtime
- Calling providers
- Writing production data
- Implementing RLS
- Creating real DB tables

## Remaining Phase 1A Design Questions

Before migration creation, Phase 1A must decide:

- DB table shape
- Enum storage strategy
- FK vs soft-ref strategy
- RLS policy
- Retention and redaction implementation
- Migration rollback plan
- API and queue handoff assumptions
- Test harness gate ordering

## Entry Gate Decision

Recommended gate outcome after Phase 0.6:

`mostly_ready_for_phase_1a_design`

Not ready for:

- Migration
- Runtime implementation
- Provider adapter implementation
- Deployment

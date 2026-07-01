# Runtime Schema Validation Plan

Status: Test Specification
Version: 0.1
Scope: Runtime schema and fixture validation plan

## Purpose

This document defines how Runtime JSON Schemas and fixtures should be validated in future CI and Runtime implementations.

## Scope

This plan covers validation expectations for the schema and fixture files. It does not add validator code or dependencies.

## Schema Inventory

Future validation should cover:

- `schemas/runtime/mission_package.schema.json`
- `schemas/runtime/runtime_task.schema.json`
- `schemas/runtime/runtime_event.schema.json`
- `schemas/runtime/execution_ledger.schema.json`
- `schemas/runtime/feedback_to_apex.schema.json`
- `schemas/runtime/human_approval.schema.json`
- `schemas/runtime/agent_run.schema.json`
- `schemas/runtime/artifact_evidence.schema.json`
- `schemas/runtime/knowledge_update_proposal.schema.json`
- `schemas/runtime/fossil_candidate.schema.json`
- `schemas/runtime/representation_refresh_request.schema.json`

## Fixture Inventory

Future validation should cover:

- `fixtures/runtime/mission_package.example.json`
- `fixtures/runtime/runtime_task.example.json`
- `fixtures/runtime/runtime_event.example.json`
- `fixtures/runtime/execution_ledger.example.json`
- `fixtures/runtime/feedback_to_apex.example.json`
- `fixtures/runtime/human_approval.example.json`
- `fixtures/runtime/agent_run.example.json`
- `fixtures/runtime/artifact_evidence.example.json`
- `fixtures/runtime/knowledge_update_proposal.example.json`
- `fixtures/runtime/fossil_candidate.example.json`
- `fixtures/runtime/representation_refresh_request.example.json`

## Validation Rules

The validator should check:

- Valid JSON syntax
- Schema syntax
- Required fields
- Type correctness
- Enum correctness
- ISO 8601 timestamp shape for timestamp fields
- Forbidden additional properties
- Array item types
- Minimum required array length where specified
- Fixture-to-schema match

## Runtime Intake Validation

When Runtime receives a mission, it should validate:

- `mission_package.schema.json`
- `runtime_task.schema.json`
- `risk_level`
- `human_approval_required`
- `allowed_tools`
- `forbidden_actions`
- `canonical_knowledge_refs`
- `representation_requirements`
- `acceptance_criteria`

## Agent Report Validation

When an agent reports, Runtime should validate:

- `runtime_event.schema.json`
- `agent_run.schema.json`
- `runtime_task.schema.json`
- `execution_ledger.schema.json`
- `artifact_evidence.schema.json`

## Feedback Validation

Before feedback goes to APEX, Runtime should validate:

- `feedback_to_apex.schema.json`
- `knowledge_update_proposal.schema.json`, when present
- `fossil_candidate.schema.json`, when present
- `representation_refresh_request.schema.json`, when present

## Approval Validation

Before human approval, Runtime should validate:

- `human_approval.schema.json`
- Evidence references exist
- Risk level is represented
- Approval state is valid
- Decision fields match state expectations

## Non-goals

This plan does not:

- Choose a JSON Schema validator
- Add package dependencies
- Write validation scripts
- Add CI files
- Create Runtime middleware

## Future Implementation Notes

Future implementation should use a standards-compliant JSON Schema validator and should fail closed when a payload cannot be validated.

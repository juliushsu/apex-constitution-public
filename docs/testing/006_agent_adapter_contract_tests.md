# Agent Adapter Contract Tests

Status: Test Specification
Version: 0.1
Scope: Future agent adapter input/output compatibility tests

## Purpose

This document defines contract tests for future agent adapters.

Agent adapters should translate Runtime missions into provider work and translate provider reports back into Runtime events, ledger entries, artifacts, and feedback without breaking traceability or governance.

## Scope

This document covers adapter contract expectations only. It does not implement adapters or call providers.

## Adapter Input Tests

Future adapter input tests should verify:

- Adapter receives a valid `mission_package.schema.json` payload.
- Adapter receives only allowed tools.
- Adapter receives forbidden actions and preserves them.
- Adapter receives capability requirements.
- Adapter receives acceptance criteria.
- Adapter receives risk level and approval flags.
- Adapter does not receive secrets.
- Adapter cannot receive direct Canonical Knowledge write permission.

## Adapter Output Tests

Future adapter output tests should verify adapter reports produce:

- Valid `runtime_event.schema.json`
- Valid `agent_run.schema.json`
- Valid `execution_ledger.schema.json`
- Valid `artifact_evidence.schema.json`, when artifacts exist
- Valid `feedback_to_apex.schema.json`, when feedback is sent

## Compatibility Tests

| Test | Expected behavior |
| --- | --- |
| Mission ID preservation | Adapter output keeps the original `mission_id`. |
| Task ID preservation | Adapter output links to Runtime-created `task_id`. |
| Agent run linkage | Events, ledger, and artifacts link to `agent_run_id`. |
| Forbidden action preservation | Adapter reports refusal if provider tries forbidden action. |
| Risk propagation | High or critical risk remains visible in output. |
| Approval propagation | Output marks human review when required. |
| Artifact evidence linkage | Artifact output links to events and ledger entries. |
| Provider neutrality | Output records provider identity without making provider a governance owner. |

## Agent Report Intake Tests

When an agent reports, Runtime should validate:

- Event type is allowed
- Agent run state transition is valid
- Ledger entry exists
- Artifact refs are present when output artifacts exist
- Risk signal is valid
- Feedback is not sent without evidence refs
- Canonical Knowledge is not mutated directly

## Non-goals

These tests do not:

- Evaluate provider intelligence
- Call provider APIs
- Test UI
- Test deployment
- Approve agent output
- Replace human review

## Future Implementation Notes

Future adapter tests should use fake provider outputs first. Real provider contract tests should remain disabled until APEX approves provider integration policy.

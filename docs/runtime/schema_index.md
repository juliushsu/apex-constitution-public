# Runtime Schema Index

Status: Canonical Contract Index
Version: 0.1
Scope: Runtime Bridge JSON Schemas and fixtures

## Purpose

This document maps Runtime Bridge documentation contracts to canonical JSON Schemas and example fixtures.

The schemas make APEX OS Runtime Bridge contracts verifiable without implementing application code, database migrations, provider calls, or deployment.

## Scope

This index covers:

- Runtime schema inventory
- Fixture purpose
- Future DB candidate mapping
- Runtime message contract mapping
- Human approval requirements
- Knowledge Evolution Pipeline entry points

## Schema Map

| Schema | Runtime document | Fixture | Purpose |
| --- | --- | --- | --- |
| `schemas/runtime/mission_package.schema.json` | `docs/runtime/002_mission_package_contract.md` | `fixtures/runtime/mission_package.example.json` | Validates APEX-to-Runtime mission package payloads. |
| `schemas/runtime/runtime_task.schema.json` | `docs/runtime/foundation/003_runtime_task_contract.md` | `fixtures/runtime/runtime_task.example.json` | Validates Runtime-created task records derived from missions. |
| `schemas/runtime/runtime_event.schema.json` | `docs/runtime/003_runtime_event_contract.md` | `fixtures/runtime/runtime_event.example.json` | Validates Runtime event envelopes and event taxonomy. |
| `schemas/runtime/execution_ledger.schema.json` | `docs/runtime/004_execution_ledger_contract.md` | `fixtures/runtime/execution_ledger.example.json` | Validates execution ledger entries. |
| `schemas/runtime/feedback_to_apex.schema.json` | `docs/runtime/005_feedback_to_apex_contract.md` | `fixtures/runtime/feedback_to_apex.example.json` | Validates Runtime-to-APEX feedback payloads. |
| `schemas/runtime/human_approval.schema.json` | `docs/runtime/006_human_approval_state_machine.md` | `fixtures/runtime/human_approval.example.json` | Validates human approval records. |
| `schemas/runtime/agent_run.schema.json` | `docs/runtime/007_agent_run_lifecycle.md` | `fixtures/runtime/agent_run.example.json` | Validates agent run lifecycle records. |
| `schemas/runtime/artifact_evidence.schema.json` | `docs/runtime/008_artifact_and_evidence_contract.md` | `fixtures/runtime/artifact_evidence.example.json` | Validates artifact and evidence metadata. |
| `schemas/runtime/knowledge_update_proposal.schema.json` | `docs/runtime/005_feedback_to_apex_contract.md` and `docs/runtime/009_minimum_viable_loop.md` | `fixtures/runtime/knowledge_update_proposal.example.json` | Validates proposed Canonical Knowledge updates before APEX review. |
| `schemas/runtime/fossil_candidate.schema.json` | `docs/architecture/005_distillation_and_knowledge_fossils.md` and `docs/runtime/005_feedback_to_apex_contract.md` | `fixtures/runtime/fossil_candidate.example.json` | Validates Knowledge Fossil candidates. |
| `schemas/runtime/representation_refresh_request.schema.json` | `docs/architecture/006_representation_engine.md` and `docs/runtime/005_feedback_to_apex_contract.md` | `fixtures/runtime/representation_refresh_request.example.json` | Validates representation refresh requests. |

## Fixture Purpose

| Fixture | Use |
| --- | --- |
| `mission_package.example.json` | Demonstrates a high-risk, documentation-only mission sent from APEX OS to Runtime. |
| `runtime_task.example.json` | Demonstrates a Runtime task created from a mission with dependencies, approval, tools, and artifact refs. |
| `runtime_event.example.json` | Demonstrates a `mission.received` Runtime event with a high risk signal. |
| `execution_ledger.example.json` | Demonstrates an auditable AI-agent action tied to mission, task, event, artifact, and approval refs. |
| `feedback_to_apex.example.json` | Demonstrates feedback that suggests a Canonical Knowledge proposal and representation refresh. |
| `human_approval.example.json` | Demonstrates an approved high-risk documentation-only approval record. |
| `agent_run.example.json` | Demonstrates an agent run in `reported` lifecycle state. |
| `artifact_evidence.example.json` | Demonstrates a review-note artifact used as evidence. |
| `knowledge_update_proposal.example.json` | Demonstrates a proposal that requires human review before becoming Canonical Knowledge. |
| `fossil_candidate.example.json` | Demonstrates a rejected idea preserved as a Knowledge Fossil candidate. |
| `representation_refresh_request.example.json` | Demonstrates a human-manager representation refresh request. |

## Future DB Candidate Mapping

| Schema | Future DB candidate |
| --- | --- |
| `mission_package.schema.json` | `runtime_missions` |
| `runtime_task.schema.json` | `runtime_tasks` |
| `runtime_event.schema.json` | `runtime_events` |
| `execution_ledger.schema.json` | `runtime_execution_ledger` |
| `feedback_to_apex.schema.json` | `runtime_feedback` |
| `human_approval.schema.json` | `runtime_human_approvals` |
| `agent_run.schema.json` | `runtime_agent_runs` |
| `artifact_evidence.schema.json` | `runtime_artifacts` |
| `knowledge_update_proposal.schema.json` | `runtime_knowledge_update_proposals` |
| `fossil_candidate.schema.json` | `runtime_fossil_candidates` |
| `representation_refresh_request.schema.json` | `runtime_representation_requests` |

`runtime_tasks` now has a foundation schema in Phase 0.6. It should enter DB design only after the enum registry, canonical ID/reference model, and state transition rules are accepted.

## Runtime Message Contracts

These schemas are primarily Runtime message contracts:

- `mission_package.schema.json`
- `runtime_event.schema.json`
- `feedback_to_apex.schema.json`
- `representation_refresh_request.schema.json`

These schemas can be both message contracts and future persisted records:

- `runtime_task.schema.json`
- `execution_ledger.schema.json`
- `human_approval.schema.json`
- `agent_run.schema.json`
- `artifact_evidence.schema.json`
- `knowledge_update_proposal.schema.json`
- `fossil_candidate.schema.json`

## Human Approval Requirements

Schemas that may require human approval depending on risk or policy:

- `mission_package.schema.json`, when `human_approval_required` is true or `risk_level` is high or critical.
- `runtime_task.schema.json`, when `requires_human_approval` is true or `risk_level` is high or critical.
- `runtime_event.schema.json`, when `requires_human_review` is true.
- `feedback_to_apex.schema.json`, when feedback proposes Canonical Knowledge, Fossil adoption, representation updates for decision views, or high-risk acceptance.
- `knowledge_update_proposal.schema.json`, always before Canonical Knowledge mutation.
- `fossil_candidate.schema.json`, before a fossil becomes durable APEX knowledge.
- `representation_refresh_request.schema.json`, when the representation drives executive, release, governance, or human-gate decisions.
- `human_approval.schema.json`, by definition records the human approval workflow.

## Knowledge Evolution Pipeline

Schemas that may enter the Knowledge Evolution Pipeline:

- `feedback_to_apex.schema.json`
- `knowledge_update_proposal.schema.json`
- `fossil_candidate.schema.json`
- `representation_refresh_request.schema.json`
- `artifact_evidence.schema.json`
- `execution_ledger.schema.json`
- `runtime_event.schema.json`

APEX OS evaluates these inputs as:

- Canonical Knowledge
- Knowledge Fossil
- Representation refresh
- Human approval request
- No-op

Runtime Layer must not directly mutate Canonical Knowledge.

## Validation Rule

Each fixture should validate against its corresponding schema before future Runtime implementation uses it as a contract example.

This phase adds schemas and fixtures only. It does not add validators, application code, database migrations, provider calls, or deployment.

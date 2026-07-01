# Enum Registry

Status: Foundation Contract
Version: 0.1
Scope: Runtime enum registry for Phase 1A DB Foundation design

## Purpose

This document centralizes Runtime enum values that are currently spread across schemas and docs.

The enum registry is a prerequisite for DB Foundation design. It prevents schema drift and makes future migrations, APIs, UI filters, and contract tests refer to the same controlled vocabularies.

## Scope

This document defines enum names, allowed values, owners, schema usage, change policy, and whether changes are breaking. It does not create database enum types, migrations, code constants, or validation code.

## Change Policy Levels

| Policy | Meaning |
| --- | --- |
| Governance approval | Requires APEX governance review and human approval. |
| Runtime review | Requires Runtime implementation review and test update. |
| Security review | Requires Red Team / Blue Team or security owner review. |
| Representation review | Requires Representation Engine review. |

## Enum Registry

| Enum name | Allowed values | Owner | Used by schemas | Change policy | Breaking change |
| --- | --- | --- | --- | --- | --- |
| `risk_level` | `none`, `low`, `medium`, `high`, `critical` | APEX OS governance | `mission_package`, `execution_ledger`, `human_approval`, `agent_run`, `knowledge_update_proposal`, `runtime_task` | Governance approval and security review | Removing or renaming values is breaking. Adding a value is breaking until UI, tests, and gates support it. |
| `risk_signal` | `none`, `low`, `medium`, `high`, `critical` | Runtime Layer with APEX security policy | `runtime_event` | Governance approval and security review | Removing or renaming values is breaking. Adding a value is breaking until event consumers support it. |
| `review_status` | `draft`, `pending`, `reviewed`, `accepted`, `rejected`, `superseded`, `archived` | APEX OS governance | `artifact_evidence` | Governance approval | Removing or renaming values is breaking. Adding a value is breaking for UI and filters. |
| `human_approval_state` | `draft`, `pending_human_review`, `approved`, `rejected`, `needs_revision`, `expired`, `superseded` | APEX OS approval policy | `human_approval`; referenced by `feedback_to_apex`, `knowledge_update_proposal` as `human_review_status` | Governance approval | Any change is breaking unless explicitly versioned. |
| `agent_run_status` | `created`, `queued`, `dispatched`, `running`, `reported`, `needs_review`, `accepted`, `rejected`, `failed`, `cancelled`, `archived` | Runtime Layer | `agent_run` | Runtime review and governance approval | Removing, renaming, or reordering transition meaning is breaking. |
| `task_status` | `created`, `queued`, `dispatched`, `running`, `reported`, `needs_review`, `accepted`, `rejected`, `failed`, `cancelled`, `archived` | Runtime Layer | `runtime_task` | Runtime review and governance approval | Removing or renaming values is breaking. |
| `mission_status` | `created`, `received`, `accepted`, `rejected`, `queued`, `running`, `waiting_human_approval`, `completed`, `failed`, `cancelled`, `archived`, `superseded` | APEX OS and Runtime Layer | Future `runtime_missions`; referenced by Runtime docs | Governance approval and Runtime review | Any change is breaking until mission APIs and UI support it. |
| `event_type` | `mission.received`, `mission.accepted`, `mission.rejected`, `task.created`, `task.dispatched`, `agent.started`, `agent.reported`, `artifact.created`, `approval.requested`, `approval.granted`, `approval.rejected`, `feedback.sent_to_apex`, `knowledge.proposal_created`, `fossil.candidate_created`, `representation.refresh_requested`, `security.red_team_flagged`, `security.blue_team_reviewed`, `redaction.requested`, `redaction.applied`, `correction.created` | Runtime Layer with APEX governance | `runtime_event` | Runtime review; security review for security, redaction, and correction events | Removing or renaming values is breaking. Adding values requires consumer, audit, redaction, and contract test updates. |
| `event_status` | `created`, `accepted`, `rejected`, `completed`, `failed`, `pending` | Runtime Layer | `runtime_event` | Runtime review | Removing or renaming values is breaking. |
| `feedback_type` | `execution_summary`, `risk_signal`, `knowledge_update_proposal`, `fossil_candidate`, `representation_refresh_request`, `human_approval_request`, `approval_result`, `no_op` | APEX OS and Runtime Layer | `feedback_to_apex` | Governance approval | Removing or renaming values is breaking. |
| `fossil_status` | `rejected`, `deferred`, `obsolete`, `speculative`, `superseded`, `reactivation_candidate` | APEX OS Knowledge Evolution | `fossil_candidate`; future fossil state machine | Governance approval | Any change is breaking unless versioned. |
| `representation_type` | `machine`, `developer`, `human_manager`, `executive` | APEX OS Representation Engine | `mission_package`, `representation_refresh_request` | Representation review and governance approval | Removing or renaming values is breaking. |
| `artifact_type` | `report`, `patch`, `log`, `screenshot`, `design`, `checklist`, `test_output`, `security_finding`, `review_note`, `diff`, `runtime_summary`, `feedback_packet`, `evidence` | Runtime Layer | `artifact_evidence` | Runtime review; security review for sensitive artifact types | Removing or renaming values is breaking. Adding values requires UI and redaction review. |
| `capability_type` | `architecture`, `backend`, `frontend`, `database`, `security`, `testing`, `documentation`, `legal`, `finance`, `product_strategy`, `ui_design`, `ux_research`, `visual_intelligence`, `motion_interaction`, `localization` | APEX OS Capability Registry | `runtime_task` and future capability registry schemas | Governance approval | Renaming is breaking. Adding values requires capability registry update. |
| `provider_type` | `ai_agent`, `cli`, `ide`, `github`, `cloudflare`, `supabase`, `human_specialist`, `runtime_service`, `test_runner`, `security_scanner`, `unknown` | Runtime Layer with APEX provider policy | Future provider adapter schemas; referenced by `runtime_task.assigned_provider` context | Runtime review and security review | Removing or renaming values is breaking. Adding provider types requires permission review. |
| `observation_type` | `runtime`, `agent`, `git`, `ci`, `deployment`, `ui`, `security`, `human_feedback`, `legal`, `business`, `representation`, `unknown` | Runtime Layer with APEX Ecology governance | `observation_event` | Runtime review; security and governance review for sensitive observation types | Removing or renaming values is breaking. Adding values requires intake, UI, and contract test updates. |
| `severity` | `none`, `low`, `medium`, `high`, `critical` | Runtime Layer with APEX risk policy | `observation_event` | Governance approval and security review | Removing or renaming values is breaking. Adding values is breaking until review gates support it. |
| `crystal_type` | `architecture`, `runtime`, `security`, `ui_ux`, `legal`, `business`, `workflow`, `prompt`, `schema`, `testing`, `representation`, `unknown` | APEX OS Knowledge Evolution | `knowledge_crystal_candidate` | Governance approval; representation review for representation values; security review for security values | Removing or renaming values is breaking. Adding values requires Knowledge Evolution, UI, and representation updates. |
| `stability_level` | `experimental`, `provisional`, `stable`, `canonical_candidate` | APEX OS Knowledge Evolution | `knowledge_crystal_candidate` | Governance approval | Removing, renaming, or changing promotion semantics is breaking. |
| `verification_status` | `unverified`, `partially_verified`, `verified`, `rejected`, `superseded` | APEX OS Knowledge Evolution | `knowledge_crystal_candidate` | Governance approval and Runtime test review | Removing, renaming, or changing verification semantics is breaking. |
| `proposal_type` | `workflow`, `prompt`, `schema`, `representation`, `test_coverage`, `runtime_policy`, `agent_adapter`, `security_policy`, `fossil_reactivation`, `dashboard`, `unknown` | APEX OS self-improvement governance | `self_improvement_proposal` | Governance approval; security review for `security_policy`; representation review for `representation` | Removing or renaming values is breaking. Adding values requires approval, UI, test, and permission review. |

## Registry Rules

- Schemas should eventually reference this registry through shared definitions or generated constants.
- DB designs should avoid hard-coded enum duplication unless migration policy is defined.
- UI filters should use registry values exactly.
- Runtime must reject unknown enum values unless a versioned compatibility policy exists.
- Adding a new enum value is considered breaking until every validator, UI, API, and test gate that consumes it is updated.

## Phase 1A Requirement

Before DB Foundation migration design, APEX must decide whether these enums become:

- Database enum types
- Lookup tables
- JSON Schema-only values
- Application constants generated from schema

No migration should be created until that decision is recorded.

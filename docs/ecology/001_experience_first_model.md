# Experience-First Model

Status: Canonical Philosophy
Version: 0.E
Scope: Experience as the primary substrate of APEX

## Purpose

This document defines the Experience-first model for APEX.

APEX begins with Experience, not answers. Stable knowledge is a later result of analysis, distillation, validation, and approval.

## Experience Definition

Experience includes:

- Events
- Tasks
- Errors
- Successes
- Discussions
- AI reports
- Human reviews
- Deployment outcomes
- Red Team / Blue Team findings
- UI usage observations
- Legal risk judgments
- Business decision context
- Runtime telemetry
- Artifact and evidence records
- Rejected or superseded paths

## Experience Properties

| Property | Meaning |
| --- | --- |
| Traceable | Experience should link to source events, people, agents, artifacts, or context. |
| Contextual | Experience should preserve environment and boundary conditions. |
| Fallible | Experience may be wrong, partial, biased, or obsolete. |
| Reusable | Experience may later support Analysis or Knowledge Crystallization. |
| Redactable | Sensitive details may be removed while preserving audit trace. |
| Non-canonical by default | Experience is not Knowledge Crystal until evaluated. |

## Experience Sources

| Source | Runtime expression |
| --- | --- |
| Mission intake | `runtime_missions`, `runtime_tasks` |
| Agent activity | `runtime_agent_runs`, `runtime_events` |
| Execution activity | `runtime_execution_ledger` |
| Artifacts and evidence | `runtime_artifacts` |
| Human approval | `runtime_human_approvals` |
| Feedback | `runtime_feedback` |
| Security review | Runtime events and future Red/Blue review records |
| UI observation | Future observation event or telemetry records |
| Environment change | Future environment snapshot records |

## Experience Safety

Experience may include sensitive or unsafe material.

Safety rules:

- Secrets must be redacted.
- Redaction does not delete audit trace.
- Security findings are restricted by default.
- Fossils may preserve concepts, not secrets.
- Customer/client data requires approval before durable use.

## Experience To Knowledge

Experience can flow into:

- Analysis
- Distillation
- Knowledge Crystal candidate
- Knowledge Fossil candidate
- Representation refresh request
- Self-improvement proposal
- No-op

## Non-goals

Experience-first does not mean:

- Everything becomes permanent knowledge
- Raw logs become truth
- Failed attempts are automatically valuable
- Sensitive data is preserved
- AI reports are accepted without review

## Future Implementation Notes

Future schemas should add:

- `observation_event.schema.json`
- `environment_snapshot.schema.json`
- Optional `experience_record.schema.json`

These should be considered after Phase 1A DB Foundation clarifies Runtime event and ledger scope.

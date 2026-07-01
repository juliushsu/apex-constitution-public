# Ecology Schema Index

Status: Future Contract Index
Version: 0.F
Scope: Ecology and Loop Engineering schema drafts

## Purpose

This index maps Phase 0.F ecology schemas to APEX Ecology, Runtime Loop, future DB candidates, message contracts, approval gates, representation refresh triggers, fossil reactivation triggers, and actions that must not run automatically.

These schemas are future contracts. They do not create DB tables, migrations, application code, deployment, or provider calls.

## Schema Summary

| Schema | Purpose | Ecology role | Primary runtime use |
| --- | --- | --- | --- |
| `schemas/ecology/environment_snapshot.schema.json` | Records the technical, legal, ethical, business, cost, security, tooling, deployment, and model conditions under which an Experience, judgment, success, failure, or fossil was valid. | Environment | Attach environment context to observations, crystal candidates, fossil reactivation, and future analysis. |
| `schemas/ecology/observation_event.schema.json` | Records a normalized observation from Runtime, agent, Git, CI, deployment, UI, security, legal, business, representation, or human feedback sources. | Experience | Intake layer for observed loop signals before analysis or feedback. |
| `schemas/ecology/knowledge_crystal_candidate.schema.json` | Records a proposed stable knowledge candidate derived from Experience, Analysis, Fossils, and Environment. | Distillation / Crystallization | Candidate packet for governance review before Canonical Knowledge is changed. |
| `schemas/ecology/self_improvement_proposal.schema.json` | Records a proposed workflow, prompt, schema, representation, test, runtime policy, agent adapter, security policy, fossil reactivation, or dashboard improvement. | Adaptive Loop | Proposal packet for human-gated self-improvement. |

## Future DB Readiness

| Schema | Future DB candidate | Readiness |
| --- | --- | --- |
| `environment_snapshot` | Yes | Suitable for future append-only or versioned environment records after retention policy is defined. |
| `observation_event` | Yes | Suitable for future observation intake table after source normalization and event volume policy are defined. |
| `knowledge_crystal_candidate` | Yes | Suitable after Knowledge Crystal review workflow, approval gates, and canonical knowledge reference model are defined. |
| `self_improvement_proposal` | Yes | Suitable after adaptive loop approval policy, owner-only action rules, and UI workflow are defined. |

## Message Contract Use

| Schema | Message contract role |
| --- | --- |
| `environment_snapshot` | May be sent with observation, fossil reactivation, or crystal candidate packets to preserve context. |
| `observation_event` | Runtime observation intake message from Runtime, CI, deployment, agent adapter, UI monitor, or reviewer. |
| `knowledge_crystal_candidate` | Governance review message from Distillation to Crystallization. |
| `self_improvement_proposal` | Adaptive loop proposal message from Runtime or APEX analysis to human approval. |

## Human Approval Requirements

| Schema | Human approval required when |
| --- | --- |
| `environment_snapshot` | Snapshot affects legal, security, business, or governance interpretation, or is used to reactivate a fossil. |
| `observation_event` | Severity is `high` or `critical`, observation type is `security` or `legal`, or `requires_human_review` is true. |
| `knowledge_crystal_candidate` | Candidate affects Canonical Knowledge, governance, production behavior, security policy, public representation, or legal/business commitments. |
| `self_improvement_proposal` | Proposal touches any restricted action, has `risk_level` of `high` or `critical`, changes policy, changes permissions, applies DB migration, performs public export, or weakens security. |

## Representation Refresh Triggers

| Schema | Trigger |
| --- | --- |
| `environment_snapshot` | Environment change invalidates a current representation or changes audience-safe wording. |
| `observation_event` | Observation type is `representation`, or the observation reveals that a machine, developer, manager, executive, or Visual AI projection is stale. |
| `knowledge_crystal_candidate` | Candidate is accepted, supersedes existing knowledge, or changes target audience guidance. |
| `self_improvement_proposal` | Proposal type is `representation`, `dashboard`, `workflow`, or changes how Runtime communicates state. |

## Fossil Reactivation Triggers

| Schema | Trigger |
| --- | --- |
| `environment_snapshot` | Environment conditions now satisfy a fossil's future reactivation condition. |
| `observation_event` | Observation indicates a rejected or deferred idea is newly viable. |
| `knowledge_crystal_candidate` | Candidate cites `source_fossil_refs` and proposes a stable replacement or reactivation. |
| `self_improvement_proposal` | Proposal type is `fossil_reactivation`. |

## Actions That Must Not Execute Automatically

The following actions may be described by a proposal, but must not be automatically executed by AI or Runtime:

- Production mutation
- Canonical Knowledge direct overwrite
- Security policy weakening
- Permission change
- DB migration apply
- Public export
- Destructive redaction
- Owner-only governance change

`self_improvement_proposal.forbidden_auto_actions` must preserve these boundaries when a proposal touches restricted areas.

## Validation Expectations

Future CI and Runtime gates should validate:

- Required fields
- Enum values
- ISO 8601 timestamp shape
- Forbidden additional properties
- ID fields as strings
- Human approval flags for high-risk cases
- Traceability references from observation to environment, candidate, feedback, and proposal records

## Non-goals

This index does not:

- Create tables
- Create migrations
- Implement Runtime observation
- Implement adaptive automation
- Grant permission to mutate Canonical Knowledge

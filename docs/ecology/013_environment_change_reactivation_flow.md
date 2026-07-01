# Environment Change Reactivation Flow

Status: Future Flow Specification
Version: 0.F
Scope: Environment snapshots and fossil reactivation

## Purpose

This document defines how Environment changes can reactivate Knowledge Fossils or reshape Knowledge Crystal candidates.

APEX treats failed, rejected, deferred, or superseded ideas as Experience. They may become viable when technical, legal, ethical, cost, tooling, model, business, security, or organizational conditions change.

## Environment Snapshot Role

`environment_snapshot` records the conditions that make a judgment valid:

- Runtime version
- Model context
- Tooling context
- Deployment context
- Legal context
- Ethical context
- Business context
- Cost context
- Security context
- Notes

Snapshots should be linked to observations, fossil candidates, crystal candidates, and self-improvement proposals when environment context affects interpretation.

## Reactivation Flow

```text
New environment_snapshot
-> Compare with fossil future_reactivation_condition
-> Create observation_event when a meaningful change is found
-> Route for analysis
-> Create fossil_reactivation self_improvement_proposal or knowledge_crystal_candidate
-> Require human approval when governance, security, production, legal, or canonical knowledge is affected
-> Refresh representation when accepted knowledge or audience guidance changes
```

## Reactivation Triggers

A fossil may be reconsidered when:

- Model capabilities change
- Runtime tooling becomes safer or more observable
- Cost constraints improve
- Legal or policy constraints change
- Security review creates a safe implementation path
- Business priority changes
- UI or user behavior shows renewed need
- A previously blocked dependency becomes available

## Required Evidence

Reactivation analysis should include:

- Source fossil refs
- Source environment snapshot ids
- New observation ids
- Limitation that changed
- Remaining risks
- Human approval requirement
- Representation impact
- Proposed next action

## Allowed Outcomes

| Outcome | Meaning |
| --- | --- |
| Keep fossilized | Environment changed, but not enough to reactivate. |
| Create new fossil candidate | Idea remains useful as historical context but should not execute. |
| Create knowledge crystal candidate | Idea may now become stable governed knowledge. |
| Create self-improvement proposal | Runtime, workflow, schema, prompt, test, dashboard, or policy should improve. |
| Create representation refresh request | Existing audience projection is stale after environment change. |

## Guardrails

- Reactivation is not execution.
- Environment change does not grant permission.
- Fossils must not preserve secrets.
- Redaction must preserve audit trace.
- High-risk reactivation requires human approval.
- Public export of reactivated content requires sanitization and approval.

## Non-goals

This document does not create a comparison algorithm, scheduler, DB migration, application code, or deployment process.

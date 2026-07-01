# Observation To Improvement Flow

Status: Future Flow Specification
Version: 0.F
Scope: Observation, analysis, crystal candidate, and self-improvement proposal flow

## Purpose

This document defines how Runtime observations can become analysis, Knowledge Crystal candidates, fossil candidates, representation refresh requests, or self-improvement proposals.

## Flow

```text
Runtime / Agent / Git / CI / Deployment / UI / Security / Human observes signal
-> Create observation_event
-> Attach environment_snapshot when context matters
-> Route for analysis when required
-> Distill reusable finding
-> Create knowledge_crystal_candidate, fossil_candidate, representation_refresh_request, or self_improvement_proposal
-> Require human approval for restricted or high-risk changes
-> Act only after approval
-> Observe result again
```

## Observation Intake

Observation intake should record:

- Source
- Observation type
- Severity
- Summary
- Raw event references
- Artifact references
- Environment snapshot reference
- Whether analysis is required
- Whether human review is required

Observation intake should not:

- Mutate Canonical Knowledge
- Apply production changes
- Bypass approval
- Delete or overwrite Runtime ledger history

## Analysis Routing

An observation should be routed to analysis when:

- `requires_analysis` is true
- Severity is `medium`, `high`, or `critical`
- Observation type is `security`, `legal`, `business`, `deployment`, or `representation`
- The observation conflicts with existing representation or canonical guidance
- The observation suggests a fossil may be reactivated

## Candidate Outcomes

| Outcome | Trigger |
| --- | --- |
| `knowledge_crystal_candidate` | Finding appears stable, reusable, governable, and verifiable. |
| `fossil_candidate` | Idea is rejected, deferred, superseded, speculative, or environment-dependent. |
| `representation_refresh_request` | Existing projection is stale or accepted knowledge changes audience-facing guidance. |
| `self_improvement_proposal` | The loop, workflow, prompt, schema, tests, Runtime policy, agent adapter, dashboard, or fossil process should improve. |

## Human Approval Gates

Human approval is required before:

- Canonical Knowledge update
- Production mutation
- Security policy weakening
- Permission change
- DB migration apply
- Public export
- Destructive redaction
- Owner-only governance change
- High-risk or critical proposal execution

## Self-Improvement Boundary

Self-improvement proposals may recommend changes, but cannot execute restricted actions.

The proposal must preserve:

- Source observations
- Source feedback
- Affected components
- Forbidden auto actions
- Rollback or supersession consideration
- Review status

## Representation Impact

If analysis or crystal candidacy changes how APEX should explain itself to Machine, Developer, Human Manager, Executive, or Visual AI audiences, Runtime should request representation refresh instead of silently changing downstream documents.

## Non-goals

This flow does not implement monitoring, CI, agent adapter code, migrations, or deployment.

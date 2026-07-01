# AI Project Manager Integration Path

Status: Canonical Philosophy
Version: 0.E
Scope: Future AI Project Manager path toward APEX Runtime Layer / Mission Control

## Purpose

This document positions the current AI project manager as the future APEX Runtime Layer / Mission Control.

The AI project manager should evolve from manual recording into an observed adaptive loop, while remaining governed by APEX approval boundaries.

## Positioning

The AI project manager is future APEX Runtime Layer / Mission Control.

It should coordinate missions, tasks, agent runs, events, artifacts, approvals, feedback, fossil candidates, representation requests, and self-improvement proposals.

It should not own Canonical Knowledge or Knowledge Crystals.

## Five-Stage Integration Path

### Stage 1: Manual Runtime

Human manually pastes Codex reports. Runtime/docs record the Experience.

Characteristics:

- Manual intake
- Markdown records
- Human interpretation
- No automated provider bridge

### Stage 2: Structured Intake

Codex / Claude / Readdy reports must conform to schema.

Characteristics:

- Mission, task, event, artifact, approval, and feedback schemas guide intake
- Provider reports are structured
- Contract validation becomes possible

### Stage 3: Evented Runtime

Tasks, reports, artifacts, and approvals produce `runtime_event`.

Characteristics:

- Event stream exists
- Ledger links exist
- Human approval routing is explicit
- Feedback to APEX is structured

### Stage 4: Observed Loop

Runtime begins monitoring Git, CI, deployment, errors, and UI usage state.

Characteristics:

- Observation intake
- Execution telemetry
- Anomaly detection
- Environment snapshots begin
- Representation refresh requests become more reliable

### Stage 5: Adaptive Loop

Runtime can propose self-improvement while still requiring human approval.

Characteristics:

- Self-improvement proposals
- Fossil reactivation proposals
- Crystal candidate proposals
- Test coverage improvement proposals
- Human approval remains mandatory for restricted actions

## Stage Gate Rule

Each stage requires:

- Schema readiness
- Fixture validation
- Sensitive string scan
- Human approval
- No direct Canonical Knowledge overwrite

## Non-goals

The integration path does not:

- Automate provider access now
- Create DB migrations now
- Allow autonomous public export
- Allow Runtime to own Knowledge Crystals
- Allow AI self-modification without approval

## Future Implementation Notes

Phase 1A DB Foundation should support Stage 2 and Stage 3 foundations before Stage 4 observation or Stage 5 adaptation.

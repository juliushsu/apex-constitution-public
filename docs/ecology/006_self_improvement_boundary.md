# Self-Improvement Boundary

Status: Canonical Philosophy
Version: 0.E
Scope: Bounded APEX self-improvement

## Purpose

This document defines how APEX may improve itself without unlimited self-rewrite.

APEX can self-improve by proposing changes. It cannot automatically execute high-risk governance, production, security, permission, DB, export, or owner-only changes.

## AI May Automatically Propose

AI may automatically propose:

- Workflow improvement proposal
- Prompt improvement proposal
- Schema improvement proposal
- Representation improvement proposal
- Test coverage improvement proposal
- Fossil reactivation proposal

## AI May Not Automatically Execute

AI may not automatically execute:

- Production mutation
- Canonical Knowledge direct overwrite
- Security policy weakening
- Permission change
- DB migration apply
- Public export
- Destructive redaction
- Owner-only governance change

These require human approval.

## Self-Improvement Proposal Requirements

A proposal should include:

- Proposal ID
- Source Experience
- Analysis summary
- Proposed improvement type
- Expected benefit
- Risk
- Affected contracts or docs
- Required approval
- Test impact
- Rollback or supersession plan

## Boundary Rules

- Proposal is not approval.
- Repeated failure may trigger proposal, not automatic mutation.
- Runtime may route proposal to APEX.
- APEX may evaluate proposal.
- Human approval is required before high-risk or governance-changing action.

## Non-goals

Self-improvement does not:

- Allow autonomous self-rewrite
- Allow AI to weaken governance
- Allow migration execution
- Allow public export
- Allow secret removal that destroys audit trace

## Future Implementation Notes

Future schema to consider:

- `self_improvement_proposal.schema.json`

This schema should be designed before Adaptive Loop automation.

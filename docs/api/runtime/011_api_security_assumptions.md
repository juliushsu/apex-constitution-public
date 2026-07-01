# API Security Assumptions

Status: Phase 1B Draft
Version: 0.1
Scope: Runtime API security assumptions

## Purpose

This document records API security assumptions for the Runtime API Skeleton.

Phase 1B does not implement auth, RLS, network transport, token validation, or deployment.

## Future Roles

| Role | API assumption |
| --- | --- |
| `owner` | Can approve governance-sensitive actions in scope. |
| `admin` | Can operate Runtime support workflows. |
| `runtime_operator` | Can create missions, tasks, events, ledger, artifacts, approvals, and feedback through Runtime APIs. |
| `reviewer` | Can review and decide approval requests. |
| `agent_provider` | Can submit reports through controlled adapter paths, not direct ledger writes. |
| `viewer` | Read-only scoped access. |

## Security Rules

- Agent providers must not directly write Canonical Knowledge.
- Agent providers must not directly write unrestricted ledger entries.
- Security findings are restricted by default.
- Runtime refs do not grant permission.
- Artifact refs require separate access checks.
- High-risk and critical actions require human approval.
- Redaction of security-sensitive data requires approval and appended audit trace.

## Forbidden API Surfaces

Phase 1B must not define:

- Canonical Knowledge write endpoint
- Migration apply endpoint
- Deployment endpoint
- Public export endpoint
- Delete event endpoint
- Delete ledger endpoint
- Patch event endpoint
- Patch ledger endpoint
- Security policy weakening endpoint

## Mock-only Limitation

Security behavior is documented as assumptions only. It is not implemented in code, middleware, RLS, or infrastructure.

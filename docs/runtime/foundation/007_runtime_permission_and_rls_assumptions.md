# Runtime Permission And RLS Assumptions

Status: Foundation Policy
Version: 0.1
Scope: Future Runtime permission and RLS assumptions

## Purpose

This document defines future permission and RLS assumptions before any DB implementation.

It does not implement RLS. It records the security assumptions that Phase 1A DB Foundation design must respect.

## Scope

This document covers future roles, permissions, and visibility assumptions for Runtime records. It does not create policies, migrations, auth code, or access-control code.

## Roles

| Role | Description |
| --- | --- |
| `owner` | Accountable owner for mission, project, or Runtime governance scope. |
| `admin` | Operational administrator for Runtime configuration and support. |
| `runtime_operator` | Runtime actor allowed to create execution records and manage dispatch state. |
| `reviewer` | Human reviewer allowed to approve, reject, or request changes within scope. |
| `agent_provider` | AI, CLI, IDE, service, or adapter provider executing assigned task scope. |
| `viewer` | Read-only observer with scoped access. |

## Permission Principles

- `agent_provider` must not directly write Canonical Knowledge.
- `runtime_operator` may create Runtime Event records.
- `reviewer` may approve or reject within assigned scope.
- `owner` may supersede missions, tasks, approvals, and governance-sensitive records.
- `viewer` is read-only.
- Security findings are restricted by default.
- Runtime refs do not grant permission by themselves.
- Cross-system refs must not imply ownership transfer.

## Permission Matrix

| Action | owner | admin | runtime_operator | reviewer | agent_provider | viewer |
| --- | --- | --- | --- | --- | --- | --- |
| Create mission record after APEX package | Yes | Yes | Yes | No | No | No |
| Create task | Yes | Yes | Yes | No | No | No |
| Create Runtime Event | Yes | Yes | Yes | Limited review events | No direct write | No |
| Append execution ledger | No direct manual append except correction approval | Yes for correction support | Yes | Review notes only through Runtime | No direct write | No |
| Submit agent report | No | No | Through Runtime | No | Yes through adapter only | No |
| Approve / reject | Yes | Limited by scope | No | Yes | No | No |
| Supersede | Yes | Yes with owner policy | No | No | No | No |
| Read non-sensitive records | Yes | Yes | Yes | Yes | Scoped | Scoped |
| Read security findings | Yes | Yes | Scoped | Scoped | Restricted | Restricted |
| Write Canonical Knowledge | APEX-governed only | No direct Runtime permission | No | No | No | No |

## RLS Assumptions

Future RLS should assume:

- Runtime records are project-scoped.
- Security findings are restricted by default.
- Artifact refs may need separate access checks.
- Human approval records are visible to approvers, owners, admins, and scoped reviewers.
- Agent providers can only see assigned mission/task context.
- Agent providers cannot read unrestricted ledger history.
- Viewers cannot mutate any Runtime record.
- Owners can supersede but should not erase audit history.

## Security Finding Visibility

Security findings should default to restricted because they may contain:

- Vulnerability detail
- Exploitability notes
- Sensitive architecture detail
- Redacted secret context
- Permission weakness
- Deployment risk

## Phase 1A Requirement

Before DB Foundation migration design, APEX must define:

- Auth subject model.
- Project scoping model.
- Role assignment source.
- RLS policy outline.
- Security finding restricted visibility rules.
- Agent provider adapter permissions.
- Owner supersession constraints.

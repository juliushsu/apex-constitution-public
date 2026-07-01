# APEX OS System Topology

Status: Blueprint
Version: 0.1
Scope: System topology for APEX OS

## Purpose

This document defines the high-level topology of APEX OS as an upper-level AI Engineering Operating System.

APEX OS governs AI engineering across many domain systems. It does not become any single domain system.

## Scope

This document covers the dependency direction among humans, APEX OS, the Runtime Layer, AI agents, tools, and domain systems.

It does not define runtime implementation, APIs, database tables, UI components, deployments, or CLI behavior.

## Definitions

| Term | Meaning |
| --- | --- |
| APEX OS | Upper-level AI Engineering Operating System. |
| Runtime Layer | Middle layer responsible for execution state and tool-facing orchestration. |
| AI Agent | A governed worker or reviewer role that acts through the Runtime Layer. |
| CLI / IDE / Provider | Tooling surface such as Codex, Claude, Gemini, Cursor, Readdy, Figma AI, GitHub, Cloudflare, or Supabase. |
| Domain System | Lower-level product or business system governed by APEX OS. |

## System Topology

Correct dependency direction:

```text
Human
-> APEX OS
-> Runtime Layer
-> AI Agents / CLI / IDE / GitHub / Cloudflare / Supabase
-> Domain Systems
```

APEX OS does not directly control Codex, Claude, Gemini, Cursor, Readdy, Figma AI, GitHub, Cloudflare, Supabase, or a production domain system. It governs missions, approval rules, knowledge, capabilities, and representations. The Runtime Layer translates approved governance intent into execution state and tool-facing activity.

## Responsibilities

APEX OS is responsible for:

1. Bootstrap
2. Governance injection
3. AI agent orchestration
4. CLI bridge governance
5. Human visual management
6. Red Team / Blue Team security review policy
7. Project manager runtime integration contract
8. Cross-project knowledge feedback
9. Knowledge evolution
10. Representation governance
11. Agent capability registry
12. Human approval workflow

The Runtime Layer is responsible for:

- Mission dispatch
- Execution ledger
- Agent status
- Task queue
- Observation
- Telemetry
- Execution report intake
- Human approval state
- Artifact tracking
- Runtime state machine
- Event bus
- Feedback to APEX

Domain systems are responsible for:

- Domain business behavior
- Domain data
- Product workflows
- Product-specific UI
- Operational rules
- Product release behavior under approved governance

## Domain Systems

Lower-level domain systems include:

- MirrorLedge
- LensBank
- Lemma HR+
- Sogoban
- Cocallab
- 皇上吉祥
- CIRQUA
- LumirerNexus

APEX may bootstrap, govern, review, secure, and learn from these systems. APEX must not absorb their business responsibility.

## Non-goals

APEX OS does not:

- Run HR attendance
- Issue invoices
- Operate rentals
- Run CRM
- Own marketplace behavior
- Operate IoT business workflows
- Directly mutate production databases
- Directly deploy domain systems
- Replace the Runtime Layer

## Relationship To APEX / Runtime / Domain Systems

APEX OS is the source of governance and Canonical Knowledge.

The Runtime Layer is the execution-state boundary between APEX OS and tools.

Domain systems are governed targets and feedback sources. They are not the owners of APEX governance.

## Future Implementation Notes

Future implementation should model this topology explicitly through:

- Stable project registry
- Runtime Layer service boundary
- Capability provider adapters
- Execution event model
- Human approval records
- Domain system registry
- Cross-project dependency graph

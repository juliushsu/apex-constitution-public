# Agent Capability Registry

Status: Blueprint
Version: 0.1
Scope: Capability governance for AI agents and providers

## Purpose

This document defines the Agent Capability Registry.

APEX manages capabilities, not specific AI vendors. Codex, Claude, GPT, Gemini, Readdy, Figma AI, Lovable, Cursor, and future tools are capability providers.

## Scope

This document defines capability categories, provider separation, and registry responsibilities. It does not select vendors, implement adapters, or call external tools.

## Definitions

| Term | Meaning |
| --- | --- |
| Capability | A governed type of work APEX may assign or evaluate. |
| Capability Provider | A model, AI product, CLI, IDE, service, or human-assisted tool that can provide a capability. |
| Capability Registry | The APEX-owned catalog of capabilities, maturity, allowed scope, providers, risks, and approval rules. |
| Visual Intelligence Capability | Ability to understand, generate, inspect, compare, or critique visual artifacts, UI, diagrams, images, motion, and spatial states. |

## Responsibilities

APEX OS must:

- Define capability taxonomy
- Track capability maturity
- Separate capability from vendor identity
- Define allowed scopes and risks
- Define human approval requirements
- Link capabilities to representations and runtime missions

Runtime Layer must:

- Match approved tasks to capability requirements
- Dispatch to approved providers
- Track provider output and status
- Report capability performance back to APEX OS

Domain systems must:

- Request capabilities through governed tasks
- Avoid coupling product logic to a specific provider

## Required Capabilities

The registry should include:

1. Architecture Capability
2. Backend Capability
3. Frontend Capability
4. Database Capability
5. Security Capability
6. Testing Capability
7. Documentation Capability
8. Legal Capability
9. Finance Capability
10. Product Strategy Capability
11. UI Design Capability
12. UX Research Capability
13. Visual Intelligence Capability
14. Motion / Interaction Capability
15. Localization Capability

## Capability Record Fields

Each capability should define:

- Capability ID
- Name
- Description
- Allowed task types
- Disallowed task types
- Required inputs
- Expected outputs
- Maturity level
- Risk level
- Human approval triggers
- Required reviewers
- Security considerations
- Representation needs
- Provider candidates
- Runtime dispatch constraints
- Evaluation metrics

## Provider Separation

Capability providers may include:

- Codex
- Claude
- GPT
- Gemini
- Readdy
- Figma AI
- Lovable
- Cursor
- GitHub tools
- Cloudflare tools
- Supabase tools
- Human specialist

Providers are replaceable. Capabilities are governed by APEX OS.

## Visual Intelligence Capability

Visual Intelligence Capability should cover:

- UI screenshot inspection
- Layout comparison
- Visual regression review
- Design artifact interpretation
- Figma or design system analysis
- Dashboard readability critique
- Risk visualization review
- Motion and interaction interpretation
- Image-based evidence review
- Human visual cognition support

This capability is important because APEX must make AI work visually understandable, not merely textually reportable.

## Non-goals

The registry does not:

- Declare a preferred vendor
- Let providers define governance
- Guarantee a provider can execute a capability safely
- Replace human professional review for legal, finance, security, or release decisions
- Implement provider adapters

## Relationship To APEX / Runtime / Domain Systems

APEX OS owns the capability registry and approval rules.

Runtime Layer uses the registry to dispatch approved work to providers.

Domain systems receive governed capability results but should not bind their architecture to provider identity.

## Future Implementation Notes

Future implementation should define:

- Capability registry schema
- Provider adapter metadata
- Capability maturity model
- Provider evaluation records
- Dispatch constraints
- Capability-specific approval gates
- Visual Intelligence evaluation rubric
- Cross-project capability performance feedback

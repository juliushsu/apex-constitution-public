# Mission Package Contract

Status: Blueprint
Version: 0.1
Scope: APEX-to-Runtime mission package contract

## Purpose

This document defines the minimum mission package APEX OS sends to the Runtime Layer.

A mission package is the governed contract that turns a human goal into executable Runtime state without giving Runtime authority over Canonical Knowledge.

## Scope

This contract defines fields and semantics only. It does not implement serialization, API endpoints, database tables, or validation code.

## Definitions

| Term | Meaning |
| --- | --- |
| Mission Package | A governed payload produced by APEX OS and consumed by Runtime Layer. |
| Capability Required | Capability category needed to execute or evaluate the mission. |
| Provider Candidate | Possible tool, model, AI provider, CLI, IDE, or human-assisted provider. |
| Governance Policy Reference | Link to APEX policy that constrains execution. |
| Representation Requirement | Required projection of mission state or output for humans, machines, developers, or executives. |

## Required Fields

| Field | Meaning |
| --- | --- |
| `mission_id` | Stable identifier for the mission. |
| `project_id` | Project receiving or requesting work. |
| `domain_system` | Lower-level domain system affected by the mission. |
| `mission_title` | Human-readable mission name. |
| `mission_goal` | Outcome the mission should pursue. |
| `capability_required` | Capability or capabilities needed. |
| `provider_candidates` | Candidate providers that may satisfy the capability. |
| `governance_policy_refs` | APEX governance rules that apply. |
| `canonical_knowledge_refs` | Approved knowledge sources that constrain the mission. |
| `representation_requirements` | Required views or projections. |
| `security_review_required` | Whether Red Team / Blue Team review is required. |
| `human_approval_required` | Whether approval is required before execution, completion, or feedback adoption. |
| `acceptance_criteria` | Conditions used to validate mission completion. |
| `allowed_tools` | Tools Runtime or providers may use. |
| `forbidden_actions` | Actions explicitly blocked. |
| `expected_artifacts` | Artifacts or evidence Runtime should collect. |
| `risk_level` | Low, medium, high, or critical. |
| `created_by` | Human or APEX role that created the mission. |
| `created_at` | Creation timestamp. |

## Responsibilities

APEX OS must:

- Create mission package from an approved goal
- Include governance and knowledge references
- Declare human approval requirements
- Declare allowed tools and forbidden actions
- Declare acceptance criteria and expected artifacts

Runtime Layer must:

- Validate that required fields exist
- Refuse missions with missing required governance constraints
- Create tasks and agent runs from the mission
- Preserve `mission_id` in events, ledger, artifacts, approvals, and feedback
- Report acceptance or rejection through Runtime events

## Example Shape

```json
{
  "mission_id": "mission_2026_0001",
  "project_id": "project_mirrorledge",
  "domain_system": "MirrorLedge",
  "mission_title": "Review permissions boundary",
  "mission_goal": "Evaluate role-policy alignment without changing production systems.",
  "capability_required": ["Security Capability", "Architecture Capability"],
  "provider_candidates": ["Codex", "Human specialist"],
  "governance_policy_refs": ["apex_governance_v0.1"],
  "canonical_knowledge_refs": ["apex_runtime_boundary_v0.1"],
  "representation_requirements": ["Developer Representation", "Human / Manager Representation"],
  "security_review_required": true,
  "human_approval_required": true,
  "acceptance_criteria": ["Findings are evidence-backed", "No production system is touched"],
  "allowed_tools": ["local static review"],
  "forbidden_actions": ["production database access", "deployment"],
  "expected_artifacts": ["security findings", "review summary"],
  "risk_level": "high",
  "created_by": "APEX OS",
  "created_at": "2026-07-01T00:00:00Z"
}
```

## Non-goals

The mission package does not:

- Execute work by itself
- Grant unrestricted tool access
- Grant Canonical Knowledge mutation authority
- Replace human approval
- Define database schema
- Define provider-specific payload formats

## Relationship To APEX / Runtime / Domain Systems

APEX OS produces the mission package.

Runtime Layer consumes the mission package and creates execution state.

Domain systems are referenced as governed targets, not as owners of APEX governance.

## Future Implementation Notes

Future implementation should define:

- Mission package JSON schema
- Version field and compatibility rules
- Validation errors
- Ingestion endpoint or queue
- Policy reference resolver
- Representation requirement resolver
- Provider candidate matching rules

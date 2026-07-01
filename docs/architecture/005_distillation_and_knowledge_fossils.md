# Distillation And Knowledge Fossils

Status: Blueprint
Version: 0.1
Scope: Distillation outputs and Knowledge Fossil model

## Purpose

This document defines distillation as a governance act that preserves both adopted knowledge and meaningful non-adopted knowledge.

Knowledge Fossils are not garbage data. They are evolutionary traces in the APEX ecosphere.

## Scope

This document defines knowledge categories, required fields, and review boundaries. It does not define storage or UI implementation.

## Definitions

| Term | Meaning |
| --- | --- |
| Distillation | The process of converting evaluated material into Canonical Knowledge and Knowledge Fossils. |
| Canonical Knowledge | Knowledge currently adopted as executable, governable, and official. |
| Knowledge Fossil | Preserved rejected, deferred, obsolete, speculative, or failed knowledge with context and possible reactivation conditions. |
| Reactivation Condition | A future technical, ethical, legal, business, or environmental condition that could make a fossil relevant again. |

## Responsibilities

APEX OS must:

- Decide what becomes Canonical Knowledge
- Preserve rejected or deferred knowledge when it carries useful context
- Require human review for durable Canonical Knowledge
- Track links between fossils and related canonical knowledge
- Re-evaluate fossils when conditions change

Runtime Layer must:

- Preserve execution report references
- Link failures, rejected runs, and deferred artifacts to possible fossils
- Send evidence back to APEX OS

Domain systems must:

- Provide context for rejected, deferred, or obsolete project decisions
- Consume only approved Canonical Knowledge as governance

## Distillation Outputs

Distillation must produce two outputs:

| Output | Meaning | Governance posture |
| --- | --- | --- |
| Canonical Knowledge | Official current truth that may drive governance, runtime policy, representations, and project behavior. | Requires review and traceable approval. |
| Knowledge Fossil | Preserved non-adopted knowledge with context, reason, and possible future value. | May be drafted automatically; durable fossils require review rules. |

## Knowledge Fossil Required Fields

Each Knowledge Fossil should contain:

1. `original_idea`
2. `status`: rejected, deferred, obsolete, or speculative
3. `reason_not_adopted`
4. `historical_context`
5. `technical_limitation_at_the_time`
6. `legal_ethical_business_limitation`
7. `future_reactivation_condition`
8. `related_canonical_knowledge`
9. `source_discussion_or_artifact_reference`
10. `reviewed_by_human`

## Fossil Status

| Status | Meaning |
| --- | --- |
| Rejected | Evaluated and not adopted. |
| Deferred | Potentially valuable but postponed. |
| Obsolete | Previously relevant but superseded by better knowledge or changed conditions. |
| Speculative | Interesting but not supported enough to adopt. |

## Fossil Use Cases

Knowledge Fossils can help APEX:

- Avoid repeating old mistakes
- Understand why an option was rejected
- Reconsider old ideas under new conditions
- Preserve dissent and tradeoff history
- Explain why Canonical Knowledge exists
- Train future evaluation prompts
- Improve Red Team / Blue Team review memory

## Non-goals

Knowledge Fossils are not:

- Trash storage
- A parallel source of truth
- Permission to act on rejected ideas
- A way to preserve secrets
- A replacement for decision records
- A substitute for human approval

## Relationship To APEX / Runtime / Domain Systems

APEX OS owns distillation policy and final classification.

Runtime Layer contributes evidence from execution and failures.

Domain systems contribute domain-specific context and may receive relevant fossil summaries as advisory context, never as binding governance.

## Future Implementation Notes

Future implementation should define:

- Fossil storage schema
- Review workflow
- Reactivation trigger model
- Linkage to decisions, artifacts, and representations
- Privacy and retention rules
- Fossil search and filtering
- Red Team / Blue Team fossil feedback rules

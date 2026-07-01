# Retention And Redaction Policy

Status: Foundation Policy
Version: 0.1
Scope: Runtime retention and redaction assumptions

## Purpose

This document defines retention and redaction assumptions for Runtime Foundation design.

The goal is to preserve traceability while preventing secrets and sensitive data from becoming durable knowledge artifacts.

## Scope

This policy covers artifacts, evidence, execution logs, sensitive strings, security findings, rejected ideas, Knowledge Fossils, and human approval records. It does not implement retention jobs, redaction tools, storage, or migrations.

## Core Rules

- Token, credential, private key, and service role values must be redacted.
- Redaction does not mean deleting the event.
- Fossils may preserve concepts, but must not preserve secret information.
- Sensitive artifacts should be restricted by default.
- Rejected ideas may be preserved when they have governance value.
- Human approval records should preserve decision context.

## Retention Categories

| Category | Retention posture | Redaction posture | Notes |
| --- | --- | --- | --- |
| Artifacts | Retain while mission, review, or Knowledge Evolution needs them. | Redact secrets and sensitive data. | Storage and expiry policy required before implementation. |
| Evidence | Retain when linked to approval, feedback, or knowledge proposal. | Redact secrets; preserve evidence existence. | Evidence refs should remain stable. |
| Execution logs | Retain enough for audit and debugging. | Redact tokens, credentials, private keys, service roles, customer secrets. | Raw logs should not become Canonical Knowledge. |
| Sensitive strings | Do not retain raw value. | Must redact. | Store only redaction marker and context when needed. |
| Security findings | Retain with restricted access. | Redact exploit payloads and secrets. | Default restricted. |
| Rejected ideas | Retain as fossil candidates when useful. | Remove secrets and sensitive details. | Preserve rationale and context. |
| Knowledge Fossils | Retain as reviewed knowledge artifacts after approval. | Must not include secrets. | May keep concept, limitation, and reactivation condition. |
| Human approval records | Retain for accountability. | Redact sensitive evidence content while preserving refs. | Approval rationale should be durable. |

## Sensitive String Classes

Must be redacted:

- API tokens
- Credentials
- Private keys
- Service role keys
- Session cookies
- Production database URLs
- Customer secrets
- Payment secrets
- Unredacted personal identifiers where policy requires protection

## Redaction Markers

Future implementations should use explicit markers, such as:

- `[REDACTED_TOKEN]`
- `[REDACTED_CREDENTIAL]`
- `[REDACTED_PRIVATE_KEY]`
- `[REDACTED_SERVICE_ROLE]`
- `[REDACTED_CUSTOMER_SECRET]`

Markers should preserve the class of sensitive value without preserving the value.

## Redaction Workflow

```text
Sensitive value detected
-> Runtime blocks raw persistence where possible
-> Runtime appends redaction event or correction entry
-> Artifact/evidence ref remains traceable
-> Human approval required if redaction affects high-risk audit record
-> APEX evaluates whether policy update is needed
```

## Fossil-Specific Rule

Knowledge Fossils may preserve:

- Original idea in safe form
- Rejection reason
- Historical context
- Technical limitation
- Legal, ethical, or business limitation
- Future reactivation condition

Knowledge Fossils must not preserve:

- Tokens
- Credentials
- Private keys
- Service role keys
- Exploit payloads that enable harm
- Production data dumps

## Phase 1A Requirement

Before DB Foundation migration design:

- Define retention classes.
- Define restricted artifact access.
- Define redaction markers.
- Define secret scan gate.
- Define redaction correction entry behavior.
- Define security finding visibility.

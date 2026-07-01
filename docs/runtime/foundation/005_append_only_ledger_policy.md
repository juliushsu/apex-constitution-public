# Append-Only Ledger Policy

Status: Foundation Policy
Version: 0.1
Scope: Runtime execution ledger immutability and correction rules

## Purpose

This document defines the append-only policy for the Runtime execution ledger.

The ledger is the audit memory of Runtime execution. It should preserve what happened, including mistakes, corrections, redactions, and human decisions.

## Scope

This policy applies to future execution ledger records and ledger-linked evidence. It does not implement storage, hashing, signing, migrations, or code.

## Core Policy

- Execution ledger is append-only.
- No destructive update is allowed.
- Correction must create a correction entry.
- Redaction must preserve audit trace.
- Hash / evidence refs should not be silently replaced.
- Runtime may append.
- APEX may evaluate.
- Human may approve.
- No agent may erase.

## Role Permissions

| Role | Ledger action |
| --- | --- |
| Runtime Layer | Append original entries and correction entries. |
| APEX OS | Evaluate ledger entries for governance, feedback, and Knowledge Evolution. |
| Human approver | Approve risk, correction policy, or redaction decisions. |
| Agent provider | May produce output for ledger capture, but may not write or erase ledger directly. |
| Viewer | Read according to permission policy. |

## Correction Policy

Corrections should:

- Reference the original `ledger_entry_id`.
- Explain the correction reason.
- Preserve original entry.
- Emit a Runtime Event.
- Link approval if correction affects high-risk or security-sensitive records.

Correction entries should not:

- Replace original action intent silently.
- Remove evidence refs.
- Remove risk signals.
- Hide failed or rejected work.

## Redaction Policy

Redaction should:

- Append a redaction/correction entry.
- Preserve original event existence.
- Preserve timestamps and actor context where safe.
- Replace secret values with redaction markers.
- Link human approval when redaction affects auditability.

Redaction should not:

- Delete the ledger event.
- Delete the fact that a sensitive value appeared.
- Preserve token, credential, private key, service role, or customer secret material.

## Evidence Hash Policy

- Hash refs should not be silently replaced.
- If an artifact is superseded, append a new artifact and correction entry.
- If a hash was wrong, append correction explaining why.
- Evidence refs should remain traceable even when the underlying artifact is redacted.

## Forbidden Actions

- Agent erases ledger entry.
- Runtime deletes ledger entry to hide failure.
- Human approval overwrites original evidence.
- APEX promotes ledger entry to Canonical Knowledge without review.
- Provider updates ledger directly.

## Phase 1A Requirement

Before DB Foundation migration design, APEX must define:

- Append-only table strategy.
- Correction entry shape.
- Redaction marker format.
- Ledger retention period.
- Ledger access controls.
- Whether ledger entries receive content hashes or signatures.

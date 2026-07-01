# Artifact API

Status: Phase 1B Draft
Version: 0.1
Scope: Artifact and evidence endpoint design

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/runtime/artifacts` | Register an artifact or evidence reference. |
| `GET` | `/runtime/artifacts/{artifact_id}` | Fetch artifact metadata by ID. |

## Schema Mapping

- Request body maps to `schemas/runtime/artifact_evidence.schema.json`.
- Future DB table maps to `runtime_artifacts`.

## POST Request Shape

Required:

- `Idempotency-Key` header
- Artifact body fields from `artifact_evidence.schema.json`

Response:

- `request_id`
- `artifact_id`
- `artifact_type`
- `review_status`
- `registered`
- `warnings`

## Artifact Rules

The API stores or returns references, not binary content.

`path_or_ref` may point to:

- Repo file
- Future object storage
- External artifact
- Provider artifact ref

Access to the underlying artifact must be checked separately.

## Redaction

Redacting an artifact reference should append an event and ledger entry. Artifact metadata may later support redaction fields, but Phase 1B does not implement storage-level redaction.

## Forbidden Operations

Artifact API must not:

- Upload secrets
- Store credentials in `path_or_ref`
- Replace `content_hash` silently
- Make security findings public by default

## Mock-only Limitation

This endpoint registers metadata only in contract form.

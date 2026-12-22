# Memory and Evidence

Konductor separates execution truth, sources, candidate knowledge, experience and projections. Data does not grant authority simply because it is remembered.

## Data model

| Object | Purpose |
|---|---|
| Artifact version | Content addressed by stable ID, version and digest; data bytes stored separately |
| EvidenceRef | Scoped observation with actual source revision, method and provenance |
| Checkpoint | Immutable materialized state at a committed event sequence |
| MemoryCandidate | Proposed durable claim with evidence and expiration |
| Experience recipe | Versioned candidate procedure with title, steps, source evidence and digest |
| Matrix | Derived projection with a watermark and lag; not authoritative state |

Local storage places relational records in SQLite and binary content in tenant-scoped blob paths. A PostgreSQL adapter exists for preview profiles; object storage and real multi-tenant operation remain profile-specific qualification work.

## Admission and retrieval

Artifact content and identity are validated on access. Sources and observations are not automatically true or canonical. A knowledge candidate requires review; experience requires a digest-bound review before admission. Search filters by scope before retrieval and revalidates evidence. Current experience retrieval uses a lexical index, not a qualified semantic/embedding service.

A recipe can guide future work but cannot silently modify a workflow, permission set, model instruction or accepted result. Human or owner-approved admission is separate from artifact creation.

Typical read-only endpoints:

- `GET /v2/artifacts`
- `GET /v2/artifacts/{artifact_id}/versions/{version}`
- `GET /v2/memory?q=term&limit=10`
- `GET /v2/experience?q=term&limit=10`
- `GET /v2/runs/{run_id}/matrix`

See [API and SDK](API-and-SDK) for the review interfaces.

## Quality and provenance

The evaluator compares actual evidence with expected sources, validates excerpts and records criteria-level outcomes. A report's reference, digest and source lineage matter more than an agent's confidence or polished output. An omission or unknown criterion must remain visible and cannot become PASS by exhaustion of the budget.

## Retention and revocation

V0.3 records logical revocation and transitive derived-artifact impacts, removes affected retrieval entries and denies access to revoked history. An explicitly requested offline local purge checks a digest-bound manifest and surviving blob references. Journal metadata is retained; copies in external backups require separate owner action.

Do not assume that deleting a file or row deletes all derived data or backups. Legitimate removal can make replay unavailable. The system must report that limitation rather than reconstruct data from unverified substitutes.

Source: `memory/artifacts.py`, `memory/evidence.py`, `memory/admission.py`, `memory/experience.py`, `memory/retention.py`, `memory/projection.py`, `memory/inbox.py`.

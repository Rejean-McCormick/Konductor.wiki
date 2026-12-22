# Contracts and ABI

The native Application Binary Interface (ABI) is a versioned, machine-readable record contract rather than a provider SDK. It is used across admission, workflow, agents, durable state and public protocol projections. The V0.3 runtime contains ABI projections and validation; not every internal record or public DTO has been exhaustively validated.

## Normative artifacts

| Repository path | Role |
|---|---|
| `contracts/KONDUCTOR_ABI.schema.json` | JSON Schema definitions for mission, scope, record references, budgets, workflow, plan, proposals, effects and events |
| `contracts/TRANSITIONS.json` | Legal state edges and guards |
| `src/konductor/resources/` | Packaged copies of schemas and SQL migrations |
| `docs/implementation/04_ABI_ET_CONTRATS.md` | Implementation contract guide |
| `docs/implementation/fixtures/` | Synthetic fixtures and canonicalization vectors |

Public and packaged copies must agree. Change machine contracts deliberately, document migration requirements, and qualify older versions before claiming compatibility.

## Identifiers and references

A stable reference identifies kind, ID and version and may pin a digest:

```json
{
  "kind": "workflow",
  "id": "audit-docs-readonly",
  "version": "2.0"
}
```

A reference is not permission. Resolution checks tenant, ownership, scope, version and digest. Never embed secrets or identity-derived privileges in model-generated parameters.

## Main contract families

- **Admission:** MissionRequest, ClientCommand, CommandEnvelope, RunMandate, Scope and BudgetVector.
- **Execution:** Run, RunManifest, WorkflowSpec, StateSchema, ChannelSpec, PlanRevision, TaskSpec, RuntimeEvent and checkpoint references.
- **Cognition:** AgentProposal, ContextPack and Verdict.
- **Mediation and evidence:** EffectIntent, approvals, receipts, artifact versions and evidence references.

Read the exact schema before constructing a request. Native workflow bundles accepted by the loader are not identical to persisted WorkflowSpec projections.

## Canonical values and digests

The implemented JSON profile bounds integers to the safe range, rejects floats, duplicate keys and non-finite values at strict ingress, validates Unicode, and orders object properties by UTF-16 code units. Digest calculation uses canonical bytes. Do not assume that arbitrary JSON serialization, alternate numeric forms or rendering text yields the same digest.

Canonicalization and hash-chain vectors must be qualified against the specified profile. Full general-purpose JSON numeric interoperability is not a current claim.

## Commands and errors

Commands have explicit identities, schema version, type and payload. Run mutations also bind a run reference and expected committed sequence. Reuse an existing command identity only for an identical logical request. Stale sequence, incompatible payload or digest conflict requires inspection, not automatic overwrite.

Stable error categories include `INVALID_CONTRACT`, `UNAUTHORIZED`, `CONFLICT`, `ILLEGAL_TRANSITION`, `STALE_FENCE`, `BUDGET_EXHAUSTED`, `REPLAY_UNAVAILABLE`, `CURSOR_EXPIRED`, `APPROVAL_EXPIRED`, `INSUFFICIENT_EVIDENCE` and `RETRYABLE_DEPENDENCY`. Check the actual error envelope and retryability before taking action.

The local API exposes schema definitions at `GET /v2/schemas/{name}` and stored scoped records at `GET /v2/records/{kind}/{id}/{version}`. These are development interfaces; see [API and SDK](API-and-SDK).

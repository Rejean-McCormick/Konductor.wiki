# Tools and External Effects

Hands mediates all registered tool operations. An agent proposal, a model function call or an available credential is never an authorization.

## Tool catalog

A ToolDefinition is identified by name, version and digest, with action, destination, capability, risk, input/output schemas, approval requirement and idempotency/reconciliation contract. Reject reserved identity, scope, policy and secret fields supplied by model-generated arguments.

Current source includes a fake export, a fake compensation adapter and an optional offline-container job adapter. Real tool/provider integrations require explicit approved profiles and qualification.

## Effect lifecycle

```mermaid
flowchart TD
    I["Recorded immutable intent"] --> G{"Fresh policy + valid approval?"}
    G -->|No| N["Denied / expired"]
    G -->|Yes| A["Authorized + recorded dispatch"]
    A --> R{"Receipt available?"}
    R -->|Confirmed| C["CONFIRMED"]
    R -->|Proven absent| F["FAILED_NO_EFFECT"]
    R -->|Ambiguous| U["UNKNOWN"]
    U --> Q["Reconcile by stable operation identity"]
    Q --> C
    Q --> F
    Q --> B["Blocked / operator review"]
```

An operation's binding contains the exact run, step, principal, tool version, scope, risk, destination, argument digest and deadline. Approval matches the immutable binding; changed parameters need a new eligible decision. Dispatch checks current authority, lease and approval before crossing the effect boundary.

## Critical failure windows

| Window | Correct behavior |
|---|---|
| Before dispatch | Revalidate the same admissible intent |
| After dispatch, before receipt | Mark UNKNOWN; do not blindly retry |
| After receipt, before commit | Reuse the existing receipt |
| After commit, before notification | Relay the outbox; deduplicate delivery |
| Expired worker returns late | Reject stale state commit; account for useful external observation |

Exactly-once external execution cannot be guaranteed unconditionally. It depends on a qualified remote contract and an idempotency/query protocol. The local simulator is not proof for a real provider.

## Approval and reconciliation (local simulation)

```bash
konductor --home .konductor approval list RUN_ID
konductor --home .konductor approval decide RUN_ID APPROVAL_ID DIGEST OPERATION_ID APPROVE
konductor --home .konductor run effects RUN_ID
konductor --home .konductor effect reconcile RUN_ID OPERATION_ID
```

Use actual IDs and digest from the inspected run. Do not fabricate an approval, change arguments after approval, or reconcile an unrelated operation.

## Compensation

A compensation is a **new independently authorized operation**, not an automatic rollback. V0.3 provides a fake compensation service for a confirmed simulated export; it links the new run to the original operation and retains both receipts. The current API exposes this through `POST /v2/runs/{run_id}/compensation`; see [API and SDK](API-and-SDK). Live compensation requires an actual owner contract.

Source: `hands/registry.py`, `hands/service.py`, `hands/mediation.py`, `hands/compensation.py`, `adapters/fake/tools.py`, `adapters/ops/sandbox_tool.py`.

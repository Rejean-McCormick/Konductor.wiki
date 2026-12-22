# System Architecture

Konductor defines its own mission, mandate, state, plan, effect and evidence semantics. The architecture is independent of programming languages and frameworks. The current implementation chooses a Python modular monolith and local SQLite as its initial profile.

## Six functional planes

```mermaid
flowchart TD
    U["User or owner application"] --> P["Protocol: admission and interfaces"]
    P --> K["Kernel: durable execution authority"]
    K --> W["Workflow: validated plan"]
    W --> A["Agent: cognition and proposals"]
    A --> W
    W --> K
    K --> H["Hands: mediated tools and effects"]
    H --> K
    K <--> M["Memory, artifacts and evidence"]
    K --> O["Operator console and projections"]
    S["Authority, policy, audit and budgets"] -.-> P
    S -.-> K
    S -.-> H
    S -.-> M
```

| Plane | Responsibility | Boundary |
|---|---|---|
| Protocol | Authentication, mission admission, command identity, API/CLI/SDK and event presentation | No authority from an unverified client payload |
| Kernel | Run and task lifecycle, scheduling, reservation, leases, commit, state, cancellation and recovery | Single logical writer of authoritative transitions |
| Workflow | Versioned specification, DAG validation, routing, dependencies, fan-in and bounded repair | Proposes admissible work; cannot bypass the Kernel |
| Agent | Model gateway, context, planning and reasoning, proposed results and evaluation | No direct state writes, credentials or tool dispatch |
| Hands | Typed tool registry, policy, approval, intent, dispatch and receipt reconciliation | No permission inferred from generated text |
| Memory and artifacts | Immutable artifact versions, provenance, work memory, governed knowledge and Matrix projection | No implicit promotion or independent authorization |

Security, budgets, evaluation, multilingual behavior, observability and human control are cross-cutting concerns, not competing state authorities.

## Mission-to-evidence lifecycle

1. A verified principal submits a mission, requested inputs, capabilities, limits and acceptance reference.
2. Admission intersects requested scope with configured policy and available authority. It pins a workflow and creates an effective run mandate.
3. The workflow compiler validates a bounded plan. The router favors the lowest sufficient agenticity mode.
4. The scheduler reserves resources, acquires an attempt lease and supplies immutable input context.
5. A deterministic executor or agent produces typed results or proposals. Hands mediates any allowed tool intent.
6. The Kernel validates proposals, data, fences, budget and transitions. Accepted writes are reduced at a commit boundary.
7. Committed events, checkpoints and the outbox establish durable history. Matrix is an observable projection of this history.
8. An evaluator checks hard criteria and evidence. If necessary, a bounded repair or human interruption is requested.
9. The run finalizes its report with provenance, outcome, costs and limitations. Finalization is not external publication.

## Architecture decisions

- Separate state authority from cognitive work.
- Keep the native ABI stable across provider substitution.
- Immutable versioned catalogs and records.
- No dual-write authoritative state with an external engine.
- Version and qualify new adapters before activation.
- Use idempotent commands, independent external operation identities and reconciliation.
- Protect tenant scope at data access and dispatch, not merely in prompts.
- Version changes to contracts and authority in Architecture Decision Records (ADRs).

A component is replaceable only if it fulfills the relevant port and passes conformance tests. The [Durable Runtime](Durable-Runtime), [Contracts and ABI](Contracts-and-ABI) and [Authority and Security](Authority-and-Security) pages describe these invariants in more detail.

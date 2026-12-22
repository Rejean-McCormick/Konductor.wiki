# Authority and Security

Konductor's security model is based on an authenticated, scoped mandate rather than instructions written in natural language. The presence of an agent, model, tool or credential cannot expand the mandate.

## Authority boundaries

Admission derives an effective intersection of the principal's authority, requested resources, workflow capabilities, eligible tools, allowed destinations and current policy. Delegation can narrow the mandate but never enlarge it. Revalidate authority at sensitive read, export, dispatch, commit and promotion boundaries. Fail closed when a required authority is unavailable.

The intended risk classes are independent of D0–D4:

| Class | Example policy treatment |
|---|---|
| R0 | Authorized non-sensitive local read |
| R1 | Draft write in a limited sandbox and controlled promotion |
| R2 | Sensitive export or bounded reversible external modification; exact policy/approval gate |
| R3 | Irreversible or privileged mutation; explicit fresh approval and qualified profile |
| FORBIDDEN | Out-of-mandate action, raw secrets, exfiltration or unregistered tool; deny |

Even a read-only model invocation can be sensitive if it sends protected data across a boundary.

## Threat model

| Threat | Required control |
|---|---|
| Prompt injection from documents, tools or memory | Treat as data; validate machine proposals and enforce scope outside the model |
| Cross-tenant access | Scoped references, tenant-filtered stores/queries, cache/index isolation and tested RLS in shared profile |
| Stale worker/approval | Lease fencing, generation, exact digest and expiry; fresh authority at dispatch |
| Tool version tampering | Immutable catalog version and pin; reject mismatches |
| Duplicate external effects | Stable operation identity, dispatch ledger and explicit reconciliation |
| Secret exposure | Broker a short-lived credential handle outside model arguments; never log secrets |
| Budget abuse | Atomic reservation and conservative uncertainty accounting |
| Memory poisoning or fabricated evidence | Scoped evidence verification and explicit review; no automatic promotion |
| Data deletion and projection leakage | Revocation, retention and derived-index invalidation; scope every read |

## Identity and credentials

The local-sim profile has a fixed local tenant and operator; the loopback console uses a bearer token. This is not a production identity system. Team/cell preview source includes pinned OIDC issuer-key and subject-to-tenant mapping, together with PostgreSQL scoping. The mapping and real issuer contracts must be supplied and qualified by the operator.

The optional credential broker issues short-lived one-use handles scoped to principal, operation and destination. Secrets must remain outside model context, arguments, traces and committed configuration.

## Sandboxing

A worktree or copied directory is not a security sandbox. The target architecture requires actual filesystem, process, resource and network isolation for arbitrary code. The optional V0.3 container adapter restricts jobs to a pinned manifest, image digest, read-only source mount and offline network policy. It has not been tested as a real isolation boundary.

Never enable remote models, external tools, shared profiles or sandbox execution based solely on the presence of implementation code. Read [Deployment and Operations](Deployment-and-Operations), obtain authorization and collect qualification evidence.

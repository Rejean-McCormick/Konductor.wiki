# Repository and Development

Konductor is a native kernel with dependency-driven ports. This page helps humans and coding agents locate the authoritative source and preserve the architecture.

## Repository map

```text
Konductor/
├── AGENTS.md
├── README.md
├── pyproject.toml
├── contracts/                 # normative ABI and transitions
├── configs/                   # local and disabled preview examples
├── migrations/                # additive SQL
├── workflows/                 # native workflow bundle examples
├── src/konductor/
│   ├── bootstrap.py           # runtime composition
│   ├── contracts/             # validation, digests, budgets, identity
│   ├── domain/                # native records and channel contracts
│   ├── kernel/                # authoritative lifecycle/commit/recovery
│   ├── workflow/              # validation, plan, node execution
│   ├── agent/                 # model gateway, proposals, context, evaluation
│   ├── hands/                 # mediated effects, approval, compensation
│   ├── memory/                # evidence, artifacts, knowledge, retention
│   ├── adapters/ and ports/   # replaceable implementations and interfaces
│   ├── protocol/ and web/     # CLI, SDK, API, console
│   ├── ops/                   # config, telemetry, quotas, DR, release
│   └── resources/             # packaged schema and migration copies
├── tests/unit/
├── tests/integration/
├── scripts/
├── deployment/
└── docs/
    ├── architecture/          # normative v2.0 reference
    ├── implementation/        # detailed implementation kit
    ├── implementation/tracking/
    ├── evidence/
    └── statut/
```

## Development rules for humans and AI agents

1. Read `AGENTS.md`, `docs/ai/INDEX.md`, the normative architecture and actual task state.
2. Identify owner, producer, consumer, contract, version, permission and required evidence before changing a boundary.
3. Keep the single authoritative Kernel. Never let a provider or remote agent write durable state directly.
4. Validate ABI objects, guard transitions, pin versions, scope all reads, reserve budgets and preserve operation identities.
5. Use synthetic local fixtures; real external effects and owner integrations need separate approval.
6. Implement or repair code, write positive/negative tests for the actual invariants, then execute the authorized qualification scope.
7. Record real output, revision, environment, observed error and artifact digest. Never fabricate evidence or silently mark DONE.
8. Update docs and tracking only to reflect actual observed state; a partial implementation is not a qualified feature.

## Typical change types

| Change | Required review |
|---|---|
| New deterministic or model node | Workflow contract, I/O schemas, channel writers, budget reservation and acceptance |
| New tool | Typed schema, scope, risk, pin, approval, receipt/reconciliation tests and sandbox |
| Model adapter | Eligible profile, data classification, egress, cost, uncertainty, credential scope |
| Schema or transition | ADR, compatibility/migration, canonical fixtures, replay and negative cases |
| Shared storage | Tenant access, atomicity, concurrency, RLS, recovery and isolation |
| UI/API | Same command authority and errors; no direct state writes; cursor and approval tests |
| Memory or search | Provenance, scope-before-index retrieval, review, TTL and revocation |
| Release | Real lock/SBOM, evidence manifests, independent review and signed promotion |

See [Qualification and Diagnostics](Qualification-and-Diagnostics) for the Q matrix and [Implementation Status](Implementation-Status) for current blockers.

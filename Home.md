# Konductor

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The runtime version and local qualification evidence are updated from 0.3.0.dev0 to 0.4.0.dev0, without claiming normative qualification.
>
> **Version/scope: ** 0.4.0.dev0 (local-tested development; architecture reference v2.0). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

**A durable, adaptive and governed agentic AI runtime.**

Konductor turns a bounded mission into verifiable work. It combines deterministic execution, model calls, workflows, specialized agents, external tools, evidence and human decisions under one native execution authority: the Konductor Kernel.

Konductor is not a model provider, a chatbot framework, a universal business-task manager or an identity provider. It is a control plane for AI execution. Applications may integrate Konductor without transferring ownership of their domain data, policies or decisions.

> **Version scope:** this wiki describes architecture reference v2.0 and the source snapshot runtime `0.4.0.dev0`. The architecture describes the intended system. The code is a local-tested development implementation, not normatively qualified. Production readiness, external integrations and Q01–Q40 qualification have not been established. See [Implementation Status](Implementation-Status) before operational use.

## Start here

| Reader | Recommended path |
|---|---|
| New user | [Getting Started](Getting-Started) → [Operator Guide](Operator-Guide) |
| Architect | [System Architecture](System-Architecture) → [Durable Runtime](Durable-Runtime) |
| Workflow or AI developer | [Workflows and Planning](Workflows-and-Planning) → [Agentic Execution](Agentic-Execution) |
| API integrator | [Contracts and ABI](Contracts-and-ABI) → [API and SDK](API-and-SDK) |
| Security or operations engineer | [Authority and Security](Authority-and-Security) → [Tools and External Effects](Tools-and-External-Effects) → [Deployment and Operations](Deployment-and-Operations) |
| Contributor | [Repository and Development](Repository-and-Development) → [Qualification and Diagnostics](Qualification-and-Diagnostics) |

## Core design

- **A single logical execution authority.** Agents propose; the Kernel checks, schedules, commits and records.
- **Durable execution.** A committed event journal, checkpoints, versioned plans, budgets, leases and an effect ledger distinguish accepted work from tentative results.
- **Graduated agenticity.** Choose the simplest execution mode that satisfies the mission: D0 deterministic execution through D4 coordinated delegation.
- **Bounded authority.** Every run is governed by a mandate. Delegation cannot create permissions. Models and tools never infer authority from prompts.
- **Evidence before success.** Results must satisfy explicit acceptance criteria. Failure, partial success, uncertainty and missing evidence remain visible.
- **Replaceable adapters.** Model providers, storage, external tools and integration protocols are choices behind native contracts; no third-party framework defines Konductor's state semantics.

## Source of truth

The main repository is the authoritative location for machine contracts, source code and implementation evidence. This English wiki is a navigation and explanation layer, not a replacement for signed owner contracts or versioned architecture decisions.

Repository entry points:

- `docs/architecture/00_REFERENCE.md` — normative architecture.
- `docs/implementation/00_START_HERE.md` — implementation kit for humans and coding agents.
- `contracts/KONDUCTOR_ABI.schema.json` and `contracts/TRANSITIONS.json` — machine contracts.
- `docs/implementation/tracking/STATE.json` — actual task and qualification status.
- `docs/statut/ETAT_REALISATION.md` — factual realization status.

See the [Glossary](Glossary) for the project's exact terminology.

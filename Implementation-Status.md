# Implementation Status

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The 21 December owner report records 87 passing local synthetic tests, zero failures and one real-sandbox test deselected, plus loopback SDK/HTTP smoke and a synthetic D0–D4 benchmark. Local checks exist for all 40 qualification scenarios; no task is DONE. The kernel, agentic execution, hands/effect ledger, evidence memory, HTTP/CLI/SDK and local operator console are development implementations. K041–K043 integrations remain blocked on owner contracts/qualification. The 21 December campaign is historical relative to the later recovery source. Formal profile qualification, verified dependencies, real sandbox, external providers, PostgreSQL staging and production deployment remain open. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**Reference architecture: v2.0. Historical runtime snapshot: 0.3.0.dev0.**  
The following V0.3 notes are retained as historical context. See the current checkpoint above for V0.4 (21–23 December 2026).

This page separates the intended architecture from source implementation and verified outcomes. Consult the current main repository `docs/implementation/tracking/STATE.json` before relying on these historical counts.

## Source coverage

| Surface | Present in the development source | Remaining validation / limits |
|---|---|---|
| Kernel | Journal, checkpoints, reservations, scheduler, fencing, CAS changes, typed channels, reductions, branching and cancellation | Functional invariants, fault tolerance, concurrency and migration |
| Workflows and agents | Native audit catalog, D0–D4 router, proposal ledger, bounded episodes, plan extension and read-only delegated runs | General business capabilities, comparative routing evidence, safety of all plan changes |
| Hands and gateway | Typed registry, fake export/compensation, model profile pins, broker, opt-in remote model/container adapters | Live contracts and real external safety not qualified |
| Knowledge and evidence | Scoped artifact/evidence services, memory review, lexical experience retrieval, logical revocation and offline purge path | Complete retention/backups, evidence and external index validation |
| Protocol and console | CLI, SDK, FastAPI, console and additional V0.3 endpoints | End-to-end contract and interactive tests |
| Deployment | SQLite default; preview PG/RLS, OIDC, quotas/cells, backup/restore and release-control source | No real preview deployment, load/DR or production proof |
| Supply chain | Dependency lock generator and SBOM/manifest script | Resolved hashed lock, clean install and signed real qualification evidence |

The V0.3 batch enriched all 27 tickets previously identified as partial. Source coverage is not a completed acceptance ticket. K001 and K047 still depend on real reproducible locks and qualification/promotion proofs. K041–K043 are blocked by missing owner/integration contracts for IK, Orgo, Konfid, diK, Spek, MCP/A2A. K048 is the outstanding qualification campaign.

## Observed checks

- V0.3 construction: Python compilation, JavaScript syntax check, migration-copy equality and archive integrity.
- No V0.3 functional mission campaign, pytest suite, benchmark, staging connection, external dispatch, container execution or production DR was performed during construction.
- Subsequent Konductor-Diag read-only baseline inspected structures and reported WARN; it did not execute Konductor runtime code. The inspected repository fingerprint remained unchanged.
- Older V0.2 smoke results are historical, not V0.3 proof.

In the historical V0.3 snapshot, Q01–Q40 were NOT_RUN. The V0.4 local source report records candidate checks for all 40 scenarios; full normative qualification remains open. No K ticket is marked DONE without actual acceptance evidence. Do not report Konductor as production-ready or security-certified.

## Historical V0.3 milestone (see the current V0.4 evidence above)

1. Produce real dependency locks and reproduce clean installation.
2. Execute the approved local tests, including migration, ledger, fencing, schema and UI cases.
3. Fix defects against the actual code and repeat relevant tests; avoid patching reports to manufacture PASS.
4. Establish dedicated Q01–Q40 tests and stage-specific evidence.
5. Obtain the missing owner contracts, provision and qualify external profiles separately.
6. Promote only after independent review and signed evidence.

Relevant sources: `docs/statut/ETAT_REALISATION.md`, `docs/implementation/COMPLEMENTS_V0.3.md`, `docs/evidence/BUILD_V0.3.md`, BACKLOG/STATE/QUALIFICATION_MAP tracking JSON.

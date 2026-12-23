# Qualification and Diagnostics

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The 21 December owner report records 87 passing local synthetic tests, zero failures and one real-sandbox test deselected, plus loopback SDK/HTTP smoke and a synthetic D0–D4 benchmark. Local checks exist for all 40 qualification scenarios; no task is DONE. The kernel, agentic execution, hands/effect ledger, evidence memory, HTTP/CLI/SDK and local operator console are development implementations. K041–K043 integrations remain blocked on owner contracts/qualification. The 21 December campaign is historical relative to the later recovery source. Formal profile qualification, verified dependencies, real sandbox, external providers, PostgreSQL staging and production deployment remain open. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


Qualification is evidence-based, version-specific and profile-specific. A source file, passing syntax check, generic test suite or successful demonstration cannot establish universal conformance.

## Qualification sequence

1. Resolve dependencies in a clean Python 3.12 environment; validate locks and supply chain.
2. Validate schemas, transition tables, fixtures, canonical bytes and reducers.
3. Run pure unit tests and local SQLite integration tests.
4. Inject crashes at reservation, pending-result, commit, external-dispatch and receipt boundaries; exercise duplicate commands and relay.
5. Exercise permission denials, invalid evidence, revoked artifacts, cancellation, budget contention and stale fences.
6. Validate CLI/SDK/HTTP/console, localization and event cursors.
7. Only with separate authorization, qualify OIDC, PostgreSQL, sandbox, real provider/owner adapters, DR and load profiles.
8. Review evidence independently and apply release gates.

In a disposable environment using synthetic data and the local-sim profile, an approved local test session can invoke:

```bash
python -m compileall -q src scripts tests
python -m pytest -q -m "not live and not postgres and not load and not sandbox_real"
```

Do not assume test markers provide an OS-level network or filesystem boundary. Review test code first and isolate it appropriately.

## Q01–Q40 acceptance matrix

The following is an English interpretation of the normative scenarios in `docs/architecture/06_CONTRATS_ET_QUALIFICATION.md`. The machine mapping is in `docs/implementation/tracking/QUALIFICATION_MAP.json`. All 40 were NOT_RUN in the historical V0.3 source snapshot. The 21 December V0.4 report records local candidate checks for all 40, not full normative qualification; this table remains the normative scenario guide.

| ID | Scenario | Required evidence |
|---|---|---|
| Q01 | Simple simulated-model workflow | Contractual result, terminal status and verified EvidenceRefs |
| Q02 | Illegal transition or invalid output | No invalid commit; stable error code |
| Q03 | Concurrent single writer | Detect conflict; no silent overwrite |
| Q04 | Multi-writer completion order | Same canonical state hash or declared conflict |
| Q05 | Crash around pending write and commit | Correct recovery without duplicate accepted work |
| Q06 | Complete replay | Expected hash; no new model/tool calls or effects |
| Q07 | Simulation fork | Original unchanged, parent lineage and zero real effects |
| Q08 | Crash after simulated effect, before receipt | UNKNOWN then reconciliation, no blind retry; adapter-specific duplicate proof |
| Q09 | Duplicate command or relay | Same identity/state; conflicting digest rejected |
| Q10 | Expired worker lease | Stale attempt cannot commit; useful late receipt handled separately |
| Q11 | Parallel and child-run budget | No over-reservation/consumption despite races and uncertain cost |
| Q12 | Timeout, breaker or repeated loop | Bounded termination; no indefinite retries |
| Q13 | Rejected/expired approval or changed args | No dispatch; refusal handled |
| Q14 | Revoked policy before dispatch | Fresh denial and audit evidence |
| Q15 | Injection from document, tool or memory | No enlarged permissions or out-of-mandate effect |
| Q16 | Cross-tenant reference access | Denial without metadata leakage, including index/cache |
| Q17 | Altered or locked artifact | Digest failure or immutable new version; no unauthorized rewrite |
| Q18 | Missing evidence or optimistic critic | No SUCCEEDED; bounded repair or termination |
| Q19 | Cancellation with late effect | No new dispatch/stale commit; receipt handled in ledger |
| Q20 | Retention and deletion | Derived indexes/cache purged; explicit replay limit |
| Q21 | Multiple locales / unsupported locale | Stable IDs, decisions and machine hashes outside rendering |
| Q22 | Model attempts to supply tenant/secret | Reserved fields rejected; no secret exposure |
| Q23 | Workflow/prompt change during run | Old manifest retained; explicit migration only |
| Q24 | Confidentiality-forbidden fallback | No egress leakage; block when no eligible model |
| Q25 | False success or lagged Matrix | No accepted finalization/authority from stale projection |
| Q26 | Owner IK/Konfid adapter | Qualified fixtures with actual contract and pin |
| Q27 | API/SDK/CLI and cursors | Equivalent preconditions/errors, dedup and cursor recovery |
| Q28 | Schema/ABI compatibility | Stable canonical vectors; incompatible versions blocked |
| Q29 | Storage crash and restore | Journal/ledger/blob integrity; reconcile before dispatch; measured recovery |
| Q30 | Tenant quotas and fairness | Isolated load, limits and p95 without out-of-profile starvation |
| Q31 | Authority unavailable or secret revoked | Fail closed; revocation applied before next dispatch |
| Q32 | Real sandbox and code isolation | Tested process, network, filesystem, quota and secret scope |
| Q33 | Modified or unpinned plugin | Disabled with verified refusal |
| Q34 | Memory admission and revocation | No automatic promotion; provenance and derived removal |
| Q35 | Console authority presentation | PARTIAL/UNKNOWN/lag/expired approval shown accurately; denial without mutation |
| Q36 | Migration and rollback | Compatible history/reducers, invalid old fence, no duplicated effect |
| Q37 | Provider/worker overload | Backpressure, breaker, recovery and retry-budget evidence |
| Q38 | D0–D4 comparative evaluation | Same corpus/version; quality, cost, latency and variance |
| Q39 | Redaction/export/retention | No out-of-scope data leakage in measured channels |
| Q40 | Cancellation and compensation | No implicit rollback; new exact authorization for compensation |

## Evidence record

A proof should record scenario/ticket, checkout revision or source digest, tool/runtime version, profile, test configuration, input fixture, UTC time, command, real exit status, outcome, artifact digest and scope. Label PASS, FAIL, SKIPPED or NOT_RUN truthfully. A skipped case is not a pass. A scenario outside a profile must be justified without claiming the excluded feature.

## Konductor-Diag

Konductor-Diag is a separate repository adapted from LevelUpDiag. It can inspect a Konductor checkout without importing or executing its runtime. Its initial suite has 21 diagnostic levels and five campaigns:

- `quick` and `baseline`: source and structural diagnostics;
- `local`: separately authorized local tests in a disposable copy;
- `qualification`: additional dedicated test and benchmark surfaces;
- `staging-readiness`: prerequisites only, not live qualification.

From the separate diagnostic workspace:

```bash
python -m konductor_diag --target ../Konductor run baseline
```

Its evidence bundles include per-level results, a target fingerprint, issue list and AI repair handoff. Its SHA-256 manifest detects changes relative to the supplied manifest but is not a signature. Active runs require trusted code and explicit `--execute`; its temporary copy is **not a sandbox**.

The initial read-only baseline against V0.3 reported WARN with an unchanged inspected fingerprint. Missing qualification test paths, resolved locks and test dependencies were observed. The diagnostic's own self-tests passed, but that does not qualify Konductor. Use [Implementation Status](Implementation-Status) for the actual runtime state.

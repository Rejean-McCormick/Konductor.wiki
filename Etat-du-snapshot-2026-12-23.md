# Source review — 23 December 2026

**Konductor — 0.4.0.dev0 (local-tested development; architecture reference v2.0)**

The runtime version and local qualification evidence are updated from 0.3.0.dev0 to 0.4.0.dev0, without claiming normative qualification.

## Scope

Documentary reconciliation of the 23 December 2026 SmartDump. Historical results retain their dates; source presence does not imply a test run, admission or activation.

## Source observations

- The 21 December owner report records 87 passing local synthetic tests, zero failures and one real-sandbox test deselected, plus loopback SDK/HTTP smoke and a synthetic D0–D4 benchmark. Local checks exist for all 40 qualification scenarios; no task is DONE.
- The kernel, agentic execution, hands/effect ledger, evidence memory, HTTP/CLI/SDK and local operator console are development implementations. K041–K043 integrations remain blocked on owner contracts/qualification.
- The recovery source updated on 23 December validates recorded results and their digests to settle known/uncertain usage; its explicit boundary is that a failed wave never publishes its staged writes.
- The 21 December campaign is historical relative to the later recovery source. Formal profile qualification, verified dependencies, real sandbox, external providers, PostgreSQL staging and production deployment remain open.

## Owner repository sources

| Repository-relative file | SHA-256 of captured source |
|---|---|
| `pyproject.toml` | `f5ece89b1c82cac95491b49efec452c8f78307d428db6e5a7b78eba594645a51` |
| `README.md` | `05b688094ef465d29dbf8bae5d6b028eadcbe63d36cf248d5b99251c872a23ce` |
| `docs/statut/ETAT_REALISATION.md` | `d4037ae78534e5d3012fe748359eaf6584af67c8d909ace5dd1141c27829e95b` |
| `docs/evidence/LOCAL_TEST_V0.4.md` | `9a954dd174fbe97107bf7513d4ff21792e12bbf4b1e7c07e532da5c2730def8f` |
| `src/konductor/kernel/recovery.py` | `67264a21ff08ef35c90f93c94abcebc1ec77accede3001eed2c602f6ab63fbe2` |

## Wiki navigation

- [Home](Home)
- [Implementation Status](Implementation-Status)
- [Getting Started](Getting-Started)
- [Durable Runtime](Durable-Runtime)
- [Qualification and Diagnostics](Qualification-and-Diagnostics)

## Limits of this update

This page reflects supplied snapshots, not live GitHub. The 32 wiki pages excluded from the SmartDump by its security policy are not reconstructed. No product test, build, database access, publication, contract change or index mutation was performed for this page.

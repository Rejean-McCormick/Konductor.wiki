# Deployment and Operations

Only the local simulation is the default development profile. Preview profile composition exists in the source, but shared, remote and container execution are **not qualified or provisioned**. Do not deploy merely because a configuration file exists.

## Profiles

| Profile | Intended composition | V0.3 posture |
|---|---|---|
| local-sim | SQLite, local blobs, fake provider and fake effects, loopback console | Default; functional qualification deferred |
| model-preview | Explicit remote model configuration with constrained destinations, classifications and broker | Disabled by default; untested |
| team-preview | PostgreSQL, forced RLS, OIDC, tenant limits | Disabled; requires owner configuration and staging proof |
| cell-preview | Shared profile plus pinned tenant/cell/region routing and quotas | Disabled; distributed capacity/failover not qualified |

Configuration source: `src/konductor/ops/config.py`, `configs/`, `deployment/README.md`.

## Configuration variables

| Variable | Purpose |
|---|---|
| `KONDUCTOR_PROFILE` | Select profile; use `local-sim` for safe development |
| `KONDUCTOR_HOME` | Explicit local runtime storage directory; CLI `--home` overrides |
| `KONDUCTOR_LOCAL_TOKEN` | Local console bearer token; secret value stays private |
| `KONDUCTOR_PROFILE_MANIFEST` | Operator-reviewed preview manifest path |
| `KONDUCTOR_PROFILE_SHA256` | Expected raw manifest SHA-256 |
| `KONDUCTOR_DATABASE_URL` | Owner-provided PostgreSQL DSN for team/cell preview |
| `KONDUCTOR_MODEL_*` | Explicitly configured remote model secret variables |

Preview profiles require the correct pinned manifest and `operator_enable: true`. Activation requires separate authorization and qualification; examples remain disabled. Do not put keys or passwords in Git or the wiki.

The PostgreSQL RLS SQL script is `deployment/postgres/enable_rls.sql`; a DBA must review and apply it after approved migrations, using a runtime role without bypass authority. Actual isolation, role privileges and tenant mapping need negative tests. It is not sufficient to merely apply the script.

## Local operations

- `konductor --home .konductor ops worker --max-ticks 10` — bounded worker.
- `GET /health`, `GET /ready` — liveness and configuration/dependency readiness.
- `GET /v2/ops/metrics` — scoped minimized metrics.
- `POST /v2/ops/relay` — authorized outbox relay.
- `konductor --home .konductor ops benchmark --repetitions 5` — synthetic benchmark, only after testing authorization.

Production SLOs, alerting, distributed worker fairness, load and chaos limits are not established. Set owner-approved targets and measure latency, backlog, duplicate observations, unknown effects, lease expirations, cost and recovery without exporting sensitive data.

## Offline backup and restore

Stop all writers first. Review the source and perform restoration on a disposable copy, not production data.

```bash
konductor --home .konductor ops backup ./backup-copy
konductor ops verify-backup ./backup-copy
konductor ops restore-quarantined ./backup-copy ./restore-copy
konductor ops review-restore ./restore-copy
```

A restored copy remains quarantined until a review confirms integrity and no blocking active/ambiguous operations. Activation is a separate, explicit offline action bound to the actual review digest. Do not remove the quarantine marker manually or enable dispatch while receipt reconciliation is outstanding.

```bash
# Only after an authorized successful review of the offline copy:
konductor ops activate-restore ./restore-copy ACTUAL_REVIEW_DIGEST --writers-stopped
```

Restore activation code is not a production DR certification. Old active runtime versions require explicit migration. Measure RPO/RTO in a separate staging campaign.

## Release and supply chain

The repository includes a script to generate real dependency locks in an approved environment and a source manifest/SBOM generator. No resolved dependency hash lock or signed qualification attestation has been established. Promotion and rollback require owner-pinned verification, actual evidence digests and approval; never confuse a source snapshot with a qualified release.

See [Qualification and Diagnostics](Qualification-and-Diagnostics) and [Implementation Status](Implementation-Status).

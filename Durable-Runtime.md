# Durable Runtime

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The recovery source updated on 23 December validates recorded results and their digests to settle known/uncertain usage; its explicit boundary is that a failed wave never publishes its staged writes. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


A model is nondeterministic; accepted transitions must be reconstructible from recorded inputs and versioned rules. Durable execution is not the same as deterministic model inference.

## Identities

A **thread** groups related runs. A **run** is one admitted mission with a mandate and immutable manifest. A **task** is a logical work unit; an **attempt** is one leased execution. An external **operation** has an identity distinct from attempt identity, so retries cannot silently create new effects.

## Run state machine

```mermaid
stateDiagram-v2
    [*] --> ADMITTED
    ADMITTED --> READY
    READY --> RUNNING
    RUNNING --> READY
    READY --> WAITING
    RUNNING --> WAITING
    WAITING --> READY
    RUNNING --> SUCCEEDED
    RUNNING --> PARTIAL
    WAITING --> PARTIAL
    ADMITTED --> FAILED
    READY --> FAILED
    RUNNING --> FAILED
    WAITING --> FAILED
    ADMITTED --> CANCEL_REQUESTED
    READY --> CANCEL_REQUESTED
    RUNNING --> CANCEL_REQUESTED
    WAITING --> CANCEL_REQUESTED
    CANCEL_REQUESTED --> CANCELLED
```

| State | Meaning |
|---|---|
| ADMITTED / READY | Accepted mission and preparation for scheduling |
| RUNNING | One or more current leased activations |
| WAITING | Durable interruption, approval, clarification, pause or reconciliation |
| SUCCEEDED | Mandatory acceptance and evidence requirements met; no blocking ambiguity |
| PARTIAL | An explicitly allowed subset; remaining limits are reported |
| FAILED | Terminal failure with retained evidence |
| CANCEL_REQUESTED / CANCELLED | Cancellation requested / fenced and closed under the cancellation rules |

Terminal runs do not resume in place. A new repair, rerun or fork has its own identity. A late external receipt is still important evidence even if the originating run has terminated.

## Commit and recovery

The journal is the authority for committed transitions. Checkpoints materialize prefixes of history and are verified by digest. Pending writes are durable attempt results, **not yet committed state**.

```mermaid
flowchart LR
    A["Reserve + claim lease"] --> B["Execute bounded task"]
    B --> C["Persist pending result"]
    C --> D["Validate fence, budget, types and producers"]
    D --> E["Commit barrier"]
    E --> F["Journal + checkpoint + outbox"]
    F --> G["Matrix projection / next work"]
```

The Kernel checks fencing tokens and generation so an expired worker cannot commit. Parallel tasks produce writes in a reproducible order. Channel contracts distinguish single-writer values and append/reducer paths; a conflict is not settled by whichever worker returns last.

V0.3 adds stored versioned structural reductions and hash-chain checks. Historical journals without reductions are identified as legacy; a legacy snapshot is not proof of independent reduction verification.

## Resource accounting

Budget dimensions include:

- input/output model tokens, model calls and tool calls;
- task count, wall-clock milliseconds and storage bytes;
- maximum fan-out and depth;
- cost in integer micros and currency.

Reserve before executing. Settle actual usage after execution, conservatively account for uncertain use, and release only legitimate unused reservation. A child run draws its budget from the parent. No green verdict may hide an overrun.

## Modes of execution

| Mode | Behavior |
|---|---|
| Resume | Continue from the last commit plus admissible pending results and ledger |
| Replay | Read and verify history using recorded data; zero new model calls or effects |
| Simulation fork | New branch from an explicit checkpoint with a restricted delta; no inherited effect approval |
| Rerun/repair | New run and fresh acceptance under a new bounded request |
| Live fork | Target architecture defines new authority and effects; disabled in the current local implementation |

When a source is revoked, replay may become unavailable. Never reconstruct missing evidence by guessing.

## Source map

`src/konductor/kernel/`: admission/service, scheduler, reservations, commit, reducer/reductions, journal, transitions, recovery, retries, cancellation, forks and subruns. `migrations/` defines the persistent layout. See [Tools and External Effects](Tools-and-External-Effects) for external uncertainty.

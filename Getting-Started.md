# Getting Started

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The kernel, agentic execution, hands/effect ledger, evidence memory, HTTP/CLI/SDK and local operator console are development implementations. K041–K043 integrations remain blocked on owner contracts/qualification. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


This guide targets an **isolated local simulation** using Konductor `0.4.0.dev0`. It is a development walkthrough, not a claim that the current runtime has passed functional qualification. Use synthetic documents only. Do not point the runtime at real production data, credentials or services.

## Prerequisites

- Python 3.12 or newer, preferably a dedicated virtual environment.
- A local checkout or extracted copy of the Konductor repository.
- Python package installation approved in your environment. Resolved hash-locked dependency files are not yet supplied; installation may need network access.

## Install

From the repository root:

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -e ".[http,dev]"
```

Before starting, ensure that the runtime profile is `local-sim` and no remote preview profile is selected.

```bash
# Bash
export KONDUCTOR_PROFILE=local-sim
konductor --version
konductor --home .konductor doctor
```

PowerShell equivalent: `$env:KONDUCTOR_PROFILE = "local-sim"`.

`doctor` initializes the local runtime and reports its catalog; it is not a certification or a read-only filesystem inspection. Use a new runtime home for experiments. The home contains local SQLite state and blob files and must not be committed to Git.

## Run a synthetic mission

```bash
konductor --home .konductor demo
```

The reference demo seeds fictional documents, uses a fake model provider and submits an audit mission. Inspect the returned run ID, status, evidence and report reference. If an error occurs, follow [Troubleshooting](Troubleshooting) and record it rather than assuming success.

For an explicit simulated export exercise:

```bash
konductor --home .konductor demo --export
```

The export is fictional and may wait for approval. For a separate synthetic exercise in which the local operator explicitly approves the fake export:

```bash
konductor --home .konductor demo --export --approve-fake
```

This option does not grant approval to any real external connector.

## Submit a document

Create a fictional audit document named `example.md`, then run:

```bash
konductor --home .konductor run submit example.md \
  --goal "Audit this synthetic document" \
  --workflow audit-docs-readonly --locale en-CA
```

Copy the returned run ID and substitute it for `RUN_ID`:

```bash
konductor --home .konductor run execute RUN_ID
konductor --home .konductor run inspect RUN_ID
konductor --home .konductor run events RUN_ID
konductor --home .konductor run checkpoints RUN_ID
konductor --home .konductor run replay RUN_ID
```

Execution stops at a terminal state or a blocking condition. Replay reads recorded history; it does not rerun models or tools.

## Start the local console

```bash
konductor --home .konductor serve
```

Open `http://127.0.0.1:8765` locally and enter the bearer token printed by the terminal (or supplied through `KONDUCTOR_LOCAL_TOKEN`). Keep this token private. The server binds to loopback; do not expose it to the public Internet. Console and API flows require qualification.

## Next steps

- [Operator Guide](Operator-Guide): inspect and steer runs.
- [Workflows and Planning](Workflows-and-Planning): choose or load a workflow.
- [Qualification and Diagnostics](Qualification-and-Diagnostics): run the approved testing campaign.
- [Implementation Status](Implementation-Status): understand what has and has not been validated.

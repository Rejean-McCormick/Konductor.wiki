# Operator Guide

Use this guide with the local simulator and synthetic inputs. Confirm the runtime home and active profile before operating.

## Inspect before acting

```bash
konductor --home .konductor run list
konductor --home .konductor run inspect RUN_ID
konductor --home .konductor run events RUN_ID --after 0
konductor --home .konductor run checkpoints RUN_ID
konductor --home .konductor run children RUN_ID
konductor --home .konductor run interrupts RUN_ID
konductor --home .konductor run effects RUN_ID
```

Inspect status, sequence, accepted plan, work results, budget use/uncertainty, pending interruptions, evidence and unresolved operations. The web console exposes related views; interactive qualification is outstanding.

## Run control

| CLI action | Intention |
|---|---|
| `run tick RUN_ID` | Request one bounded scheduling tick |
| `run execute RUN_ID` | Run until terminal/blocked or the runtime limit |
| `run pause RUN_ID --reason "review"` | Request a durable pause |
| `run cancel RUN_ID --reason "operator request"` | Request cancellation and fencing |
| `run resume RUN_ID --interrupt INTERRUPT_ID` | Resolve a pause with its actual interrupt ID |
| `run replay RUN_ID --through SEQUENCE` | Verify recorded history through a sequence |
| `run fork RUN_ID --checkpoint CHECKPOINT_ID` | Create a simulation fork from the named checkpoint |

Prefix these commands with `konductor --home .konductor`. A pause or cancellation is not proof that an already dispatched external effect has stopped. Inspect the effect ledger separately.

## Workflow review and clarification

For a human-review interrupt, prepare an explicit JSON response containing the actual ID:

```json
{"decision": "APPROVE", "interrupt_id": "REPLACE_WITH_ACTUAL_INTERRUPT_ID"}
```

```bash
konductor --home .konductor run resume RUN_ID --interrupt INTERRUPT_ID --response-file decision.json
```

For an agent clarification, the response shape contains `answer` and `interrupt_id` instead of the workflow approval decision. A workflow review does not approve a Hands effect. Use the dedicated tool approval interface with exact binding.

## Evidence output

```bash
konductor --home .konductor artifact list
konductor --home .konductor artifact get ARTIFACT_ID VERSION --output report.json
```

Use actual reference IDs and versions. Store reports only in appropriate locations; provenance may contain private information. Never overwrite a previously accepted artifact version with different bytes.

## Status interpretation

- SUCCEEDED: inspect the acceptance and evidence; not a universal certification.
- PARTIAL: declared subset only; identify the remaining work.
- WAITING: inspect the interrupt and operation status before resuming.
- FAILED: record the failure and preserve evidence; request a separate repair if eligible.
- UNKNOWN (effect): reconcile, do not repeat.
- CANCELLED: no new work on that run; unresolved external observations may still require supervised reconciliation.

Continue with [Troubleshooting](Troubleshooting) and [Deployment and Operations](Deployment-and-Operations).

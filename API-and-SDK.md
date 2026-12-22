# API and SDK

The development API is implemented in FastAPI under `src/konductor/protocol/api.py` and the small synchronous Python client in `protocol/client.py`. This page lists the source-declared V0.3 endpoints. It is not an assertion of complete HTTP conformance.

## Local transport and authentication

Start the local server:

```bash
konductor --home .konductor serve
```

Base URL: `http://127.0.0.1:8765`. Authenticated routes require `Authorization: Bearer TOKEN`. Use the token from the server, never commit it. The loopback UI, `/health` and `/ready` are local development surfaces. Readiness is not certification.

```bash
curl -s http://127.0.0.1:8765/health
curl -s -H "Authorization: Bearer ${KONDUCTOR_LOCAL_TOKEN}" \
  http://127.0.0.1:8765/v2/workflows
```

Use the authenticated `GET /v2/openapi.json` and `GET /v2/schemas/{name}` to inspect the installed snapshot.

## Endpoint index

| Area | Methods and routes |
|---|---|
| Mission | POST/GET `/v2/runs`; GET `/v2/runs/{run_id}`; POST `/v2/runs/{run_id}/tick`, `/execute`, `/commands` |
| History | GET `/v2/runs/{run_id}/events`, `/events/abi`, `/events/{event_id}/payload`, `/stream`, `/checkpoints`, `/replay`, `/matrix` |
| Control | POST `/v2/runs/{run_id}/forks`, `/plan`, `/repair`, `/compensation`; GET `/interrupts`, `/children`, `/proposals` under the run |
| Effects | GET `/v2/runs/{run_id}/approvals`, `/effects`; POST `/v2/approvals/{approval_id}/decisions`; POST `/v2/effects/{operation_id}/reconcile` |
| Workflow | GET/POST `/v2/workflows` |
| Artifacts | GET/POST `/v2/artifacts`; GET `/v2/artifacts/{artifact_id}/versions/{version}`; POST `/v2/artifacts/{id}/{version}/revoke` |
| ABI | GET `/v2/schemas/{name}`, `/v2/records/{kind}/{id}/{version}` |
| Memory | POST `/v2/memory/candidates`, `/v2/memory/{candidate_id}/review`, `/v2/memory/{candidate_id}/revoke`; GET `/v2/memory` |
| Experience | GET/POST `/v2/experience`; POST `/v2/experience/{id}/{version}/review`, `/revoke` |
| Operations | GET `/v2/capabilities`, `/v2/ops/metrics`; POST `/v2/ops/relay`, `/v2/demo` |

Paths beginning with a slash in grouped entries are suffixes of the displayed full base path.

## SDK example: inspect a synthetic demo

The SDK does not own credentials, permissions, automatic retries or state. This example is intended for an explicitly authorized loopback local-sim session; it has not been executed as an HTTP test.

```python
import os
from konductor.protocol.client import Client

client = Client(token=os.environ["KONDUCTOR_LOCAL_TOKEN"])
ack = client.request("POST", "/v2/demo", {"export": False, "parallel": False})
run_id = ack["run_id"]

print(client.inspect(run_id)["status"])
result = client.execute(run_id)
print(result["status"])
```

A normal mission submission uses a `SUBMIT_MISSION` ClientCommand containing a fully populated MissionRequest. Consult the schema rather than sending a bare goal string.

## Optimistic commands

For supported mutations, send the command envelope with explicit command ID, `schema_version: "2.0"`, command type, `target_ref`, `expected_sequence` and the exact payload required by the type. Obtain the current sequence from inspect. On stale sequence, re-inspect and decide; do not silently change an old command's contents. Duplicate command identity is accepted only when the contents match.

Example request bodies for separate V0.3 services:

- Repair: `{"expected_sequence": 12, "reason": "Re-evaluate the documented defect"}`
- Compensation: `{"expected_sequence": 12, "operation_id": "REPLACE_WITH_CONFIRMED_SIMULATED_OPERATION"}`
- Memory review: `{"accept": true}`
- Experience review: `{"expected_digest": "REPLACE_WITH_ACTUAL_DIGEST", "accept": true}`
- Plan extension: `{"expected_sequence": 12, "nodes": [{"id": "extra", "kind": "DETERMINISTIC", "depends": ["inventory"], "config": {"value": {"reviewed": true}}}]}`

Sequence values and identifiers are placeholders. Approval decisions and reconciliation have dedicated binding requirements; see [Tools and External Effects](Tools-and-External-Effects).

## Events and cursor handling

Use `after` and `limit` on event listing. A stream presents events; it is not an authoritative write channel. Use committed sequence to deduplicate and detect gaps; on `CURSOR_EXPIRED` recover from an inspected checkpoint or the permitted journal. Do not infer success from a stale Matrix view. Restricted or revoked history may be unavailable.

See [Contracts and ABI](Contracts-and-ABI) for records and digest behavior.

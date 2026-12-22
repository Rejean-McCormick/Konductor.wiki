# Workflows and Planning

A workflow is a versioned executable specification; a plan is an accepted run-specific revision. Konductor's workflow compiler checks identity, supported node kind, dependency existence, acyclicity, bounds, branch conditions, channels and finalization. A workflow's control loop is not a cycle in a task DAG.

## Native node kinds

| Node | Intended use |
|---|---|
| DETERMINISTIC / INVENTORY | Local validated operation or source inventory |
| MODEL / ANALYZE | One scoped provider invocation |
| AGENT | Bounded proposal and repair episode |
| DECISION | Validated route selection |
| FANOUT / FANIN | Bounded partition and explicit join |
| APPROVAL | Workflow-level human decision, not tool authority |
| SUBWORKFLOW | Child run with narrowed scope and reserved budget |
| TOOL / EXPORT | Hands-managed operation |
| EVALUATOR / EVALUATE | Evidence and acceptance checks |
| FINALIZER / FINALIZE | Proof-bearing terminal report assembly |

The current native subset uses audit-oriented rules and does not implement every arbitrary business capability.

## Built-in reference catalog

| Workflow | Purpose |
|---|---|
| `audit-docs-readonly` | Default local source audit without export |
| `audit-docs` | Audit with optional simulated export |
| `audit-docs-parallel` | Parallel source analysis |
| `audit-inventory` | Deterministic source inventory |
| `audit-agent` | Bounded cognitive agent |
| `audit-conditional` | Conditional path |
| `audit-map-reduce` | Partition and join |
| `audit-human-review` | Explicit human workflow decision |
| `audit-delegated` | Read-only delegated subrun |
| `audit-compensation` | Internal simulated compensation mission, created through the governed compensation service |

Catalog entries are versioned. Do not execute the compensation workflow as an ordinary user-supplied export request; it requires an existing confirmed effect and its distinct linkage.

```bash
konductor --home .konductor workflow list
konductor --home .konductor workflow validate audit-docs-readonly --version 2.0
konductor --home .konductor workflow load workflows/audit-docs/workflow.json
```

## Minimal native workflow bundle

This illustrative bundle follows the current loader's native shape (not the full ABI WorkflowSpec projection). Load a new version rather than replacing an existing catalog version.

```json
{
  "id": "wiki-example-audit",
  "version": "2.0",
  "required_criteria": ["contract", "evidence"],
  "allow_partial": false,
  "nodes": [
    {"id": "inventory", "kind": "INVENTORY", "depends": []},
    {"id": "analysis", "kind": "ANALYZE", "depends": ["inventory"]},
    {"id": "evaluate", "kind": "EVALUATE", "depends": ["analysis"]},
    {"id": "finalize", "kind": "FINALIZE", "depends": ["evaluate"]}
  ]
}
```

The sample is documentation, not a newly tested workflow.

## Adaptive plans and delegation

Agents may propose PLAN_DELTA; the Kernel interprets the request, checks budget, dependencies and capability restrictions, and accepts or rejects a new immutable revision. An operator can also request an extension at an eligible pre-evaluation boundary. Committed tasks and historical plans remain immutable.

Child runs use separate IDs and causal links. The local implementation restricts child work to read-only local work; nesting must reduce the depth budget. It does not treat an agent role, handoff or parent permission as new authority. Join rules such as all-required, quorum or best-effort are explicit; they cannot hide mandatory acceptance criteria.

## Source map

`workflow/registry.py`, `workflow/validation.py`, `workflow/loader.py`, `workflow/local_catalog.py`, `workflow/control.py`, `kernel/planner.py`, `kernel/plan_service.py`, `kernel/subruns.py`. Paths in this and other source maps are relative to `src/konductor/` unless otherwise stated.

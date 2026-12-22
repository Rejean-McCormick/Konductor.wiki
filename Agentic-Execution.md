# Agentic Execution

Konductor selects agenticity according to mission complexity, available capability, risk, budget and evidence requirements. More agents are not intrinsically better.

## D0–D4

| Mode | Execution style | Example |
|---|---|---|
| D0 | Deterministic | Validate a schema or inventory sources |
| D1 | One model invocation | Extract structured observations |
| D2 | Governed hybrid workflow | Analyze, evaluate, authorize simulated export |
| D3 | Bounded cognitive agent | Explore evidence, propose repairs or clarify |
| D4 | Coordinated delegation | Partition independent sources, join results |

The native router is currently heuristic and catalog-based. Comparative utility and latency are to be measured, not assumed. D0–D4 are execution mechanisms, not security risk classes.

## Agent contract

An agent is a versioned capability with eligible modes, model profiles, input/output constraints, a permitted tool scope, budget and stop conditions. The agent has no direct control over durable state or dispatch.

| Proposal kind | Interpretation |
|---|---|
| RESULT | Proposed structured result for validation and evaluation |
| PLAN_DELTA | Proposed new bounded tasks; Kernel may accept or reject |
| ROUTE | Select an eligible route under workflow rules |
| TOOL_INTENT | Advisory suggestion for an eligible tool path; not authorization |
| CLARIFICATION | Request a human answer through a durable interruption |
| VERDICT | Advisory evaluation; cannot confer acceptance authority |

V0.3 persists proposals and decisions in the proposal ledger. Current tool-intent and verdict proposals remain advisory. The independent evaluator and Kernel remain decisive.

## Context engineering

A ContextPack is a bounded, purpose-specific view of permitted sources, provenance, revisions and language. Minimize it before model invocation. Documents, tool results, agent messages and retrieved memory are untrusted data as instructions. Omit prohibited or over-budget fragments and surface omissions to evaluation.

The gateway checks eligible model profiles, allowed data classes, destinations, mandate, lease, availability and reserved cost. It records invocation identity and observed usage. The current default is a fake local provider. Optional remote OpenAI-compatible profiles are configuration-gated, untested and not required by the architecture.

## Evaluation and repair

The evaluator verifies evidence references, expected source versions, excerpts and mandatory criteria. Hard checks precede subjective judgment. Verdicts include ACCEPT, REPAIR, REJECT and INSUFFICIENT_EVIDENCE; not every target verdict path is implemented generically.

Repair is bounded by iteration limits, repeated defect signatures, time and budget. A workflow-level repair creates a new linked run; it does not rewrite the source run or repeat its external effects.

## Benchmarking

Use the same synthetic corpus, acceptance rules, model configuration and scope across D0–D4. Measure accepted mission rate, evidence quality, model/tool calls, cost, p50/p95 latency, human interruptions, failure recovery and variance. The prepared benchmark is not proof of comparative performance.

```bash
konductor --home .konductor ops benchmark --repetitions 5
```

Only execute after authorizing a local test campaign. See [Qualification and Diagnostics](Qualification-and-Diagnostics).

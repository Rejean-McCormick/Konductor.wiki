# Glossary

| Term | Meaning |
|---|---|
| ABI | Native versioned machine contract for Konductor records and protocol objects |
| AcceptanceSpec | Explicit constraints, criteria, evidence and stop/partial rules |
| AgentProposal | Typed proposal made by an agent, never direct authority |
| Artifact | Versioned immutable content reference with digest and provenance |
| Attempt | Leased execution of a logical task |
| BudgetVector | Integer resource limits and accounting across tokens, calls, tasks, time, storage, depth, fanout and cost |
| Channel | Typed state path with declared writer/reducer rules |
| Checkpoint | Immutable materialization of a committed journal prefix |
| Command | Identified, versioned request with explicit type, payload and applicable sequence precondition |
| ContextPack | Bounded scoped input for cognition, with provenance and classification |
| D0–D4 | Deterministic, single-model, hybrid workflow, bounded agent and coordinated delegation |
| EffectIntent | Immutable binding of a logical external operation and its scope |
| EffectReceipt | Observation about an operation's externally confirmed or uncertain outcome |
| EvidenceRef | Scoped reference to verified observation/source provenance |
| Fence | Monotonic execution claim token preventing stale commit |
| Fork | A new branch/run linked to a source checkpoint; not an edit of history |
| Hands | Tool mediation, approval, dispatch and reconciliation plane |
| Journal | Authoritative sequence of committed transitions and recorded history |
| Kernel | Single logical execution authority |
| Lease | Time-limited right to perform one attempt, subject to fence and mandate |
| Matrix | Derived materialized projection with watermark and lag |
| ModelProfile | Versioned provider eligibility and capability/cost/data/destination constraints |
| Outbox / inbox | Durable delivery and consumer deduplication mechanism |
| Pending write | Persisted result not yet accepted into authoritative state |
| PlanRevision | Immutable accepted version of the run's task plan |
| Principal | Authenticated actor with tenant and action scope |
| Replay | Reconstruction of recorded history without new effects or model calls |
| Run | One admitted mission with manifest, mandate, state and history |
| RunMandate | Effective bounded authority, scopes, capabilities, deadlines and budget |
| Subrun | Child execution with causal link and narrowed authority/resources |
| Thread | Grouping of related runs |
| UNKNOWN | An effect observation is ambiguous; requires reconciliation, not blind retry |
| Verdict | Criterion-level evaluation: ACCEPT, REPAIR, REJECT or INSUFFICIENT_EVIDENCE |
| WorkflowSpec | Versioned structure for admissible execution and acceptance |
| Q01–Q40 | Normative qualification scenarios; distinct from K001–K048 construction tickets |

Use the exact identifiers and enum values from the machine ABI rather than translating them in protocol records.

# Troubleshooting

Troubleshoot in an isolated local-sim workspace. Preserve the error envelope, run ID, committed sequence, profile, runtime version and relevant evidence. Never widen permissions, change an immutable digest or erase a ledger to make a test appear green.

| Symptom | Investigate | Safe next step |
|---|---|---|
| Import/install error | Python version and clean dev environment; unresolved dependency lock | Prepare a reviewed dedicated venv and record the actual installation failure |
| UNAUTHORIZED | Principal, scope, capability, destination, revoked policy or disabled profile | Inspect authority; obtain correct permission rather than bypassing it |
| INVALID_CONTRACT | ABI schema, payload type, version, command shape or unknown workflow | Read `/v2/schemas/{name}` and loader documentation; correct the candidate input |
| CONFLICT | Stale expected sequence, reused command ID with changed contents, immutable version | Inspect latest committed state; submit a new authorized command only when appropriate |
| ILLEGAL_TRANSITION | Current state and legal edge/guard | Resolve the actual dependency or use a new run; do not edit state rows directly |
| STALE_FENCE | Attempt lease/generation and competing worker | Let recovery account for the old attempt; inspect ledger for observed effects |
| BUDGET_EXHAUSTED | Used, reserved, uncertain and limit per dimension | Reduce scope or submit a new approved bounded mandate |
| WAITING | Interrupt, approval, deadline and unresolved operation | Use the dedicated resolution mechanism; verify binding |
| UNKNOWN effect | Operation ID, receipt ledger, idempotency class and current policy | Reconcile; do not blindly dispatch again |
| FAILED / PARTIAL | Acceptance verdict, evidence and remaining criteria | Preserve evidence; request a bounded new repair if eligible |
| REPLAY_UNAVAILABLE | Missing/revoked source, old runtime version, reducer or checkpoint evidence | Report replay limitation; never reconstruct invented history |
| CURSOR_EXPIRED | Committed event position and available checkpoint | Re-inspect authorized state and resume at a valid cursor |
| Console cannot authenticate | Loopback URL, token, profile and local browser state | Restart only the local development service if authorized; do not weaken auth |
| Restore quarantined | Backup hashes, active runs, ambiguous receipts and reviewed digest | Review offline; do not remove the marker manually |
| Preview fails admission | Manifest hash, explicit enablement, missing DSN/OIDC, profile policy | Leave disabled until qualified configuration and authority are supplied |

## Diagnostic workflow

1. Record the exact issue and command; avoid sharing credentials or raw private source.
2. Use Konductor-Diag baseline in a separate workspace to inspect structural defects.
3. Inspect relevant logs, journal, checkpoints and effect ledger. Do not treat a Matrix projection or diagnostic log as authoritative.
4. Reproduce on synthetic data, capture an evidence artifact and map the defect to the relevant K/Q ticket.
5. Implement a minimal correction and rerun relevant positive and negative tests.
6. Update recorded evidence and status truthfully.

Use [Qualification and Diagnostics](Qualification-and-Diagnostics) to plan the tests. See [Authority and Security](Authority-and-Security) and [Tools and External Effects](Tools-and-External-Effects) for unsafe recovery paths to avoid.

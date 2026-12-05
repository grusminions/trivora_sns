# Project Sentinel — Judge Q&A Reference

### 1. Why is a neuro-symbolic architecture used instead of a pure LLM or pure rule-based system?
Pure rule engines detect threshold violations deterministically but cannot synthesize messy cross-signal logs, traces, and hypotheses cleanly for operators. Pure LLMs hallucinate metrics, invent arbitrary shell commands, or prematurely declare fixes "resolved". Project Sentinel separates responsibilities: **symbolic logic** handles mathematical anomaly detection, allowlist enforcement, and post-action verification, while **neural reasoning** explains root causes and suggests bounded candidate actions grounded strictly in symbolic evidence IDs.

### 2. What does the Neural Engine do?
`Neural_engine2` (powered by hosted AdaptionLabs `gemma-4-31b-it`, with local Ollama `Neural_engine` `gemma3:4b` + deterministic placeholder fallbacks) runs structured multi-stage reasoning over sanitized operational context:
1. Summarizes correlated telemetry, logs, and anomaly evidence (`InvestigationOutput`).
2. Synthesizes ranked root-cause hypotheses and propagation chains (`RootCauseDiagnosisOutput`).
3. Proposes bounded, allowlisted remediation candidates with rollback plans (`RemediationProposalOutput`) and interprets post-action verification outcomes (`VerificationInterpretationOutput`).

It clamps confidence when signals are missing, strips hallucinated `evidence_ids`, and never executes actions directly.

### 3. What does the Symbolic Engine do?
`symbolic_engine` provides deterministic, reproducible infrastructure checks:
- Ingest validation & deduplication.
- Adaptive baseline statistics and multi-detector anomaly detection (threshold + statistical/trend correlation).
- Cooldown-aware incident opening and dependency impact propagation.
- Deterministic allowlist catalog + safety rules.
- `RecoveryVerifier`: evaluates consecutive post-action telemetry snapshots against health thresholds before returning `PENDING`, `VERIFYING`, `INCONCLUSIVE`, `RECOVERED`, or `FAILED`.

### 4. Why can AI never authorize itself?
In `Neural_engine2` and `sentinel-backend`, LLM outputs are **strictly advisory**. `ActionPolicyValidator` checks every proposal against a hardcoded allowlist (`ALLOWLISTED_ACTION_SPEC`), rejects shell injection / out-of-bounds parameters, and `RecoveryManager` enforces mandatory human review for all `high` and `critical` actions regardless of any `requires_human_approval=False` flag in the request payload.

### 5. How does human approval work?
1. Staged actions requiring sign-off enter `authorization_status="pending_review"`.
2. In the UI (`Recovery Console`), clicking **Approve** opens a confirmation modal displaying exact `actionKey`, risk level, target service/container, parameters, and verification plan.
3. Calling `/api/v1/recovery/approve` records actor, reason, UTC expiration (`ttl_minutes`, default 30m), and a **SHA-256 hash (`approved_spec_hash`)** computed over `(id, action_key, target_container, sorted(affected_services), parameters)`.
4. Execution (`POST /actions/{id}/execute`) checks `authorization_status == "authorized"`, rejects unapproved attempts with HTTP `403`, rejects expired tokens, and blocks mutated parameters if the SHA-256 hash mismatches.

### 6. How does fresh telemetry verify recovery?
Executing an action never marks an incident resolved on its own (it sets `verificationResult.status = "inconclusive"` initially). The verification engine (`RecoveryVerifier` + `RecoveryManager.verify_with_post_snapshots`) enforces:
- Timestamp monotonicity: snapshots with `observed_at <= action.executed_at` are discarded as stale pre-action data.
- Stability streak: metrics (`error_rate`, `latency_ms`, `cpu`, `memory`, `dependencies_healthy`) must remain healthy across consecutive post-action samples (`streak=2/2` in Simulation Lab).
- Symbolic precedence: if the symbolic verifier reports `FAILED` or `INCONCLUSIVE`, an optimistic LLM verification summary is deterministically overridden.

### 7. What does the system currently repair?
Within the isolated `simulation_lab` and allowlisted simulation actions, Project Sentinel stages, approves, executes, and verifies bounded operations such as:
- `clear_application_cache` / `clear_cache` (cache flush)
- `scale_service_within_limit` / `scale_pool_connections`
- `drain_stale_connections`
- `restart_unhealthy_service` / `restart_container`
- `rollback_canary_deployment`
- `throttle_traffic` / `flush_queue`
- Read-only triage (`inspect_service_health`, `collect_diagnostic_logs`, `escalate_to_operator`).

Real host OS / Docker socket execution is intentionally disabled outside the Simulation Lab hook.

### 8. What remains a limitation?
1. **No production host/Docker execution**: Safe simulation only unless a tightly scoped executor is explicitly wired.
2. **Unauthenticated localhost control plane**: REST/WebSocket endpoints do not enforce user authentication tokens or RBAC yet (demo/localhost trust boundary only).
3. **Live Browser Verification Gap in Automated Session**: Interactive Chrome rendering could not be driven automatically in this session because `chrome_devtools` MCP was not installed; verified via Vite TS build + direct REST/WS contract checks instead.
4. **Git & Single-Node Storage**: Git is not initialized in this workspace folder, and default SQLite (`sentinel.db`) is single-writer.
5. **Conservative LLM selection**: Live Gemma 4 occasionally recommends diagnostic collection (`collect_diagnostic_logs`) before heavier remediation actions unless operator-staged.

### 9. How does Project Sentinel differ from conventional monitoring dashboards?
Conventional dashboards (Prometheus/Grafana) stop at **metric visualization and static threshold alerts**, leaving triage, correlation, root-cause synthesis, action selection, approval governance, and post-change verification completely manual. Project Sentinel closes the entire operational loop inside one governed workflow: **telemetry -> symbolic anomaly -> grounded AI hypothesis -> policy & SHA-256 bound human approval -> bounded execution -> deterministic post-action proof of recovery -> persistent operational memory**.

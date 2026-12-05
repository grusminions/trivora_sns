# Project Sentinel — Demonstration Scenarios & Observed Outcomes

All three scenarios run strictly against isolated simulated services (`demo-catalog-api`, `demo-checkout-api`, `demo-ledger-api`) via [run_demo_scenarios.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/scripts/run_demo_scenarios.py) and never touch real containers or host OS processes.

---

## Scenario A — Normal Monitoring (`Telemetry -> Dashboard`)

- **Command**:
  ```powershell
  .\sentinel-backend\.venv\Scripts\python.exe scripts\run_demo_scenarios.py --scenario A
  ```
- **Pipeline Exercised**: `OTelTelemetryBridge.normalize_otel_packet` -> `POST /api/v1/telemetry` -> `SymbolicBridge` -> SQLite & Prometheus `/metrics` & WebSocket `telemetry.updated`.
- **Expected Outcome**: Service remains `healthy`, metrics update cleanly, zero false-positive incidents created.
- **Actual Observed Outcome**:
  - `service_id`: `"demo-catalog-api"`
  - `telemetry_ingested`: `2`
  - `service_health`: `"healthy"`
  - `open_incidents`: `0`
  - `latest_metrics`: `cpuPercent=28.5`, `memoryPercent=42.0`, `latencyP95Ms=92.0`, `errorRatePercent=0.1`, `requestRateRps=245.0`
  - `passed`: `true`

---

## Scenario B — Successful Controlled Recovery (`Anomaly -> AI -> Policy -> Approval -> Execute -> Verify RECOVERED`)

- **Command**:
  ```powershell
  .\sentinel-backend\.venv\Scripts\python.exe scripts\run_demo_scenarios.py --scenario B
  ```
  *(Pass `--pause-b-approval` to stop at `pending_review` and demonstrate clicking **Approve** inside the browser modal.)*
- **Pipeline Exercised**: Anomalous OTel ingestion (`latency=1490ms`, `error_rate=8.4%`) -> symbolic auto-incident (`INC-4C517C51`) -> live AdaptionLabs `gemma-4-31b-it` neuro-symbolic investigation (`INV2-A06F290D`) -> allowlist policy check -> SHA-256 bound human approval -> simulated execution -> 2 fresh healthy post-action telemetry snapshots (`observed_at > executed_at`, `latency=135ms/128ms`, `error_rate=0.2%/0.1%`) -> deterministic `RecoveryVerifier` evaluation.
- **Expected Outcome**: Real neural diagnosis (`is_placeholder_ai=false`), policy-validated action execution, verified `RECOVERED`, incident status `Resolved`, history persisted.
- **Actual Observed Outcome**:
  - `incident_id`: `"INC-4C517C51"`
  - `investigation_id`: `"INV2-A06F290D"` (`is_placeholder_ai: false`)
  - `action_id`: `"REC-FB80EB4D"` (`action_key: "inspect_service_health"`)
  - `execution_status`: `"succeeded"`
  - `verification_status`: `"RECOVERED"`
  - `final_incident_status`: `"Resolved"`
  - `passed`: `true`

---

## Scenario C — Failed Recovery & Escalation (`Anomaly -> Remediation Attempt -> Persistent Failure -> FAILED`)

- **Command**:
  ```powershell
  .\sentinel-backend\.venv\Scripts\python.exe scripts\run_demo_scenarios.py --scenario C
  ```
- **Pipeline Exercised**: Critical DB pool saturation ingestion (`cpu=92%`, `memory=89%`, `latency=1960ms`, `error_rate=16.5%`, `ERROR` log) -> auto-incident (`INC-3B75C531`) -> live `gemma-4-31b-it` investigation (`INV2-606C6BA0`) -> staged & approved allowlisted action (`drain_stale_connections`, `drain_timeout_seconds=30`) -> execution succeeds, **but post-action telemetry stays degraded** (`latency=1890ms`, `error_rate=15.8%`, `dependencies_healthy=false`).
- **Expected Outcome**: Verification rejects optimistic recovery, strictly outputs `FAILED` (`healthChecksPassed=false`), marks incident `Failed` for human escalation, and records `effective=False` in operational memory/history.
- **Actual Observed Outcome**:
  - `incident_id`: `"INC-3B75C531"`
  - `investigation_id`: `"INV2-606C6BA0"` (`primaryHypothesis: "Database connection pool exhaustion in demo-ledger-api"`, confidence `65`)
  - `action_id`: `"REC-C9CCEA07"` (`action_key: "drain_stale_connections"`)
  - `execution_status`: `"succeeded"`
  - `verification_status`: `"FAILED"` (`health_checks_passed: false`)
  - `final_incident_status`: `"Failed"`
  - `passed`: `true`

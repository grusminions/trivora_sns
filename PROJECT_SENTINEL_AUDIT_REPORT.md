# Project Sentinel — Telemetry-to-Intelligence End-to-End Integration Audit

**Audit Date**: 2026-12-06  
**Workspace**: `C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2`  
**Audit Objective**: Trace an actual telemetry event through all 10 layers of Project Sentinel, catalog every schema mismatch, missing adapter, duplicate pathway, and disconnection, and establish a minimal dependency-ordered plan for one reproducible live end-to-end lifecycle (`Telemetry -> Detection -> Investigation -> Policy -> Controlled Recovery -> Verification -> Memory -> Frontend`).

---

## 1. Architecture Integration Diagram

```text
[1. Monitoring / OTel Collector]   <-- NOT IMPLEMENTED (no OTel collector config or OTLP protobuf endpoint)
         |
         | POST /api/v1/telemetry  (normalized JSON: TelemetryIngestRequest)
         v
[2. Backend TelemetryManager]      sentinel-backend/app/services/telemetry_manager.py
         |   - Persists TelemetryRecordModel + ServiceModel (SQLite sentinel.db)
         |   - Uses hardcoded thresholds (cpu>=90, lat>=1500, err>=5)
         |   X DISCONNECTED: never invokes SymbolicIntelligenceEngine, never auto-creates incidents
         |
         | (gap: manual POST /api/v1/incidents + manual POST /api/v1/investigations required today)
         v
[3. Symbolic Engine]               symbolic_engine/core/engine.py (standalone; in-memory MemorySymbolicRepository)
         |   - Telemetry ingestion adapter exists ONLY inside symbolic_engine/interfaces/backend_interface.py
         |   X DISCONNECTED from sentinel-backend telemetry ingestion & SQLite persistence
         v
[4. Neural_engine2 (Primary)]      Neural_engine2/app/main.py -> IncidentHandler -> AdaptionLabs (gemma-4-31b-it)
   [Neural_engine (Fallback)]      Neural_engine/reasoning_engine.py -> Ollama (gemma3:4b)
         |   ^ Called by OrchestrationService.run_investigation() with raw SQLite incident + recent telemetry
         |   ! Schema drift: allowlists diverge (5 keys blocked/dropped between Neural_engine2 & backend)
         v
[5. Incident Management]           sentinel-backend/app/services/incident_manager.py
         |   ! Workspace endpoint hardcodes recommendedActionKey="drain_stale_connections"
         |   ! Recovery/Orchestration set non-canonical status="Open" & bypass _archive_incident()
         v
[6. Policy Engine]                 Neural_engine2/safety/action_validator.py + recovery.py ALLOWED_RECOVERY_ACTION_KEYS
         |   - Human approval gate enforced (403 before /approve; recovery_approvals + audit_trail recorded)
         v
[7. Recovery Executor (Safe Sim)]  sentinel-backend/app/services/recovery_manager.py::execute_simulated_recovery()
         |   - No Docker/shell execution; transitions execution_status="succeeded"
         |   ! Does not transition incident status to "Recovering"/"Verifying"
         v
[8. Verification Engine]           Pathway A: execute_simulated_recovery() -> _evaluate_telemetry_verification() (reads pre-existing DB rows; returns "passed" if 0 telemetry rows exist!)
         |                         Pathway B: POST /recovery/actions/{id}/verify -> SymbolicAdapter + RecoveryVerifier + coordinator.interpret_verification()
         |   ! No automated post-action observation collector or UI trigger for Pathway B
         v
[9. Operational Memory]            Neural_engine2/memory/incident_memory.py (OutcomeStore JSONL)
         |   X DISCONNECTED from RecoveryManager.verify_with_post_snapshots() (HTTP path never writes outcomes!)
         |   ! Bug: relative NEURAL2_MEMORY_DIR writes inside sentinel-backend/Neural_engine2/data/memory
         v
[10. Frontend / WebSocket]         Frontend/src/services/websocket.ts + SettingsPage + RecoveryConsolePage + InvestigationPage
         |   - Built & verified (typecheck + vite build); displays /provider/status and evidenceNotes
         |   ! Drops backend WS event "recovery.awaiting_approval" (not in HANDLED_EVENT_TYPES)
```

---

## 2. Verified File Paths & Entry Points (All 10 Components)

| Component | Key File Paths & Entry Points |
| :--- | :--- |
| **1. OTel / Monitoring Input** | None present (verified via recursive scan: zero `*otel*`/`*collector*`/`*prometheus*` YAML/JSON configs; ingestion starts at REST `POST /api/v1/telemetry` normalized JSON). |
| **2. Backend TelemetryManager** | `sentinel-backend/app/api/telemetry.py::ingest_telemetry`, `sentinel-backend/app/services/telemetry_manager.py::TelemetryManager.ingest_telemetry`, `classify_health` |
| **3. Symbolic Engine** | `symbolic_engine/core/engine.py::SymbolicIntelligenceEngine`, `symbolic_engine/remediation/verification_criteria.py::RecoveryVerifier`, `symbolic_engine/interfaces/backend_interface.py::BackendAdapter`, `symbolic_engine/storage/memory_repository.py` |
| **4. Neural_engine2 (and Fallback)** | Primary: `Neural_engine2/app/main.py::build_runtime`, `Neural_engine2/providers/adaption_provider.py::AdaptionLabsProvider`, `Neural_engine2/orchestration/workflow.py::SelfHealingWorkflow`; Fallback: `Neural_engine/reasoning_engine.py::NeuralReasoningEngine` |
| **5. Incident Management** | `sentinel-backend/app/api/incidents.py`, `sentinel-backend/app/api/investigation.py`, `sentinel-backend/app/services/incident_manager.py`, `sentinel-backend/app/services/orchestration_service.py` |
| **6. Policy Engine** | `Neural_engine2/safety/action_validator.py::ActionPolicyValidator`, `sentinel-backend/app/schemas/recovery.py::ALLOWED_RECOVERY_ACTION_KEYS`, `symbolic_engine/remediation/action_catalog.py::ALLOWLISTED_ACTIONS` |
| **7. Recovery Executor** | `sentinel-backend/app/api/recovery.py`, `sentinel-backend/app/services/recovery_manager.py::RecoveryManager.execute_simulated_recovery` |
| **8. Verification Engine** | `sentinel-backend/app/services/recovery_manager.py::_evaluate_telemetry_verification`, `verify_with_post_snapshots`, `Neural_engine2/integrations/symbolic_adapter.py::SymbolicAdapter.evaluate_post_recovery` |
| **9. Operational Memory** | `Neural_engine2/memory/outcome_store.py::OutcomeStore`, `Neural_engine2/memory/incident_memory.py::IncidentMemory` |
| **10. Frontend / WebSocket** | `sentinel-backend/app/core/websocket.py::ws_manager`, `Frontend/src/services/websocket.ts::SentinelWebSocketManager`, `Frontend/src/pages/{OverviewPage,IncidentsPage,InvestigationPage,RecoveryConsolePage,SettingsPage}.tsx` |

---

## 3. End-to-End Data-Flow Trace (Telemetry Event Lifecycle)

Tracing a degraded metric payload sent for service `checkout-api`:

1. **Ingestion (`POST /api/v1/telemetry`)**: `TelemetryIngestRequest` validates `cpu_percent`, `memory_percent`, `latency_ms`, `error_rate_percent`, normalized `logs`, and `traces`. Returns `202 Accepted`.
2. **Backend Processing (`TelemetryManager.ingest_telemetry`)**: Stores `TelemetryRecordModel` in SQLite (`sentinel.db`), updates `ServiceModel` via hardcoded thresholds (`classify_health`), prunes retention, and broadcasts `telemetry.updated` over `/ws`. **Stops here.** No call to `SymbolicIntelligenceEngine`, no baseline/trend/statistical evaluation, no risk calculation, no incident created.
3. **Incident Creation (Manual Disconnect)**: Operator/caller must separately call `POST /api/v1/incidents` with manually assembled `detection_evidence` and `severity`. `IncidentManager.create_incident()` persists `IncidentModel` (`status="Detected"`) and broadcasts `incident.created`.
4. **Investigation Trigger (Manual Disconnect)**: Operator/UI clicks "Run Investigation" (`POST /api/v1/investigations` or `/investigation/run`). `OrchestrationService.run_investigation()` builds `evidence_dict` from raw DB rows (no `symbolic_engine` risk assessment or anomaly IDs attached).
5. **Neural Engine Routing & Fallback**:
   - When `NeuralEngine2Settings().has_api_key` is `True`, `_run_neural_engine2()` builds `NeuralEngine2Runtime`, queries `IncidentMemory` (from CWD-relative folder), calls AdaptionLabs (`gemma-4-31b-it`), validates JSON schemas + evidence IDs + `ActionPolicyValidator`, persists `InvestigationModel`, stages allowlisted recovery action (`Awaiting approval` if policy requires human review), and broadcasts `agent.progress`, `recovery.awaiting_approval`, and `investigation.completed`.
   - When `has_api_key` is `False` or `Neural_engine2` fails, control falls back cleanly to `Neural_engine` (local Ollama `gemma3:4b`) and then Phase 1 placeholder stubs.
6. **Human Approval & Safe Simulation Execution**: `POST /api/v1/recovery/approve` writes `RecoveryApprovalModel` and sets `authorization_status="authorized"`. `POST /api/v1/recovery/actions/{id}/execute` executes simulated recovery (`execution_status="succeeded"`) without touching Docker/shell.
7. **Post-Action Verification Split**:
   - Immediately inside `/execute`, `_evaluate_telemetry_verification()` checks **old** existing rows in `TelemetryRepository` (fails if service still has degraded telemetry; returns `"passed"` if 0 telemetry rows exist).
   - Separate endpoint `POST /api/v1/recovery/actions/{id}/verify` accepts fresh post-action telemetry snapshots, runs `SymbolicAdapter` (`RecoveryVerifier`) + `NeuroSymbolicCoordinator.interpret_verification()`, overrides false LLM optimism, and writes final `"passed"` or `"failed"` verdict + updates `IncidentModel`.
8. **Outcome Archival & Operational Memory (Broken Return Path)**:
   - `verify_with_post_snapshots()` assigns `inc.status = "Resolved"` directly on the ORM object (skipping `IncidentManager._archive_incident()` so `/api/v1/history` misses it!) and sets invalid `"Open"` status on failure.
   - `verify_with_post_snapshots()` **never calls `IncidentMemory.record_outcome()`**, preventing learning loop persistence across real HTTP calls.
9. **Frontend State Sync**: Frontend receives `incident.created`, `agent.progress`, `investigation.completed`, `recovery.completed`, `recovery.failed`, and `verification.completed` over `/ws` (invalidating TanStack Query caches), but drops `recovery.awaiting_approval` because it is omitted from `HANDLED_EVENT_TYPES`.

---

## 4. Component & Link Integration Status Table

| Link / Component | Status | Exact Finding |
| :--- | :---: | :--- |
| 1. OTel Collector -> `/api/v1/telemetry` | **DISCONNECTED / NOT IMPLEMENTED** | Only normalized REST JSON `POST /telemetry` exists; no OTel Collector config or OTLP protobuf endpoint exists. |
| 2. `TelemetryManager` -> `SymbolicIntelligenceEngine` | **DISCONNECTED** | Hardcoded static thresholds in `telemetry_manager.py:33-40`; `symbolic_engine` is never imported or invoked during telemetry ingestion. |
| 3. `Symbolic Engine` -> `IncidentManager` | **DISCONNECTED** | Critical telemetry never auto-creates incidents; `BackendAdapter` in `symbolic_engine` only posts over HTTP externally when called by demo scripts. |
| 4. `IncidentManager` -> `Neural_engine2` (+ Fallback) | **PARTIALLY INTEGRATED** | Routing works cleanly with fallback preserved, **but** investigation must be triggered manually and lacks `symbolic_engine` risk/anomaly payloads. |
| 5. `Neural_engine2` -> `Backend` Investigation Persistence | **PARTIALLY INTEGRATED** | Stages `InvestigationModel` & `RecoveryActionModel`, **but** `get_workspace_payload()` (`incident_manager.py:287`) hardcodes `"recommendedActionKey": "drain_stale_connections"`. |
| 6. `Neural_engine2` Policy <-> Backend Policy Allowlist | **PARTIALLY INTEGRATED (DRIFT)** | 5 action keys accepted by `Neural_engine2` (`clear_cache`, `scale_service`, `throttle_traffic`, `flush_queue`, `escalate`) are rejected by backend `ALLOWED_RECOVERY_ACTION_KEYS`, and 5 backend keys are blocked by `Neural_engine2`. |
| 7. Policy Gate -> Recovery Executor | **IMPLEMENTED (SAFE SIM)** | `403` before approval, allowlist checked on creation/approval, immutable audit log, simulated execution only (no real Docker execution). |
| 8. Recovery Executor -> Post-Action Telemetry -> Verification | **PARTIALLY INTEGRATED** | `/execute` evaluates pre-existing DB rows (or defaults `"passed"` when 0 telemetry rows exist); `/verify` works deterministically, **but** has no automatic observation window or Frontend trigger. |
| 9. Verification Outcome -> History Archive & `IncidentMemory` | **DISCONNECTED** | `verify_with_post_snapshots()` never calls `_archive_incident()` or `IncidentMemory.record_outcome()`, writes invalid `"Open"` status, and `memory_dir` defaults relative to CWD. |
| 10. Backend WebSocket -> Frontend UI | **PARTIALLY INTEGRATED** | `agent.progress`, `investigation.completed`, `verification.completed` handled; `recovery.awaiting_approval` & `remediation.*` dropped by `Frontend/src/services/websocket.ts`. `IncidentStatus`/`Severity` casing differs between Python and TS types. |

---

## 5. Missing Adapters, Schema Mismatches & Duplicate Pathways

### Schema Mismatches
1. **Metric & Trace Vocabulary (`sentinel-backend` vs `symbolic_engine`)**:
   - Backend `MetricValuesSchema`: `cpu_percent`, `memory_percent`, `latency_ms`, `error_rate_percent`, `request_rate_rps` vs Symbolic `CanonicalMetricName`: `cpu_utilization`, `memory_utilization`, `response_latency`, `error_rate`, `request_rate`.
   - Backend `TelemetryTraceInput.status`: `"ok" | "error" | "degraded"` vs Symbolic `TraceSummary.status`: `"ok" | "error" | "slow"`.
2. **Allowlist Divergence (`Neural_engine2/safety/action_validator.py` vs `sentinel-backend/app/schemas/recovery.py`)**:
   - Backend-only: `scale_pool_connections`, `enable_circuit_breaker`, `drain_stale_connections`, `rollback_canary_deployment`, `recycle_worker_threads`.
   - Neural_engine2-only: `clear_cache`, `scale_service`, `throttle_traffic`, `flush_queue`, `escalate`.
   - Shared: `inspect_service_health`, `collect_diagnostic_logs`, `clear_application_cache`, `scale_service_within_limit`, `restart_unhealthy_service`, `restart_container`, `escalate_to_operator`.
3. **Incident Status & Severity Enums (`sentinel-backend` vs `Frontend/src/types/sentinel.ts`)**:
   - `OrchestrationService` (`orchestration_service.py:174`) and `RecoveryManager` (`recovery_manager.py:381`) assign `"Open"`, which is invalid against backend `CanonicalIncidentStatus` and absent from Frontend `IncidentStatus`.
   - Frontend types use lowercase (`'identified'`, `'low'...'critical'`) whereas backend persists Title-Case (`"Diagnosed"`, `"Awaiting approval"`, `"Verifying"`, `"Failed"`).

### Missing Adapters & Duplicate Pathways
- **Missing In-Process Adapter**: `BackendTelemetryToSymbolicAdapter` mapping `TelemetryIngestRequest` (+ DB service history for baseline) into `TelemetryBatch` -> `SymbolicIntelligenceEngine.process_batch()`, returning normalized `SymbolicAssessment` + `RiskAssessment`.
- **Missing Post-Verification Feedback Hook**: Bridge from `RecoveryManager.verify_with_post_snapshots()` -> `IncidentManager._archive_incident()` + `IncidentMemory.record_outcome()`.
- **Duplicate Pathways**: Recovery verification splits across `_evaluate_telemetry_verification()` (inside `/execute`) vs `verify_with_post_snapshots()` (inside `/verify`) vs `SelfHealingWorkflow.execute()` (inside `Neural_engine2`).

---

## 6. Critical Blockers Ranked by Severity

1. **CRITICAL — Backend Telemetry Never Reaches `symbolic_engine` or Triggers Incident Creation** (`sentinel-backend/app/services/telemetry_manager.py`). Without this bridge, real telemetry monitoring is passive KPI storage only.
2. **HIGH — Action Allowlist Divergence Drops Valid Proposals** (`Neural_engine2/safety/action_validator.py` vs `sentinel-backend/app/schemas/recovery.py`). Proposed actions valid in `Neural_engine2` are silently omitted from backend recovery queues.
3. **HIGH — Verified Outcomes Neither Archive to Incident History Nor Update `IncidentMemory`** (`sentinel-backend/app/services/recovery_manager.py` lines 378–383). Operational learning loop and audit history remain incomplete across HTTP runs, and failed verifications assign non-canonical `"Open"` status.
4. **MEDIUM — Premature `"passed"` Verification When Zero Post-Action Telemetry Exists & No Post-Action Telemetry Collector** (`recovery_manager.py:216-237`).
5. **MEDIUM — Relative `NEURAL2_MEMORY_DIR` Anchoring Bug** (`Neural_engine2/config/settings.py:95`) writes memory artifacts inside `sentinel-backend/` depending on CWD.
6. **MEDIUM — Workspace Response Hardcodes `recommendedActionKey` (`incident_manager.py:287`) & Dropped WebSocket Events (`Frontend/src/services/websocket.ts:6-16`)**.
7. **MEDIUM — Unauthenticated Recovery/Telemetry Endpoints & Missing Automated Post-Action Verify UI Action**.

---

## 7. Existing Tests & Latest Observed Results

| Component | Command | Result | Scope / Limitations |
| :--- | :--- | :--- | :--- |
| `symbolic_engine` | `.\symbolic_engine\.venv\Scripts\python.exe -m pytest symbolic_engine\tests -v` | **20 passed** (`1.03s`) | Full standalone pipeline, synthetic/deterministic scenarios |
| `Neural_engine` | `.\Neural_engine\.venv\Scripts\python.exe -m pytest Neural_engine\tests -v` | **15 passed, 1 skipped** (`1.11s`) | Mocked Ollama HTTP; live probe `SENTINEL_RUN_LIVE_OLLAMA_TEST=1` also **1 passed** (`0.96s`) |
| `Neural_engine2` | `.\Neural_engine2\.venv\Scripts\python.exe -m pytest Neural_engine2\tests -v` | **24 passed, 1 skipped** (`0.79s`) | Mocked SDK + `RecoveryVerifier` (`test_live_adaptionlabs_connectivity_smoke` skipped before key update) |
| `Neural_engine2` (Live API Check) | `list_models.py` + `run_low_cost_validation.py` | **PASS** (`3175.02 ms`, `1191` tokens) | Authenticated `gemma-4-31b-it` on synthetic `sentinel-test-api` payload; strict Pydantic + grounding passed |
| `sentinel-backend` | `Set-Location sentinel-backend; .\.venv\Scripts\python.exe -m pytest tests -v` | **10 passed** (`7.26s`) | Mocked Neural providers; SQLite TestClient |
| `Frontend` | `npm.cmd run typecheck && npm.cmd run build` | **PASS** (`10.06s`) | Zero TypeScript/Vite errors; no automated Vitest/Playwright UI tests |

---

## 8. Synthetic Demonstration vs Live Telemetry Operation

| Aspect | What Exists & Passes Today (Synthetic / Disconnected Tests) | What Does NOT Run Automatically on Real Telemetry Yet |
| :--- | :--- | :--- |
| Telemetry Input | Synthetic batches inside `symbolic_engine/main.py`, `Neural_engine2/scripts/run_demo.py`, and unit test fixtures | Live OTel Collector OTLP/HTTP export stream from containers into `POST /api/v1/telemetry` |
| Anomaly & Risk | Computed in isolation by `symbolic_engine` unit tests | Computed live on incoming `POST /api/v1/telemetry` payloads with persistent baselines |
| Auto Incident & Investigation | Verified only when `POST /incidents` + `POST /investigations` are invoked manually or sequentially in `TestClient` | Automatic incident creation and queued investigation dispatch on symbolic risk threshold crossing |
| Recovery & Verification | `execute_simulated_recovery()` + explicit `POST /verify` tested with injected synthetic snapshots | Bounded observation wait window after action execution reading real newly arrived telemetry records |
| Memory Feedback | Tested inside `Neural_engine2/tests/test_integration.py` via in-process `SelfHealingWorkflow` | Automatic `IncidentMemory.record_outcome()` execution after backend HTTP `/verify` completes |

---

## 9. Missing Integration Tests

1. **`test_telemetry_ingest_triggers_symbolic_risk_and_incident_creation`**: Send baseline + anomalous `POST /api/v1/telemetry` sequence -> assert `symbolic_engine` baseline/anomaly/risk attached and incident auto-opened cleanly (with cooldown deduplication).
2. **`test_full_http_loop_telemetry_to_neural2_to_verify_to_memory`**: Telemetry -> auto incident -> `Neural_engine2` (mocked SDK) investigation -> unified allowlist stage -> approve -> execute (`Verifying` / pending verification) -> ingest post-action healthy telemetry -> `/verify` -> assert `IncidentHistoryModel` archived + `IncidentMemory` outcome persisted + follow-up investigation retrieves that outcome.
3. **`test_telemetry_verification_waits_for_post_action_samples`**: Verify that executing an action without post-action telemetry returns `"pending"`/`"inconclusive"` rather than unconditionally claiming `"passed"` unless running a documented dry-run test.
4. **`test_allowlist_parity_between_neural2_and_backend`**: Assert `set(ALLOWLISTED_ACTION_SPEC) >= set(ALLOWED_RECOVERY_ACTION_KEYS)` or identical shared keys so no proposed action is silently dropped.
5. **`test_websocket_events_consumed_by_frontend_contract`**: Verify every event emitted by `ws_manager` in `sentinel-backend` (`recovery.awaiting_approval`, `agent.progress`, `verification.completed`, etc.) is handled cleanly without dropping.

---

## 10. Minimal Implementation Plan (Dependency Order)

1. **Step 1 — Shared Contracts & Path Anchoring (Foundation)**
   - Unify `ALLOWLISTED_ACTION_SPEC` (`Neural_engine2/safety/action_validator.py`) and `ALLOWED_RECOVERY_ACTION_KEYS` (`sentinel-backend/app/schemas/recovery.py`) onto the exact canonical allowlist.
   - Anchor `NeuralEngine2Settings.memory_dir` (`Neural_engine2/config/settings.py`) relative to the `Neural_engine2/` package directory (`Path(__file__).resolve().parent.parent / "data/memory"`), eliminating CWD drift.
   - Replace `"Open"` assignments in `orchestration_service.py` / `recovery_manager.py` with canonical `CanonicalIncidentStatus` (`"Investigating"` / `"Verifying"` / `"Failed"`).

2. **Step 2 — Telemetry -> Symbolic Engine Bridge (`sentinel-backend`)**
   - Add a lightweight in-process adapter in `sentinel-backend/app/services/symbolic_bridge.py` translating `TelemetryIngestRequest` + recent DB history into `SymbolicIntelligenceEngine` (`TelemetryBatch` -> metric/trace mapping).
   - Wire `TelemetryManager.ingest_telemetry()` to invoke it, return symbolic health + risk score, auto-open/update deduplicated incidents on symbolic anomaly/rule breach (storing structured `symbolic_analysis` / `risk_score`), and remove stale `"Phase 2 Gemma reasoning not yet active."` copy.

3. **Step 3 — Evidence Enrichment & Workspace Consistency**
   - Include symbolic `risk_assessment`, `anomalies`, and baseline context in `OrchestrationService._build_evidence_dict()` and trigger investigation cleanly on critical incidents (guarded against duplicate concurrent runs).
   - Store and return real `recommended_action_key` on `InvestigationModel` / `get_workspace_payload()` instead of hardcoded `"drain_stale_connections"`.

4. **Step 4 — Verification, Archival & Operational Memory Closure**
   - Distinguish pre-action vs post-action timestamps in `RecoveryManager`: evaluate only telemetry ingested *after* `executed_at` cleanly (`pending` / `failed` / `passed`), and provide an explicit verification run in `/recovery/actions/{id}/verify` (plus optional auto-verify when fresh post-action `/telemetry` arrives for a service in `Verifying` state!).
   - Call `IncidentManager._archive_incident()` on resolution/failure and persist sanitized outcomes via `IncidentMemory.record_outcome()`.

5. **Step 5 — WebSocket & Frontend Alignment + Integration Tests**
   - Add `recovery.awaiting_approval` and missing event types to `HANDLED_EVENT_TYPES` in `Frontend/src/services/websocket.ts`, expose a "Verify with Latest Telemetry" action in `RecoveryConsolePage.tsx`, and add a minimal sample OTel Collector config (`otel-collector-config.yaml`) targeting `/api/v1/telemetry` (optional HTTP JSON webhook/adapter) plus the 5 missing integration tests above.

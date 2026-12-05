# Project Sentinel — Custom Monitoring Engine Baseline Report

**Inspection Timestamp**: 2026-12-06T02:20:00+05:30  
**Repository Root**: `C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2`

---

## 1. Existing Component Inventory & Reuse Analysis

| Module | Current State | Reusable Assets | Identified Gaps for Custom Monitoring |
| :--- | :--- | :--- | :--- |
| **`monitoring/`** | Contains `otel_bridge.py` (139 LOC OTel JSON normalizer + `httpx` forwarder), `docker-compose.monitoring.yml`, `prometheus.yml`, `otel-collector-config.yaml` | `OTelTelemetryBridge` finite-number checks, SHA-1 packet fingerprint deduplication | No standalone modular engine (`collector`, `normalization`, `metrics`, `logs`, `traces`, `health`, `anomaly`, `correlation`, `dependency`, `incidents`, `evidence`, `storage`, `api`, `config`, `tests`); no canonical business/app event schema; no local outage buffer; no API router |
| **`symbolic_engine/`** | Full deterministic neuro-symbolic library (no HTTP server) | `TelemetryNormalizer`, `TelemetryAggregator`, `BaselineCalculator`, `AdaptiveBaseline`, `AnomalyDetectionEngine` (threshold/statistical/trend), `ServiceDependencyGraph`, `DependencyAnalyzer`, `EvidenceCorrelator`, `RuleEngine`, `RecoveryVerifier`, `EvidencePayloadContract` | No direct ingestion collector API, no business-event metrics (`order_processing_duration_ms`, checkout/payment/inventory failures), no rate-of-change detector, no distinction of `"observed"` vs `"inferred"` dependency edges in backend UI payloads |
| **`sentinel-backend/`** | FastAPI + SQLAlchemy + SQLite (`sentinel.db`) + WebSocket broadcaster | `/api/v1/telemetry`, `/api/v1/metrics`, `/api/v1/stats/overview`, `/api/v1/services`, `/api/v1/incidents`, `/api/v1/investigations`, `/api/v1/recovery/*`, `/metrics`, `/ws`, `TelemetryManager`, `symbolic_bridge.py`, `OrchestrationService`, `RecoveryManager`, `WebSocketManager` | Lacks dedicated `/api/v1/monitoring/*` endpoints, persistent tables for detections/correlations/evidence packages/aggregates/dependency edges, ingestion API key auth support, and live monitoring threshold config API |
| **`Neural_engine2/`** | Hosted AdaptionLabs `gemma-4-31b-it` reasoning + safety validator + outcome memory | Verified Pydantic input contracts (`IncidentContextInput`, `TelemetryMetricSnapshot`, `BuiltOperationalContext`), verified output schemas (`InvestigationOutput`, `RootCauseDiagnosisOutput`, `RemediationProposalOutput`), `SymbolicAdapter.from_evidence_packet()` | Already provides strict grounded contracts — **must be reused verbatim** without creating a competing AI API |
| **`Frontend/`** | React 18 + TypeScript + Vite 6 Command Centre | `OverviewPage`, `InfrastructurePage`, `ServicesPage`, `ServiceDetailPage`, `IncidentsPage`, `IncidentDetailPage`, `InvestigationPage`, `DependencyMapPage`, `RecoveryConsolePage`, `IncidentHistoryPage`, `SettingsPage`, Recharts widgets, Zustand store, `sentinelWs` | Needs integrated monitoring summary tiles (unavailable count, recent detections), observed-vs-inferred edge badges on topology, structured Evidence Package tabs separating facts/calculations/detections/inferences/missing data, telemetry vs AI visual provenance, and Monitoring Configuration UI |
| **`NEXORA Commerce`** | **Not present yet in repository or workstation** | User confirmed they will add the external website later (`"create only thee monitoring layer now i add the website later you can access it"`) | Engine must expose standard documented REST/OTel/health ingestion contracts and test harnesses simulating commerce payloads without fabricating a real NEXORA installation |

---

## 2. Verified Neural Engine 2 Input & Output Contracts

Inspected directly in `Neural_engine2/schemas/` and `Neural_engine2/integrations/symbolic_adapter.py`:
- **Input to Neural Engine 2**:
  - `IncidentContextInput` (`incident_id`, `service_name`, `severity`, `title`, `summary`, `environment`, `telemetry_window_minutes`, `telemetry_snapshots: list[TelemetryMetricSnapshot]`, `symbolic_analysis: dict`, `dependency_context: dict`, `evidence_items: list[dict]`, `recent_logs: list[str]`, `historical_incidents: list[dict]`)
  - Or symbolic bridge `EvidencePayloadContract` converted via `SymbolicAdapter.from_evidence_packet(...)` (expects `incident_id`, `affected_service`, `observed_facts`, `derived_conclusions`, `anomalies`, `logs`, `traces`, `dependency_impact`, `risk_assessment`, `missing_information`).
- **Validated Output from Neural Engine 2**:
  - `InvestigationOutput` (`incident_summary`, `primary_symptom`, `impacted_services`, `anomaly_assessments`, `cited_evidence_ids`, `timeline_observations`, `missing_signals`, `uncertainty_notes`, `confidence`)
  - `RootCauseDiagnosisOutput` (`primary_root_cause`, `failure_domain`, `propagation_chain`, `hypotheses: list[RootCauseHypothesis]`, `cited_evidence_ids`, `confidence`, `insufficient_evidence`, `verification_gaps`, `reasoning_summary`)
  - `RemediationProposalOutput` (`recommended_action`, `fallback_action`, `requires_human_approval`, `escalation_recommended`, `safety_warnings`, `expected_recovery_signals`)

---

## 3. Existing Database Schema (`sentinel-backend/app/models/`)

- `services`, `containers`
- `telemetry_records` (`service_id`, `timestamp`, `cpu_percent`, `memory_percent`, `latency_ms`, `error_rate_percent`, `request_rate_rps`, JSON `metrics/logs/traces/resource_attributes`)
- `incidents`, `investigations`, `incident_history`
- `recovery_actions`, `recovery_approvals`

Additional indexed tables can be safely added via SQLAlchemy ORM (`Base.metadata.create_all`) without altering existing columns.

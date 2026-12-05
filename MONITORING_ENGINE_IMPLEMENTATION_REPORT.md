# Project Sentinel — Custom Monitoring Engine Implementation Report

**Completion Timestamp**: 2026-12-06T03:00:00+05:30

---

## 1. Architecture & Reuse Summary

| Category | Modules | Notes |
| :--- | :--- | :--- |
| **Already Existed & Reused** | `symbolic_engine` (`AnomalyEngine`, `BaselineCalculator`, `ServiceDependencyGraph`, `RecoveryVerifier`), `Neural_engine2` (`IncidentContextInput`, `NeuroSymbolicCoordinator`, `SelfHealingWorkflow`, `ActionPolicyValidator`), `sentinel-backend` (`FastAPI`, `RecoveryManager`, `WebSocketManager`, SQLite ORM), `monitoring/otel_bridge.py`, `Frontend` pages | Preserved without rewriting core engines; wrapped directly rather than duplicating detection or AI schemas |
| **Modified (Minimal Targeted Fixes & Extensions)** | `Neural_engine2/orchestration/coordinator.py` (`FallbackRemediationCandidate` bug fix in `_fallback_remediation`), `sentinel-backend/app/core/websocket.py` (`anomaly.detected`, `monitoring.config_updated`), `sentinel-backend/app/main.py` (router mount), `sentinel-backend/tests/conftest.py` (DB reset isolation), `Frontend/src/{types/sentinel.ts,hooks/useSentinelData.ts,services/websocket.ts,pages/{OverviewPage,DependencyMapPage,IncidentDetailPage,InvestigationPage,SettingsPage}.tsx}` | Kept all existing routes and working contracts intact |
| **Newly Implemented** | `monitoring/{config,normalization,collector,metrics,logs,traces,health,anomaly,correlation,dependency,incidents,evidence,storage,api,tests}`, `sentinel-backend/app/api/monitoring.py`, `sentinel-backend/app/services/monitoring_service.py`, `Frontend/src/api/monitoring.ts`, `sentinel-backend/tests/test_monitoring_integration.py` | Full standalone Modular Engine A–H + persistent SQLite storage + REST/WS API + UI views |

---

## 2. Implemented Capabilities (Modules A–H)

1. **Module A (`monitoring/collector`)**: Multi-source batch & OTel packet intake, active HTTP `/health` prober, ingestion error deque, in-memory outage retry queue (`buffer_on_outage` / `drain_outage_buffer`).
2. **Module B (`monitoring/normalization`)**: Canonical `CanonicalTelemetryEvent` schema normalizing UTC timestamps, metric aliases across HTTP/infra/DB/commerce KPIs, finite number checks (`NaN`/`Inf`/negative rejection), and SHA-256 fingerprint deduplication.
3. **Module C (`monitoring/metrics`)**: Rolling window averages, min/max, conditional `p50`/`p95`/`p99` percentiles (`sample_count >= min_samples_for_percentile`), prior-window rate-of-change `%`, request rate, error rate %, availability %, and business failure sums.
4. **Module D (`monitoring/anomaly`)**: `HybridAnomalyDetector` combining static thresholds, rate-of-change spikes, repeated business/exception failures, availability drops, and `symbolic_engine.detection.AnomalyEngine` statistical baselines across 4 explicit classifications (`normal`, `warning`, `anomaly`, `confirmed_incident`). All scores carry explicit `score_note="heuristic_non_probabilistic"`.
5. **Module E (`monitoring/correlation`)**: `EventCorrelationEngine` clustering detections across time proximity, shared `trace_id`/`request_id`, dependency links, and commerce latency/payment/checkout failure cascades, paired with explicit non-causation caveats and alternative explanations.
6. **Module F (`monitoring/dependency`)**: `ServiceDependencyMapper` cleanly tagging runtime trace edges as `"observed"` and config/static registrations as `"inferred"` (`relationship_kind`), tracking `service | database | external` nodes and downstream callers.
7. **Module G (`monitoring/incidents`)**: `MonitoringIncidentManager` supporting full lifecycle (`OPEN`, `INVESTIGATING`, `ACTION_PENDING`, `RECOVERING`, `VERIFYING`, `RECOVERED`, `FAILED`, `INCONCLUSIVE`, `ESCALATED`, `RESOLVED`) and raising `ValueError` if transitioning to `RECOVERED`/`RESOLVED` without `verified_by_independent_check=True`.
8. **Module H (`monitoring/evidence`)**: `EvidencePackagingEngine` enforcing `max_evidence_chars`, separating `observed_facts`, `calculated_values`, `statistical_detections`, `inferred_relationships`, and `missing_information`, and validating every package against `Neural_engine2.schemas.incident.IncidentContextInput`.

# Project Sentinel — Custom Monitoring Engine Architecture

## 1. Design Principles

1. **Zero Core Dependency on External Grafana/Prometheus/Loki/Tempo**: All collection, normalization, window aggregation, anomaly detection, correlation, dependency mapping, incident creation, and evidence packaging execute natively in Python inside `monitoring/` + `symbolic_engine/`. Optional OTel / Prometheus endpoints remain strictly interoperable extras.
2. **Reuse Over Duplication**: Wraps existing `symbolic_engine` algorithms (`AnomalyDetectionEngine`, `ServiceDependencyGraph`, `EvidenceCorrelator`, `TelemetryNormalizer`, `RecoveryVerifier`), `sentinel-backend` FastAPI/SQLite/WebSocket runtime, and `Neural_engine2` Pydantic contracts (`IncidentContextInput`, `EvidencePayloadContract`).
3. **Truthful Evidence Separation**: Every evidence package assigns stable `EV-...` IDs and explicitly partitions `observed_facts`, `calculated_values`, `statistical_detections`, `inferred_relationships`, and `missing_information`.
4. **Observation-Only Safety Boundary**: The monitoring layer never executes host, Docker, or application mutations directly. Any recovery path routes exclusively through `Policy -> Approval -> Recovery Executor -> Independent Verification`.

---

## 2. Modular Package Architecture (`monitoring/`)

```text
monitoring/
  config/         # Externalized MonitoringConfig (windows, thresholds, retention, payload caps, ingestion API key)
  normalization/  # CanonicalTelemetryEvent schema (14+ metrics + logs/traces/health/business), validator, UTC & dedup
  collector/      # Multi-source TelemetryCollector, HTTP health probe runner, outage buffer & retry queue
  metrics/        # Rolling average, min/max, p50/p95/p99 percentiles, error/request rate, availability windowing
  logs/           # Structured exception/error log analyzer with trace/request correlation
  traces/         # Distributed span analyzer extracting observed service call edges & slow/error spans
  health/         # Passive & active service + DB health tracker (healthy | degraded | critical | unavailable)
  anomaly/        # Hybrid detector wrapping symbolic_engine + rate-of-change + business anomalies (4 states)
  correlation/    # Time-window, service, trace_id/request_id, dependency, business-impact correlator
  dependency/     # Observed (trace/instrumentation) vs Inferred dependency graph tracker
  incidents/      # Incident lifecycle manager (OPEN -> INVESTIGATING -> ACTION_PENDING -> RECOVERING -> VERIFYING -> RECOVERED / FAILED / INCONCLUSIVE / ESCALATED / RESOLVED)
  evidence/       # Compact, bounded EvidencePackagingEngine validated directly against Neural_engine2 IncidentContextInput
  storage/        # Bounded SQLite/JSON persistence store + outage queue for independent engine use & tests
  api/            # Reusable engine facade + FastAPI APIRouter mounted in sentinel-backend at /api/v1/monitoring
  tests/          # Comprehensive pytest suite (20+ deterministic unit & integration scenarios)
```

---

## 3. Data Pipeline & WebSocket Flow

```mermaid
flowchart TD
    Src["External Website / Future NEXORA / Simulation / Probes"] -->|"POST /api/v1/monitoring/events (with optional API key)"| Col["Module A: TelemetryCollector"]
    Col -->|"Batch + Outage Buffer"| Norm["Module B: Canonical Normalization Engine"]
    Norm -->|"Metric Events"| Met["Module C: MetricsProcessor (Windows + Percentiles)"]
    Norm -->|"Logs / Traces / Health"| Signals["Logs, Traces & Health Analyzers"]
    Signals -->|"Observed Call Spans"| Dep["Module F: DependencyTracker (Observed vs Inferred)"]
    Met --> Anom["Module D: HybridAnomalyDetector (Normal / Warning / Anomaly / Confirmed)"]
    Signals --> Anom
    Anom --> Corr["Module E: EventCorrelationEngine"]
    Dep --> Corr
    Corr -->|"Sustained/Correlated Confirmations"| Inc["Module G: MonitoringIncidentManager"]
    Inc --> Ev["Module H: EvidencePackagingEngine"]
    Ev -->|"Validated IncidentContextInput / EvidencePayloadContract"| N2["Neural Engine 2 (gemma-4-31b-it / Fallback)"]
    Inc -->|"telemetry.updated / anomaly.detected / incident.created"| WS["FastAPI WebSocketManager"]
    WS --> UI["Frontend Command Centre"]
```

---

## 4. Storage Persistence Additions (`sentinel-backend` + `monitoring/storage/`)

All new SQLAlchemy tables use bounded retention pruning and indexed timestamps:
- `monitoring_events`: Canonical normalized event ledger (`event_id`, `service_name`, `category`, `metric_name`, `metric_value`, `severity`, `trace_id`, `timestamp` indexed)
- `monitoring_metric_aggregates`: Windowed rolling stats (`avg`, `min`, `max`, `p50`, `p95`, `p99`, `error_rate`, `request_rate`, `availability_pct`)
- `monitoring_detections`: Hybrid detection records (`detection_id`, `service_name`, `classification`, `severity`, `observed_value`, `threshold_or_baseline`, `timestamp`)
- `monitoring_correlations`: Correlated event clusters + explicit alternative hypotheses
- `monitoring_evidence_packages`: Compact JSON evidence payloads with size metrics and Neural Engine 2 compatibility status
- `monitoring_dependencies`: Directed edges with explicit `relationship_kind` (`"observed"` | `"inferred"`) and `edge_type` (`service` | `database` | `external`)
- `monitoring_config_state`: Persisted operator threshold, interval, and window overrides

---

## 5. Planned Vertical Slice Rollout

1. **Slice 1 (Schemas, Collector, Normalization, Metrics, Storage)**: Canonical event model, finite validation, outage queue, rolling percentile aggregator.
2. **Slice 2 (Logs, Traces, Health, Hybrid Anomaly, Correlation, Dependency, Incidents, Evidence)**: Full pipeline producing verified `IncidentContextInput` packages.
3. **Slice 3 (Backend Router, Persistence ORM, WebSocket Events, Neural Engine 2 Integration)**: `/api/v1/monitoring/*` mounted in `sentinel-backend`.
4. **Slice 4 (Frontend Dashboard & Real-Time UI)**: Extended Overview, Telemetry, Dependency Topology (`observed` vs `inferred`), Incident Evidence Explorer, AI vs Telemetry provenance view, and Monitoring Configuration page.
5. **Slice 5 (Test Suite, Simulated External Commerce E2E, Final Documentation)**.

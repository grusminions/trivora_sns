# Project Sentinel — Custom Monitoring Engine (`monitoring/`)

Standalone, modular observability and neuro-symbolic evidence packaging engine integrated into Project Sentinel (`sentinel-backend`, `symbolic_engine`, `Neural_engine2`, and `Frontend` Command Centre).

**Core capability**: Requires **no external Grafana, Prometheus, Loki, or Tempo server** to ingest telemetry, compute rolling window percentiles, detect hybrid anomalies, correlate multi-service cascades, track observed vs inferred dependencies, generate incidents, and build validated evidence packages for `Neural_engine2`.

---

## 1. Quick Integration for External Websites / Future NEXORA Commerce

Any external web application or commerce backend can push metrics, logs, traces, health probes, or business events directly into `POST http://<backend-host>:8000/api/v1/monitoring/events`:

### Example Telemetry Push Payload
```json
{
  "environment": "staging",
  "events": [
    {
      "service_name": "nexora-checkout",
      "event_type": "trace",
      "metric_name": "http_request_duration_ms",
      "metric_value": 1680.0,
      "trace_id": "tr-order-98412",
      "severity": "error",
      "attributes": {
        "operation": "POST /api/checkout",
        "spans": [
          {
            "source_service": "nexora-checkout",
            "target_service": "nexora-payment",
            "status": "error",
            "duration_ms": 1620.0
          }
        ]
      }
    },
    {
      "service_name": "nexora-checkout",
      "event_type": "business",
      "metric_name": "failed_checkout_count",
      "metric_value": 3,
      "trace_id": "tr-order-98412",
      "severity": "critical"
    }
  ]
}
```

### Supported Canonical Metric Names
- Infrastructure & HTTP: `http_request_duration_ms`, `http_request_count`, `http_error_count`, `request_rate_rps`, `error_rate_pct`, `cpu_utilization`, `memory_utilization`, `service_availability`
- Database & Application: `db_connection_health`, `db_query_latency_ms`, `app_exception_count`, `dependency_failure_count`
- Commerce / Business Flows: `order_processing_duration_ms`, `failed_checkout_count`, `payment_failure_count`, `inventory_update_failure_count`

---

## 2. REST API Reference (`/api/v1/monitoring`)

| Endpoint | Method | Auth Protected* | Purpose |
| :--- | :--- | :--- | :--- |
| `/monitoring/events` | `POST` | Yes | Ingest canonical events or `otel_packet` through Modules A–H |
| `/monitoring/probe` | `POST` | Yes | Actively HTTP-probe a target `/health` URL |
| `/monitoring/services/register` | `POST` | Yes | Register service metadata & inferred static dependencies |
| `/monitoring/summary` | `GET` | No | System health, service counts (`healthy`/`degraded`/`critical`/`unavailable`), recent detections |
| `/monitoring/metrics` | `GET` | No | Rolling avg, min, max, `p50`/`p95`/`p99`, rate-of-change & service KPIs |
| `/monitoring/detections` | `GET` | No | Hybrid detection records (`normal`/`warning`/`anomaly`/`confirmed_incident`) |
| `/monitoring/correlations` | `GET` | No | Correlated event clusters + non-causation caveats |
| `/monitoring/dependencies` | `GET` | No | Service dependency nodes & edges (`observed` vs `inferred`) |
| `/monitoring/incidents` | `GET` | No | Monitoring incidents (`OPEN`..`RECOVERED`/`FAILED`/`ESCALATED`) |
| `/monitoring/evidence/{incident_id}` | `GET` | No | Compact separated `MonitoringEvidencePackage` |
| `/monitoring/investigate/{incident_id}` | `POST` | No | Dispatch validated evidence package to `Neural_engine2` |
| `/monitoring/config` | `GET`/`PUT` | `PUT` Yes | View/update thresholds, collection interval, window & retention settings |

*\*Set `SENTINEL_MONITORING_API_KEY=<secret>` to require `X-Monitoring-Api-Key: <secret>` or `Authorization: Bearer <secret>` on ingestion and mutation endpoints.*

---

## 3. Running Tests

```powershell
# Standalone Custom Monitoring Engine tests (offline)
$env:ADAPTION_API_KEY = ""
.\sentinel-backend\.venv\Scripts\python.exe -m pytest monitoring\tests\test_monitoring_engine.py -v

# Backend + Monitoring HTTP + Auth + WebSocket integration tests
Set-Location sentinel-backend
.\.venv\Scripts\python.exe -m pytest tests\test_monitoring_integration.py -v
```

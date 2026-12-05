# Project Sentinel — Inter-Service Communication Architecture

All container services communicate via **Kubernetes DNS / Docker Compose service names** — never hardcoded `localhost` or container IP addresses.

---

## 1. Internal Service DNS Matrix

| Caller | Target DNS URL | Auth Header | Timeout / Retry Policy |
| :--- | :--- | :--- | :--- |
| `sentinel-frontend` (Nginx) | `http://sentinel-backend:8000` (`/api/`, `/ws`) | None (Ingress edge) | `proxy_connect_timeout 5s`, `proxy_read_timeout 120s` (API) / `3600s` (WS) |
| `sentinel-backend` | `http://sentinel-ai.sentinel-system.svc.cluster.local:8001` | `X-Service-Token` (`SENTINEL_INTERNAL_AUTH_TOKEN`) | Connect `3s`, Read `90s`, 2 retries on `502/503/504`/connect errors |
| `sentinel-backend` | `http://sentinel-monitoring.sentinel-system.svc.cluster.local:8002` | `X-Monitoring-Api-Key` (`SENTINEL_MONITORING_API_KEY`) | Connect `3s`, Read `15s`, 2 retries |
| `sentinel-backend` | `http://sentinel-recovery.sentinel-system.svc.cluster.local:8003` | `X-Recovery-Token` (`SENTINEL_RECOVERY_TOKEN`) | Connect `3s`, Read `15s`, 2 retries |
| `sentinel-backend` | `sentinel-database.sentinel-system.svc.cluster.local:5432` | `DATABASE_URL` PostgreSQL credentials | SQLAlchemy pooled connections |

Shared HTTP client implementation: [services/http_client.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/services/http_client.py).

---

## 2. Backward Compatibility in Local Non-Container Runs

When `SENTINEL_AI_SERVICE_URL`, `SENTINEL_MONITORING_SERVICE_URL`, and `SENTINEL_RECOVERY_SERVICE_URL` are unset (`""`), `sentinel-backend` falls back cleanly to its in-process `Neural_engine2`, `CustomMonitoringEngine`, and `RecoveryManager` runtimes, preserving 100% existing unit-test and single-process dev ergonomics.

---

## 3. Request Tracing & Correlation

- Both [http_client.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/services/http_client.py) and every service FastAPI middleware (`ai_service`, `monitoring_service`, `recovery_service`) attach and echo `X-Correlation-ID` (`cor-...`) across HTTP hops and structured stdout logs.

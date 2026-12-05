# Project Sentinel — Container Configuration & Secrets Guide

All container configuration is supplied strictly through environment variables (`ConfigMap` + `Secret` in Kubernetes; `.env` / environment in Docker Compose). Zero credentials or `.env` files are copied into container images (`.dockerignore` excludes `.env` and `*.env`).

---

## 1. Environment Variable Catalog

| Variable | Storage Type | Target Services | Purpose |
| :--- | :--- | :--- | :--- |
| `DATABASE_URL` | Secret | `sentinel-backend` | PostgreSQL SQLAlchemy URI (`postgresql+psycopg://...`) |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Secret | `sentinel-database` | PostgreSQL initialization credentials |
| `ADAPTION_API_KEY` | Secret | `sentinel-ai`, `sentinel-backend` (if fallback used) | AdaptionLabs API key (`SecretStr` runtime only) |
| `SENTINEL_INTERNAL_AUTH_TOKEN` | Secret | `sentinel-backend`, `sentinel-ai` | Shared token enforcing `X-Service-Token` on `sentinel-ai` |
| `SENTINEL_MONITORING_API_KEY` | Secret | `sentinel-backend`, `sentinel-monitoring` | Auth key enforcing `X-Monitoring-Api-Key` on monitoring ingestion/config |
| `SENTINEL_RECOVERY_TOKEN` | Secret | `sentinel-backend`, `sentinel-recovery` | Shared token enforcing `X-Recovery-Token` on restricted execution |
| `SENTINEL_AI_SERVICE_URL` | ConfigMap / Compose | `sentinel-backend` | `http://sentinel-ai...:8001` |
| `SENTINEL_MONITORING_SERVICE_URL` | ConfigMap / Compose | `sentinel-backend` | `http://sentinel-monitoring...:8002` |
| `SENTINEL_RECOVERY_SERVICE_URL` | ConfigMap / Compose | `sentinel-backend` | `http://sentinel-recovery...:8003` |
| `SENTINEL_EXECUTION_MODE` | ConfigMap / Dockerfile | `sentinel-recovery` | Fixed `simulation_only` |
| `NEURAL2_MEMORY_DIR` | ConfigMap / Compose | `sentinel-ai` | `/data/memory` (PVC mount) |
| `SENTINEL_MONITORING_STORAGE_DB_PATH` | ConfigMap / Compose | `sentinel-monitoring` | `/data/monitoring/monitoring_state.db` (PVC mount) |
| `CORS_ORIGINS` | ConfigMap / Compose | `sentinel-backend` | Explicit UI origin allowlist |
| `VITE_API_BASE_URL` | Build Arg (`Frontend/Dockerfile`) | `sentinel-frontend` | `/api/v1` (Nginx proxy route) |

Templates provided at [.env.example](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/.env.example), [infrastructure/compose/.env.example](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/infrastructure/compose/.env.example), and [secrets.yaml.example](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/infrastructure/kubernetes/secrets.yaml.example).

# Project Sentinel — Containerized Architecture Overview

## 1. Six-Service Deployment Topology

```mermaid
flowchart LR
    User["Operator Browser"] -->|"HTTP / WS"| Ing["Ingress (sentinel.local)"]
    Ing -->|"/"| FE["sentinel-frontend (Nginx unprivileged, 2 replicas, :8080)"]
    Ing -->|"/api, /ws"| BE["sentinel-backend (FastAPI, 2 replicas, :8000)"]
    FE -->|"/api/, /ws proxy"| BE
    BE -->|"SQLAlchemy + psycopg"| DB["sentinel-database (PostgreSQL 16 StatefulSet, 1 replica, :5432)"]
    BE -->|"HTTP + X-Service-Token"| AI["sentinel-ai (Neural Engine 2 + Gemma 4, 1 replica, :8001)"]
    BE -->|"HTTP + X-Monitoring-Api-Key"| MON["sentinel-monitoring (Custom Monitoring Engine, 1 replica, :8002)"]
    BE -->|"HTTP + X-Recovery-Token"| REC["sentinel-recovery (Restricted simulation_only, 1 replica, :8003)"]
    AI -.->|"HTTPS"| LLM["AdaptionLabs Hosted API (gemma-4-31b-it)"]
```

---

## 2. Statefulness & Replica Decisions

| Service | Replicas (K8s) | Statefulness | Storage / PVC | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **`sentinel-frontend`** | `2` | Stateless SPA | Read-only static files | Nginx unprivileged (`UID 101`); safely horizontally scalable |
| **`sentinel-backend`** | `2` | Stateless API backed by PostgreSQL | External `sentinel-database` | Safe multi-replica scale once `DATABASE_URL` points to PostgreSQL |
| **`sentinel-database`** | `1` (`StatefulSet`) | Stateful Relational DB | `sentinel-postgres-pvc` (`5Gi`) | Single PostgreSQL primary avoids SQLite multi-writer locks |
| **`sentinel-ai`** | `1` | Stateful outcome JSONL store | `sentinel-ai-memory-pvc` (`1Gi`) | RWO PVC stores `IncidentMemory` JSONL outcomes cleanly |
| **`sentinel-monitoring`** | `1` | Stateful sliding buffers & SQLite state | `sentinel-monitoring-pvc` (`2Gi`) | Single writer on `/data/monitoring/monitoring_state.db` |
| **`sentinel-recovery`** | `1` | Stateless restricted boundary | None (`readOnlyRootFilesystem: true`) | Zero K8s/Docker privileges; enforces `simulation_only` execution |

---

## 3. SQLite -> PostgreSQL Migration & Rollback Notes

- **Forward Migration**: Point `DATABASE_URL=postgresql+psycopg://<user>:<password>@sentinel-database:5432/<db>`. Startup `init_db()` in [database.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/sentinel-backend/app/core/database.py) uses SQLAlchemy portable types and dialect-aware additive columns (`TIMESTAMP WITH TIME ZONE` on PostgreSQL vs `DATETIME` on SQLite).
- **Backward Rollback**: Leave `DATABASE_URL` unset (or set `sqlite:///./sentinel.db`) to run single-node SQLite unchanged for local dev/pytest without modifying code.

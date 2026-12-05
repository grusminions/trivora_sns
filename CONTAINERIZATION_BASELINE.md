# Project Sentinel — Containerization Runtime Baseline (Phase 1)

**Audit Timestamp**: 2026-12-06T03:10:00+05:30  
**Project Root**: `C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2`

---

## 1. Existing Host Tooling Inspection

| Tool | Observed Version / State | Verification Scope |
| :--- | :--- | :--- |
| **Docker CLI** | `Docker version 29.10.1` (`desktop-linux` context) | Available |
| **Docker Compose CLI** | `Docker Compose version v5.8.1` | Available (`docker compose config` offline schema validation works) |
| **Docker Daemon** | Not running (`npipe:////./pipe/dockerDesktopLinuxEngine` unavailable; `Docker Desktop.exe` absent) | Live container image build / runtime unavailable on this host |
| **Kubernetes CLI** | `kubectl Client Version: v1.36.1`, `Kustomize Version: v5.8.1` | Available (`kubectl kustomize` offline manifest rendering works) |
| **Kubernetes Cluster** | No configured cluster (`kubectl config get-contexts` empty; no `kind`/`minikube`) | Live cluster deployment unavailable on this host |

---

## 2. Per-Component Runtime & Dependency Audit

| Component | Runtime & Actual Startup Command | Dependencies | Required Environment Variables | Listening Port | Health Endpoint | Filesystem / Persistent Storage | Internal Dependencies | Independent Execution |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Frontend`** (`sentinel-frontend`) | Node `20+` build (`tsc --noEmit && vite build`), Nginx static SPA server in production | `react`, `vite`, `@tanstack/react-query`, `axios`, `zustand`, `recharts`, `lucide-react` | Build/Runtime: `VITE_API_BASE_URL` (proxy `/api/v1`), `VITE_WS_URL` (proxy `/ws`) | `80` (Nginx) / `5173` (dev) | `GET /healthz` (Nginx) / `/` | Read-only static bundle `/usr/share/nginx/html` | `sentinel-backend` | Yes (SPA UI) |
| **`sentinel-backend`** | Python `3.13`, `uvicorn app.main:app --host 0.0.0.0 --port 8000` | `fastapi==0.115.8`, `uvicorn==0.34.0`, `sqlalchemy==2.0.38`, `pydantic==2.10.6`, `httpx==0.28.1`, `psycopg[binary]` (for PostgreSQL) | `DATABASE_URL`, `CORS_ORIGINS`, `SENTINEL_AI_SERVICE_URL`, `SENTINEL_MONITORING_SERVICE_URL`, `SENTINEL_RECOVERY_SERVICE_URL`, `SENTINEL_INTERNAL_AUTH_TOKEN` | `8000` | `GET /api/v1/health`, `GET /metrics` | Ephemeral unless `sqlite`; **PostgreSQL PVC recommended** | `sentinel-database`, `sentinel-ai`, `sentinel-monitoring`, `sentinel-recovery` | Yes |
| **`Neural_engine2`** (`sentinel-ai`) | Python `3.13`, `uvicorn services.ai_service.main:app --host 0.0.0.0 --port 8001` | `fastapi`, `uvicorn`, `adaption==0.20.0`, `pydantic>=2.10`, `httpx`, `numpy`, `PyYAML`, `symbolic_engine` schemas | `ADAPTION_API_KEY` (Secret), `ADAPTION_MODEL_ID`, `NEURAL2_MEMORY_DIR`, `SENTINEL_INTERNAL_AUTH_TOKEN`, `OLLAMA_BASE_URL` (optional) | `8001` | `GET /health` | Persistent PVC `/data/memory` for outcome JSONL store (`IncidentMemory`) | Hosted AdaptionLabs API (fallback: local deterministic / optional Ollama) | Yes |
| **`monitoring`** (`sentinel-monitoring`) | Python `3.13`, `uvicorn services.monitoring_service.main:app --host 0.0.0.0 --port 8002` | `fastapi`, `uvicorn`, `pydantic`, `pydantic-settings`, `httpx`, `numpy`, `PyYAML`, `symbolic_engine` | `SENTINEL_MONITORING_STORAGE_DB_PATH`, `SENTINEL_MONITORING_API_KEY` (Secret), `SENTINEL_BACKEND_URL`, `SENTINEL_MONITORING_WINDOW_SECONDS` | `8002` | `GET /health` | Persistent PVC `/data/monitoring` (`monitoring_state.db`) + in-memory ring buffer | Optional push to `sentinel-backend`, `symbolic_engine` library | Yes |
| **`Recovery & Verification`** (`sentinel-recovery`) | Python `3.13`, `uvicorn services.recovery_service.main:app --host 0.0.0.0 --port 8003` | `fastapi`, `uvicorn`, `pydantic`, `numpy`, `PyYAML`, `symbolic_engine` | `SENTINEL_RECOVERY_TOKEN` (Secret), `SENTINEL_EXECUTION_MODE=simulation_only`, `SENTINEL_RECOVERY_REQUIRED_SAMPLES=2` | `8003` | `GET /health` | None (stateless policy/verification & isolated simulation registry; **zero host/Docker mounts**) | Called by `sentinel-backend`; uses `symbolic_engine` `RecoveryVerifier` & `ActionCatalog` | Yes |
| **`symbolic_engine`** | Embedded Python library (not a network daemon) | `pydantic==2.10.6`, `numpy`, `PyYAML` | `SYMBOLIC_LOG_LEVEL` | N/A (library) | N/A | None (`storage_path=""` in stateless containers) | Co-packaged cleanly inside `sentinel-backend`, `sentinel-ai`, `sentinel-monitoring`, and `sentinel-recovery` | Embedded library |
| **`sentinel-database`** | `postgres:16-alpine` | PostgreSQL 16 engine | `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` (Secret), `PGDATA` | `5432` | `pg_isready -U sentinel -d sentinel` | Persistent PVC `/var/lib/postgresql/data` | None | Yes |

---

## 3. SQLite-to-PostgreSQL Compatibility Assessment (Phase 5 Audit)

Inspected `sentinel-backend/app/core/database.py` and ORM models (`ServiceModel`, `ContainerModel`, `TelemetryRecordModel`, `IncidentModel`, `InvestigationModel`, `IncidentHistoryModel`, `RecoveryActionModel`, `RecoveryApprovalModel`):
- **Good compatibility**: All models already use portable SQLAlchemy 2.0 `Mapped[...]` types (`String`, `Text`, `Integer`, `Float`, `DateTime(timezone=True)`, `JSON`).
- **Confirmed dialect fix needed**: `database.py:48` contains an inline additive DDL `ALTER TABLE recovery_actions ADD COLUMN approval_expires_at DATETIME`. On PostgreSQL, column type `DATETIME` does not exist (`TIMESTAMP WITH TIME ZONE` must be used when dialect != `sqlite`). This will be updated cleanly while keeping SQLite untouched for pytest.

# Project Sentinel — Architecture Overview

Project Sentinel is a **neuro-symbolic infrastructure intelligence and controlled self-healing platform** built to investigate incidents with LLM reasoning while keeping anomaly detection, policy enforcement, and recovery verification strictly deterministic.

---

## 1. End-to-End Neuro-Symbolic Pipeline

```mermaid
flowchart LR
    OTel["Monitoring / OTel Bridge (monitoring/otel_bridge.py)"] -->|"HTTP POST /api/v1/telemetry"| API["Sentinel Backend (FastAPI + SQLite)"]
    API -->|"Deterministic thresholds & rules"| Sym["Symbolic Engine (symbolic_engine/)"]
    Sym -->|"Deduplicated Incident + Evidence IDs"| API
    API -->|"Primary Cloud Inference (gemma-4-31b-it)"| N2["Neural Engine 2 (Neural_engine2/)"]
    N2 -.->|"Fallback on outage"| N1["Neural Engine 1 (Ollama gemma3:4b / Deterministic)"]
    N2 -->|"Advisory Candidate ONLY"| Policy["Policy & Approval Gate (ActionPolicyValidator + RecoveryManager)"]
    Policy -->|"Human Sign-Off (SHA-256 + TTL)"| Exec["Controlled Simulation Executor (simulation_lab/)"]
    Exec -->|"Post-Action Snapshots (observed_at > executed_at)"| Ver["Symbolic RecoveryVerifier"]
    Ver -->|"RECOVERED / FAILED / INCONCLUSIVE"| API
    API -->|"WebSocket + REST"| UI["React + TypeScript Dashboard (Frontend/)"]
```

---

## 2. Component Inventory

| Component | Path | Responsibility | Mandatory / Optional |
| :--- | :--- | :--- | :--- |
| **Sentinel Backend** | [sentinel-backend/](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/sentinel-backend) | FastAPI REST API, SQLite ORM persistence, WebSocket broadcaster, recovery governance | **Mandatory** |
| **Symbolic Engine** | [symbolic_engine/](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/symbolic_engine) | Adaptive baselines, z-score/threshold anomaly detection, rule evaluation, dependency graph, recovery verifier | **Mandatory** |
| **Neural Engine 2** | [Neural_engine2/](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/Neural_engine2) | AdaptionLabs `gemma-4-31b-it` adapter, evidence grounding, JSON validation, allowlist validator, operational memory | **Mandatory module** (Cloud API optional via fallback) |
| **Frontend Dashboard** | [Frontend/](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/Frontend) | React 18 + Vite 6 command center (`/`, `/services`, `/incidents`, `/investigation`, `/recovery`, `/history`, `/settings`) | **Mandatory** |
| **OTel Monitoring Bridge** | [monitoring/](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/monitoring) | Metric/log/trace normalization, `NaN`/`Inf` rejection, deduplication | **Mandatory (Bridge library)** / Docker stack Optional |
| **Simulation Lab** | [simulation_lab/](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/simulation_lab) | Isolated multi-scenario fault injection & controlled executor hook | **Mandatory (Demo)** |
| **Neural Engine 1 (Ollama)** | [Neural_engine/](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/Neural_engine) | Legacy local Ollama (`gemma3:4b`) multi-agent fallback | **Optional** |
| **Docker Monitoring Stack** | [docker-compose.monitoring.yml](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/monitoring/docker-compose.monitoring.yml) | External OTel Collector, Prometheus, Loki, Tempo, Grafana (`:3000`, `:9090`) | **Optional** |

---

## 3. Verified Runtime & Dependency Baseline

- **Python**: `3.13.18`
- **Backend Core**: `fastapi==0.115.8`, `uvicorn==0.34.0`, `pydantic==2.10.6`, `pydantic-settings==2.7.1`, `sqlalchemy==2.0.38`, `httpx==0.28.1`, `numpy==2.5.5`, `PyYAML==6.0.4`, `pytest==8.3.4`
- **Hosted LLM**: `adaption==0.20.0`, Model `gemma-4-31b-it` via `https://api.prod.adaptionlabs.ai`
- **Local Fallback LLM**: `gemma3:4b` via Ollama (`http://localhost:11434`)
- **Frontend**: Node `v26.14.0`, `react@^18.3.1`, `vite@^6.1.0` (`6.4.6` resolved), `typescript@^5.7.3`, `@tanstack/react-query@^5.66.0`, `zustand@^5.0.3`, `axios@^1.7.9`, `recharts@^2.15.1`

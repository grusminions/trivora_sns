# Project Sentinel — Containerization Known Limitations & Operational Boundaries

1. **Docker Daemon & Kubernetes Cluster Unavailable on Audit Host**:
   - Docker Compose configuration (`docker compose config`) and Kubernetes Kustomize rendering (`kubectl kustomize`) passed offline, and the 3 extracted FastAPI microservices (`sentinel-ai`, `sentinel-monitoring`, `sentinel-recovery`) passed FastAPI `TestClient` contract/security suites, **but live multi-container image building, container networking, and PostgreSQL runtime persistence inside a live Docker/Kubernetes cluster remain unverified until executed on a host with Docker Engine / Kubernetes running**.
2. **Replica Constraints on Stateful File-Backed Pods**:
   - `sentinel-database` (`StatefulSet`, PostgreSQL), `sentinel-ai` (JSONL outcome memory), and `sentinel-monitoring` (SQLite state DB + ring buffer) are pinned to `replicas: 1` with `ReadWriteOnce` PVCs to prevent multi-writer file corruption. Only `sentinel-frontend` (`replicas: 2`) and `sentinel-backend` (`replicas: 2`, when backed by PostgreSQL) scale horizontally.
3. **Simulation-Only Recovery Execution Boundary**:
   - `sentinel-recovery` enforces `SENTINEL_EXECUTION_MODE=simulation_only` and mounts no Docker socket, Kubernetes API token, or host filesystem. Pod restarts triggered by Kubernetes LivenessProbes represent container-orchestration restarts, not Sentinel application incident remediation.
4. **Control-Plane RBAC / Ingress Auth**:
   - Backend user-facing approval routes do not enforce end-user JWT/OIDC login inside FastAPI itself; production internet exposure requires an Ingress authentication proxy (e.g., OAuth2 Proxy / API Gateway).

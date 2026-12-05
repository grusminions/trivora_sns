# Project Sentinel — Container & Kubernetes Security Review

## 1. Self-Healing Security Boundary (`sentinel-recovery`)

- **Isolation from Kubernetes Control Plane**: All ServiceAccounts in [rbac.yaml](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/infrastructure/kubernetes/rbac.yaml) set `automountServiceAccountToken: false` with zero Roles or ClusterRoles bound.
- **Locked Execution Mode**: `sentinel-recovery` enforces `SENTINEL_EXECUTION_MODE=simulation_only`, has zero Docker socket mounts, zero hostPath volumes, and zero OS shell commands; non-simulation requests fail with HTTP `403`.
- **Container Hardening**: Runs non-root UID `10001`, `readOnlyRootFilesystem: true` in Kubernetes (`read_only: true` in Compose), `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`.
- **Allowlist + Human Sign-Off**: `POST /v1/execute` blocks unapproved critical/high actions (`403`) and disallows non-allowlisted action keys (`422`); `POST /v1/verify` rejects stale pre-action snapshots (`observed_at <= executed_at` -> `INCONCLUSIVE`).

---

## 2. Network Isolation & Exposure

- **Docker Compose**: `sentinel-database`, `sentinel-monitoring`, and `sentinel-recovery` attach only to `sentinel-internal` (`internal: true`), having no direct public bridge or egress. Only `sentinel-frontend:8080` and `sentinel-backend:8000` publish edge ports.
- **Kubernetes NetworkPolicies** ([network-policies.yaml](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/infrastructure/kubernetes/network-policies.yaml)):
  - Default-deny ingress across `sentinel-system`.
  - Database (`5432`), AI (`8001`), Monitoring (`8002`), and Recovery (`8003`) are exposed solely via `ClusterIP` Services and permit ingress exclusively from `sentinel-backend` pods.
  - Database and Recovery have empty egress rules (`egress: []`), blocking outbound internet calls.

---

## 3. Image & Secret Hygiene

- [.dockerignore](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/.dockerignore) excludes all `.env`, `*.db`, `.venv/`, `node_modules/`, and caches from build contexts.
- Every image runs under a non-root user (`sentinel` UID `10001` or Nginx `101`).
- Inter-service routes require `X-Service-Token`, `X-Monitoring-Api-Key`, and `X-Recovery-Token` when configured via Secrets.

---

## 4. Remaining Security Gaps (Honest Disclosure)

- Public-facing edge endpoints on `sentinel-backend` (`/api/v1/recovery/approve`, `/incidents`) and `/ws` rely on trusted private Ingress or an external OIDC/SSO proxy in production (no built-in JWT operator login layer yet).
- TLS termination is delegated to Kubernetes Ingress (`sentinel-ingress`) or an upstream reverse proxy; internal pod-to-pod traffic inside Compose/ClusterIP is plain HTTP unless paired with a service mesh (`mTLS`).

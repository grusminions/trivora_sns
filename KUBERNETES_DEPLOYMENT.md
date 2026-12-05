# Project Sentinel — Kubernetes Deployment Guide

**Manifests Directory**: `infrastructure/kubernetes/`  
**Namespace**: `sentinel-system`

---

## 1. Prerequisites & Container Images

Ensure all built container images are available to cluster nodes (`sentinel-frontend:latest`, `sentinel-backend:latest`, `sentinel-ai:latest`, `sentinel-monitoring:latest`, `sentinel-recovery:latest`), plus an Ingress controller (e.g., NGINX Ingress) and default StorageClass for RWOnce PVCs.

---

## 2. Render & Validate Manifests Offline (Kustomize)

```powershell
Set-Location C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2
kubectl kustomize infrastructure\kubernetes
```

---

## 3. Provision Namespace & Secrets Securely

Never commit [secrets.yaml.example](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/infrastructure/kubernetes/secrets.yaml.example) with real credentials. Create the namespace and secret directly:

```powershell
kubectl apply -f infrastructure\kubernetes\namespace.yaml

kubectl -n sentinel-system create secret generic sentinel-secrets `
  --from-literal=POSTGRES_DB=sentinel `
  --from-literal=POSTGRES_USER=sentinel `
  --from-literal=POSTGRES_PASSWORD="<STRONG_DB_PASSWORD>" `
  --from-literal=DATABASE_URL="postgresql+psycopg://sentinel:<STRONG_DB_PASSWORD>@sentinel-database.sentinel-system.svc.cluster.local:5432/sentinel" `
  --from-literal=ADAPTION_API_KEY="<YOUR_ADAPTION_API_KEY>" `
  --from-literal=SENTINEL_INTERNAL_AUTH_TOKEN="<RANDOM_TOKEN>" `
  --from-literal=SENTINEL_MONITORING_API_KEY="<RANDOM_KEY>" `
  --from-literal=SENTINEL_RECOVERY_TOKEN="<RANDOM_TOKEN>"
```

---

## 4. Deploy Workloads, PVCs, RBAC & NetworkPolicies

```powershell
kubectl apply -k infrastructure\kubernetes

# Watch pod readiness (database, ai, monitoring, recovery, backend, frontend)
kubectl -n sentinel-system get pods -w
kubectl -n sentinel-system get pvc,svc,networkpolicy,ingress
```

For quick local port-forwarding without DNS setup:
```powershell
kubectl -n sentinel-system port-forward svc/sentinel-frontend 8080:80
```

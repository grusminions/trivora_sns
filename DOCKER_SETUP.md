# Project Sentinel — Docker & Compose Setup Guide (Windows PowerShell)

**Compose File**: [docker-compose.yml](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/infrastructure/compose/docker-compose.yml)  
**Environment Template**: [infrastructure/compose/.env.example](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/infrastructure/compose/.env.example)

---

## 1. Configure Local Compose Environment (Never Commit `.env`)

```powershell
Set-Location C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2
Copy-Item infrastructure\compose\.env.example infrastructure\compose\.env
# Edit infrastructure\compose\.env to add ADAPTION_API_KEY and strong local tokens
```

---

## 2. Validate Schema & Build All Images

```powershell
# Offline schema & syntax validation
docker compose -f infrastructure\compose\docker-compose.yml config --quiet

# Build all 5 custom application images cleanly (no cached secrets)
docker compose --env-file infrastructure\compose\.env -f infrastructure\compose\docker-compose.yml build
```

---

## 3. Start Stack, Check Health & Inspect Logs

```powershell
# Start database, internal services, backend, and Nginx frontend
docker compose --env-file infrastructure\compose\.env -f infrastructure\compose\docker-compose.yml up -d

# Check container status & Docker healthchecks
docker compose -f infrastructure\compose\docker-compose.yml ps

# Verify backend health & monitoring summary
Invoke-RestMethod http://localhost:8000/api/v1/health
Invoke-RestMethod http://localhost:8000/api/v1/monitoring/summary

# Tail logs across services
docker compose -f infrastructure\compose\docker-compose.yml logs -f sentinel-backend sentinel-ai sentinel-monitoring sentinel-recovery
```

Access Dashboard: `http://localhost:8080/` (reverse-proxies `/api/` and `/ws` directly to `sentinel-backend:8000`).

---

## 4. Stop Stack Without Deleting Persistent Volumes

```powershell
# Stop & remove containers cleanly while PRESERVING sentinel_pg_data, sentinel_ai_memory, and sentinel_monitoring_data
docker compose -f infrastructure\compose\docker-compose.yml down
```

*(Never pass `-v` unless you intentionally want to wipe persistent PostgreSQL, AI memory, and monitoring volumes.)*

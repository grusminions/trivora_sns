# Project Sentinel — Final Execution Guide (Windows PowerShell)

**Project Root**: `C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2`

---

## 1. Prerequisite Validation

Run the non-destructive prerequisite validator before starting services:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\validate_startup.ps1
```

Skip the optional local Ollama check if running solely with AdaptionLabs or deterministic fallback:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\validate_startup.ps1 -SkipOllamaCheck
```

---

## 2. Running Test Suites (Component-by-Component)

Each Python package maintains its own `.venv`. From the repository root:

```powershell
# 1. Symbolic Engine (20 tests)
.\symbolic_engine\.venv\Scripts\python.exe -m pytest symbolic_engine\tests -v

# 2. Neural Engine 1 — Local Ollama fallback (15 tests + 1 opt-in live test)
.\Neural_engine\.venv\Scripts\python.exe -m pytest Neural_engine\tests -v

# 3. Neural Engine 2 — Offline unit/policy suite (26 tests)
.\Neural_engine2\.venv\Scripts\python.exe -m pytest Neural_engine2\tests -k "not test_live_adaptionlabs_connectivity_smoke" -v

# 4. Sentinel Backend + Negative Scenario Regression Suite (25 tests)
Push-Location sentinel-backend
.\.venv\Scripts\python.exe -m pytest tests -v
Pop-Location

# 5. Frontend Typecheck & Production Build
Push-Location Frontend
$env:PATH = "C:\Program Files\nodejs;$env:PATH"
npm.cmd run typecheck
npm.cmd run build
Pop-Location
```

*(Note: Do not invoke `symbolic_engine\tests` and `Neural_engine2\tests` in the same `pytest` command because both contain `test_integration.py` and `test_remediation.py` filenames.)*

---

## 3. Running Simulation Lab & Live E2E Verification

### Offline 6-Scenario Benchmark (Zero External API Cost)
```powershell
.\sentinel-backend\.venv\Scripts\python.exe simulation_lab\runner.py
```

### Live AdaptionLabs Single-Scenario Verification (`gemma-4-31b-it`)
Requires `ADAPTION_API_KEY` configured inside `Neural_engine2\.env`:
```powershell
.\sentinel-backend\.venv\Scripts\python.exe simulation_lab\runner.py --live-single --scenario increased_latency
```

---

## 4. Starting Backend & Frontend Locally

### Terminal 1 — FastAPI Backend (`http://127.0.0.1:8000`)
```powershell
Set-Location C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2\sentinel-backend
.\.venv\Scripts\uvicorn.exe app.main:app --host 0.0.0.0 --port 8000 --reload
```
- API Health Check: `GET http://127.0.0.1:8000/api/v1/health`
- Prometheus Scrape Endpoint: `GET http://127.0.0.1:8000/metrics`
- Provider Status (Secret-Redacted): `GET http://127.0.0.1:8000/api/v1/provider/status`

### Terminal 2 — React + Vite Frontend (`http://localhost:5173`)
```powershell
Set-Location C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2\Frontend
$env:PATH = "C:\Program Files\nodejs;$env:PATH"
npm.cmd run dev
```

*(CORS origins default to `http://localhost:5173,http://127.0.0.1:5173` in [config.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/sentinel-backend/app/core/config.py).)*

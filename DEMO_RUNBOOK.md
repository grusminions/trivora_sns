# Project Sentinel — Hackathon Demonstration Runbook

**Target Environment**: Windows 10/11 PowerShell 5.1 (`C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2`)

---

## 1. Pre-Demo Checklist (30 Seconds)

Run the prerequisite validator before launching services:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\validate_startup.ps1 -SkipOllamaCheck
```

Expected output: `[PASS]` on all 7 directories, 4 `.venv` interpreters, Node.js `v26.14.0`, `Frontend\node_modules`, and `Neural_engine2/.env ADAPTION_API_KEY - Configured (value redacted)`.

*(Note: Ensure ports `8000` and `5173` are free. Do NOT expose or print `Neural_engine2/.env` during screen share.)*

---

## 2. Start Mandatory Demo Services

### Terminal 1 — FastAPI Neuro-Symbolic Backend (`http://localhost:8000`)
```powershell
Set-Location C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2\sentinel-backend
.\.venv\Scripts\uvicorn.exe app.main:app --host 0.0.0.0 --port 8000
```

Verify readiness in a third check window:
- `GET http://127.0.0.1:8000/api/v1/health` -> `"status": "healthy"`, `"database": "connected"`
- `GET http://127.0.0.1:8000/api/v1/provider/status` -> `"configured": true`, `"model_id": "gemma-4-31b-it"`
- `GET http://127.0.0.1:8000/metrics` -> HTTP `200`, `sentinel_database_up 1`

### Terminal 2 — React + Vite Dashboard (`http://localhost:5173`)
```powershell
Set-Location C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2\Frontend
$env:PATH = "C:\Program Files\nodejs;$env:PATH"
npm.cmd run dev -- --strictPort
```

Open `http://localhost:5173/` in Chrome. Confirm the header shows `Backend Connected` and `WebSocket Live`.

---

## 3. Running Live Hackathon Demo (Terminals & Browser Together)

### Option 1 — Automated 3-Scenario E2E Walkthrough (~60s with live Gemma 4)
From repository root:
```powershell
.\sentinel-backend\.venv\Scripts\python.exe scripts\run_demo_scenarios.py --scenario all
```

### Option 2 — Interactive Human-in-the-Loop Walkthrough (Recommended for Judges)
1. **Scenario A (Healthy Baseline)**:
   ```powershell
   .\sentinel-backend\.venv\Scripts\python.exe scripts\run_demo_scenarios.py --scenario A
   ```
   Show **Overview** and **Services** -> `demo-catalog-api` is green (`healthy`), zero incidents opened.
2. **Scenario B (Anomaly -> Gemma 4 -> Human Approval UI)**:
   ```powershell
   .\sentinel-backend\.venv\Scripts\python.exe scripts\run_demo_scenarios.py --scenario B --pause-b-approval
   ```
   Walk through **Incidents** -> **AI Investigation** (show evidence IDs, Gemma 4 root-cause confidence & primary hypothesis) -> **Recovery Console**. Click **Approve** to display the `<ConfirmDialog>` modal (showing exact action key, risk level, parameters, and verification rule).
3. **Scenario C (Failed Recovery & Honest Escalation)**:
   ```powershell
   .\sentinel-backend\.venv\Scripts\python.exe scripts\run_demo_scenarios.py --scenario C
   ```
   Show **Recovery Console** & **History** -> `drain_stale_connections` ran, telemetry stayed degraded (`latency=1890ms`, `error_rate=15.8%`), verification returned `FAILED`, and the incident escalated cleanly instead of faking recovery.

---

## 4. Fallback During Offline Venue Wi-Fi

If internet access to AdaptionLabs fails during live demo:
- Backend automatically preserves deterministic symbolic anomaly detection, deterministic placeholder investigations, policy governance, and verification without crashing.
- For an instant zero-network full 6-scenario benchmark run:
  ```powershell
  .\sentinel-backend\.venv\Scripts\python.exe simulation_lab\runner.py
  ```

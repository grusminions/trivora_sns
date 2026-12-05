# Project Sentinel — Custom Monitoring Engine Known Limitations & Blockers

1. **NEXORA Commerce Target Website Not Yet Added**:
   - No `NEXORA Commerce` codebase or telemetry emitter existed in `trivora_sns_v2` during inspection. Per user instruction (*"create only thee monitoring layer now i add the website later you can access it"*), real NEXORA end-to-end verification remains **pending** until the user deploys/connects the NEXORA application to `/api/v1/monitoring/events` or `/api/v1/monitoring/probe`. All validation of commerce signals used simulated multi-service test payloads.
2. **Interactive Chrome DOM Check Unavailable in This Environment**:
   - Frontend TypeScript compilation (`tsc --noEmit`) and production bundle creation (`vite build`, `2501` modules) succeeded cleanly, and backend API responses matched TypeScript types, **but** live Chrome DOM inspection via `chrome_devtools` MCP remains unavailable in this environment and was not visually inspected in a running browser window after the new monitoring UI edits.
3. **Optional Authentication Mode by Default**:
   - Protected monitoring endpoints (`POST /monitoring/events`, `POST /monitoring/probe`, `POST /monitoring/services/register`, `PUT /monitoring/config`) enforce `X-Monitoring-Api-Key` / Bearer auth **when `SENTINEL_MONITORING_API_KEY` is set**, and operate in open localhost mode when unset. Core recovery/incident routes in `sentinel-backend` still do not enforce operator RBAC/JWT tokens.
4. **In-Memory Sliding Buffers Paired with Single-File SQLite**:
   - Window calculations (`_latest_windows`, `_recent_detections`, `_recent_correlations`) prioritize the live process memory sliding buffer (capped at `5000` events) plus SQLite persistence (`monitoring_state.db`). Multi-worker uvicorn scaling (`--workers > 1`) would split in-memory window state unless moved to PostgreSQL/Redis later.
5. **Heuristics Are Non-Probabilistic**:
   - Hybrid anomaly `heuristic_score` values reflect deterministic severity ranking (`0-100`) and are explicitly marked `"heuristic_non_probabilistic"`; probability calibration has not been performed.
6. **External Monitoring Stack & Remediation Boundary**:
   - External Grafana/Prometheus/Loki/Tempo are unused by the monitoring engine core, and automated host/Docker remediation stays intentionally disabled outside controlled verification/policy gates.

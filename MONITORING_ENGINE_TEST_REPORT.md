# Project Sentinel — Custom Monitoring Engine Test Report

**Verification Timestamp**: 2026-12-06T03:00:00+05:30

---

## 1. Executed Test Suites (All Passed After Final Code Edit)

| Suite | Command Executed | Passed | Skipped / Deselected | Duration |
| :--- | :--- | :--- | :--- | :--- |
| **Custom Monitoring Engine** | `.\sentinel-backend\.venv\Scripts\python.exe -m pytest monitoring\tests\test_monitoring_engine.py -v` | **9** (covering Section 8 scenarios 1–17 & 20) | 0 | 1.96s |
| **Sentinel Backend + Monitoring API** | `Set-Location sentinel-backend; .\.venv\Scripts\python.exe -m pytest tests -v` | **27** (includes WS, auth, payload cap, DB failure, negative suite) | 0 | 15.31s |
| **Symbolic Engine** | `.\symbolic_engine\.venv\Scripts\python.exe -m pytest symbolic_engine\tests -v` | **20** | 0 | 1.35s |
| **Neural Engine 1 (Fallback)** | `.\Neural_engine\.venv\Scripts\python.exe -m pytest Neural_engine\tests -v` | **15** | 1 skipped (`SENTINEL_RUN_LIVE_OLLAMA_TEST=1` unset) | 1.32s |
| **Neural Engine 2 (Offline)** | `.\Neural_engine2\.venv\Scripts\python.exe -m pytest Neural_engine2\tests -k "not test_live_adaptionlabs_connectivity_smoke" -v` | **27** (includes `None -> []` schema coercion test) | 1 deselected | 1.01s |
| **Frontend Command Centre** | `Set-Location Frontend; npm.cmd run build` (`tsc --noEmit && vite build`) | **Pass** (`2501` modules, `0` TS errors) | 0 | 7.90s |

---

## 2. Live AdaptionLabs `gemma-4-31b-it` End-to-End Monitoring Pipeline Check

Executed standalone `CustomMonitoringEngine` pipeline against simulated future website traffic (`future-commerce-web` -> trace cascade -> `future-payment-svc` payment failures) **without** hinting injected fault metadata to the AI:

- **Incident Generated**: `MINC-E44B1EEE` (`affected_services: ["future-commerce-web", "future-payment-svc"]`)
- **Evidence Package Built**: `EVPKG-DAA28CF06A` (`4,555` chars; validated against `IncidentContextInput`)
- **Neural Engine 2 Invocation**: `INV2-E37A889C` (`model_id: "gemma-4-31b-it"`, `fallback_used: false`)
- **AI Primary Root Cause**: *"Downstream failure in future-payment-svc causing request timeouts and latency propagation to future-commerce-web."*
- **Policy Outcome**: `policy_allowed: true`, `recommended_action: "collect_diagnostic_logs"`, `requires_human_approval: true`

---

## 3. Section 8 Requirement Coverage

- Tests 1–17 & 20: verified inside [test_monitoring_engine.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/monitoring/tests/test_monitoring_engine.py).
- Test 18 (WebSocket event delivery) & Backend Auth/Payload caps: verified inside [test_monitoring_integration.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/sentinel-backend/tests/test_monitoring_integration.py).
- Test 19 (Dashboard build & type contracts): TypeScript + Vite production build verified (`2501` modules, `0` errors); interactive browser DOM rendering noted in `MONITORING_ENGINE_KNOWN_LIMITATIONS.md`.

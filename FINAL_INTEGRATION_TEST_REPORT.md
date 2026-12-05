# Project Sentinel — Final Integration & Negative Scenario Test Report

**Date**: 2026-12-06  
**Final Post-Fix Test Runs**: All executed cleanly after final code & test edits.

---

## 1. Component Suite Summary

| Component | Exact Command | Passed | Skipped / Deselected | Duration |
| :--- | :--- | :--- | :--- | :--- |
| `symbolic_engine` | `.\symbolic_engine\.venv\Scripts\python.exe -m pytest symbolic_engine\tests -v` | 20 | 0 | 0.81s |
| `Neural_engine` | `.\Neural_engine\.venv\Scripts\python.exe -m pytest Neural_engine\tests -v` | 15 | 1 skipped (`SENTINEL_RUN_LIVE_OLLAMA_TEST=1` unset) | 0.83s |
| `Neural_engine2` | `.\Neural_engine2\.venv\Scripts\python.exe -m pytest Neural_engine2\tests -k "not test_live_adaptionlabs_connectivity_smoke" -v` | 26 | 1 deselected (live AdaptionLabs test covered separately) | 0.78s |
| `sentinel-backend` | `Set-Location sentinel-backend; .\.venv\Scripts\python.exe -m pytest tests -v` | 25 | 0 | 10.82s |
| `Frontend` | `npm.cmd run typecheck` + `npm.cmd run build` | Pass | 0 | 6.26s (`vite build`, `2500` modules) |
| **Total Automated Assertions** | All component suites combined (offline) | **86 Python tests + Frontend TS/Vite** | 1 skipped, 1 deselected | **100% Pass** |

---

## 2. 18-Item Negative Test Matrix Traceability

| # | Negative Scenario | Test Case Coverage | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Empty telemetry payload | `test_extract_json_rejects_empty_oversized_and_corrupt` (`Neural_engine2`), `test_valid_and_invalid_telemetry_rejection` (`symbolic_engine`), `test_telemetry_ingestion_validation_and_metrics` (`sentinel-backend`) | PASS |
| 2 | `NaN` / `Inf` / negative telemetry values | `test_otel_bridge_normalization_dedup_and_validation` (`sentinel-backend`), `test_valid_and_invalid_telemetry_rejection` (`symbolic_engine`) | PASS |
| 3 | Oversized payload | `test_context_builder_truncates_oversized_payload`, `test_extract_json_rejects_empty_oversized_and_corrupt` (`Neural_engine2`) | PASS |
| 4 | Duplicate events | `test_otel_bridge_normalization_dedup_and_validation`, `test_telemetry_auto_opens_deduplicated_incident_and_auto_verifies_fresh_telemetry` (`sentinel-backend`), `test_duplicate_observation_handling_and_batch_limit` (`symbolic_engine`), `test_duplicate_incident_execution_blocked` (`Neural_engine2`) | PASS |
| 5 | Stale telemetry | `test_negative_stale_post_action_snapshots_rejected` (`sentinel-backend`) | PASS |
| 6 | Unallowlisted recovery action | `test_disallowed_action_returns_explicit_422_and_canonical_failed_status` (`sentinel-backend`), `test_policy_blocks_non_allowlisted_action` (`Neural_engine2`), `test_unsafe_and_shell_remediation_actions_rejected` (`symbolic_engine`) | PASS |
| 7 | Execution without approval | `test_recovery_safety_approval_and_rejection` (`sentinel-backend`) | PASS |
| 8 | Critical/high action requesting `requires_human_approval=False` | `test_negative_critical_and_high_actions_enforce_human_approval` (`sentinel-backend`) | PASS |
| 9 | Expired approval | `test_approval_expiry_and_spec_mutation_invalidation` (`sentinel-backend`) | PASS |
| 10 | Parameter mismatch after approval | `test_approval_expiry_and_spec_mutation_invalidation` (`sentinel-backend`) | PASS |
| 11 | Missing post-action telemetry | `test_neural2_integration.py` empty `/verify` & missing telemetry -> `INCONCLUSIVE`, `test_recovery_verification_requires_observed_stability` (`symbolic_engine`) | PASS |
| 12 | Verification timeout | `test_negative_verification_timeout_returns_failed` (`sentinel-backend`) | PASS |
| 13 | Database unavailable (`/api/v1/health` & `/metrics`) | `test_negative_database_unavailable_degrades_gracefully` (`sentinel-backend`) | PASS |
| 14 | Neural Engine unavailable fallback | `test_negative_neural_engines_unavailable_deterministic_fallback` (`sentinel-backend`), `test_individual_agent_failures_and_deterministic_fallback` (`Neural_engine`) | PASS |
| 15 | Cloud AI unavailable (401/429/timeout/circuit) | `test_auth_error_never_retried_and_secret_redacted`, `test_transient_rate_limit_retries_then_succeeds`, `test_circuit_breaker_opens_after_repeated_timeouts`, `test_investigation_falls_back_cleanly_when_provider_unavailable` (`Neural_engine2`), `test_negative_neural_engines_unavailable_deterministic_fallback` (`sentinel-backend`) | PASS |
| 16 | Monitoring bridge unreachable backend | `test_negative_monitoring_bridge_unreachable_backend` (`sentinel-backend`) | PASS |
| 17 | WebSocket connection drop cleanup | `test_negative_websocket_dead_connection_cleanup`, `test_websocket_connection_and_broadcast` (`sentinel-backend`) | PASS |
| 18 | Operational Memory persistence failure | `test_negative_operational_memory_failure_logs_audit_event` (`sentinel-backend`) | PASS |

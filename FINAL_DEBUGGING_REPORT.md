# Project Sentinel — Final Debugging Report

**Date**: 2026-12-06  
**Scope**: Confirmed defects reproduced, patched minimally, and verified with regression tests.

---

## Defect #1: High/Critical Risk Human-Approval Bypass in `RecoveryManager.create_action`

- **File**: [recovery_manager.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/sentinel-backend/app/services/recovery_manager.py)
- **Root Cause**: `create_action()` trusted caller-supplied `payload.requires_human_approval` directly when computing `authorization_status` and generating an immediate `approved_spec_hash`. A caller passing `risk_classification="high"` or `"critical"` with `requires_human_approval=False` could stage an immediately `"authorized"` critical recovery action without human sign-off.
- **Fix Applied**: Enforced mandatory approval gating for `high` and `critical` risk classifications:
  ```python
  effective_requires_approval = bool(
      payload.requires_human_approval or payload.risk_classification in {"high", "critical"}
  )
  ```
- **Regression Test**: `test_negative_critical_and_high_actions_enforce_human_approval` in [test_negative_scenarios.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/sentinel-backend/tests/test_negative_scenarios.py) confirms both `critical` (`restart_container`) and `high` (`rollback_canary_deployment`) actions return `requiresHumanApproval=True`, `authorizationStatus="pending_review"`, and HTTP `403` if execution is attempted unapproved.

---

## Defect #2: Stale Pre-Action Snapshots Accepted by `POST /api/v1/recovery/actions/{id}/verify`

- **File**: [recovery_manager.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/sentinel-backend/app/services/recovery_manager.py)
- **Root Cause**: When callers invoked `verify_with_post_snapshots(..., snapshots=[...])` directly with explicit snapshot dictionaries containing `observed_at` timestamps preceding `action.executed_at`, `RecoveryVerifier.verify` only checked `action_executed_at` when `snapshots` was empty (timeout detection), allowing stale pre-action healthy snapshots to contribute toward `RECOVERED`.
- **Fix Applied**: Added UTC-aware timestamp parsing helper `_parse_observed_at()` and filtered explicit snapshots with `observed_at <= action.executed_at`. When all supplied snapshots are rejected as stale, `verification_result` explicitly sets `canonicalStatus="INCONCLUSIVE"`, `healthChecksPassed=False`, and appends an audit/evidence note explaining stale snapshot rejection.
- **Regression Test**: `test_negative_stale_post_action_snapshots_rejected` verifies a healthy snapshot observed 5 minutes before `executedAt` is rejected as `INCONCLUSIVE`.

---

## Defect #3: Unhandled Exception (`HTTP 500`) on `GET /metrics` When Database Is Unavailable

- **File**: [main.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/sentinel-backend/app/main.py)
- **Root Cause**: `prometheus_metrics()` executed `with SessionLocal() as db:` without error handling, causing Prometheus scrapes to crash with HTTP 500 during SQLite outages even though `/api/v1/health` already degraded safely.
- **Fix Applied**: Wrapped DB metric queries in `try/except Exception` cleanly, defaulting counters to `0` and emitting `# TYPE sentinel_database_up gauge` (`sentinel_database_up 0` when DB fails, `1` when healthy).
- **Regression Test**: `test_negative_database_unavailable_degrades_gracefully` asserts HTTP `200` on both `/api/v1/health` (`status="degraded"`, `database="error"`) and `/metrics` (`sentinel_database_up 0`).

---

## Defect #4: Silent Exception Swallowing in Operational Memory Persistence

- **File**: [recovery_manager.py](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/sentinel-backend/app/services/recovery_manager.py)
- **Root Cause**: `_finalize_verified_outcome()` wrapped `IncidentMemory().record_outcome(...)` in `except Exception: pass`, hiding I/O, permission, or serialization errors with zero log or audit visibility.
- **Fix Applied**: Added module logger `sentinel_backend.recovery` (`logger.warning(...)`) and appended an explicit `MEMORY_PERSISTENCE_FAILED` audit entry onto `action.audit_trail` before committing the action state.
- **Regression Test**: `test_negative_operational_memory_failure_logs_audit_event` simulates an `OSError("Simulated read-only filesystem / disk full")` during `IncidentMemory.record_outcome` and asserts `"MEMORY_PERSISTENCE_FAILED"` is persisted in `auditTrail`.

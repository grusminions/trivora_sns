# Project Sentinel — Final Known Limitations & Operational Boundaries

**Date**: 2026-12-06

---

## 1. Intentional Safety & Execution Boundaries

1. **No Live Production Container / Host Execution**:
   - Production OS shell commands, Kubernetes rollouts, and direct Docker socket mutations remain intentionally disabled. Real execution behavior is confined to the registered simulation hook (`register_simulation_executor`) inside `simulation_lab`.
2. **Mandatory Human Approval Gate on High/Critical Actions**:
   - Even when automated workflows propose `high` or `critical` remediations with `requires_human_approval=False`, the backend overrides this to `pending_review` until an operator approves within the TTL window.
3. **Conservative Live LLM Action Selection**:
   - Across 3 live AdaptionLabs `gemma-4-31b-it` runs on `increased_latency`, the model consistently proposed read-only `collect_diagnostic_logs` first rather than directly flushing cache (`clear_application_cache`). Multi-turn automated remediation escalation after diagnostic collection is left to operator approval or policy tuning.

---

## 2. Environment, Storage & Tooling Limitations

1. **Git Version Control Not Initialized**:
   - `C:\Users\SAKTHIVEL\OneDrive\Documents\trivora_sns_v2` is not currently a Git repository. Pre-audit code snapshots are stored externally at `C:\Users\SAKTHIVEL\.gemini\antigravity\brain\43fee909-57be-4f71-84e2-36e00986f90c\scratch\audit_backup_pre_fix`.
2. **Duplicate Test Filenames Across Separate Packages**:
   - Both `symbolic_engine/tests/` and `Neural_engine2/tests/` define `test_integration.py` and `test_remediation.py`. Collecting both directories in a single `pytest` command causes an import file mismatch; each suite must be executed independently with its own `.venv`.
3. **Optional Ollama Local Daemon**:
   - The opt-in Ollama live test in `Neural_engine/tests/test_integration.py` skips unless `SENTINEL_RUN_LIVE_OLLAMA_TEST=1` is explicitly exported, and [validate_startup.ps1](file:///c:/Users/SAKTHIVEL/OneDrive/Documents/trivora_sns_v2/scripts/validate_startup.ps1) prints `[WARN]` if `http://localhost:11434` is not running (deterministic fallback stays active).
4. **SQLite Concurrency Ceiling**:
   - `sentinel-backend` defaults to single-file SQLite (`sqlite:///./sentinel.db`). Under high concurrent multi-worker API ingest rates, migrating `DATABASE_URL` to PostgreSQL is recommended.
5. **Frontend Bundle Chunk Size Warning**:
   - `vite build` succeeds cleanly (`dist/assets/index-BiBMZWt1.js` `985.53 kB`) and emits Rollup's standard chunk-size optimization hint (`> 500 kB`). Manual code-splitting (`manualChunks`) can be added later if bundle startup size becomes critical.

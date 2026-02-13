# Changelog

## v0.2.1 (2026-02-13)
- Documentation alignment:
  - Added backend `/web/models` one-click Astr config pull note to README.
  - Clarified that QQ export push and backend web pull can coexist as dual sync paths.

## v0.2.0 (2026-02-12)
- Added V1.1 backend bridge capabilities:
  - `/助手 模型导出JSON` now supports auto push to backend `POST /api/v1/models/import-astr`.
  - Added `backend_exec_job` tool for L3+ backend executor dispatch.
  - Diagnostics now include backend reachability and last model sync status.
- Added plugin config fields:
  - `backend_api_url`, `backend_api_token`, `backend_request_timeout_seconds`
  - `model_sync_auto_push`
  - `executor_backend_enabled`, `executor_wait_timeout_seconds`, `executor_poll_interval_seconds`
  - `executor_allow_global_workdir`
- Security and audit enhancements:
  - `backend_exec_job` is treated as high-risk action (confirmation required by policy).
  - Audit records now include `backend_job_id` and `executor` when backend executor is used.
- Version bump:
  - `metadata.yaml` -> `v0.2.0`

## v0.1.3 (2026-02-12)
- Split plugin from monorepo.
- Kept Astr plugin files at repository root (`main.py`, `_conf_schema.json`, `metadata.yaml`).
- Preserved QQ V1 gateway mode and security defaults.

## v0.1.4 (2026-02-12)
- Updated plugin README to reflect dual-repo split.
- Added explicit backend repository link for sidecar deployment templates.

## v0.1.5 (2026-02-12)
- Security hardening:
  - High-risk confirmation changed to strict action-bound one-time grants by default (`confirm_mode=strict_bound_once`).
  - Command ambiguity now rejected by default (`command_conflict_policy=reject`).
- Audit hardening:
  - Tool execution outcomes are normalized with `status/error_code/decision_reason`.
  - Added audit fields: `denied`, `decision_reason`, `error_code`.
- Stability hardening:
  - Memory guard now considers cgroup limits and reports source in diagnostics.
- Diagnostics:
  - Added `HTTP 403 -> auth_failed` mapping.

# Changelog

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

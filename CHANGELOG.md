# Changelog

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- OIDC end-to-end verification with a local mock IdP (`scripts/oidc-e2e.ps1`)
- HTTPS/TLS end-to-end check using the production nginx config (`scripts/https-e2e.ps1`)
- T17 load-test harness with cold/hot start and 1/2/4-space concurrency (`scripts/load_test.py`)
- SOC 2 control mapping and pentest scope (`docs/SECURITY_ASSESSMENT.md`)
- PostgreSQL HA/archive runbook (`docs/PG_HA_RUNBOOK.md`)

## 2026-11-20 — Hardening release

### Security (P1)
- CSRF header-only enforcement (no cookie fallback)
- API token scopes enforced across admin endpoints via `require_permission`
- Password strength policy for creation/reset/bootstrap
- `SESSION_SIGNING_KEY_PREVIOUS` rotation window for OIDC/MFA state cookies
- Lifespan-based graceful shutdown

### Correctness (P0)
- Shared start-quota checks used by both the API and the worker reconciler
- Redis-backed login rate limiter with local fallback
- DB `statement_timeout` / `idle_in_transaction_session_timeout`
- Automatic GC of orphan space networks; generation advanced only after successful rebuild
- Clean 409 instead of 500 on rapid stop→start

### Performance (P2)
- Route-level code splitting and manual chunks (entry bundle 1.33 MB → 13 KB)
- 30s `/api/me` cache with explicit invalidation on logout
- Audit/model-request retention policy and prune script
- Shared HTTP connection pool and concurrency cap in the model proxy

### Observability & CI (P3)
- Prometheus text metrics on API and LLM, alert rules, optional Grafana/Prometheus compose
- Audit CSV export endpoint and UI button
- Local CI gate and GitHub Actions workflow; secret scanner

### Docs
- Requirements / Design / Technical / Deployment / Operations / Tenant Resources / Verification
- P0–P5 status reports, threat model, runbooks

## 2026-11-18 — Initial implementation

- Multi-tenant control plane, isolated Docker runtimes, one-time entry tickets
- Real DeepSeek chat, file service, PTY terminal
- Local login, tenant/user/membership administration, RBAC
- Alembic migrations 0001–0007, backup/restore/PITR drills
- Upstream dsh version lock and upgrade gate

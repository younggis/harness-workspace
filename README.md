# Harness Workspace — Multi-Tenant AI Development Platform

[![CI](https://github.com/younggis/harness-workspace/actions/workflows/ci.yml/badge.svg)](https://github.com/younggis/harness-workspace/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776ab.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009485.svg)](https://fastapi.tiangolo.com/)
[![Vue 3](https://img.shields.io/badge/UI-Vue%203-4FC08D.svg)](https://vuejs.org/)
[![Docker](https://img.shields.io/badge/runtime-Docker-2496ED.svg)](https://www.docker.com/)
[![Stars](https://img.shields.io/github/stars/younggis/harness-workspace?style=social)](https://github.com/younggis/harness-workspace/stargazers)

**English** · [中文](README.zh-CN.md)

> A self-hosted, multi-tenant AI workspace platform. Give every user an isolated Linux container with an AI coding agent, file editor, and interactive terminal — managed through a browser with enterprise identity, RBAC, audit, and per-tenant resource quotas.

If you are looking for a **multi-tenant AI workspace**, **isolated Docker sandbox for AI agents**, **self-hosted AI coding platform**, or a **FastAPI + Vue 3 reference implementation with enterprise SSO**, this project is for you.

---

## Why Harness Workspace?

Most AI coding demos are single-user. This project is built for **teams and enterprises**:

- **True tenant isolation** — every workspace gets its own container, volumes, and internal Docker network. No default bridge, no host access, no cross-space reachability.
- **Enterprise identity out of the box** — local accounts (Argon2id), **OIDC Authorization Code + PKCE** with JWKS/nonce validation, **TOTP MFA**, **SCIM 2.0** provisioning, and scoped **API tokens** for service accounts.
- **Fine-grained authorization** — platform admin / tenant admin / member roles plus 11 granular permissions, with cross-tenant resources returning uniform 404.
- **Full workbench in the browser** — watch the agent's reasoning stream, edit files with ETag-safe writes, and use a real PTY terminal.
- **Production-shaped operations** — lease-based operation queue, reconciler, backup/restore/PITR drills, Prometheus metrics, alerts, Docker secrets, HTTPS/HSTS, and a CI gate.

## Features

| Area | What you get |
|---|---|
| Multi-tenancy | Global users, tenant memberships with roles, workspaces owned by tenant members, per-tenant quotas |
| Isolation | Per-space container + volumes + internal network, non-root, read-only rootfs, `cap_drop=ALL`, no docker socket |
| AI agent | Locked dsh runtime, real DeepSeek chat via an OpenAI-compatible proxy with budget reservation and streaming |
| Identity | Local login, OIDC SSO (PKCE/JWKS/nonce), TOTP MFA, SCIM 2.0, API tokens with scopes |
| Authorization | 11 fine-grained permissions, session listing/revocation, Redis cross-process revocation |
| Files & terminal | Path-traversal/symlink-safe file service, atomic writes, ETag conflict detection, PTY over WebSocket |
| Resource control | Tenant-configurable CPU / memory / PIDS per space and running totals, enforced by both API and worker |
| Observability | `/metrics`, alert rules, Grafana/Prometheus compose, audit CSV export, request IDs |
| Reliability | Idempotent operations, lease takeover, reconciliation, backup/restore/PITR, orphan-network GC |

## Architecture

```
Browser (portal / workspace host)
        │
        ▼
   nginx edge ──► FastAPI control plane ──► Redis (revocation, rate limit)
        │              │
        │              ├─► worker: DockerRuntimeDriver (queue + reconciler)
        │              └─► relay ──► llm proxy ──► DeepSeek
        │
        └──► per-space runtime container (adapter → dsh)
                     ├── file service (dir_fd, O_NOFOLLOW)
                     └── PTY terminal
PostgreSQL (dedicated schema: harness / harness_test)
```

See [`docs/DESIGN.md`](docs/DESIGN.md) for the full design and threat model.

## Quick Start

Prerequisites: **Windows 11 + Docker Desktop (Linux containers)**, a local PostgreSQL, Node/pnpm, and a DeepSeek API key.

```powershell
Copy-Item .env.example .env.local
.\scripts\init-local.ps1
# One-time: maintainer enters the PostgreSQL password interactively
psql -h 127.0.0.1 -p 5432 -U postgres -d postgis -W -f .\db\bootstrap.psql
.\scripts\doctor.ps1
.\scripts\build.ps1
.\scripts\migrate.ps1
.\scripts\admin-create.ps1
.\scripts\up.ps1
```

Open `http://portal.127.0.0.1.nip.io:8080`. The first admin is created interactively — there is no default password.

> The project only touches the dedicated `harness` / `harness_test` schemas. It never modifies your existing GIS tables, `public` schema, or other Docker projects. Secrets live only in `.env.local` (gitignored) or Docker secrets.

See [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) for production HTTPS/secrets deployment and [`docs/OPERATIONS.md`](docs/OPERATIONS.md) for day-2 operations.

## Testing & Verification

```powershell
.\scripts\test.ps1 -Suite offline       # 99 passed / 11 skipped, no credentials needed
.\scripts\test.ps1 -Suite integration   # real Docker + PostgreSQL: 104 passed / 6 skipped
.\scripts\ci.ps1                        # secret scan + tests + build + compose config
cd apps/portal; pnpm run test; cd ../..  # 9 frontend tests
```

Real acceptance results, extreme-condition tests, and P0–P5 hardening are recorded in [`docs/verification.md`](docs/verification.md). Highlights:

- Full browser E2E: login → tenant switch → workspace entry → real DeepSeek chat → files → terminal → RBAC → logout
- 26 offline abnormal-input tests + 19/19 in-container file-service probes
- T17 load test: 4 spaces, cold start **1.93s avg**, hot start **1.97s avg**, 4-space concurrency **4.58s**
- OIDC and HTTPS end-to-end checks with local mock IdP and production nginx config

## Documentation

| Doc | Purpose |
|---|---|
| [Requirements](docs/REQUIREMENTS.md) | Functional / non-functional requirements, T01–T17 acceptance mapping |
| [Design](docs/DESIGN.md) | Architecture, data model, sequences, isolation and security design |
| [Technical](docs/TECHNICAL.md) | Stack, API reference, configuration, data, proxy chain |
| [Tenant Resources](docs/TENANT_RESOURCES.md) | CPU / memory / PIDS quota design |
| [Deployment](docs/DEPLOYMENT.md) | Dev/prod deployment, secrets, TLS, networking, upgrade/rollback |
| [Operations](docs/OPERATIONS.md) | Runbooks, health checks, troubleshooting, incident response |
| [Verification](docs/verification.md) | Real execution records and hardening results |
| [Security Assessment](docs/SECURITY_ASSESSMENT.md) | SOC 2 mapping, pentest scope, internal evidence |
| [P5 Status](docs/P5_STATUS.md) | External-dependency items and what was verified locally |

## Roadmap / Known Limits

- GPU passthrough is not implemented (needs NVIDIA Container Toolkit and a security review).
- SAML/LDAP and a Kubernetes RuntimeDriver are not implemented (the driver interface is ready).
- Real enterprise IdP, public-CA certificates, third-party pentest / SOC 2 / DPA, and Windows PostgreSQL HA changes require external environment or authorization.

## Contributing

Contributions are welcome — bug reports, docs, tests, and features. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) and open an issue or PR. If you find this useful, a ⭐ on the repo helps others discover it.

## License

[MIT](LICENSE) © 2026 younggis

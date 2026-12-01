# Contributing to Harness Workspace

Thanks for your interest! This project is a production-shaped, multi-tenant AI workspace platform. Contributions of all sizes are welcome.

## Before you start

- Read [`README.md`](README.md) for the feature set and [`docs/DESIGN.md`](docs/DESIGN.md) for the architecture.
- Search existing issues before opening a new one.
- For security vulnerabilities, **do not open a public issue** — see [Security reporting](#security-reporting).

## Development setup

```powershell
Copy-Item .env.example .env.local
.\scripts\init-local.ps1
psql -h 127.0.0.1 -p 5432 -U postgres -d postgis -W -f .\db\bootstrap.psql
.\scripts\build.ps1
.\scripts\migrate.ps1
.\scripts\up.ps1
```

## Checks before a PR

Run the full local CI gate; it must pass:

```powershell
.\scripts\ci.ps1
```

It runs: secret scan → backend tests → frontend tests → frontend build → compose config validation.

Additional targeted suites:

```powershell
.\scripts\test.ps1 -Suite integration   # needs real Docker + PostgreSQL
.\scripts\oidc-e2e.ps1                  # local mock IdP OIDC flow
.\scripts\https-e2e.ps1                 # TLS/HSTS via production nginx config
```

## Conventions

- Backend: Python 3.11+, FastAPI, SQLAlchemy 2, type hints where practical. Keep secrets out of code — use `.env.local` / `<NAME>_FILE` secrets.
- Frontend: Vue 3 Composition API + TypeScript + Element Plus. Keep route-level code splitting.
- Never modify existing GIS tables, the `public` schema, or other Docker projects.
- Add a regression test for every bug fix. Update `docs/verification.md` when behavior changes.
- Commit messages: short imperative subject, e.g. `Fix CSRF fallback on write endpoints`.

## Pull request checklist

- [ ] `.\scripts\ci.ps1` passes
- [ ] New behavior has tests
- [ ] Docs updated if behavior/config changed
- [ ] No secrets, `.env.local`, or generated artifacts committed
- [ ] Description explains the "why" and any migration/rollback impact

## Security reporting

Please report vulnerabilities privately to the maintainer via GitHub Security Advisories or direct contact rather than a public issue. Include reproduction steps and impact. You should receive an acknowledgement within a few days.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

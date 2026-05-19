# FARMRIPO — Sistema de Controle de Produção Agrícola

## Project Context

Agricultural production control system (ERP-like) for a single Brazilian agro company.
See `.planning/PROJECT.md` for full context.

**Core Value:** Visibilidade clara do consumo e custo de insumos por unidade produtiva.

**Stack:** FastAPI 0.128 · SQLAlchemy 2.0 · PostgreSQL 16 · React 18 + Vite 6 · Ant Design 5 · Docker

## GSD Workflow

This project uses GSD (Get Shit Done) for structured execution.

### Before starting any work

1. Check current phase: `/gsd:progress`
2. Start a phase: `/gsd:discuss-phase N` → `/gsd:plan-phase N` → `/gsd:execute-phase N`

### Planning directory

```
.planning/
  PROJECT.md          ← project context and requirements
  REQUIREMENTS.md     ← 30 v1 requirements with REQ-IDs
  ROADMAP.md          ← 6-phase roadmap
  STATE.md            ← current execution state
  config.json         ← workflow settings (YOLO, parallel, balanced models)
  research/           ← domain research (stack, features, architecture, pitfalls)
```

### Roadmap summary

| Phase | Goal |
|-------|------|
| 1 | Infrastructure & Auth Foundation — stack + login + RBAC |
| 2 | Master Data — products, productive units, unit conversions |
| 3 | NF-e Import, Stock & Accounts Payable — legacy replacement threshold |
| 4 | Operations — maintenance, requisitions |
| 5 | Intelligence — reports, cost/ha, dashboard, export |
| 6 | Administration & Settings — alerts, user management, config |

## Critical Architecture Constraints

These are non-negotiable decisions from research — do not deviate:

1. **Decimal for all money/quantities** — `decimal.Decimal` in Python, `NUMERIC(15,4)` in PostgreSQL. Never `float`.
2. **Append-only stock ledger** — `stock_ledger` table is insert-only. Never UPDATE or DELETE movement rows.
3. **NF-e two-phase import** — stock entries commit first (Phase A), AP records deferred (Phase B). Single transaction coupling is a bug.
4. **Per-product unit conversion factors** — `unit_conversions` table with optional `product_id`. No global "1 saco = X kg" constants.
5. **Dynamic NF-e namespace** — parse namespace from root element dynamically; never hardcode namespace string.
6. **Named Docker volumes** — `postgres_data:` named volume, not anonymous. Alembic from day 1, never `create_all()`.

## Stack Decisions

### Backend
- FastAPI 0.128 + Uvicorn + Gunicorn
- SQLAlchemy 2.0 + Alembic (migrations from day 1)
- asyncpg (async driver) + psycopg2-binary (Alembic CLI only)
- PostgreSQL 16
- lxml 5 for NF-e XML parsing
- python-jose + passlib[bcrypt] for auth
- pydantic-settings for config

### Frontend
- React 18 + Vite 6 + TypeScript 5
- Ant Design 5.26 + @ant-design/pro-components 2
- TanStack Query v5 (server state)
- Zustand v5 (client UI state)
- React Hook Form v7 + Zod v3

### Infrastructure
- Docker + Docker Compose
- Nginx (static files + `/api` reverse proxy)

## RBAC

Two hardcoded roles — do NOT over-engineer:
```python
ROLE_PERMISSIONS = {
    "admin": {"*"},
    "tecnico_campo": {"stock:read", "requisicao:create", "manutencao:create", "relatorio:read"}
}
```

## File Naming Conventions

- Backend modules: `app/modules/<domain>/` (router.py, models.py, schemas.py, service.py)
- Frontend modules: `src/modules/<domain>/`
- API client functions: `src/api/<domain>.ts`

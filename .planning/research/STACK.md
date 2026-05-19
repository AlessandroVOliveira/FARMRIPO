# Stack Research — FARMRIPO

**Domain:** Agricultural production control system (Brazilian agro, ERP-like)
**Confidence:** HIGH (core stack verified via Context7 official docs)

---

## Recommended Stack

### Backend

| Library | Version | Purpose |
|---------|---------|---------|
| FastAPI | 0.128.x | REST API framework |
| Uvicorn + Gunicorn | 0.30.x / 23.x | ASGI server for Docker production |
| SQLAlchemy | 2.0.x | ORM with async support |
| Alembic | 1.13.x | Schema migrations |
| asyncpg | 0.29.x | Async PostgreSQL driver |
| psycopg2-binary | 2.9.x | Sync driver for Alembic |
| PostgreSQL | 16.x | Primary database |
| pydantic-settings | 2.x | BaseSettings reads .env / Docker env vars |
| python-jose[cryptography] | 3.3.x | JWT signing |
| passlib[bcrypt] | 1.7.x | Password hashing |
| lxml | 5.x | NF-e XML parsing (namespace-aware XPath) |
| nfelib | 2.x | NF-e 4.00 schema models (**VERIFY on PyPI before pinning**) |

### Frontend

| Library | Version | Purpose |
|---------|---------|---------|
| React + Vite | 18.x / 6.x | Pre-defined |
| TypeScript | 5.x | Required for maintainability (15+ entity types) |
| Ant Design | 5.26.x | Primary UI component library |
| @ant-design/pro-components | 2.x | ProTable, ProForm, ProLayout — CRUD acceleration |
| TanStack Query | v5.90.x | Server state (fetching, caching, optimistic updates) |
| Zustand | v5.0.x | Client UI state (selected productive unit, sidebar) |
| React Hook Form | v7.66.x | Form state management |
| Zod | v3.x | Schema validation via zodResolver |
| Axios | 1.7.x | HTTP client with JWT interceptors |

### Infrastructure

| Tool | Version | Purpose |
|------|---------|---------|
| Docker + Docker Compose | 27.x / v2.x | Pre-defined |
| Nginx | 1.27.x | Serves Vite build, proxies `/api` to Uvicorn |

---

## Key Decisions & Rationale

**FastAPI over Django/Flask**
Django fights the React+API split and adds unnecessary complexity. Flask is too minimal for ERP concerns (auth, file upload, RBAC, background tasks). FastAPI's `Depends()` injection, native async, and `BackgroundTasks` map directly to NF-e import and stock management flows.

**SQLAlchemy 2.0 + Alembic over SQLModel**
ERP-scale complexity (15+ tables, financial aggregations, unit conversions) needs the full ORM power and the ability to evolve schema and API shapes independently. SQLModel's merged-concern model becomes a liability at this scale.

**PostgreSQL over MySQL**
`NUMERIC` precision for financial values, `JSONB` for MAPA product data and unit conversion config, mature row-level locking for concurrent stock movements.

**Ant Design v5 over alternatives**
`ProTable`, `ProForm`, sortable/filterable `Table`, `Upload`, `InputNumber` with formatters. shadcn/ui requires assembling admin components from primitives at high cost; MUI's DataGrid is a paid tier.

**TanStack Query v5 + Zustand v5 (no Redux)**
Server state (inventory, suppliers, NF-e data) belongs in TanStack Query's cache. Client-only UI state (selected productive unit, sidebar) goes in Zustand.

**JWT Bearer tokens**
Stateless, Docker-compatible, maps cleanly to FastAPI's `OAuth2PasswordBearer + Depends(require_role(...))` RBAC pattern.

**lxml over stdlib ElementTree**
stdlib `ElementTree` cannot handle NF-e XML namespaces correctly.

---

## What NOT to Use

| Rejected | Reason |
|----------|--------|
| Django | Full-stack monolith; fights React+API split |
| Flask | Too minimal; manual assembly of auth, file upload, RBAC |
| SQLModel | Merges ORM + API schema — painful for complex ERP queries |
| Tortoise ORM | Smaller ecosystem; weaker for window functions/CTEs in financial reports |
| MySQL | Weaker NUMERIC precision; no JSONB; inferior row-level locking |
| Redux | Server state belongs in TanStack Query; client state is tiny |
| shadcn/ui | Primitives only; admin table/form assembly cost too high |
| MUI | DataGrid (essential) is paid tier; Material aesthetic inappropriate for agri-industrial |
| Formik | Stagnating; slower controlled inputs; no Zod integration |
| stdlib ElementTree | Cannot handle NF-e XML namespaces |
| Session-based auth | Requires server-side state; complicates Docker horizontal scaling |

---

## Architecture Patterns

**NF-e import flow:** `POST /nfe/import` receives `UploadFile`, parses XML with lxml, creates purchase records + accounts payable in one transaction. Use `BackgroundTasks` for large files (return `202 Accepted`). No Celery/Redis needed for 10–50 users.

**Stock movements:** Append-only `StockMovement` table — never UPDATE quantities directly. Current level = `SUM(movements)`. Essential for audit trail in MAPA regulatory context.

**Unit conversion:** `UnitConversions` table with factors (e.g., `saco_60kg → kg: 60`). All internal calculations in base unit (kg/L). Conversion applied in Pydantic response serializers.

**RBAC:** Two roles (`admin`, `field_technician`) — simple `role` column on `users` table, `Depends(require_role("admin"))` per protected route.

---

## Open Questions

1. **nfelib maintenance**: Check PyPI for last release date. If abandoned, use pure lxml with documented XPath for NF-e 4.00 schema.
2. **NF-e XML version**: Confirm whether suppliers use NF-e 4.00 only or if 3.10 legacy XMLs may appear.
3. **TypeScript adoption**: Not pre-defined in constraints — confirm team accepts TypeScript (strongly recommended).
4. **@ant-design/pro-components compatibility**: Verify pro-components 2.x is compatible with antd 5.26.x (they version separately).
5. **Deploy target**: Docker Compose assumes single-host. On-premise VM or cloud single-node both appropriate at 10–50 users.

---

*Research date: 2026-05-19*

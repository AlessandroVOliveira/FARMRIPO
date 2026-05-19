# Architecture Research — FARMRIPO

**Domain:** Agricultural production control system (Brazilian agro, ERP-like)
**Confidence:** HIGH (FastAPI patterns, Docker, RBAC), MEDIUM (NF-e pipeline, cost engine, forecasting)

---

## Recommended Architecture: Layered Modular Monolith

Not microservices. Single-tenant, 10–50 users, and domain modules are tightly coupled (cost aggregation depends on stock, stock depends on NF-e import, maintenance depends on productive units). A modular monolith with explicit boundaries is correct — simple Docker deploy, clear ownership per domain, extractable later if needed.

```
React + Vite (SPA)
  └── HTTPS/REST JSON
FastAPI (Python)
  ├── API Layer (Routers per module)
  ├── Services (Business Logic per module)
  ├── Domain Core (SQLAlchemy Models + Pydantic Schemas)
  └── SQLAlchemy ORM + Alembic
PostgreSQL
```

---

## Component Boundaries

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| Unidades Produtivas | Farm/plot master data: hectares, owner info | Maintenance, Cost Engine, Reports |
| Produtos / Insumos | Product catalog: MAPA registration, base unit, conversion factors | Stock, NF-e Import, Requisitions |
| Estoque (Ledger) | Append-only stock movement log + current position | Requisitions, NF-e, Cost Engine |
| Importador NF-e | XML parse → validate → deduplicate → create stock entries + AP records | Stock, Produtos, Contas a Pagar |
| Contas a Pagar | AP records from NF-e or manual, payment tracking | NF-e Import, Reports |
| Manutenções | Maintenance records + hectare-based auto-calc of input quantities | Productive Units, Stock, Cost Engine |
| Requisições | Stock movement requests | Stock, Productive Units |
| Cost Engine | Aggregate cost per productive unit across all sources | Manutenções, Requisições, Stock |
| Previsão de Estoque | Min/max/seasonal forecasting from historical movements | Stock (read-only) |
| RBAC / Auth | JWT auth + module-level permissions | All API routers via dependency injection |
| Conversão de Unidades | Per-product conversion factor registry | Stock, Manutenções, Requisições |
| Reports | Read-only aggregation of cost + consumption | Cost Engine, Stock, Manutenções |

---

## Data Flow

**Core dependency chain:**

```
NF-e import  →  StockLedger (entrada) + ContaPagar
Maintenance approved  →  StockLedger (saída, source_type=manutencao)
Requisição approved  →  StockLedger (saída, source_type=requisicao)
StockLedger (all)  →  CostAggregation per productive_unit
```

The `stock_ledger` is a central append-only fact table. Every source of stock change inserts a row with `(source_type, source_id)`. This enables full audit trail and makes cost calculation a simple aggregation query.

---

## Key Architecture Decisions

### NF-e XML Import Pipeline
1. Upload XML → parse with `lxml` (namespace-aware: `http://www.portalfiscal.inf.br/nfe`)
2. Extract: `chNFe` (44-char key), `emit`, `dest`, `det` items, `total`, `cobr/dup` (installments)
3. Validate: schema structure, duplicate check on `chave_acesso`
4. Product matching: by NCM code or description → create draft if no match
5. Atomic transaction: INSERT `nota_fiscal` + items + `stock_ledger` entries + `conta_a_pagar` records
6. Background task: recalculate affected stock position and cost aggregation

Store structured data in relational tables. Keep raw XML in `nfe_raw_xml` column for audit only.

### Unit Conversion Architecture
Store all stock quantities in the product's `base_unit` (kg or L) — never in display units. Conversion is display-layer only.

Table: `unit_conversions(product_id NULLABLE, from_unit, to_unit, factor)`
- `product_id IS NULL` → generic SI conversion
- `product_id IS NOT NULL` → product-specific (wheat saco=50kg, soy saco=60kg)

A global "1 saco = 60 kg" rule breaks when product specs differ.

### Cost Calculation Engine
Event-driven recalculation: when maintenance/requisition reaches `approved`, a `BackgroundTask` recalculates that unit's cost for the affected period, writes to `cost_aggregation` table. Reports always read from pre-aggregated table — never live JOINs across the entire ledger.

No Redis/Celery needed at 10–50 users. Upgrade path: swap BackgroundTasks for Celery later without changing the rest.

### Stock Forecasting Algorithm
```
Historical movements (last 12-24 months)
  → Group by product + month
  → avg_monthly_consumption, peak_month, low_month

Config per product:
  - min_stock_days (coverage for reorder point)
  - safety_stock_factor (seasonal peak multiplier)

Outputs (recalculated weekly or on-demand):
  - reorder_point = avg_daily × lead_time_days × safety_factor
  - recommended_max = avg_monthly × (1 + seasonal_peak_factor)
  - days_remaining = current_stock ÷ avg_daily_consumption
```

Start with moving average over 12 months + manual seasonal overrides. No ML models until historical data exists to validate them.

### RBAC
Data model: `User → user_roles → Role → role_permissions → Permission`
Permissions are `module:action` strings (`stock:read`, `nfe:import`, `maintenance:approve`).

Default roles:
- `admin` — all permissions
- `tecnico_campo` — stock:read, maintenance:write, requisitions:write, reports:read
- `financeiro` (optional) — nfe:import, accounts_payable:write, reports:read

Pattern: `Depends(require_permission("module:action"))` on every protected route.

---

## Project Structure

### Backend
```
app/
  core/           # Config, auth, exceptions, background tasks
  dependencies.py # Shared FastAPI Depends (auth, DB session)
  main.py         # App factory, router registration
  modules/
    produtos/     # router.py, models.py, schemas.py, service.py
    estoque/
    unidades/
    nfe/
    manutencoes/
    requisicoes/
    contas_pagar/
    relatorios/
    usuarios/
    configuracoes/
```

### Frontend
```
src/
  api/            # Axios client functions per module
  components/     # Shared UI components
  modules/
    produtos/
    estoque/
    unidades/
    nfe/
    manutencoes/
    ...
```

### Docker Compose
- **Dev**: bind-mount volumes for hot reload, `uvicorn --reload`, Vite dev server, all ports exposed
- **Prod**: built images, no bind mounts, `uvicorn --workers 2`, Nginx for SSL + static files + reverse proxy, DB port not exposed to host

---

## Suggested Build Order

| Layer | Components | Why This Order |
|-------|-----------|----------------|
| 0 — Infrastructure | Docker, DB, Alembic, FastAPI skeleton, Auth/RBAC, React skeleton | Nothing else works without this |
| 1 — Master Data | Products + unit conversions, Productive Units | Pre-requisite for all operations |
| 2 — Stock Foundation | Stock Ledger model, NF-e import, Accounts Payable | Core value delivery begins here |
| 3 — Operational | Maintenance module, Requisitions module | Depends on stock + productive units |
| 4 — Aggregation | Cost Engine, Reports | Depends on populated ledger |
| 5 — Intelligence | Stock Forecasting | Needs historical data to be meaningful |
| 6 — Administration | Settings, User Management UI | Can be done anytime; last for MVP |

---

## Anti-Patterns to Avoid

1. **Mutable stock ledger** — Never update/delete movement rows. Insert compensating entries for corrections.
2. **Storing display-unit quantities** — Always store in base_unit (kg/L). Conversion factor changes break data otherwise.
3. **Real-time cost JOIN on reports** — Pre-aggregate into `cost_aggregation` table.
4. **Re-parsing NF-e XML on read** — Parse once, store structured. Raw XML for audit only.
5. **Global unit conversion factors** — Per-product factors required (soy ≠ wheat sac weight).
6. **Inline auth checks in route handlers** — Always use `Depends(require_permission(...))`.

---

## Open Questions

- **NF-e namespace**: Verify `chNFe` field location in NFe 4.0 schema against SEFAZ official docs before implementation.
- **Cost model**: Confirm whether weighted-average cost (CMPM) or FIFO is regulatory preference for agricultural inputs in Brazil.
- **Approval workflow**: Confirm if requisitions/maintenance need simple two-state (pending→approved) or multi-step flow.

---

*Research date: 2026-05-19*

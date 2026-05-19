# Project Research Summary

**Project:** FARMRIPO — Sistema de Controle de Producao Agricola
**Domain:** Agricultural input management / production control ERP (Brazilian agro, single-tenant)
**Researched:** 2026-05-19
**Confidence:** MEDIUM-HIGH (stack HIGH, features MEDIUM, architecture HIGH, pitfalls HIGH)

---

## Executive Summary

FARMRIPO is a single-tenant, internal ERP system for a Brazilian agricultural company (10-50 users) that replaces a legacy system lacking XML import, stock intelligence, and cost reporting. The correct architecture is a layered modular monolith — not microservices. All domain modules (stock, NF-e, cost, maintenance) share the same PostgreSQL database and are tightly coupled by design; the complexity does not justify distributed systems at this scale. FastAPI + SQLAlchemy 2.0 + PostgreSQL + React/Vite with Ant Design Pro Components is the right stack, verified against official sources. The core data structure is an append-only stock ledger — every stock change inserts a row, never updates one. This is non-negotiable for audit trail, cost attribution, and regulatory compliance in the Brazilian MAPA context.

The highest-risk technical areas are the NF-e XML import pipeline and financial arithmetic. Brazilian NF-e XML comes in two structural variants (NFe root vs nfeProc envelope), uses dynamic namespace strings, and has free-text unit fields (uCom) that are inconsistent across suppliers. All monetary values and conversion factors must use decimal.Decimal with NUMERIC(15,4) PostgreSQL columns — any float at the data model layer will cause rounding drift that compounds through the unit conversion chain and produces incorrect cost-per-hectare reports. These decisions must be locked in during Phase 1 data model setup; retrofitting them requires a full data migration.

The MVP replacement threshold is clear: users will not switch from the legacy system until NF-e import with automatic stock entry and accounts payable generation works reliably, plus cost-per-hectare reporting. Everything else is incremental improvement. Seasonal stock forecasting must be explicitly deferred to v2 — it requires 12+ months of historical data to produce meaningful outputs, and building it on a greenfield system wastes delivery capacity and erodes user trust with empty charts.

---

## Key Findings

### Recommended Stack

FastAPI is the right backend choice: native async, Depends() injection for RBAC, BackgroundTasks for NF-e import without needing Redis/Celery at this user count. SQLAlchemy 2.0 (not SQLModel) is required — ERP-scale query complexity needs the full ORM power and the ability to evolve API schemas independently of database models. PostgreSQL 16 is mandatory over MySQL for NUMERIC precision, JSONB (MAPA product data, unit conversion config), and mature row-level locking for concurrent stock operations.

On the frontend, Ant Design v5 with @ant-design/pro-components provides the admin UI primitives needed for a 15+ entity ERP without assembling them from scratch. TanStack Query v5 manages server state; Zustand v5 manages client-only UI state. React Hook Form + Zod handles all form state — not Formik, not uncontrolled useState chains.

**Core technologies:**
- FastAPI 0.128.x — REST API, async, Depends() RBAC, BackgroundTasks for NF-e processing
- SQLAlchemy 2.0 + Alembic 1.13.x — full ORM with schema migrations from day 1
- PostgreSQL 16 — NUMERIC precision, JSONB, row-level locking for concurrent stock
- asyncpg 0.29.x — async PostgreSQL driver; psycopg2-binary for Alembic CLI only
- lxml 5.x — NF-e XML parsing with namespace-aware XPath (stdlib ElementTree cannot handle NF-e namespaces correctly)
- Ant Design 5.26.x + @ant-design/pro-components 2.x — ProTable, ProForm, ProLayout for CRUD acceleration
- TanStack Query v5 + Zustand v5 — server state cache + client UI state (no Redux)
- React Hook Form v7 + Zod v3 — form state and validation via zodResolver
- Docker + Nginx — single-host deploy; Nginx serves Vite build, proxies /api to Uvicorn

### Expected Features

**Must have (table stakes — required to replace the legacy system):**
- Cadastro de unidades produtivas (fazenda > talhao > gleba hierarchy, with hectares)
- Cadastro de insumos with type (defensivo/fertilizante/semente) and MAPA registration for defensivos
- Cadastro de fornecedores (CNPJ, razao social)
- Importacao de NF-e XML (SEFAZ 4.0 layout) with automatic stock entry creation
- Contas a pagar generated from NF-e import (linked to vencimento, fornecedor, installments)
- Controle de estoque: append-only ledger with entrada/saida/saldo
- Conversao de unidades with configurable per-product factors (kg, saco, L, mL)
- Registro de aplicacoes/manutencoes por talhao (insumo + quantidade + responsavel)
- Calculo de custo por hectare per productive unit
- Relatorios de consumo e custo with CSV/PDF export
- Controle de acesso admin / tecnico de campo (2 roles minimum)
- Historico de movimentacoes de estoque (full audit trail)

**Should have (differentiators — ship after replacement threshold is met):**
- Registro MAPA with toxicological/environmental class validation (soft gate, admin override)
- Dashboard operacional (estoque critico, gastos do mes, area em producao)
- Alerta de estoque minimo (configurable threshold per product, in-app alert)
- Calculo automatico de quantidade de insumo por area (dose x hectares auto-fill)
- Metricas de giro de estoque (turn rate per product per period)
- CSV/PDF export from any grid or report
- Log de auditoria (user + timestamp on every mutation)

**Defer to v2+:**
- Previsao de estoque com sazonalidade — needs 12+ months historical data; meaningless on empty system
- Comparativo safra atual vs safra anterior — requires safra tagging on all records from launch
- Rastreabilidade de lote completa (NF-e lot number through to field application)
- GIS / georeferenced talhao maps — hectares + text description sufficient for v1
- Receituario agronomico — separate regulated system; out of scope
- Integracao APIs de cotacao de insumos — explicitly deferred in PROJECT.md

### Architecture Approach

Layered modular monolith with one FastAPI backend, one PostgreSQL database, and one React SPA. Domain boundaries are enforced by folder structure (app/modules/produtos/, app/modules/estoque/, etc.), not service separation. The central data structure is an append-only stock_movements fact table — every stock change (NF-e entrada, maintenance saida, requisicao saida) inserts a row with (source_type, source_id, quantity_base_unit, unit_cost_at_time_of_entry). Current stock = SUM(movements). Cost aggregation writes pre-computed results to a cost_aggregation table via BackgroundTasks on record approval — reports never run live JOINs across the full ledger.

NF-e import uses a two-phase model: Phase A atomically commits the NF-e record and stock entries; Phase B generates AP records and can fail independently without rolling back stock. All stock quantities are stored in the product base unit (kg or L) only — conversion to display units happens in Pydantic serializers. RBAC uses two hardcoded roles (admin, tecnico_campo) with a flat permission map via Depends(require_permission(...)) on every protected route. No permission tables until a validated requirement for more granularity exists.

**Major components:**
1. Importador NF-e — lxml parse, deduplicate via chave_acesso unique constraint, two-phase commit (stock first, AP deferred)
2. Estoque Ledger — append-only stock_movements table; current position = aggregation; never UPDATE or DELETE rows
3. Cost Engine — BackgroundTask on approval; writes to cost_aggregation; reports always read pre-aggregated
4. Unidades Produtivas — master entity for all cost attribution and maintenance records
5. Manutencoes / Requisicoes — operational modules writing approved records to stock ledger
6. RBAC / Auth — JWT Bearer tokens; Depends(require_permission(...)) on all protected routes
7. Conversao de Unidades — per-product conversion table + unit_alias table for NF-e free-text unit matching

### Critical Pitfalls

1. **NF-e namespace version blindness** — Use dynamic namespace extraction (root.nsmap) and handle both NFe root and nfeProc envelope. A hardcoded namespace string returns empty results silently with HTTP 200. Include test fixtures for NF-e 3.10, 4.00, and the nfeProc wrapper.

2. **Float arithmetic in financial and agricultural calculations** — Use decimal.Decimal for ALL monetary values and conversion factors. Store as NUMERIC(15,4) in PostgreSQL. Rounding errors compound through saco to kg to dose/ha x hectares to total_cost chains and produce incorrect cost-per-hectare reports. Decide at the data model phase — retrofitting requires full data migration.

3. **Mutable stock ledger / retroactive NF-e correction** — Never UPDATE or DELETE stock movement rows. Corrections require compensating entries. NF-e corrections require a nota_status enum (ATIVA, CANCELADA, CORRIGIDA) and compensating stock adjustments at old and new prices. unit_cost_at_time_of_entry must be stored on each movement row — never recalculated from current price.

4. **Concurrent requisition race condition** — Two simultaneous requisitions can both read sufficient stock and both commit, sending stock negative. Use SELECT FOR UPDATE on stock position during requisition approval. Add CHECK (quantity >= 0) database constraint as backstop. PostgreSQL default READ COMMITTED does not protect against this pattern.

5. **Free-text NF-e unit field (uCom)** — The same 60 kg sack appears as SC, SACO, BAG, SC 60KG from different suppliers. Auto-creating stock with conversion factor 1 for an unknown unit silently enters 1 kg instead of 60 kg. Require a unit_alias table and flag unknown units as PENDENTE_CONVERSAO requiring human confirmation before the stock entry commits.

---

## Implications for Roadmap

Based on the dependency graph from FEATURES.md and the build-order analysis from ARCHITECTURE.md, 6 phases are recommended.

### Phase 1: Infrastructure and Auth Foundation
**Rationale:** Nothing else runs without the database schema, migrations, auth, and Docker environment. Decimal vs float, named volumes, and async session strategy are irreversible decisions that must be made here before a single business table is created.
**Delivers:** Running Docker Compose stack (dev + prod configs), PostgreSQL with Alembic migrations, FastAPI skeleton with JWT auth and flat-map RBAC, React skeleton with Axios JWT interceptors and Zustand, Nginx reverse proxy.
**Addresses:** User management, access control (table stakes)
**Avoids:** Float arithmetic (lock NUMERIC(15,4) in first migration), Docker anonymous volume loss, sync DB calls in async handlers, RBAC over-engineering (two-role flat map only)

### Phase 2: Master Data (Products, Units, Productive Units, Suppliers)
**Rationale:** Every operational module depends on these entities. NF-e import requires produtos and fornecedores as match targets. Unit conversion must be configured before any quantity is stored.
**Delivers:** Full CRUD for produtos (MAPA registration, base unit, conversion factors), unidades produtivas (hectares, hierarchy), fornecedores (CNPJ), unit_alias table pre-populated with common Brazilian agro units (SC, SACO, BAG, KG, L, ML).
**Addresses:** Cadastros (table stakes: unidades produtivas, insumos, fornecedores)
**Avoids:** Global unit conversion factors (per-product factors from the start), MAPA as a hard gate (soft validation with admin override)

### Phase 3: Stock Foundation and NF-e Import
**Rationale:** This is the primary replacement-threshold value delivery. NF-e import + automatic stock entries + accounts payable is the feature that convinces users to switch from the legacy system. The two-phase import model and immutable ledger must be implemented correctly from the start — retrofitting these patterns after data exists is prohibitively expensive.
**Delivers:** Append-only stock_movements ledger, NF-e XML upload and parse pipeline (lxml, namespace-aware, both root variants handled), automatic product/supplier matching or draft creation, two-phase commit (stock first, AP deferred), accounts payable records with installment tracking, nota_status enum for corrections.
**Addresses:** NF-e import, stock control, contas a pagar (table stakes)
**Avoids:** All 5 NF-e parsing pitfalls (namespace blindness, nfeProc envelope, encoding, tight AP coupling, duplicate import); float arithmetic; free-text unit ambiguity; retroactive ledger mutation

### Phase 4: Operational Modules (Maintenance and Requisitions)
**Rationale:** With stock populated from NF-e imports, maintenance and requisition modules can write saida movements to the ledger. These are the primary daily workflows for field technicians.
**Delivers:** Manutencoes module (application per talhao with auto-calculated input quantity from dose x hectares), Requisicoes module (stock withdrawal requests with pending to approved workflow), both modules writing approved records to stock_movements, concurrent access protection (SELECT FOR UPDATE + CHECK constraint).
**Addresses:** Manutencoes, requisicoes, dose-per-hectare calculation (table stakes + differentiators)
**Avoids:** Concurrent requisition race condition (SELECT FOR UPDATE), application rate unit ambiguity (separate rate_value + rate_unit fields on product)

### Phase 5: Cost Engine and Reports
**Rationale:** Once the ledger is populated from NF-e, maintenance, and requisitions, cost aggregation becomes computable. Cost-per-hectare and consumption reports are the primary management value and the key reason to adopt the system.
**Delivers:** Cost aggregation BackgroundTask (triggered on maintenance/requisition approval), pre-computed cost_aggregation table, custo por hectare per productive unit per period, relatorio de consumo por insumo por periodo, CSV and PDF export from all grids and reports, operational dashboard (estoque critico, gastos do mes, area em producao).
**Addresses:** Custo por hectare, relatorios, dashboard (table stakes + differentiators)
**Avoids:** Real-time cost JOINs across full ledger (pre-aggregated table only), float rounding in cost chain

### Phase 6: Intelligence and Administration
**Rationale:** Stock alert thresholds and turn-rate metrics require at least 30 days of operational data to be non-trivial. User management UI and configuracoes are administrative scaffolding that can ship last without blocking any other phase.
**Delivers:** Estoque minimo/maximo configurable thresholds per product, alerta de estoque minimo (in-app), metricas de giro de estoque (30/60/90-day rolling window), user management UI (admin only), configuracoes gerais (tax percentages, margins), full audit log viewer.
**Addresses:** Alerta estoque, giro, user management, configuracoes (differentiators)
**Avoids:** Seasonal forecasting on empty data (deferred to v2 after first full safra cycle, typically 12 months post-launch)

### Phase Ordering Rationale

- Foundation before business logic (Phase 1 to 2): Decimal types, named Docker volumes, and async session strategy are irreversible. Setting them wrong in Phase 1 costs a full data migration.
- Master data before transactions (Phase 2 to 3): NF-e import requires produtos and fornecedores as match targets. No product catalog means no stock entries.
- Inputs before outputs (Phase 3 to 4 to 5): Stock ledger must be populated before maintenance/requisitions can write to it; both must be writing before cost aggregation has data to aggregate.
- Operational before intelligence (Phase 5 to 6): Stock alerts and turn metrics require at least 30 days of data to produce non-trivial results.
- NF-e import is Phase 3 not Phase 2: Despite being the highest-value feature, it depends on Phase 2 master data. Attempting both simultaneously increases risk on the most complex module in the system.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 3 (NF-e Import):** NF-e XML edge cases (namespace variants, nfeProc envelope, encoding detection, cobr installment parsing, det item iteration) have multiple documented failure modes. Validate against real supplier XML samples before planning sprint tasks. Confirm NF-e 3.10 vs 4.00 supplier mix with client before planning this phase.

Phases with standard patterns (skip research phase):
- **Phase 1:** FastAPI JWT auth, Docker Compose, Alembic migrations — extensively documented, established patterns
- **Phase 2:** CRUD with SQLAlchemy 2.0 and Ant Design ProForm — standard ERP patterns
- **Phase 4:** Approval workflow state machine, ledger write with row locking — well-defined patterns
- **Phase 5:** BackgroundTask aggregation, CSV/PDF export — well-documented patterns in the Python ecosystem
- **Phase 6:** Rolling average metrics, min/max threshold alerts — straightforward SQL aggregations

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Verified against Context7 official docs for FastAPI, SQLAlchemy 2.0, Alembic, TanStack Query v5, Zustand v5. Version numbers confirmed current as of research date. |
| Features | MEDIUM | Table stakes list based on training knowledge of SIAGRI, Agri/Agroadvance, Brazilian NF-e requirements (cutoff August 2025). WebSearch unavailable during research — validate against current SIAGRI/Agri feature pages before roadmap finalization. |
| Architecture | HIGH | Modular monolith, append-only ledger, two-phase NF-e import, BackgroundTasks aggregation — all well-established patterns for this domain and scale. NF-e pipeline details are MEDIUM confidence pending real XML sample validation. |
| Pitfalls | HIGH | NF-e namespace issues, float arithmetic, concurrent stock, and immutable ledger requirements confirmed from Brazilian fiscal domain, Python decimal documentation, and PostgreSQL locking documentation. |

**Overall confidence:** MEDIUM-HIGH

### Gaps to Address

- **CMPM vs FIFO cost model:** Unresolved open question from ARCHITECTURE.md. Brazilian agricultural inputs may have a regulatory or accounting preference. Confirm with client before Phase 5 planning — it affects the cost_aggregation schema and cannot be changed retroactively without data migration.
- **NF-e 3.10 vs 4.00 supplier mix:** If legacy suppliers send 3.10 XMLs, the import pipeline needs backward compatibility from the start. Confirm with client actual supplier list before Phase 3 planning.
- **nfelib library viability:** STACK.md flags potential abandonment. Check last PyPI release before committing. Pure lxml with documented XPath is the fully sufficient fallback.
- **TypeScript adoption:** STACK.md flags this as unconfirmed with the team. Strongly recommended for maintainability across 15+ entity types, but needs explicit team sign-off before Phase 1 frontend scaffold.
- **Approval workflow complexity:** Confirm with client whether requisitions/maintenance need simple two-state (pending to approved) or multi-step approval before Phase 4 planning.
- **Competitive feature validation:** FEATURES.md competitive positioning is based on training data only. Verify current SIAGRI/Agri feature sets before using competitive claims in any planning or sales materials.

---

## Sources

### Primary (HIGH confidence)
- D:/FARMRIPO/.planning/PROJECT.md — requirements, constraints, out-of-scope decisions
- Context7: FastAPI 0.128.x official docs — Depends(), BackgroundTasks, OAuth2PasswordBearer
- Context7: SQLAlchemy 2.0 official docs — async session, with_for_update(), Alembic migration patterns
- Context7: TanStack Query v5 official docs — useQuery, useMutation, cache invalidation
- Context7: Zustand v5 official docs — store patterns
- Python decimal module docs — ROUND_HALF_UP, context precision
- PostgreSQL 16 docs — NUMERIC type, JSONB, row-level locking

### Secondary (MEDIUM confidence)
- Training knowledge: SIAGRI feature set as of ~2024 — table stakes and differentiators baseline
- Training knowledge: Agri/Agroadvance feature set as of ~2024 — UX positioning reference
- Training knowledge: Brazilian NF-e schema v4.0 and SEFAZ layout — chNFe, emit, det, cobr/dup field locations
- Training knowledge: MAPA registration requirements for defensivos agricolas

### Tertiary (LOW confidence)
- Competitive positioning of Strider, Agrotools in 2026 — needs manual verification; both companies pivoted since training cutoff
- nfelib 2.x PyPI maintenance status — needs manual verification before pinning as dependency

---

*Research completed: 2026-05-19*
*Ready for roadmap: yes*

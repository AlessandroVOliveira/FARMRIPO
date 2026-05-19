# Domain Pitfalls — FARMRIPO

**Domain:** Agricultural production control system — NF-e import, inventory management, cost calculation (Brazil)
**Researched:** 2026-05-19
**Confidence:** HIGH (NF-e/Brazilian fiscal, Python decimal, SQLAlchemy locking, Docker); MEDIUM (MAPA data, React form patterns)

---

## Critical Pitfalls

### Pitfall 1: NF-e Namespace Version Blindness

**What goes wrong:** Code with a hardcoded namespace string silently returns empty results when a supplier's ERP generates a different NF-e version. No exception — just no data imported, with HTTP 200 returned.

**Prevention:**
```python
root = etree.fromstring(xml_bytes)
ns = {'nfe': root.nsmap.get(None) or root.nsmap.get('nfe')}
# Or use Clark wildcard: root.findall('.//{*}prod')
```
Assert at import entry that the root namespace contains `portalfiscal.inf.br/nfe`. Include at minimum 3 real-world XML fixtures: version 3.10, version 4.00, and one `<nfeProc>` envelope.

**Warning signs:** Hardcoded namespace string as module-level constant. Test suite has only one sample XML file.

**Phase:** NF-e import phase. Fix before any other parsing logic.

---

### Pitfall 2: `<nfeProc>` Wrapper vs Raw `<NFe>` Root

**What goes wrong:** NF-e files come in two forms: (a) raw `<NFe>` root, (b) SEFAZ envelope `<nfeProc>` wrapping `<NFe>` + `<protNFe>`. Most real-world files are form (b). Code expecting `<NFe>` as root fails silently.

**Prevention:**
```python
root = etree.fromstring(xml_bytes)
if root.tag.endswith('nfeProc'):
    nfe_root = root.find('{*}NFe')
elif root.tag.endswith('NFe'):
    nfe_root = root
else:
    raise ValueError(f"Unexpected root element: {root.tag}")
```

**Warning signs:** Works with one supplier, breaks with another. Root tag never checked.

**Phase:** NF-e import phase. Fix before any other parsing logic.

---

### Pitfall 3: Float Arithmetic in Financial and Agricultural Calculations

**What goes wrong:** Using Python `float` for monetary values or unit conversion factors causes IEEE 754 rounding errors that compound in conversion chains: `saco → kg → dose_per_ha × hectares → total_cost`. Stock balances drift; NF-e reconciliation fails by R$ 0.01.

**Prevention:**
- Use `decimal.Decimal` for ALL monetary values and conversion factors.
- Store as `NUMERIC(15, 4)` in PostgreSQL — never `FLOAT` or `REAL`.
- Set at app startup: `getcontext().prec = 28`
- Parse NF-e values with `Decimal(element.text)`, never `float(element.text)`.
- Final monetary values round to 2 decimal places with `ROUND_HALF_UP`; intermediate keeps 6.

**Warning signs:** Any `float` type on price, quantity, or conversion factor DB columns. Tests use `assertAlmostEqual` for financial comparisons.

**Phase:** Data model phase — before any transaction is recorded. Retrofitting Decimal after float data exists requires a full migration.

---

### Pitfall 4: Concurrent Requisitions — Negative Stock Race Condition

**What goes wrong:** Two field technicians submit requisitions simultaneously for the same product. Both read sufficient stock, both commit — stock goes negative. PostgreSQL default `READ COMMITTED` isolation does not protect against this.

**Prevention:**
```python
stock = session.query(Stock).filter_by(product_id=pid).with_for_update().first()
if stock.quantity < requested:
    raise InsufficientStockError(...)
stock.quantity -= requested
session.commit()
```
Also add database constraint: `CHECK (quantity >= 0)` — turns race into rollback rather than silent corruption.

**Warning signs:** Stock update logic does `SELECT` then separate `UPDATE` without locking. No `CHECK (quantity >= 0)` constraint. Tests only exercise single-user scenarios.

**Phase:** Stock requisition phase. `CHECK` constraint at schema creation; `FOR UPDATE` when building requisition endpoint.

---

### Pitfall 5: Retroactive NF-e Correction Without Audit Trail

**What goes wrong:** A NF-e imported at R$ 10.00/kg is later corrected to R$ 11.50/kg. Developer updates in place. Historical requisition costs now mix old and corrected prices. Reports inconsistent, audit impossible.

**Prevention:**
- NF-e as immutable ledger: never update an imported NF-e in place.
  1. Mark original as `CANCELADA` or `CORRIGIDA`.
  2. Create correction entry with revised values.
  3. Generate compensating stock adjustment (negative entry at old price + positive at new price).
- Store `unit_cost_at_time_of_entry` on every stock movement row — never recalculate historically.
- Add `nota_status` enum: `ATIVA | CANCELADA | CORRIGIDA`.
- Add `chave_de_acesso` unique constraint to prevent duplicate imports.

**Warning signs:** No `nota_status` field. Requisition records reference product's current price. An "edit NF-e" endpoint that does in-place UPDATE.

**Phase:** NF-e import and accounts payable phases — must be designed before any cost calculation logic.

---

### Pitfall 6: NF-e Unit `<uCom>` Free-Text — Conversion Chain Break

**What goes wrong:** NF-e `<uCom>` (commercial unit) is free-text. Same 60 kg sack may appear as `SC`, `SACO`, `BAG`, `SC 60KG`, or `KG` from different suppliers. Code that maps this directly to a conversion factor either fails or silently treats unknowns as 1:1, entering 1 unit instead of 60 kg.

**Prevention:**
- Flag product as `PENDENTE_CONVERSAO` when `uCom` doesn't map to a known unit. Require human confirmation before committing the stock entry.
- Create `unit_alias` table: `(alias: "SC 60KG", maps_to_unit: "KG", factor: 60)`. Pre-populate with common variants. Allow admins to add aliases.
- Never auto-create a product with conversion factor 1 when the unit is unknown.

**Warning signs:** Import pipeline creates products and stock entries in one step without confirmation for unknown units. No `unit_alias` table.

**Phase:** Product registration and NF-e import phases — must exist before NF-e import goes live.

---

### Pitfall 7: Tight AP Coupling in NF-e Import Transaction

**What goes wrong:** Wrapping NF-e import + stock update + AP creation in a single transaction means an AP validation error rolls back the entire import — including the stock entry. Users must re-upload the note.

**Prevention:** Two-phase import model:
1. **Phase A (atomic):** Parse XML → create NF-e record → create stock entries. Commit independently.
2. **Phase B (deferred):** Generate AP records from the committed NF-e. Can fail without rolling back stock.

Mark NF-e with `ap_status: PENDENTE | GERADO | ERRO`. AP failure leaves NF-e imported but flagged for retry.

**Warning signs:** Single try/except wrapping XML parsing + stock insert + AP insert. No `chave_de_acesso` unique constraint.

**Phase:** NF-e import and AP phases — design the two-phase model before implementing either.

---

## Moderate Pitfalls

### Pitfall 8: MAPA Registration Data Quality

**What goes wrong:** MAPA does not offer a structured REST API (as of 2025). Data requires Excel/CSV download or scraping, with inconsistencies and outdated registrations.

**Prevention:**
- Treat MAPA data as advisory, not a hard gate. Allow admin override with "confirm anyway."
- Store `mapa_registro` as text with optional `mapa_validated_at` timestamp.
- Do not build automatic MAPA scraping in Phase 1.

**Phase:** Product registration phase.

---

### Pitfall 9: RBAC Over-Engineering

**What goes wrong:** Generalized permission engine (resources × actions × roles × scopes) takes 3x longer than needed for two stated roles.

**Prevention:**
```python
ROLE_PERMISSIONS = {
    "admin": {"*"},
    "tecnico": {"stock:read", "requisicao:create", "manutencao:create", "relatorio:read"}
}
```
Simple `role` enum column on `users`. Add per-user overrides only when explicitly requested.

**Warning signs:** `permissions`, `role_permissions`, `user_permissions`, and `resource_scopes` tables before any business logic is implemented.

**Phase:** Authentication phase — role enum first, extract to permissions table only when validated requirement exists.

---

### Pitfall 10: React Form State for Complex Admin Screens

**What goes wrong:** NF-e import review and maintenance registration screens have complex derived state. Using `useState` per field leads to prop drilling and stale closure bugs.

**Prevention:**
- `react-hook-form` for all admin forms: uncontrolled inputs, Zod validation, `useFieldArray` for NF-e line items.
- Use `watch()` for derived/computed fields — not `useEffect` + `useState` chains.
- Treat NF-e import review as a wizard with scoped form steps.

**Phase:** Frontend — establish as standard pattern in Phase 1 boilerplate.

---

### Pitfall 11: Docker Persistence and Migration Mismanagement

**What goes wrong:** Anonymous volumes are wiped on `docker-compose down -v`. `create_all()` used instead of Alembic causes schema drift between environments.

**Prevention:**
```yaml
volumes:
  postgres_data:
services:
  db:
    volumes:
      - postgres_data:/var/lib/postgresql/data
```
Never `Base.metadata.create_all()` in production. API runs `alembic upgrade head` at startup. Secrets via env vars, not hardcoded in compose.

**Phase:** Infrastructure phase (Phase 1) — must be correct before any data is persisted.

---

### Pitfall 12: Seasonal Forecasting Without Historical Baseline

**What goes wrong:** Statistical forecasting on a greenfield system with no data produces nonsense or divide-by-zero. Weeks spent on a feature with no value for 6–12 months.

**Prevention:**
- Ship manual `estoque_minimo` / `estoque_maximo` thresholds first — immediately useful for low-stock alerts.
- `giro de estoque` calculable from actual movements once data exists (30/60/90-day rolling window).
- Defer season-based statistical forecasting until at least one full agricultural cycle (12 months) of data.

**Phase:** Manual thresholds in Phase 1; statistical forecasting deferred to v2.

---

## Minor Pitfalls

### Pitfall 13: NF-e XML Encoding Issues

```python
import re
match = re.search(rb'encoding=["\']([^"\']+)["\']', raw_bytes[:200])
encoding = match.group(1).decode('ascii') if match else 'utf-8'
xml_text = raw_bytes.decode(encoding)
root = etree.fromstring(xml_text.encode('utf-8'))
```

**Phase:** NF-e import — add multi-encoding test fixtures.

---

### Pitfall 14: Application Rate Unit Ambiguity (g/ha vs mL/ha vs kg/ha)

Store `application_rate_value` (Decimal) and `application_rate_unit` (enum: `g_per_ha | mL_per_ha | L_per_ha | kg_per_ha`) as separate fields. Maintenance calculation must convert from application unit to stock unit via the unit conversion table.

**Phase:** Product registration and maintenance calculation phases.

---

### Pitfall 15: Sync DB Calls Inside Async FastAPI Handlers

Synchronous SQLAlchemy `Session` calls inside `async def` handlers block the event loop. Choose one strategy at project start: (a) `AsyncSession` + `asyncpg` throughout, or (b) `run_in_threadpool` wrappers for sync sessions. Do not mix.

**Phase:** Backend setup (Phase 1).

---

## Phase-Specific Warning Summary

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| Data model | Float for monetary columns | `NUMERIC(15,4)` + `Decimal` from Day 1 |
| Data model | No `CHECK (quantity >= 0)` | DB constraint at creation |
| Data model | Anonymous Docker volumes | Named volumes in compose from Day 1 |
| Backend setup | Sync DB calls in async handlers | Choose async or sync session strategy upfront |
| Migrations | `create_all()` in production | Alembic from Day 1, `upgrade head` at startup |
| NF-e import | Namespace version blindness | Dynamic namespace extraction + multi-version fixtures |
| NF-e import | `<nfeProc>` vs `<NFe>` root | Root tag check before any parsing |
| NF-e import | Encoding detection | Decode from XML declaration, normalize to UTF-8 |
| NF-e import | Tight AP coupling | Two-phase import: stock commit first, AP deferred |
| NF-e import | Duplicate import | Unique constraint on `chave_de_acesso` |
| Product registration | Free-text unit from NF-e | `unit_alias` table + pending-confirmation flow |
| Product registration | MAPA as hard gate | Soft validation with admin override |
| Product registration | Application rate units | Separate `rate_value` + `rate_unit` fields |
| Stock / requisitions | Concurrent depletion | `SELECT FOR UPDATE` + `CHECK(qty>=0)` |
| Cost calculation | Float rounding in conversion chain | `Decimal` throughout |
| NF-e correction | Retroactive price revision | Immutable ledger + compensating entries + `nota_status` |
| RBAC | Over-engineered permissions | Two hardcoded roles, flat permission map |
| Frontend forms | Stale closure / prop drilling | react-hook-form + React Query as standard |
| Stock forecasting | No historical baseline | Manual thresholds first; defer statistical forecasting |

---

*Research date: 2026-05-19*

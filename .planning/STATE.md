# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-05-19)

**Core value:** Visibilidade clara do consumo e custo de insumos por unidade produtiva, permitindo decisões informadas sobre a operação agrícola.
**Current focus:** Phase 1 — Infrastructure & Auth Foundation

## Current Position

Phase: 1 of 6 (Infrastructure & Auth Foundation)
Plan: 0 of ? in current phase
Status: Ready to plan
Last activity: 2026-05-19 — Roadmap created (6 phases, 30 requirements mapped)

Progress: [░░░░░░░░░░] 0%

## Performance Metrics

**Velocity:**
- Total plans completed: 0
- Average duration: —
- Total execution time: 0 hours

**By Phase:**

| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| - | - | - | - |

**Recent Trend:**
- Last 5 plans: —
- Trend: —

*Updated after each plan completion*

## Accumulated Context

### Decisions

Decisions are logged in PROJECT.md Key Decisions table.
Recent decisions affecting current work:

- Roadmap: AUTH-03/AUTH-04 user management UI deferred to Phase 6 (admin seeds users at launch; UI not needed day 1)
- Roadmap: ESTQ-04/ESTQ-05 (min/max thresholds + alerts) deferred to Phase 6 (require operational data to be meaningful)
- Architecture: Use NUMERIC(15,4) for all monetary values and conversion factors — lock in Phase 1 first migration
- Architecture: Append-only stock_ledger — never UPDATE or DELETE movement rows
- Architecture: Two hardcoded roles (admin, tecnico_campo) — no permission tables in v1
- Architecture: NF-e import is two-phase (stock commit first, AP records independently)

### Pending Todos

None yet.

### Blockers/Concerns

- Phase 3: Confirm NF-e 3.10 vs 4.00 supplier mix with client before planning (affects parser backward compatibility)
- Phase 3: Validate against real supplier XML samples before planning sprint tasks
- Phase 5: Confirm CMVM vs FIFO cost model with client before planning (affects cost_aggregation schema — cannot change retroactively)
- General: Confirm TypeScript adoption with team before Phase 1 frontend scaffold

## Deferred Items

| Category | Item | Status | Deferred At |
|----------|------|--------|-------------|
| v2 | PREV-01: Previsão sazonal de estoque | Deferred — needs 12+ months data | Roadmap |
| v2 | PREV-02: Giro de estoque (turn rate) | Deferred | Roadmap |
| v2 | PRECO-01: Integração APIs cotação insumos | Deferred — integration path unclear | Roadmap |

## Session Continuity

Last session: 2026-05-19
Stopped at: Roadmap and STATE.md created. REQUIREMENTS.md traceability updated. Ready to plan Phase 1.
Resume file: None

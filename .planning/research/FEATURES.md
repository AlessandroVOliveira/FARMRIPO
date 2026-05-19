# Feature Landscape — Agricultural Production Control (Brazil)

**Domain:** Agricultural input management / production control ERP, Brazilian agro sector
**Researched:** 2026-05-19
**Confidence note:** WebSearch and WebFetch were unavailable during this research session. Findings are based on training knowledge (cutoff August 2025) covering SIAGRI, Strider, Agrotools, Agri, and the broader Brazilian agro-tech market. All claims are MEDIUM confidence unless noted. Validate critical competitive assumptions before Phase 1.

---

## Reference Systems Surveyed

| System | Segment | Key Strength |
|--------|---------|--------------|
| SIAGRI | Mid/Large farms, full ERP | Most complete Brazilian agro ERP; deep NF-e integration, stock, financeiro |
| Strider | Precision agriculture, large | Prescription maps, spray management, field monitoring |
| Agrotools | Market intelligence, rural credit | Geo-intelligence, risk scoring, credit analysis — less operational |
| Agri (Agroadvance) | Small/mid farms | Simpler UX, custo por hectare, defensivos, talhões |
| Conta Azul Agro | Micro/small rural producers | Financial + NF-e, not field operations |
| AgroReceita | Compliance-focused | Agronomic prescription issuance (receituário agronômico) |

FARMRIPO competes most directly with **SIAGRI** (operationally) and **Agri/Agroadvance** (target segment: mid-size, field + stock focus). Strider and Agrotools serve different value propositions.

---

## Table Stakes

Features users expect from any agricultural input control system. Missing = product feels incomplete or users keep the legacy system.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Cadastro de unidades produtivas (talhões/glebas) com hectares | Core entity — every Brazilian agro system starts here | Low | Must support hierarchy: fazenda > talhão > gleba |
| Cadastro de insumos com tipo (defensivo, fertilizante, semente) | Without product catalog there is no stock | Low | Product type drives different validation rules |
| Registro MAPA para defensivos agrícolas | Legal/regulatory — defensivos sem registro MAPA são ilegais de comercializar e aplicar | Medium | Number, class, active ingredient, culture authorization |
| Controle de estoque (entradas, saídas, saldo) | Core operational need | Medium | Multiple warehouses/depósitos even for single farm |
| Conversão de unidades (kg ↔ saco, L ↔ mL, t ↔ kg) | Agro purchases in bulk units, applications in field units | Medium | Configurable conversion factors per product |
| Importação de NF-e XML (SEFAZ layout) | Brazil standard — all suppliers issue NF-e; manual entry is error-prone and slow | High | Schema NF-e 4.0; parse produtos, quantidades, valores, CFOP, impostos |
| Contas a pagar geradas a partir de NF-e | NF-e import without payables is half a feature; every agro manager expects this | Medium | Link vencimento, forma de pagamento, fornecedor |
| Registro de aplicações/manutenções por unidade produtiva | Core operational tracking — what was applied where | Medium | Link insumo + quantidade + talhão + data + responsável |
| Cálculo de custo por hectare por unidade produtiva | Primary KPI for all Brazilian farm managers | Medium | Total custo / área em hectares; filtrable por período |
| Relatório de consumo por insumo por período | Operational reporting minimum | Low | Pivot: insumo × talhão × período |
| Relatório de custo por unidade produtiva | Management reporting minimum | Low | Derived from aplicações + stock movements |
| Controle de acesso por perfil (admin, técnico) | Multi-user system requires this | Low | At minimum 2 roles; field tech cannot access financial |
| Cadastro de fornecedores | Required by NF-e import and contas a pagar | Low | CNPJ, razão social, contato |
| Histórico de movimentações de estoque | Auditability — every agro manager wants to trace a stock discrepancy | Low | Who moved what when |

---

## Differentiators

Features that set FARMRIPO apart from legacy systems and simpler competitors. Not universally expected at first contact, but valued and sticky once discovered.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Previsão de estoque com sazonalidade (estoque mínimo, máximo, giro) | Legacy systems show current balance only; forecasting prevents stockouts at planting/spraying peaks | High | Requires historical consumption + calendar-aware algorithm; seasonal adjustment by safra period |
| Métricas de giro de estoque por insumo | Identifies dead stock and over-purchasing | Medium | Turn rate = consumed / avg balance per period |
| Alerta de estoque mínimo proativo | Push notification before stockout, not after | Medium | Configurable threshold per product; email/in-app alert |
| Cálculo automático de quantidade de insumo por área (dose × hectares) | Reduces field tech calculation errors; bridges purchase quantity to application quantity | Medium | Requires dose/ha field on product + talhão area |
| Validação de classe toxicológica e classe ambiental de defensivos | MAPA registration includes class; system can flag misuse or missing safety data | Low | Data from MAPA registration number |
| Rastreabilidade de lote (número de lote de insumo) | Full traceability from NF-e purchase to field application | Medium | Lot number on NF-e → stock entry → application record |
| Análise comparativa de custo entre unidades produtivas | Which talhão is most expensive to operate? | Medium | Cross-talhão cost comparison view |
| Comparativo safra atual vs safra anterior | Year-over-year operational comparison | Medium | Requires safra/season tagging on all records |
| Dashboard operacional (estoque crítico, gastos do mês, área em produção) | Single-view situational awareness for managers | Medium | Requires aggregation layer; high perceived value |
| Exportação para planilha (Excel/CSV) | Brazilian agro managers heavily use Excel for reporting to owners/banks | Low | Must export any grid/report |
| Geração de PDF de relatórios | Formal reports for bank credit, rural insurance (PROAGRO), agronomist visits | Low | PDF renderable from any report |
| Log de auditoria (quem fez o quê) | Trust and accountability in multi-user environment | Low | Timestamp + user on every mutation |

---

## Anti-Features

Features to explicitly NOT build in v1. Building these would dilute focus, add complexity, and delay delivery of the core value.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Receituário agronômico (agronomic prescription) | Regulated document requiring licensed agronomist signature; separate legal system (AgroReceita, e-receituário); out of FARMRIPO's scope | Reference AgroReceita integration as v3+ |
| Integração com APIs de cotação de insumos (fornecedores) | How to integrate is uncertain (PROJECT.md explicitly deferred); adds API dependency and negotiation overhead | Out of scope per PROJECT.md; revisit v2 |
| App mobile nativo (iOS/Android) | Web-first validated first; mobile adds native dev cost; 10-50 internal users can use responsive web | Responsive web design from day 1; PWA as stepping stone |
| Multi-tenancy / SaaS | System is single-tenant by design (PROJECT.md); multi-tenancy requires auth isolation, billing, onboarding — different product | Stay single-tenant; v3+ if business model changes |
| Módulo financeiro completo (DRE, balanço, fluxo de caixa) | SIAGRI does this well; overkill for v1; deepens accounting complexity | Contas a pagar only (generated from NF-e); integrate with Conta Azul or export to accountant |
| Módulo de RH / folha de pagamento | Different domain entirely; no stated need | Out of scope indefinitely |
| Gestão de maquinário/frotas | Legitimate agro need but separate module; not in requirements | Log as v3+ backlog |
| Mapa georreferenciado de talhões (GIS) | Strider/Agrotools territory; requires geospatial stack; high complexity for v1 value | Use hectares + text description; GIS as v3+ |
| Integração SPED/EFD fiscal | Full fiscal compliance module; requires contador involvement; not core to input management | Fiscal reports exported to CSV for accountant; no SPED integration |
| Portal do fornecedor | Supplier self-service portal; entirely different user type; not needed for 10-50 internal users | Out of scope indefinitely |
| Planejamento de safra (planejamento vs realizado) | Valuable but requires harvest planning module — different workflow from control/tracking | Backlog v2; use reports for informal comparison |

---

## Feature Dependencies

```
NF-e XML import
  → Fornecedor cadastrado (auto-create or match on CNPJ)
  → Produto cadastrado (auto-create or match on code/description)
  → Estoque entry created
  → Contas a pagar entry created

Produto cadastrado
  → Tipo (defensivo/fertilizante/semente) required before MAPA validation
  → Unidade base + fator de conversão required before stock operations
  → Registro MAPA required for defensivos before application can be logged

Aplicação/Manutenção registrada
  → Unidade produtiva must exist
  → Insumo must exist in stock (or allow negative with warning)
  → Stock saldo decremented

Cálculo custo/hectare
  → Aplicações registered with cost (from NF-e unit cost or manual)
  → Unidade produtiva has hectares set

Previsão de estoque
  → Histórico de movimentações (at least 1 safra of data)
  → Estoque mínimo/máximo configured per product

Relatórios
  → All upstream entities must be active (products, talhões, aplicações)
  → Date range filters require consistent date discipline on all entries
```

---

## MVP Recommendation

Based on the stated core value ("visibilidade clara do consumo e custo de insumos por unidade produtiva") and the need to replace a legacy system, the MVP must deliver:

**Priority 1 — The replacement threshold (must have to switch from legacy):**
1. Cadastro de unidades produtivas + insumos + fornecedores
2. Importação NF-e XML com criação automática de entradas de estoque e contas a pagar
3. Registro de aplicações/manutenções por talhão
4. Cálculo de custo por hectare
5. Relatório de consumo e custo (export CSV/PDF)
6. Controle de acesso admin / técnico

**Priority 2 — The "better than legacy" proof (should ship in first milestone after replacement):**
7. Registro MAPA + validação de defensivos
8. Conversão de unidades com fatores configuráveis
9. Dashboard operacional básico
10. Alerta de estoque mínimo

**Defer to v2:**
- Previsão de estoque com sazonalidade (requires 1+ safra of data to be useful anyway)
- Comparativo safra anterior
- Rastreabilidade de lote

**Rationale for deferral of stock forecasting:** Seasonal forecasting requires historical data. A system with zero history cannot forecast. The right time to build forecasting is after the first full crop cycle (safra) has been recorded — typically 6-12 months post-launch. Building it in MVP creates a feature that shows empty charts and erodes confidence.

---

## Competitive Positioning Map

```
                    Operational Depth
                         HIGH
                          |
          SIAGRI ---------|--------- (FARMRIPO target)
                          |
Simple UX <---------------|---------------> Complex UX
                          |
           Agri/Agroadvance         Strider
                          |
                         LOW
                   Operational Depth
```

FARMRIPO's target quadrant: **High operational depth + Simpler UX than SIAGRI**. SIAGRI is powerful but complex and expensive. The legacy system being replaced has low complexity but zero intelligence. FARMRIPO wins by being the "intelligent but usable" middle ground for a single company with 10-50 users who know their own domain.

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Table stakes list | MEDIUM | Based on training knowledge of SIAGRI, Agri, Brazilian agro ERP patterns. Cannot verify against live product pages. Core items (NF-e, MAPA, custo/ha, estoque) are well-established industry requirements. |
| Differentiators list | MEDIUM | Seasonal forecasting, dashboard, lot traceability are confirmed features in SIAGRI and Agri — competitive gap vs legacy systems is the differentiator. |
| Anti-features list | HIGH | GIS, receituário, multi-tenancy, SaaS explicitly excluded in PROJECT.md or clearly out of scope for stated segment. |
| MVP recommendation | MEDIUM | Ordering logic is sound based on dependency graph. Validate with actual users before committing to phase sequence. |
| Competitive positioning | LOW | Competitive landscape based on training data only. Agrotools pivoted several times; Strider was acquired. Verify current positioning before using in sales/marketing materials. |

---

## Sources

- PROJECT.md (D:/FARMRIPO/.planning/PROJECT.md) — primary requirements and constraints (HIGH confidence)
- Training knowledge: SIAGRI feature set as of ~2024 (MEDIUM confidence)
- Training knowledge: Agri/Agroadvance feature set as of ~2024 (MEDIUM confidence)
- Training knowledge: Brazilian NF-e schema v4.0 layout and MAPA registration requirements (MEDIUM confidence)
- WebSearch and WebFetch unavailable during this session — recommend manual verification against current product pages of SIAGRI (siagri.com.br), Agri (agri.com.br), and Strider (strider.ag) before roadmap finalization

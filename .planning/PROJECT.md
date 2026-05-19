# FARMRIPO — Sistema de Controle de Produção Agrícola

## What This Is

Sistema web para gestão de unidades produtivas agrícolas, controle de estoque de insumos e rastreamento de custos operacionais. Substitui um sistema legado que não atende às necessidades atuais de integração e inteligência de dados. Destinado a administradores e técnicos de campo de uma única empresa com 10–50 usuários.

## Core Value

Visibilidade clara do consumo e custo de insumos por unidade produtiva, permitindo decisões informadas sobre a operação agrícola.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Importação de notas de compra via XML (NF-e) com cadastro automatizado de produtos, quantidades e valores
- [ ] Controle de estoque com regras de negócio agrícolas (conversão de unidades, dados de defensivos por hectare, registro MAPA)
- [ ] Gestão de unidades produtivas com dados do proprietário e cálculo de custo por hectare
- [ ] Registro de manutenções por unidade produtiva com cálculos automáticos baseados em hectares
- [ ] Módulo de requisições para saídas e entradas de insumos do estoque
- [ ] Contas a pagar geradas automaticamente a partir das notas de compra importadas
- [ ] Relatórios de consumo e custo por unidade produtiva
- [ ] Previsão de estoque com métricas sazonais (estoque mínimo, máximo, giro)
- [ ] Gestão de usuários com controle de acesso por módulo
- [ ] Configurações gerais (margens, percentuais de impostos)

### Out of Scope

- Integração com APIs de preço de fornecedores — como integrar ainda é incerto; diferido para v2
- App mobile — sistema web-first; mobile para versão futura
- Multi-tenancy / SaaS — sistema para uma única empresa

## Context

- **Sistema legado**: existe um sistema em uso mas com tecnologia desatualizada, sem importação de XML, sem previsão de estoque e relatórios insuficientes para tomada de decisão
- **Usuários**: administradores (gestão completa, importação de notas, cadastros) e técnicos de campo (registro de manutenções, requisições, consulta de estoque e relatórios)
- **Contexto agrícola brasileiro**: produtos cadastrados seguem regulamentação MAPA (Ministério da Agricultura), NF-e é o padrão de nota fiscal eletrônica em XML
- **Cálculos por hectare**: cada unidade produtiva tem tamanho em hectares e os lançamentos de manutenção calculam automaticamente quantidade de insumos necessária
- **Conversão de unidades**: produtos são trabalhados em múltiplas unidades (kg, sacos, litros) com fatores de conversão configuráveis

## Constraints

- **Tech stack**: React + Vite (frontend), Python (backend/API) — já definido
- **Deploy**: Docker — facilitar implantação on-premise ou em cloud
- **Escala**: single-tenant, 10–50 usuários simultâneos
- **Regulatório**: produtos defensivos agrícolas devem ter registro MAPA e dados de aplicação por hectare

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| React/Vite + Python | Stack definida pelo time, sem negociação | — Pending |
| Docker | Facilitar deploy em qualquer ambiente | — Pending |
| Single-tenant | Sistema interno, não SaaS | — Pending |
| APIs de preço → v2 | Como integrar ainda é incerto; não bloqueia o valor central | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-05-19 after initialization*

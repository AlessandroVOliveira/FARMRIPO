# FARMRIPO

Sistema web de controle de produção agrícola — gestão de unidades produtivas, estoque de insumos, importação de NF-e e custo por hectare.

## Sobre o projeto

FARMRIPO substitui um sistema legado para uma operação agrícola de médio porte (~10–50 usuários). O foco central é dar visibilidade clara do consumo e custo de insumos por unidade produtiva, permitindo decisões informadas sobre a operação.

### Principais funcionalidades

- **Importação de NF-e XML** — upload de nota fiscal eletrônica com cadastro automatizado de produtos, quantidades e geração de contas a pagar
- **Controle de estoque** — ledger imutável com rastreabilidade completa de entradas e saídas
- **Unidades produtivas** — cadastro de fazendas/talhões com cálculo automático de insumos por hectare
- **Manutenções** — registro de aplicações com dose × hectares e duplicação de lançamentos anteriores
- **Contas a pagar** — parcelas e vencimentos gerados automaticamente das notas importadas
- **Relatórios** — consumo e custo por unidade produtiva, dashboard operacional, exportação CSV/PDF
- **Controle de acesso** — papéis `admin` e `tecnico_campo` com permissões por módulo

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Backend | FastAPI 0.128 + SQLAlchemy 2.0 + Alembic |
| Banco de dados | PostgreSQL 16 |
| Frontend | React 18 + Vite 6 + TypeScript 5 |
| UI | Ant Design 5 + Pro Components |
| Estado | TanStack Query v5 + Zustand v5 |
| Formulários | React Hook Form v7 + Zod v3 |
| Deploy | Docker + Docker Compose + Nginx |

## Roadmap

| Fase | Objetivo | Status |
|------|---------|--------|
| 1 | Infrastructure & Auth — stack, login, RBAC | Pendente |
| 2 | Master Data — produtos, unidades produtivas, conversões de unidade | Pendente |
| 3 | NF-e Import + Stock + Contas a Pagar — limiar de substituição do legado | Pendente |
| 4 | Operations — manutenções, requisições | Pendente |
| 5 | Intelligence — relatórios, custo/ha, dashboard, exportação | Pendente |
| 6 | Administration & Settings — alertas, gestão de usuários, configurações | Pendente |

## Estrutura do projeto

```
FARMRIPO/
├── .planning/              # Planejamento GSD
│   ├── PROJECT.md          # Contexto e requisitos do projeto
│   ├── REQUIREMENTS.md     # 30 requisitos v1 com IDs
│   ├── ROADMAP.md          # Roadmap de 6 fases
│   ├── STATE.md            # Estado de execução atual
│   ├── config.json         # Configurações de workflow
│   └── research/           # Pesquisa de domínio (stack, features, arquitetura, pitfalls)
├── backend/                # FastAPI (a criar)
├── frontend/               # React + Vite (a criar)
├── docker-compose.yml      # A criar
└── CLAUDE.md               # Guia de desenvolvimento com IA
```

## Desenvolvimento

> Código ainda não iniciado — planejamento concluído, execução das fases em andamento.

### Pré-requisitos

- Docker + Docker Compose
- Node.js 20+
- Python 3.12+

### Subir o ambiente

```bash
docker compose up
```

Frontend: `http://localhost:5173` · API: `http://localhost:8000` · Docs: `http://localhost:8000/docs`

## Decisões de arquitetura

- **Ledger imutável** — `stock_ledger` é append-only; correções via entradas compensatórias
- **Decimal em tudo** — `decimal.Decimal` no Python, `NUMERIC(15,4)` no PostgreSQL; nunca `float`
- **Importação NF-e em duas fases** — estoque commita primeiro; contas a pagar de forma independente
- **Conversão de unidade por produto** — fatores configuráveis por produto (ex.: saco de soja ≠ saco de trigo)
- **RBAC simples** — dois papéis hardcoded (`admin`, `tecnico_campo`); sem framework de permissões

## Planejamento

O projeto utiliza GSD (Get Shit Done) para execução estruturada. Ver `.planning/` para contexto completo.

# Roadmap: FARMRIPO — Sistema de Controle de Produção Agrícola

## Overview

FARMRIPO substitui um sistema legado de controle de produção agrícola. O roteiro parte da infraestrutura e autenticação, constrói os cadastros mestre que tudo depende, entrega o limiar de substituição (importação de NF-e + estoque + contas a pagar), adiciona os módulos operacionais diários, fecha com relatórios e inteligência de custo, e termina com administração e configurações. Cada fase entrega uma capacidade verificável de ponta a ponta antes que a próxima comece.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Infrastructure & Auth Foundation** - Stack rodando, login funcional, RBAC aplicado
- [ ] **Phase 2: Master Data** - Cadastros de produtos, unidades produtivas e conversões de unidade
- [ ] **Phase 3: NF-e Import, Stock & Accounts Payable** - Limiar de substituição do sistema legado
- [ ] **Phase 4: Operations** - Manutenções por unidade produtiva e requisições de insumos
- [ ] **Phase 5: Intelligence** - Relatórios de custo e consumo, dashboard operacional, exportação
- [ ] **Phase 6: Administration & Settings** - Alertas de estoque, gestão de usuários e configurações gerais

## Phase Details

### Phase 1: Infrastructure & Auth Foundation
**Goal**: Usuários podem fazer login e o sistema aplica controle de acesso por papel em todos os endpoints
**Mode**: mvp
**Depends on**: Nothing (first phase)
**Requirements**: AUTH-01, AUTH-02, AUTH-05
**Success Criteria** (what must be TRUE):
  1. Usuário pode fazer login com email e senha e receber um token JWT válido
  2. Sessão do usuário persiste entre refreshes do navegador sem exigir novo login
  3. Usuário logado pode alterar seu próprio nome e senha
  4. Rota protegida por papel (admin vs tecnico_campo) rejeita acesso com token do papel errado
  5. Stack Docker Compose sobe em um único comando (dev e prod)
**Plans**: TBD
**UI hint**: yes

### Phase 2: Master Data
**Goal**: Administrador pode cadastrar todos os dados mestre que os módulos transacionais dependem
**Mode**: mvp
**Depends on**: Phase 1
**Requirements**: PROD-01, PROD-02, UP-01
**Success Criteria** (what must be TRUE):
  1. Admin pode cadastrar um produto/insumo com tipo, unidade base, dados MAPA de defensivos e tipo de produção aplicável
  2. Admin pode configurar fatores de conversão de unidade por produto (ex.: 1 saco = 60 kg) e o sistema usa esses fatores em todos os cálculos subsequentes
  3. Admin pode cadastrar uma unidade produtiva com dados do proprietário (CNPJ, IE, inscrição de produtor), área em hectares e tipo de produção
  4. Produtos com unidades desconhecidas são sinalizados como PENDENTE_CONVERSAO e bloqueiam a criação de movimentações de estoque até serem confirmados
**Plans**: TBD
**UI hint**: yes

### Phase 3: NF-e Import, Stock & Accounts Payable
**Goal**: Usuário pode importar uma NF-e XML e o sistema cria automaticamente as entradas de estoque e os registros de contas a pagar correspondentes
**Mode**: mvp
**Depends on**: Phase 2
**Requirements**: ESTQ-01, ESTQ-02, ESTQ-03, NFE-01, NFE-02, NFE-03, APAG-01, APAG-02, APAG-03
**Success Criteria** (what must be TRUE):
  1. Admin pode importar um arquivo XML de NF-e (layout SEFAZ 4.0) e o sistema cria automaticamente entradas de estoque para cada item da nota
  2. Sistema detecta e rejeita reimportação de NF-e com a mesma chave de acesso
  3. Importação gera automaticamente registros de contas a pagar com parcelas e datas de vencimento extraídas da nota
  4. Usuário pode visualizar histórico completo de movimentações de estoque com filtros por produto, período e tipo
  5. Usuário pode registrar manualmente uma entrada ou saída de estoque
  6. Usuário pode visualizar listagem de parcelas a vencer por período e registrar pagamento de uma parcela
**Plans**: TBD
**UI hint**: yes

### Phase 4: Operations
**Goal**: Técnico de campo pode registrar manutenções e criar requisições de insumos que movimentam o estoque automaticamente mediante aprovação
**Mode**: mvp
**Depends on**: Phase 3
**Requirements**: UP-02, UP-03, UP-04, REQUI-01, REQUI-02, REQUI-03
**Success Criteria** (what must be TRUE):
  1. Usuário pode registrar uma manutenção em uma unidade produtiva com cálculo automático de quantidade de insumos baseado nos hectares e dose configurada
  2. Usuário pode duplicar uma manutenção anterior como base para uma nova, preservando produto, quantidade e unidade produtiva
  3. Sistema exibe o custo total de insumos por unidade produtiva calculado a partir das manutenções registradas
  4. Usuário pode criar uma requisição de saída ou entrada de insumos; admin pode aprovar ou rejeitar
  5. Requisição aprovada cria automaticamente uma movimentação de estoque no ledger imutável
**Plans**: TBD
**UI hint**: yes

### Phase 5: Intelligence
**Goal**: Usuário pode visualizar relatórios de consumo e custo por unidade produtiva e exportar os dados
**Mode**: mvp
**Depends on**: Phase 4
**Requirements**: REL-01, REL-02, REL-03, REL-04
**Success Criteria** (what must be TRUE):
  1. Usuário pode visualizar consumo total de insumos por unidade produtiva filtrado por período
  2. Usuário pode visualizar custo total em reais de insumos por unidade produtiva por período (custo por hectare incluído)
  3. Dashboard exibe visão operacional em tempo real: itens com estoque crítico, gastos do mês corrente e área total em produção
  4. Usuário pode exportar qualquer relatório de consumo ou custo em CSV e PDF
**Plans**: TBD
**UI hint**: yes

### Phase 6: Administration & Settings
**Goal**: Admin pode configurar alertas de estoque, gerenciar contas de usuário e ajustar parâmetros gerais do sistema
**Mode**: mvp
**Depends on**: Phase 5
**Requirements**: ESTQ-04, ESTQ-05, AUTH-03, AUTH-04, CFG-01
**Success Criteria** (what must be TRUE):
  1. Admin pode configurar estoque mínimo e máximo por produto; sistema exibe alerta visível quando estoque cai abaixo do mínimo
  2. Admin pode cadastrar, editar e desativar contas de usuários via interface de gestão
  3. Admin pode definir quais módulos cada usuário pode acessar através da interface de controle de acesso
  4. Admin pode configurar parâmetros gerais do sistema (margens, percentuais de impostos) via tela de configurações
**Plans**: TBD
**UI hint**: yes

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Infrastructure & Auth Foundation | 0/? | Not started | - |
| 2. Master Data | 0/? | Not started | - |
| 3. NF-e Import, Stock & Accounts Payable | 0/? | Not started | - |
| 4. Operations | 0/? | Not started | - |
| 5. Intelligence | 0/? | Not started | - |
| 6. Administration & Settings | 0/? | Not started | - |

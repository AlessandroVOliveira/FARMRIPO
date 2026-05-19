# Requirements: FARMRIPO — Sistema de Controle de Produção Agrícola

**Defined:** 2026-05-19
**Core Value:** Visibilidade clara do consumo e custo de insumos por unidade produtiva, permitindo decisões informadas sobre a operação agrícola.

---

## v1 Requirements

### Authentication & Acesso (AUTH)

- [ ] **AUTH-01**: Usuário pode fazer login com email e senha
- [ ] **AUTH-02**: Sessão do usuário persiste entre refreshes do navegador (JWT)
- [ ] **AUTH-03**: Admin pode cadastrar, editar e desativar contas de usuários
- [ ] **AUTH-04**: Admin pode definir quais módulos cada usuário pode acessar
- [ ] **AUTH-05**: Usuário logado pode alterar próprio nome e senha

### Unidades Produtivas (UP)

- [ ] **UP-01**: Admin pode cadastrar uma unidade produtiva com dados do proprietário (CNPJ, IE, inscrição de produtor, telefone, email, observações), área em hectares e tipo de produção
- [ ] **UP-02**: Usuário pode registrar uma manutenção em uma unidade produtiva com cálculo automático de quantidade de insumos baseado nos hectares
- [ ] **UP-03**: Usuário pode duplicar uma manutenção anterior como base para uma nova
- [ ] **UP-04**: Sistema calcula e exibe o custo total de insumos por unidade produtiva

### Produtos & Insumos (PROD)

- [ ] **PROD-01**: Admin pode cadastrar produto/insumo com nome, tipo (defensivo/fertilizante/semente/outros), unidade base, dados de defensivos agrícolas (quantidade por hectare, registro MAPA, descrição de uso) e tipo de produção ao qual se aplica
- [ ] **PROD-02**: Admin pode configurar unidades de medida e seus fatores de conversão por produto (ex.: 1 saco = 60 kg)

### Estoque (ESTQ)

- [ ] **ESTQ-01**: Sistema mantém ledger imutável de movimentações de estoque com referência de origem para cada lançamento
- [ ] **ESTQ-02**: Usuário pode registrar manualmente uma entrada ou saída de estoque
- [ ] **ESTQ-03**: Usuário pode visualizar histórico completo de movimentações com filtros por produto, período e tipo
- [ ] **ESTQ-04**: Admin pode configurar estoque mínimo e máximo por produto
- [ ] **ESTQ-05**: Sistema exibe alerta quando estoque de um produto cair abaixo do mínimo configurado

### Importação NF-e (NFE)

- [ ] **NFE-01**: Admin pode importar um arquivo XML de nota fiscal de compra (NF-e SEFAZ 4.0) com cadastro automatizado de produtos, quantidades, unidades e valores
- [ ] **NFE-02**: Importação cria entrada de estoque para cada item da nota
- [ ] **NFE-03**: Sistema detecta e rejeita importação duplicada de NF-e pela chave de acesso

### Contas a Pagar (APAG)

- [ ] **APAG-01**: Sistema gera automaticamente registros de contas a pagar a partir da NF-e importada, incluindo parcelas e datas de vencimento
- [ ] **APAG-02**: Usuário pode visualizar listagem de parcelas a vencer por período para previsão de caixa
- [ ] **APAG-03**: Usuário pode registrar pagamento de uma parcela

### Requisições (REQUI)

- [ ] **REQUI-01**: Usuário pode criar uma requisição de saída ou entrada de insumos informando produto, quantidade e unidade produtiva de destino
- [ ] **REQUI-02**: Admin pode aprovar ou rejeitar uma requisição
- [ ] **REQUI-03**: Requisição aprovada cria automaticamente uma movimentação de estoque

### Relatórios & Dashboard (REL)

- [ ] **REL-01**: Usuário pode visualizar consumo total de insumos por unidade produtiva por período
- [ ] **REL-02**: Usuário pode visualizar custo total em reais de insumos por unidade produtiva por período
- [ ] **REL-03**: Dashboard exibe visão operacional: itens com estoque crítico, gastos do mês e área em produção
- [ ] **REL-04**: Usuário pode exportar relatórios de consumo e custo em CSV e PDF

### Configurações (CFG)

- [ ] **CFG-01**: Admin pode configurar parâmetros gerais do sistema (margens, percentuais de impostos e outras configurações)

---

## v2 Requirements

### Previsão de Estoque (PREV)

- **PREV-01**: Sistema calcula previsão de demanda baseada em sazonalidade histórica (requer 12+ meses de dados)
- **PREV-02**: Usuário pode visualizar giro de estoque (turn rate) por produto

### Integração de Preços (PRECO)

- **PRECO-01**: Sistema consulta APIs de fornecedores para comparar preços de compra de produtos
*(como integrar ainda é incerto — diferido para v2)*

---

## Out of Scope

| Feature | Reason |
|---------|--------|
| Integração com APIs de preço de fornecedores | Como integrar ainda é incerto; não bloqueia o valor central |
| Previsão sazonal estatística (v1) | Requer 12+ meses de dados históricos; produz resultados sem sentido no lançamento |
| App mobile | Web-first; mobile para versão futura |
| Multi-tenancy / SaaS | Sistema interno para uma única empresa |
| GIS / georreferenciamento | Produto diferente (Strider-like); fora do foco |
| Receituário agronômico | Produto diferente (AgroReceita-like); fora do foco |
| SPED / escrituração fiscal completa | Domínio de software contábil especializado |

---

## Traceability

*Populated during roadmap creation.*

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | — | Pending |
| AUTH-02 | — | Pending |
| AUTH-03 | — | Pending |
| AUTH-04 | — | Pending |
| AUTH-05 | — | Pending |
| UP-01 | — | Pending |
| UP-02 | — | Pending |
| UP-03 | — | Pending |
| UP-04 | — | Pending |
| PROD-01 | — | Pending |
| PROD-02 | — | Pending |
| ESTQ-01 | — | Pending |
| ESTQ-02 | — | Pending |
| ESTQ-03 | — | Pending |
| ESTQ-04 | — | Pending |
| ESTQ-05 | — | Pending |
| NFE-01 | — | Pending |
| NFE-02 | — | Pending |
| NFE-03 | — | Pending |
| APAG-01 | — | Pending |
| APAG-02 | — | Pending |
| APAG-03 | — | Pending |
| REQUI-01 | — | Pending |
| REQUI-02 | — | Pending |
| REQUI-03 | — | Pending |
| REL-01 | — | Pending |
| REL-02 | — | Pending |
| REL-03 | — | Pending |
| REL-04 | — | Pending |
| CFG-01 | — | Pending |

**Coverage:**
- v1 requirements: 30 total
- Mapped to phases: 0
- Unmapped: 30 ⚠️ *(will be resolved by roadmapper)*

---
*Requirements defined: 2026-05-19*
*Last updated: 2026-05-19 after initial definition*

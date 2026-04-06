# Documento de Arquitetura

Atualizado em 2026-04-06.

## 1. Objetivo

Descrever a arquitetura atual do EVM Project Manager, seus modulos, responsabilidades, fluxos principais e limitacoes conhecidas.

## 2. Drivers arquiteturais

- simplicidade de operacao local
- baixa barreira de entrada para uso interno
- isolamento de dados por usuario
- rastreabilidade de calculos EVM
- velocidade de evolucao funcional
- custo baixo de manutencao

## 3. Visao de contexto

```mermaid
flowchart LR
    U["Usuario autenticado"] --> W["Aplicacao web Flask"]
    W --> DB["SQLite local"]
    W --> FS["Uploads temporarios"]
    W --> PDF["Relatorios PDF"]
    W --> IMG["Graficos PNG"]
```

## 4. Visao logica em camadas

```mermaid
flowchart TB
    subgraph Presentation["Camada de apresentacao"]
        T1["Templates Jinja / Bootstrap"]
        R1["Blueprints Flask"]
    end

    subgraph Application["Camada de aplicacao"]
        H1["route_helpers.py"]
        S1["services.py"]
        Q1["formula_helpers.py"]
    end

    subgraph Domain["Camada de dominio"]
        M1["models.py"]
        C1["charts.py"]
        P1["reports.py"]
    end

    subgraph Persistence["Camada de persistencia"]
        D1["storage.py"]
        D2["SQLite"]
        D3["Sessao Flask"]
    end

    R1 --> H1
    H1 --> S1
    S1 --> M1
    S1 --> Q1
    R1 --> C1
    R1 --> P1
    H1 --> D1
    D1 --> D2
    R1 --> D3
```

## 5. Modulos principais

| Modulo | Responsabilidade |
| --- | --- |
| `app.py` | cria a aplicacao Flask, configura seguranca de sessao, CSRF e bootstrap da persistencia |
| `routes.py` | compoe o blueprint principal e registra os modulos de rota |
| `auth_routes.py` | login, cadastro e logout |
| `squad_routes.py` | importacao inicial, selecao de squad, time e custos, exclusoes e regras de protecao de upload |
| `planning_routes.py` | planejamento de releases, baseline e sprints |
| `dashboard_routes.py` | dashboard geral e dashboard por squad |
| `chart_routes.py` | geracao de graficos PNG |
| `report_routes.py` | exportacao de relatorios executivos em PDF |
| `route_helpers.py` | cola entre rotas, sessao, persistencia e servicos |
| `services.py` | fachada de planejamento, estrategias de metrica, projecoes e calculos consolidados |
| `models.py` | entidades, importador de planilha e calculadora EVM |
| `charts.py` | builders de graficos usando Matplotlib |
| `reports.py` | construcao de relatorios PDF multiplas paginas |
| `storage.py` | CRUD SQLite para usuarios, squads e workspaces |

## 6. Principais padroes adotados

### 6.1 Factory Method

- `SprintMetricsStrategyFactory` escolhe a estrategia de calculo das metricas
- `ChartBuilderFactory` escolhe o builder de grafico

### 6.2 Strategy

- `PointsBasedMetricsStrategy`
- `PlannedValueMetricsStrategy`

### 6.3 Facade

- `PlanningService` centraliza regras de negocio de planejamento e EVM

### 6.4 Template Method

- `BaseChartBuilder` define o fluxo de construcao dos graficos

## 7. Modelo de dados

### 7.1 Entidades persistidas

| Entidade | Chave | Descricao |
| --- | --- | --- |
| `users` | `id`, `username` | credenciais e autenticacao |
| `squads` | `owner_username`, `name` | dados base da squad e workspace associado |

### 7.2 Estrutura de `squad_data`

```json
{
  "members": [
    {
      "cargo": "Dev",
      "area": "Backend",
      "qtde": 1,
      "custo_mhh": 100,
      "preco_mhh": 120,
      "total_grupo": 4032
    }
  ],
  "total_cost": 4032
}
```

### 7.3 Estrutura de `workspace_data`

```json
{
  "members": [],
  "releases": [{"points": 40, "sprints": 4}],
  "history": [],
  "squad_members_from_file": [],
  "squad_total_cost": 4032,
  "squad_cost": 5032,
  "infrastructure_cost": 500,
  "health_plan_cost": 300,
  "meal_allowance_cost": 200,
  "additional_costs_total": 1000,
  "default_sprint_weeks": 2,
  "baseline": {}
}
```

## 8. Fluxos arquiteturais principais

### 8.1 Acesso e hidratacao da sessao

1. O usuario autentica.
2. `app.py` garante token CSRF e verifica sessao.
3. Se a sessao nao tiver `squads_data`, a aplicacao consulta SQLite.
4. O menu lateral e o contexto da navegacao sao montados a partir da sessao.

### 8.2 Carga inicial da planilha

1. O usuario envia arquivo na tela de upload.
2. `SquadLoader` valida colunas e converte valores.
3. Cada squad importada vira um registro em `squads`.
4. O upload passa a ficar bloqueado apos a primeira carga, para preservar dados em andamento.

### 8.3 Planejamento e execucao

1. `ensure_current_squad_workspace()` garante o workspace da squad ativa.
2. `PlanningService.calculate_planning_totals()` consolida releases, custos, BAC e valor por ponto.
3. No registro de sprint, as metricas sao recalculadas e o historico e persistido.
4. Baseline e comparativos usam snapshot do estado consolidado.

### 8.4 Dashboards, graficos e PDF

1. `calculate_workspace_summary()` monta o resumo executivo por squad.
2. `chart_routes.py` gera PNG com builders de graficos.
3. `report_routes.py` gera PDF via `ExecutiveReportBuilder`.
4. As figuras Matplotlib sao fechadas apos o uso para evitar leak de memoria.

## 9. Seguranca e integridade

- autenticacao por usuario com hash de senha
- protecao CSRF em formularios `POST`
- isolamento por `owner_username` na persistencia
- sessao com `HTTPOnly`, `SameSite=Lax` e TTL configurado
- upload limitado por extensao e tamanho maximo
- bloqueio de reimportacao apos a carga inicial

## 10. Qualidade e testes

O projeto possui cobertura automatizada para:

- rotas principais
- parsing e importacao de CSV UTF-8
- calculos de custo
- planejamento e baseline
- dashboards, graficos e relatorios
- protecoes de regressao de upload e planejamento

## 11. Decisoes arquiteturais relevantes

| Decisao | Beneficio | Trade-off |
| --- | --- | --- |
| Flask com templates server-side | simplicidade, baixa complexidade operacional | menos flexibilidade para interacoes ricas no cliente |
| SQLite local | setup simples e sem dependencia externa | escala e concorrencia limitadas |
| Sessao como cache de navegacao | boa responsividade entre telas | exige cuidado para manter sessao e banco sincronizados |
| Wiki e documentacao textual | onboarding rapido | manutencao manual continua necessaria |
| Upload apenas inicial | evita perda de dados de planejamento | exige criar squads novas manualmente apos a carga inicial |

## 12. Limitacoes atuais

- nao ha controle de perfil por papel
- baseline ainda e unica por squad
- nao existe trilha de auditoria de mudancas
- nao ha integracao com ferramentas externas
- relatorios e graficos sao gerados de forma sincrona

## 13. Evolucao recomendada

1. introduzir versionamento de baseline e historico de alteracoes
2. adicionar RBAC para leitura, edicao e governanca
3. expor API para integracoes e consolidacao corporativa
4. adicionar observabilidade e logs estruturados
5. mover relatorios pesados para processamento assincrono

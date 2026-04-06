# Guia de Uso e Prototipos

Atualizado em 2026-04-06.

Esta pagina resume o fluxo de uso do sistema e apresenta prototipos de baixa fidelidade baseados nas telas implementadas.

## 1. Fluxo recomendado de uso

1. Criar conta ou entrar no sistema.
2. Fazer a carga inicial da planilha de squads.
3. Selecionar a squad que sera trabalhada.
4. Ajustar time e custos da squad.
5. Configurar releases e duracao base da sprint.
6. Gerar a baseline inicial.
7. Registrar as sprints conforme a execucao.
8. Acompanhar dashboard, baseline, graficos e relatorio PDF.

## 2. Jornada principal

```mermaid
flowchart LR
    A["Login / Cadastro"] --> B["Upload inicial"]
    B --> C["Selecionar squad"]
    C --> D["Time e custos"]
    D --> E["Planejamento da squad"]
    E --> F["Baseline do projeto"]
    E --> G["Dashboard da squad"]
    G --> H["PDF executivo"]
```

## 3. Perfis que mais se beneficiam

| Perfil | Uso principal |
| --- | --- |
| Product Owner | planejar releases, registrar mudanca de escopo e acompanhar baseline |
| Scrum Master / Delivery Manager | operar sprint, monitorar CPI, SPI e historico |
| Lider de engenharia | ajustar time, custos e capacidade |
| Sponsor / PMO | acompanhar dashboards, baseline e relatorio PDF |

## 4. Prototipos de tela

### 4.1 Tela de autenticacao

Rotas: `/login` e `/register`

```mermaid
flowchart TB
    subgraph Auth["Tela de autenticacao"]
        A1["Proposta de valor do produto"]
        A2["Formulario de login ou cadastro"]
        A3["Alternancia entre entrar e criar conta"]
    end
```

Objetivo:

- autenticar o usuario
- iniciar a carga inicial da conta

### 4.2 Tela de upload inicial

Rota: `/upload`

```mermaid
flowchart TB
    subgraph Upload["Tela de upload"]
        U1["Banner com orientacao da etapa 1"]
        U2["Card para envio de arquivo XLSX / XLS / CSV"]
        U3["Card com estrutura esperada da planilha"]
        U4["Aviso de bloqueio apos a carga inicial"]
    end
```

Objetivo:

- realizar a carga inicial da estrutura de squads
- orientar sobre formato aceito e restricao de uso

### 4.3 Tela de selecao de squad

Rota: `/select_squad`

```mermaid
flowchart TB
    subgraph Select["Tela de selecao de squad"]
        S1["Lista de squads disponiveis"]
        S2["Acao para abrir squad"]
        S3["Formulario para ativar squad"]
        S4["Formulario para criar nova squad manualmente"]
    end
```

Objetivo:

- escolher a squad ativa
- criar squads sem depender de nova importacao

### 4.4 Tela de time e custos

Rota: `/setup`

```mermaid
flowchart TB
    subgraph Setup["Tela de time e custos"]
        T1["Cards de custo da planilha, custo manual e custo da squad"]
        T2["Formulario de custos complementares"]
        T3["Tabela de membros importados"]
        T4["Formulario para adicionar membro manual"]
        T5["Tabela de membros adicionados manualmente"]
    end
```

Objetivo:

- ajustar a composicao do time
- consolidar custos complementares
- refletir impacto automatico no custo da squad e no planejamento

### 4.5 Tela de planejamento da squad

Rota: `/plan`

```mermaid
flowchart TB
    subgraph Plan["Tela de planejamento da squad"]
        P1["Acoes rapidas: baseline e navegacao"]
        P2["Configuracao de releases"]
        P3["Configuracao base da sprint"]
        P4["Contexto da squad"]
        P5["Contexto do projeto"]
        P6["Formulario da sprint vigente"]
        P7["Ultimas metricas"]
        P8["Projecao consolidada"]
        P9["Historico e graficos"]
    end
```

Objetivo:

- configurar horizonte de release
- definir duracao de sprint
- registrar e corrigir execucao
- acompanhar indicadores e projecoes

### 4.6 Tela de baseline

Rota: `/baseline`

```mermaid
flowchart TB
    subgraph Baseline["Tela de baseline"]
        B1["Resumo da squad"]
        B2["Snapshot baseline"]
        B3["Comparativo atual x baseline"]
        B4["Acoes para abrir dashboard e exportar PDF"]
    end
```

Objetivo:

- congelar referencia do plano
- comparar escopo, custo e prazo contra o estado atual

### 4.7 Dashboard geral

Rota: `/dashboard`

```mermaid
flowchart TB
    subgraph Dashboard["Dashboard geral"]
        D1["Banner executivo"]
        D2["Cards resumo por squad"]
        D3["Status, custo, BAC, conclusao e previsao"]
        D4["Atalhos para dashboard e planejamento da squad"]
    end
```

Objetivo:

- comparar rapidamente todas as squads do usuario
- abrir o contexto detalhado de cada projeto

### 4.8 Dashboard da squad

Rota: `/dashboard/squad/<squad_name>`

```mermaid
flowchart TB
    subgraph SquadDash["Dashboard da squad"]
        Q1["Resumo executivo da squad"]
        Q2["Botao Time e custos"]
        Q3["Ritmo das ultimas sprints"]
        Q4["Historico de sprints"]
        Q5["Projecao consolidada da release"]
        Q6["Acesso ao PDF executivo"]
    end
```

Objetivo:

- oferecer leitura executiva da squad ativa
- concentrar custo, progresso e risco em uma unica visao

## 5. Guia pratico por etapa

### Etapa 1 - Carga inicial

- faca login
- carregue a planilha com a estrutura das squads
- confirme se as squads apareceram na tela de selecao

### Etapa 2 - Preparacao da squad

- abra a squad desejada
- revise membros vindos da planilha
- ajuste quantidades e custos complementares
- inclua membros manuais se necessario

### Etapa 3 - Planejamento

- configure releases, pontos e sprints
- ajuste a duracao base da sprint
- confira custo da squad, custo base da sprint e BAC
- gere a baseline inicial

### Etapa 4 - Operacao

- registre cada sprint com pontos, PV, AC e duracao
- use edicao quando houver correcoes
- acompanhe o historico e os graficos

### Etapa 5 - Governanca

- use o dashboard geral para priorizar atencao
- use o dashboard da squad para leitura detalhada
- use a baseline para discussao de desvios
- exporte o PDF para comites e checkpoints executivos

## 6. Dicas de operacao

- mantenha a squad ativa sempre alinhada com a analise desejada
- trate custos complementares como parte do custo real da squad
- use a baseline como referencia de compromisso e nao como fotografia descartavel
- registre pontos adicionados sempre que houver aumento de escopo
- evite mudar a estrutura de release depois do inicio da execucao

## 7. Perguntas frequentes

### Posso importar uma nova planilha depois que comecei a usar o sistema?

Nao. A importacao fica bloqueada apos a carga inicial para proteger o planejamento, o historico e a baseline. Para incluir novos times, use a criacao manual de squad.

### Onde atualizo a estrutura do time?

Na tela `Time e custos` (`/setup`).

### Onde comparo o plano original com a execucao?

Na tela `Baseline do Projeto` (`/baseline`).

### Onde exporto o material executivo?

No dashboard da squad ou na pagina de baseline, pela acao de PDF do projeto.

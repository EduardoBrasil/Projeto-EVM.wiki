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

<img width="1750" height="720" alt="image" src="https://github.com/user-attachments/assets/f842be27-6ea4-4d36-87e2-c63ae295ea60" />

Objetivo:

- autenticar o usuario
- iniciar a carga inicial da conta

### 4.2 Tela de upload inicial

Rota: `/upload`

<img width="1750" height="920" alt="image" src="https://github.com/user-attachments/assets/97178c7b-dcd6-44f1-b081-e2e42492a112" />

Objetivo:

- realizar a carga inicial da estrutura de squads
- orientar sobre formato aceito e restricao de uso

### 4.3 Tela de selecao de squad

Rota: `/select_squad`

<img width="1750" height="720" alt="image" src="https://github.com/user-attachments/assets/d8cbe40c-94dd-4df7-a912-bf58d4a61b22" />

### Tela de selecão de squad
* Lista de squads disponiveis
* Acao para abrir squad
* Formulario para ativar squad
* Formulario para criar nova squad manualmente"
   

Objetivo:

- escolher a squad ativa
- criar squads sem depender de nova importacao

### 4.4 Tela de time e custos

Rota: `/setup`

<img width="1750" height="720" alt="image" src="https://github.com/user-attachments/assets/d1405cf8-80ee-41b6-aaee-b0c3aeb09f51" />


### Tela de time e custos
* Cards de custo da planilha, custo manual e custo da squad
* Formulario de custos complementares
* Tabela de membros importados
* Formulario para adicionar membro manual
* Tabela de membros adicionados manualmente


Objetivo:

- ajustar a composicao do time
- consolidar custos complementares
- refletir impacto automatico no custo da squad e no planejamento

### 4.5 Tela de planejamento da squad

Rota: `/plan`

<img width="1750" height="720" alt="image" src="https://github.com/user-attachments/assets/f8492ca1-dafe-4e12-a15e-a692231b5544" />
<img width="1750" height="720" alt="image" src="https://github.com/user-attachments/assets/5dc4743d-0602-44fa-a3ec-4fb589f4157a" />


### Tela de planejamento da squad
* Acoes rapidas: baseline e navegacao
* Configuracao de releases
* Configuracao base da sprint
* Contexto da squad
* Contexto do projeto
* Formulario da sprint vigente
* Ultimas metricas
* Projecao consolidada
* Historico e graficos


Objetivo:

- configurar horizonte de release
- definir duracao de sprint
- registrar e corrigir execucao
- acompanhar indicadores e projecoes

### 4.6 Tela de baseline

Rota: `/baseline`

<img width="1750" height="720" alt="image" src="https://github.com/user-attachments/assets/7c21fe0a-b774-458f-81d6-463c2021e8b7" />

### Tela de baseline
* Resumo da squad
* Snapshot baseline
* Comparativo atual x baseline
* Acoes para abrir dashboard e exportar PDF

Objetivo:

- congelar referencia do plano
- comparar escopo, custo e prazo contra o estado atual

### 4.7 Dashboard geral

Rota: `/dashboard`

<img width="1750" height="720" alt="image" src="https://github.com/user-attachments/assets/47ec36b5-989a-436a-a578-8b70c4192a1f" />

### Dashboard geral
* Banner executivo
* Cards resumo por squad
* Status, custo, BAC, conclusao e previsao
* Atalhos para dashboard e planejamento da squad

Objetivo:

- comparar rapidamente todas as squads do usuario
- abrir o contexto detalhado de cada projeto

### 4.8 Dashboard da squad

Rota: `/dashboard/squad/<squad_name>`

<img width="1750" height="720" alt="image" src="https://github.com/user-attachments/assets/e6bf6a84-3df0-44ef-a70f-639993176fcf" />


### Dashboard da squad
* Resumo executivo da squad
* Botao Time e custos
* Ritmo das ultimas sprints
* Historico de sprints
* Projecao consolidada da release
* Acesso ao PDF executivo

Objetivo:

- oferecer leitura executiva da squad ativa
- concentrar custo, progresso e risco em uma unica visao


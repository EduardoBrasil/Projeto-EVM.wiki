# Wiki do Projeto EVM

Atualizado em 2026-04-06.

Esta wiki consolida a visao de produto, o backlog, a arquitetura e o guia operacional do EVM Project Manager.

## Navegacao

- [Home](Home)
- [Lean Inception](Lean-Inception)
- [Product Backlog](Product-Backlog)
- [Documento de Arquitetura](Documento-de-Arquitetura)
- [Guia de Uso e Prototipos](Guia-de-Uso-e-Prototipos)

## Termo de Abertura do Projeto

### 1. Nome do projeto

EVM Project Manager

### 2. Contexto de negocio

Times de produto e engenharia precisam acompanhar custo, prazo e escopo da entrega de forma integrada. Na pratica, boa parte dos ritos ageis mostra velocidade, throughput e percepcao de risco, mas nao oferece leitura consolidada de impacto financeiro e previsibilidade da release.

### 3. Problema a ser resolvido

Hoje ha baixa visibilidade executiva sobre:

- custo real da squad por release
- desvio entre planejado e entregue
- impacto de mudancas de escopo durante a execucao
- comparacao entre plano original, baseline e estado atual

### 4. Objetivo do projeto

Entregar uma aplicacao web que permita configurar squads, planejar releases, registrar sprints e gerar indicadores EVM em tempo real para apoiar decisao tatico-operacional e executiva.

### 5. Resultado esperado

- aumentar a previsibilidade de custo e prazo
- reduzir leitura subjetiva do status do projeto
- dar transparencia para comparacao entre baseline e execucao
- apoiar governanca por squad, release e sprint

### 6. Escopo do produto

#### Dentro do escopo

- autenticacao por usuario
- importacao inicial da estrutura de squads via planilha
- gestao de squad por time e custos
- planejamento de releases com pontos e sprints
- baseline por squad
- registro, edicao e exclusao de sprints
- metricas EVM e projecoes
- dashboards geral e por squad
- exportacao de relatorios executivos em PDF

#### Fora do escopo desta versao

- integracao nativa com Jira, Azure DevOps ou ERPs
- controle de folha de pagamento
- gestao multiempresa com perfis e permissoes por papel
- workflow de aprovacao de baseline
- orquestracao de jobs assincronos para relatorios

### 7. Stakeholders principais

| Stakeholder | Papel esperado | Necessidade principal |
| --- | --- | --- |
| Sponsor / Lideranca executiva | Patrocinio e cobranca de resultado | Leitura simples de risco, prazo e custo |
| Product Owner | Prioriza backlog e define valor | Transparencia de escopo, progresso e previsao |
| Scrum Master / Delivery Manager | Acompanhamento operacional | Ritmo das sprints e gargalos de execucao |
| Lider de engenharia | Gestao da squad | Custo consolidado, capacidade e desvios |
| PMO / Governanca | Controle de baseline | Comparacao entre plano e realizado |
| Time de desenvolvimento | Operacao diaria do sistema | Fluxo simples, rapido e confiavel |

### 8. Premissas

- cada usuario gerencia seu proprio conjunto de squads
- uma squad possui um workspace isolado de planejamento
- o custo mensal da squad pode ser calculado a partir da planilha, de membros manuais e de custos adicionais
- pontos adicionados durante a execucao impactam o escopo total da release
- a importacao de planilha e tratada como carga inicial para preservar dados ja trabalhados

### 9. Restricoes

- persistencia local em SQLite
- interface web baseada em Flask e templates server-side
- uso de sessao para cache de navegacao do usuario
- graficos e PDFs gerados de forma sincrona no servidor

### 10. Principais riscos

| Risco | Impacto | Mitigacao |
| --- | --- | --- |
| dados incorretos na planilha inicial | alto | validacao de colunas e parsing robusto |
| uso inconsistente de pontos planejados x concluidos | medio | ajuda contextual e historico recalculado |
| interpretacao equivocada de CPI e SPI | medio | dashboards com texto explicativo e PDF executivo |
| perda de informacao por reimportacao | alto | bloqueio de upload apos carga inicial |
| crescimento de escopo sem governanca | alto | baseline, comparativo e projecao consolidada |

### 11. Criterios de sucesso

| Objetivo | Indicador de sucesso |
| --- | --- |
| operacionalizar EVM sem friccao | configuracao inicial e registro de sprint em poucos passos |
| dar visibilidade de desvio | CPI, SPI, CV, SV e projecoes disponiveis no dashboard |
| suportar governanca | baseline e comparativo atual x baseline disponiveis por squad |
| apoiar tomada de decisao | relatorio PDF executivo com resumo do projeto e historico |
| preservar dados do usuario | isolamento por usuario e bloqueio de reimportacao destrutiva |

## EAP do Projeto

### 1. Gestao do produto e alinhamento

1.1 Visao de produto e proposta de valor  
1.2 Roadmap e backlog priorizado  
1.3 Definicao de stakeholders e criterios de aceite  
1.4 Acompanhamento da evolucao funcional

### 2. Plataforma base

2.1 Estrutura Flask e blueprints  
2.2 Persistencia SQLite e migracao simples  
2.3 Sessao, autenticacao e protecao CSRF  
2.4 Suite automatizada de testes

### 3. Gestao de squads

3.1 Importacao inicial por planilha  
3.2 Selecao, criacao e exclusao de squads  
3.3 Gestao de membros vindos da planilha  
3.4 Inclusao de membros manuais  
3.5 Consolidacao de custos adicionais

### 4. Planejamento e controle

4.1 Configuracao de releases  
4.2 Configuracao base da sprint  
4.3 Calculo de custo base da sprint e BAC  
4.4 Geracao e comparacao de baseline  
4.5 Registro, edicao e exclusao de sprints

### 5. Inteligencia EVM

5.1 Calculo de PV, EV, AC, CV, SV, CPI e SPI  
5.2 Recalculo de historico com mudanca de escopo  
5.3 Projecao de prazo e custo final  
5.4 Status executivo do projeto

### 6. Dashboards, graficos e relatorios

6.1 Dashboard geral por squad  
6.2 Dashboard detalhado da squad  
6.3 Graficos cumulativos, CPI e SPI  
6.4 Relatorio executivo em PDF  
6.5 Guia de uso e documentacao

## Leitura recomendada

- Para alinhamento de produto e MVP: [Lean Inception](Lean-Inception)
- Para detalhamento de backlog: [Product Backlog](Product-Backlog)
- Para visao tecnica: [Documento de Arquitetura](Documento-de-Arquitetura)
- Para onboarding e navegacao: [Guia de Uso e Prototipos](Guia-de-Uso-e-Prototipos)

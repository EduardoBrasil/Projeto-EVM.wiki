# Lean Inception

Atualizado em 2026-04-06.

Esta pagina registra a aplicacao do framework de Lean Inception, conforme a abordagem proposta por Paulo Caroli, adaptada ao contexto atual do EVM Project Manager.

## Objetivo da Lean Inception

Alinhar produto, negocio, tecnologia e experiencia do usuario para responder de forma colaborativa:

- qual problema o produto resolve
- para quem o produto gera valor
- qual recorte de solucao deve ser entregue primeiro
- como fatiar a evolucao do produto ate o MVP e alem dele

## Participantes recomendados para a oficina

| Papel | Contribuicao esperada |
| --- | --- |
| Sponsor executivo | visao de negocio, patrocinio e criterio de sucesso |
| Product Owner | direcionamento de valor, backlog e priorizacao |
| Delivery Manager / Scrum Master | fluxo operacional e riscos da entrega |
| Lider de engenharia | restricoes tecnicas, custos e capacidade |
| UX / Product Designer | fluxo de uso, clareza e experiencia |
| PMO / Governanca | baseline, comparativos e uso executivo |

## 1. Visao do produto

### Elevator pitch

Para Product Owners, Delivery Managers, lideres de engenharia e PMO que precisam acompanhar custo, prazo e escopo de squads ageis, o EVM Project Manager e uma aplicacao web de governanca de entrega que conecta time, custos, releases, baseline e execucao de sprints em uma unica visao. Ao contrario de planilhas dispersas e leituras subjetivas de status, o produto transforma EVM em decisao pratica, visual e rastreavel.

### Visao resumida

- problema central: baixa previsibilidade executiva e operacional
- publico principal: lideranca de produto, entrega, engenharia e governanca
- proposta de valor: unir custo, prazo, escopo e baseline na mesma conversa
- diferencial: tornar EVM utilizavel no dia a dia, sem depender de consolidacao manual

## 2. O produto e / nao e, faz / nao faz

### O produto e / nao e

| O produto e | O produto nao e |
| --- | --- |
| Uma ferramenta de governanca de squads e releases | Um ERP financeiro |
| Um sistema de apoio a decisao com EVM | Uma ferramenta completa de gestao de backlog |
| Um consolidado de custo, prazo, escopo e baseline | Um substituto integral de Jira ou Azure DevOps |
| Um painel executivo-operacional por squad | Um sistema de folha de pagamento |

### O produto faz / nao faz

| O produto faz | O produto nao faz |
| --- | --- |
| Importa a estrutura inicial das squads | Sincroniza automaticamente com ferramentas externas |
| Consolida time, custos e custos complementares | Controla orcamento corporativo completo |
| Planeja releases e registra sprints | Faz alocacao automatica de pessoas |
| Gera baseline, dashboards, graficos e PDF | Faz workflow formal de aprovacao multinivel |

## 3. Objetivos do produto

### Objetivos de negocio

- aumentar a previsibilidade de custo e prazo por squad
- reduzir dependencia de planilhas paralelas
- melhorar a qualidade da governanca executiva
- apoiar decisao com base em variacao real, nao em percepcao

### Objetivos de produto

- permitir configuracao simples de squad, releases e sprints
- consolidar custo real da squad, incluindo custos complementares
- gerar baseline comparavel ao estado atual
- recalcular automaticamente indicadores EVM e projecoes
- disponibilizar leitura executiva via dashboards e PDF

### Objetivos de sucesso

| Objetivo | Indicador sugerido |
| --- | --- |
| acelerar setup de uma squad | tempo para primeira configuracao |
| melhorar governanca | uso recorrente de baseline e dashboard |
| aumentar confianca na previsao | uso de projecoes em ritos de acompanhamento |
| reduzir risco operacional | ausencia de perda de dados por reimportacao |

## 4. Personas

| Persona | Papel | Dor principal | O que valoriza |
| --- | --- | --- | --- |
| Carolina, Product Owner | responsavel pelo valor da release | escopo muda e a previsao perde confiabilidade | clareza de progresso, baseline e decisao rapida |
| Rafael, Delivery Manager | acompanha execucao e ritmo | dificuldade para conectar sprint, custo e atraso | historico, graficos e projecoes acionaveis |
| Fernanda, Lider de Engenharia | gere time e capacidade | custo real da squad pouco transparente | composicao do time, custos e impacto no planejamento |
| Paula, PMO | faz governanca e comparativos | falta de referencia formal para cobrar variacao | baseline, trilha comparativa e leitura executiva |
| Sergio, Sponsor | patrocina investimento | status pouco objetivo e dificil de consumir | visao simples de risco, custo e prazo |

## 5. Jornada dos usuarios com base nas personas

### Carolina, Product Owner

1. acessa a squad
2. configura releases, pontos e sprints
3. gera baseline
4. acompanha mudanca de escopo ao longo das sprints
5. usa o comparativo atual x baseline para decidir replanejamento

### Rafael, Delivery Manager

1. abre o planejamento da squad
2. registra sprint com pontos, PV, AC e duracao
3. interpreta CPI, SPI, historico e graficos
4. ajusta sprint quando identifica erro operacional
5. compartilha o status com time e lideranca

### Fernanda, Lider de Engenharia

1. acessa a tela de time e custos
2. ajusta membros importados e membros manuais
3. informa custos complementares
4. valida impacto no custo da squad e custo base da sprint
5. usa o dashboard da squad para acompanhar saude geral do projeto

### Paula, PMO

1. abre baseline do projeto
2. compara escopo, prazo, custo da squad e BAC
3. revisa projecao consolidada
4. exporta relatorio PDF para rito de governanca

### Sergio, Sponsor

1. entra no dashboard geral
2. identifica squads com risco maior
3. aprofunda no dashboard da squad
4. consome relatorio executivo em PDF
5. decide onde atuar ou pedir replanejamento

## 6. Brainstorm de funcionalidades

### Descobertas ja entregues

- autenticacao por usuario
- importacao inicial de squads por planilha
- criacao manual de squad
- gestao de time e custos
- custos complementares
- configuracao de releases
- configuracao base da sprint
- baseline do projeto
- registro, edicao e exclusao de sprint
- metricas EVM
- projecoes de prazo e custo
- dashboard geral
- dashboard por squad
- graficos cumulativos, CPI e SPI
- relatorio executivo em PDF

### Oportunidades de evolucao

- versionamento de baseline
- motivo da mudanca de baseline
- auditoria de alteracoes
- perfis e permissoes
- alertas executivos configuraveis
- integracoes com Jira, Azure DevOps ou ERP
- API para consulta de indicadores
- observabilidade e logs operacionais
- processamento assincrono de relatorios

## 7. Revisao tecnica, de negocio e UX

### Revisao tecnica

| Ponto | Leitura |
| --- | --- |
| Stack atual | Flask, Jinja, SQLite e Matplotlib atendem bem um MVP interno |
| Forca | simplicidade, curva baixa de manutencao e boa velocidade de evolucao |
| Risco | escalabilidade limitada, ausencia de RBAC e trilha de auditoria |
| Recomendacao | manter stack no curto prazo e priorizar integridade de dados, auditoria e observabilidade |

### Revisao de negocio

| Ponto | Leitura |
| --- | --- |
| Valor principal | previsibilidade e governanca sobre release e squad |
| Diferencial | leitura unificada de custo, prazo, escopo e baseline |
| Risco | produto ser percebido como "mais uma planilha" se a narrativa nao for executiva |
| Recomendacao | reforcar uso em ritos de governanca, baseline e PDF executivo |

### Revisao de UX

| Ponto | Leitura |
| --- | --- |
| Forca | fluxo principal esta claro e orientado por etapas |
| Risco | termos tecnicos podem gerar ambiguidades para usuarios nao tecnicos |
| Aprendizado recente | nomenclaturas orientadas ao negocio, como "Time e custos", melhoram compreensao |
| Recomendacao | manter linguagem simples, evitar acoes destrutivas e deixar impacto das mudancas visivel |

## 8. Sequenciador

O sequenciador abaixo organiza a entrega do produto do recorte minimo ate evolucoes posteriores.

### MVP 1 - Operar uma release com governanca basica

- autenticacao por usuario
- importacao inicial de squads
- selecao ou criacao manual de squad
- time e custos
- configuracao de releases
- configuracao base da sprint
- registro de sprint
- calculo EVM
- dashboard da squad

### MVP 2 - Tornar a leitura executiva confiavel

- baseline do projeto
- comparativo atual x baseline
- dashboard geral
- projecoes consolidadas
- graficos de acompanhamento

### MVP 3 - Ampliar comunicacao executiva

- relatorio PDF executivo
- refinamentos de linguagem e navegacao
- protecao contra upload destrutivo
- clareza dos custos complementares

### Evolucao 4 - Governanca madura

- versionamento de baseline
- auditoria de alteracoes
- perfis e permissoes
- alertas executivos configuraveis

### Evolucao 5 - Escala e ecossistema

- API externa
- integracoes com ferramentas de execucao
- observabilidade
- processamento assincrono

## 9. Canvas MVP

### Publico-alvo

- Product Owner
- Delivery Manager
- Lider de Engenharia

### Problema

Falta uma forma simples e confiavel de acompanhar custo, prazo e escopo da release por squad, sem depender de planilhas paralelas e consolidacao manual.

### Solucao

Uma aplicacao web que permite configurar squads, planejar releases, registrar sprints e interpretar automaticamente as metricas EVM e a baseline do projeto.

### Jornada de usuario escolhida para o MVP

1. importar ou criar a squad
2. ajustar time e custos
3. configurar releases e sprint base
4. gerar baseline
5. registrar sprint
6. acompanhar dashboard da squad

### Funcionalidades do MVP

- autenticacao
- carga inicial de squads
- criacao manual de squad
- time e custos
- releases
- baseline
- registro e correcao de sprint
- metricas EVM
- dashboard da squad

### Resultado esperado

- leitura objetiva do status do projeto
- capacidade de agir antes do desvio se agravar
- governanca minima viavel para squad e release

### Metricas de validacao do MVP

| Metrica | Objetivo |
| --- | --- |
| tempo para configurar uma squad | baixo esforco de onboarding |
| tempo para registrar uma sprint | baixa friccao operacional |
| uso da baseline | sinal de governanca real |
| uso do dashboard da squad | sinal de valor recorrente |
| uso do PDF executivo | sinal de adocao em ritos de decisao |

### Riscos do MVP

- baixa disciplina de entrada de dados
- interpretacao incorreta de indicadores
- tentativa de usar o produto como backlog manager
- pressao por integracoes antes da consolidacao do fluxo base

### Hipotese central do MVP

Se Product Owners, Delivery Managers e lideres de engenharia tiverem um fluxo simples para conectar time, custo, release e sprint, entao conseguirao tomar decisoes mais cedo e com mais confianca sobre prazo, escopo e custo.

## Encerramento da oficina

Ao final da Lean Inception, o time deve sair com:

- visao compartilhada do produto
- personas e jornadas priorizadas
- backlog inicial estruturado
- recorte claro de MVP
- sequenciador de evolucao acordado

Para detalhamento do backlog resultante, consultar [Product Backlog](Product-Backlog).

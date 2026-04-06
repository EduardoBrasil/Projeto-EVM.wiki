# Product Backlog

Atualizado em 2026-04-06.

Esta pagina organiza o backlog por tema de investimento, epico, feature e historias de usuario.

## Legenda de status

| Status | Significado |
| --- | --- |
| Concluido | Ja entregue e disponivel no produto |
| Em evolucao | Ja iniciado, com espaco para refinamento funcional |
| Proximo ciclo | Candidato forte para a proxima iteracao |
| Backlog estrategico | Oportunidade validada, sem compromisso de curto prazo |

## Tema de investimento 1 - Governanca e previsibilidade da release

### Epico 1.1 - Planejamento e baseline

#### Feature 1.1.1 - Configuracao de releases

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-001 | Como Product Owner, quero definir a quantidade de releases para planejar o horizonte do projeto. | Alta | Concluido |
| US-002 | Como Product Owner, quero informar pontos e sprints por release para montar um plano realista. | Alta | Concluido |
| US-003 | Como Product Owner, quero adicionar mais uma release com um clique para evoluir o plano sem refazer a configuracao. | Media | Concluido |

#### Feature 1.1.2 - Baseline do projeto

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-004 | Como PMO, quero congelar uma baseline da squad para comparar escopo, prazo e custo ao longo da execucao. | Alta | Concluido |
| US-005 | Como gestor, quero enxergar variacao entre baseline e estado atual para decidir se mantenho ou reviso o plano. | Alta | Concluido |
| US-006 | Como governanca, quero historico de baselines com motivo da mudanca para auditar alteracoes de planejamento. | Media | Proximo ciclo |

### Epico 1.2 - Monitoramento de desempenho EVM

#### Feature 1.2.1 - Metricas e status

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-007 | Como Delivery Manager, quero ver PV, EV, AC, CV, SV, CPI e SPI por sprint para interpretar custo e prazo. | Alta | Concluido |
| US-008 | Como lider de engenharia, quero um status acumulado do projeto para identificar se a release esta atrasada ou acima do custo. | Alta | Concluido |

#### Feature 1.2.2 - Projecoes

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-009 | Como sponsor, quero previsao de custo final e prazo final para tomar decisoes antecipadas. | Alta | Concluido |
| US-010 | Como PMO, quero alertas visuais de risco com thresholds configuraveis para acelerar a governanca. | Media | Backlog estrategico |

## Tema de investimento 2 - Operacao da squad e controle de custos

### Epico 2.1 - Cadastro e manutencao da squad

#### Feature 2.1.1 - Importacao e selecao de squads

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-011 | Como usuario, quero importar a estrutura inicial das squads via planilha para acelerar o setup. | Alta | Concluido |
| US-012 | Como usuario, quero selecionar ou criar uma squad manualmente para iniciar o planejamento sem depender de nova planilha. | Alta | Concluido |
| US-013 | Como usuario, quero bloquear reimportacao depois da carga inicial para proteger os dados que ja foram trabalhados. | Alta | Concluido |

#### Feature 2.1.2 - Time e custos

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-014 | Como lider de engenharia, quero ajustar quantidades dos membros importados para refletir a composicao real do time. | Alta | Concluido |
| US-015 | Como Product Owner, quero adicionar membros manuais e custos complementares para consolidar o custo real da squad. | Alta | Concluido |
| US-016 | Como gestor, quero ver explicitamente que infraestrutura, plano de saude e vale entram no custo total da squad. | Alta | Concluido |

### Epico 2.2 - Gestao operacional de sprint

#### Feature 2.2.1 - Registro de execucao

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-017 | Como Scrum Master, quero registrar pontos planejados, concluidos, adicionados, PV, AC e duracao da sprint. | Alta | Concluido |
| US-018 | Como Product Owner, quero que pontos adicionados passem a compor o escopo atual da release para manter a leitura correta do progresso. | Alta | Concluido |

#### Feature 2.2.2 - Correcao de historico

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-019 | Como gestor, quero editar ou excluir sprints registradas para corrigir erro operacional sem quebrar os indicadores. | Alta | Concluido |
| US-020 | Como governanca, quero trilha de auditoria das alteracoes em sprint para aumentar confiabilidade dos dados. | Media | Proximo ciclo |

## Tema de investimento 3 - Experiencia do usuario e leitura executiva

### Epico 3.1 - Dashboards

#### Feature 3.1.1 - Dashboard geral

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-021 | Como sponsor, quero uma visao consolidada de todas as squads para identificar rapidamente projetos em risco. | Alta | Concluido |
| US-022 | Como PMO, quero abrir o dashboard detalhado de uma squad a partir do painel geral para aprofundar a analise. | Alta | Concluido |

#### Feature 3.1.2 - Dashboard da squad

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-023 | Como Product Owner, quero um resumo executivo por squad com status, custo, conclusao e projecao. | Alta | Concluido |
| US-024 | Como usuario, quero navegacao com linguagem mais orientada ao negocio, como "Time e custos", para reduzir ambiguidade. | Media | Concluido |

### Epico 3.2 - Visual analytics e relatorios

#### Feature 3.2.1 - Graficos de acompanhamento

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-025 | Como gestor, quero graficos cumulativos de PV, EV e AC para interpretar tendencia de entrega e custo. | Alta | Concluido |
| US-026 | Como gestor, quero graficos de CPI e SPI para avaliar eficiencia da execucao ao longo das sprints. | Alta | Concluido |

#### Feature 3.2.2 - Relatorio executivo em PDF

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-027 | Como sponsor, quero exportar um PDF executivo por squad para compartilhar status em reunioes de governanca. | Alta | Concluido |
| US-028 | Como PMO, quero incluir recomendacoes executivas automaticas no PDF para acelerar a leitura da lideranca. | Media | Em evolucao |

## Tema de investimento 4 - Plataforma, seguranca e escalabilidade

### Epico 4.1 - Fundacao tecnica e seguranca

#### Feature 4.1.1 - Controle de acesso e integridade

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-029 | Como usuario, quero meus dados isolados por conta para que cada equipe veja apenas o proprio contexto. | Alta | Concluido |
| US-030 | Como time tecnico, queremos protecao CSRF nos formularios para reduzir risco de requisicoes indevidas. | Alta | Concluido |
| US-031 | Como administrador, quero perfis com diferentes permissoes para separar leitura, operacao e governanca. | Media | Proximo ciclo |

#### Feature 4.1.2 - Qualidade automatizada

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-032 | Como equipe de engenharia, queremos cobertura automatizada das rotas e regras de negocio para reduzir regressao. | Alta | Concluido |
| US-033 | Como equipe de engenharia, queremos testes E2E reais com navegacao visual para validar layout e usabilidade antes de publicar. | Media | Backlog estrategico |

### Epico 4.2 - Evolucao da plataforma

#### Feature 4.2.1 - Integracoes e automacao

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-034 | Como Product Owner, quero importar dados continuamente a partir de ferramentas de execucao para reduzir retrabalho manual. | Media | Backlog estrategico |
| US-035 | Como PMO, quero API para consulta de indicadores e consolidacao em outros paineis corporativos. | Media | Backlog estrategico |

#### Feature 4.2.2 - Escalabilidade e observabilidade

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-036 | Como time tecnico, queremos logs operacionais e monitoramento de erros para facilitar suporte. | Media | Proximo ciclo |
| US-037 | Como time tecnico, queremos separar geracao de PDF e graficos em jobs assincronos para suportar maior volume. | Baixa | Backlog estrategico |

## Horizonte sugerido de roadmap

### Horizonte 1 - Consolidacao do produto

- versionamento de baseline
- auditoria de alteracoes em sprint e planejamento
- mensagens mais orientadas ao negocio

### Horizonte 2 - Governanca ampliada

- perfis e permissoes
- alertas executivos configuraveis
- logs e observabilidade

### Horizonte 3 - Escala e integracao

- integracoes com ferramentas externas
- API de consulta
- processamento assincrono de relatorios

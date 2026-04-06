# Product Backlog

Atualizado em 2026-04-06.

Esta pagina organiza o backlog por tema de investimento, epico, feature, historias de usuario e criterios de aceite.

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

##### Criterios de aceite

###### US-001

- Deve ser possivel informar a quantidade de releases na configuracao inicial do planejamento.
- A tela deve gerar exatamente a quantidade correspondente de linhas de configuracao antes da gravacao.
- Ao salvar, o workspace da squad deve persistir a quantidade informada de releases.

###### US-002

- Deve ser possivel informar pontos e sprints de cada release no momento da configuracao inicial.
- Deve ser possivel editar os valores de pontos e sprints diretamente na grade de releases.
- Totais de pontos, sprints, BAC e projecoes devem refletir os novos valores apos salvar.

###### US-003

- Deve existir um botao explicito para adicionar mais uma release.
- Ao acionar o botao, uma nova release deve ser criada sem remover ou sobrescrever as anteriores.
- A nova release deve nascer editavel na mesma grade de planejamento.

#### Feature 1.1.2 - Baseline do projeto

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-004 | Como PMO, quero congelar uma baseline da squad para comparar escopo, prazo e custo ao longo da execucao. | Alta | Concluido |
| US-005 | Como gestor, quero enxergar variacao entre baseline e estado atual para decidir se mantenho ou reviso o plano. | Alta | Concluido |
| US-006 | Como governanca, quero historico de baselines com motivo da mudanca para auditar alteracoes de planejamento. | Media | Proximo ciclo |

##### Criterios de aceite

###### US-004

- Ao gerar a baseline, o sistema deve armazenar releases, custos, BAC, total de pontos, total de sprints e data de criacao.
- A baseline deve ficar vinculada a squad ativa.
- A baseline gerada deve ficar acessivel na pagina de baseline do projeto.

###### US-005

- A pagina de baseline deve exibir comparativo entre estado atual e baseline para escopo, prazo, custo da squad e BAC.
- Quando nao houver baseline, a interface deve apresentar uma mensagem clara de ausencia de referencia.
- Sempre que o planejamento mudar, o comparativo deve ser recalculado com base no estado mais recente do workspace.

###### US-006

- O sistema deve permitir armazenar mais de uma baseline por squad.
- Cada baseline deve registrar autor, data e motivo da mudanca.
- O usuario deve conseguir selecionar qual baseline deseja comparar com o estado atual.

### Epico 1.2 - Monitoramento de desempenho EVM

#### Feature 1.2.1 - Metricas e status

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-007 | Como Delivery Manager, quero ver PV, EV, AC, CV, SV, CPI e SPI por sprint para interpretar custo e prazo. | Alta | Concluido |
| US-008 | Como lider de engenharia, quero um status acumulado do projeto para identificar se a release esta atrasada ou acima do custo. | Alta | Concluido |

##### Criterios de aceite

###### US-007

- Ao registrar ou editar uma sprint, o sistema deve calcular PV, EV, AC, CV, SV, CPI e SPI.
- As metricas devem aparecer no historico da sprint e nos cards de acompanhamento.
- O status da sprint deve ser derivado automaticamente das metricas calculadas.

###### US-008

- O dashboard da squad deve apresentar um status executivo acumulado do projeto.
- O status acumulado deve considerar atraso e custo projetado, e nao apenas o desempenho da ultima sprint.
- Sempre que uma sprint for criada, editada ou removida, o status acumulado deve ser atualizado.

#### Feature 1.2.2 - Projecoes

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-009 | Como sponsor, quero previsao de custo final e prazo final para tomar decisoes antecipadas. | Alta | Concluido |
| US-010 | Como PMO, quero alertas visuais de risco com thresholds configuraveis para acelerar a governanca. | Media | Backlog estrategico |

##### Criterios de aceite

###### US-009

- O sistema deve calcular projecao de custo final, prazo final e sprints restantes com base no historico e no escopo atual.
- As projecoes devem aparecer na tela de planejamento e no dashboard da squad.
- A atualizacao das projecoes deve ocorrer automaticamente apos qualquer mudanca de sprint ou release.

###### US-010

- O usuario deve poder definir thresholds de risco para CPI, SPI, atraso e variacao de custo.
- Os dashboards devem destacar visualmente o risco conforme a configuracao definida.
- Os mesmos thresholds devem ser aplicados tambem na geracao do relatorio executivo.

## Tema de investimento 2 - Operacao da squad e controle de custos

### Epico 2.1 - Cadastro e manutencao da squad

#### Feature 2.1.1 - Importacao e selecao de squads

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-011 | Como usuario, quero importar a estrutura inicial das squads via planilha para acelerar o setup. | Alta | Concluido |
| US-012 | Como usuario, quero selecionar ou criar uma squad manualmente para iniciar o planejamento sem depender de nova planilha. | Alta | Concluido |
| US-013 | Como usuario, quero bloquear reimportacao depois da carga inicial para proteger os dados que ja foram trabalhados. | Alta | Concluido |

##### Criterios de aceite

###### US-011

- O sistema deve aceitar arquivos `.xlsx`, `.xls` e `.csv` na carga inicial.
- A importacao deve validar as colunas esperadas e agrupar registros pelo nome da squad.
- Ao concluir com sucesso, as squads importadas devem ficar disponiveis na tela de selecao.

###### US-012

- O usuario deve conseguir selecionar uma squad existente e seguir para a configuracao.
- O usuario deve conseguir criar manualmente uma nova squad sem depender de nova importacao.
- Uma squad criada manualmente deve ficar disponivel imediatamente para configuracao e planejamento.

###### US-013

- Apos a carga inicial, a acao de importacao deve ficar bloqueada nas telas de navegacao e na propria pagina de upload.
- Requisicoes posteriores para upload nao devem sobrescrever squads nem workspaces existentes.
- A interface deve orientar o usuario a usar criacao manual de squad em vez de reimportacao.

#### Feature 2.1.2 - Time e custos

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-014 | Como lider de engenharia, quero ajustar quantidades dos membros importados para refletir a composicao real do time. | Alta | Concluido |
| US-015 | Como Product Owner, quero adicionar membros manuais e custos complementares para consolidar o custo real da squad. | Alta | Concluido |
| US-016 | Como gestor, quero ver explicitamente que infraestrutura, plano de saude e vale entram no custo total da squad. | Alta | Concluido |

##### Criterios de aceite

###### US-014

- O usuario deve poder alterar a quantidade dos membros vindos da planilha.
- O custo total da squad deve ser recalculado imediatamente apos salvar a alteracao.
- As alteracoes devem ficar persistidas no workspace da squad.

###### US-015

- O usuario deve poder adicionar membros manuais informando cargo, funcao, salario, valor hora e quantidade.
- O usuario deve poder informar infraestrutura, plano de saude e vale alimentacao/refeicao.
- O custo consolidado da squad deve incluir membros da planilha, membros manuais e custos complementares.

###### US-016

- As telas de configuracao, dashboard e planejamento devem deixar claro que os custos complementares entram no custo total da squad.
- A interface deve exibir o valor total dos custos complementares e seus componentes principais.
- O custo da sprint e o BAC devem ser calculados a partir do custo consolidado da squad.

### Epico 2.2 - Gestao operacional de sprint

#### Feature 2.2.1 - Registro de execucao

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-017 | Como Scrum Master, quero registrar pontos planejados, concluidos, adicionados, PV, AC e duracao da sprint. | Alta | Concluido |
| US-018 | Como Product Owner, quero que pontos adicionados passem a compor o escopo atual da release para manter a leitura correta do progresso. | Alta | Concluido |

##### Criterios de aceite

###### US-017

- O formulario da sprint deve permitir informar pontos planejados, concluidos, adicionados, PV, AC e semanas da sprint.
- Ao salvar, a sprint deve ser adicionada ao historico da squad ativa.
- Todos os indicadores derivados devem ser recalculados e refletidos nas telas de acompanhamento.

###### US-018

- Pontos adicionados em uma sprint devem incrementar o escopo total considerado da release.
- O percentual concluido deve considerar o novo escopo acumulado.
- As projecoes de prazo e custo devem refletir o escopo reajustado.

#### Feature 2.2.2 - Correcao de historico

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-019 | Como gestor, quero editar ou excluir sprints registradas para corrigir erro operacional sem quebrar os indicadores. | Alta | Concluido |
| US-020 | Como governanca, quero trilha de auditoria das alteracoes em sprint para aumentar confiabilidade dos dados. | Media | Proximo ciclo |

##### Criterios de aceite

###### US-019

- O usuario deve poder editar uma sprint existente e persistir os novos valores.
- O usuario deve poder excluir uma sprint do historico.
- Apos qualquer edicao ou exclusao, as metricas historicas e projecoes devem ser recalculadas sem inconsistencias.

###### US-020

- O sistema deve registrar quem alterou ou removeu uma sprint.
- Cada alteracao deve armazenar data, valores anteriores e valores novos.
- A trilha deve ser consultavel para governanca e auditoria.

## Tema de investimento 3 - Experiencia do usuario e leitura executiva

### Epico 3.1 - Dashboards

#### Feature 3.1.1 - Dashboard geral

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-021 | Como sponsor, quero uma visao consolidada de todas as squads para identificar rapidamente projetos em risco. | Alta | Concluido |
| US-022 | Como PMO, quero abrir o dashboard detalhado de uma squad a partir do painel geral para aprofundar a analise. | Alta | Concluido |

##### Criterios de aceite

###### US-021

- O dashboard geral deve listar todas as squads do usuario autenticado.
- Cada card deve apresentar pelo menos status, custo da squad, BAC, conclusao e previsao de entrega.
- A pagina deve permitir comparacao rapida entre squads sem exigir navegacao adicional.

###### US-022

- Cada card do dashboard geral deve oferecer acao para abrir o dashboard detalhado da squad.
- O usuario deve conseguir abrir o planejamento da squad a partir do mesmo contexto.
- Ao abrir a squad, o contexto ativo da navegacao deve ser atualizado corretamente.

#### Feature 3.1.2 - Dashboard da squad

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-023 | Como Product Owner, quero um resumo executivo por squad com status, custo, conclusao e projecao. | Alta | Concluido |
| US-024 | Como usuario, quero navegacao com linguagem mais orientada ao negocio, como "Time e custos", para reduzir ambiguidade. | Media | Concluido |

##### Criterios de aceite

###### US-023

- O dashboard da squad deve exibir resumo executivo com status, custo da squad, BAC, conclusao, ritmo e projecao.
- O historico de sprints e a projecao consolidada devem estar acessiveis na mesma pagina.
- A pagina deve refletir sempre os dados da squad atualmente ativa.

###### US-024

- Rotulos e botoes criticos devem usar linguagem orientada ao negocio.
- O acesso a configuracao da squad deve aparecer com o nome "Time e custos" no dashboard da squad.
- A nomenclatura deve ser consistente entre navegacao, dashboard e pagina de configuracao.

### Epico 3.2 - Visual analytics e relatorios

#### Feature 3.2.1 - Graficos de acompanhamento

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-025 | Como gestor, quero graficos cumulativos de PV, EV e AC para interpretar tendencia de entrega e custo. | Alta | Concluido |
| US-026 | Como gestor, quero graficos de CPI e SPI para avaliar eficiencia da execucao ao longo das sprints. | Alta | Concluido |

##### Criterios de aceite

###### US-025

- O sistema deve gerar grafico cumulativo de PV, EV e AC a partir do historico da squad.
- Quando nao houver historico suficiente, a interface deve exibir um estado vazio claro.
- O grafico deve estar disponivel na tela de planejamento e no relatorio executivo.

###### US-026

- O sistema deve gerar graficos separados de CPI e SPI.
- Os graficos devem apresentar linha de referencia para o valor 1.
- Os graficos devem ser acessiveis tanto nas telas operacionais quanto no PDF executivo.

#### Feature 3.2.2 - Relatorio executivo em PDF

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-027 | Como sponsor, quero exportar um PDF executivo por squad para compartilhar status em reunioes de governanca. | Alta | Concluido |
| US-028 | Como PMO, quero incluir recomendacoes executivas automaticas no PDF para acelerar a leitura da lideranca. | Media | Em evolucao |

##### Criterios de aceite

###### US-027

- O usuario deve conseguir exportar o relatorio do projeto a partir do dashboard da squad e da baseline.
- O PDF deve conter resumo executivo, insights, historico de sprints e graficos de apoio.
- O arquivo baixado deve usar nome coerente com a squad exportada.

###### US-028

- O relatorio deve incluir recomendacoes executivas contextuais baseadas no risco do projeto.
- As recomendacoes devem variar conforme atraso, custo acima do esperado e mudanca de escopo.
- A linguagem deve ser objetiva e adequada para leitura executiva.

## Tema de investimento 4 - Plataforma, seguranca e escalabilidade

### Epico 4.1 - Fundacao tecnica e seguranca

#### Feature 4.1.1 - Controle de acesso e integridade

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-029 | Como usuario, quero meus dados isolados por conta para que cada equipe veja apenas o proprio contexto. | Alta | Concluido |
| US-030 | Como time tecnico, queremos protecao CSRF nos formularios para reduzir risco de requisicoes indevidas. | Alta | Concluido |
| US-031 | Como administrador, quero perfis com diferentes permissoes para separar leitura, operacao e governanca. | Media | Proximo ciclo |

##### Criterios de aceite

###### US-029

- Cada usuario autenticado deve enxergar apenas squads e workspaces associados ao seu identificador.
- A carga de dados em sessao deve ser feita filtrando pelo usuario logado.
- Um usuario nao deve conseguir acessar squads de outro usuario pela interface normal da aplicacao.

###### US-030

- Toda requisicao de escrita deve exigir token CSRF valido fora do ambiente de teste.
- Formularios server-side devem renderizar o token CSRF automaticamente.
- Requisicoes sem token ou com token invalido devem ser rejeitadas.

###### US-031

- O sistema deve permitir ao menos perfis de leitura, operacao e governanca.
- Acoes sensiveis devem ficar restritas aos perfis autorizados.
- A interface deve ocultar ou desabilitar acoes nao permitidas ao perfil corrente.

#### Feature 4.1.2 - Qualidade automatizada

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-032 | Como equipe de engenharia, queremos cobertura automatizada das rotas e regras de negocio para reduzir regressao. | Alta | Concluido |
| US-033 | Como equipe de engenharia, queremos testes E2E reais com navegacao visual para validar layout e usabilidade antes de publicar. | Media | Backlog estrategico |

##### Criterios de aceite

###### US-032

- As rotas e regras de negocio criticas devem possuir testes automatizados de regressao.
- A suite principal deve validar importacao, planejamento, dashboards, baseline, graficos e PDF.
- A execucao da suite deve passar de forma repetivel antes de publicacoes importantes.

###### US-033

- O fluxo E2E deve cobrir autenticacao, configuracao da squad, planejamento, baseline e dashboard.
- Os testes devem validar interacao visual e responsividade dos principais fluxos.
- Falhas E2E devem gerar evidencias para diagnostico rapido.

### Epico 4.2 - Evolucao da plataforma

#### Feature 4.2.1 - Integracoes e automacao

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-034 | Como Product Owner, quero importar dados continuamente a partir de ferramentas de execucao para reduzir retrabalho manual. | Media | Backlog estrategico |
| US-035 | Como PMO, quero API para consulta de indicadores e consolidacao em outros paineis corporativos. | Media | Backlog estrategico |

##### Criterios de aceite

###### US-034

- O sistema deve permitir configurar ao menos um conector para ferramenta externa de execucao.
- A sincronizacao deve importar dados relevantes sem apagar o historico ja consolidado.
- O usuario deve conseguir identificar a ultima sincronizacao realizada e eventuais falhas.

###### US-035

- Deve existir API autenticada para consultar indicadores por squad.
- A API deve suportar filtros por periodo, squad e tipo de indicador.
- A documentacao da API deve descrever contrato, autenticacao e exemplos de resposta.

#### Feature 4.2.2 - Escalabilidade e observabilidade

| ID | Historia de usuario | Prioridade | Status |
| --- | --- | --- | --- |
| US-036 | Como time tecnico, queremos logs operacionais e monitoramento de erros para facilitar suporte. | Media | Proximo ciclo |
| US-037 | Como time tecnico, queremos separar geracao de PDF e graficos em jobs assincronos para suportar maior volume. | Baixa | Backlog estrategico |

##### Criterios de aceite

###### US-036

- O sistema deve registrar eventos operacionais relevantes com contexto suficiente para suporte.
- Erros de processamento devem ficar rastreaveis por data, rota e usuario afetado.
- Dados sensiveis nao devem ser expostos nos logs.

###### US-037

- A geracao de PDF e graficos deve poder ser executada fora da requisicao sincrona do usuario.
- O usuario deve receber retorno de status do processamento e poder recuperar o resultado depois.
- O mecanismo de fila deve prever reprocessamento em caso de falha temporaria.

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


# 📄 1️⃣ Termo de Abertura do Projeto 
## 📌 Nome do Projeto

### Aplicação de Gestão de Sprints com EVM

## 🎯 Objetivo

Desenvolver uma aplicação para gestão financeira e de performance de squads ágeis, utilizando a metodologia Earned Value Management (EVM) para acompanhamento de custo, prazo e eficiência das sprints.

## 🏗️ Justificativa

O EVM (Earned Value Management) resolve um problema comum na gestão de projetos: a falta de integração entre prazo, custo e escopo. Em ambientes ágeis, normalmente acompanhamos apenas pontos entregues e velocidade, mas isso não mostra se o projeto está financeiramente saudável ou se terminará dentro do orçamento.

O aplicativo é necessário porque transforma o EVM em algo prático e automático. Ele conecta o custo da squad, o planejamento da release e a execução das sprints, gerando indicadores como CPI e SPI em tempo real. Assim, permite identificar desvios cedo, aumentar a previsibilidade e apoiar decisões estratégicas com base em dados, e não apenas em percepção.


## 📦 Escopo do Projeto

### Configuração de Squad (pré-condição)

Adicione membros com cargo, função, salário base, valor/hora

O app calcula o custo total da squad automaticamente

Tabela exibe todos os membros

Necessário configurar pelo menos 1 membro para avançar

### Planejamento de Sprints

Predefina pontos por release, pontos por sprint, total de sprints

BAC é calculado automaticamente (custo squad ÷ pontos release)

Sprint vigente é rastreada automaticamente

### Registro de Sprints

Informe para cada sprint:

Pontos planejados
Pontos concluídos
Pontos adicionados (scope)
Custo real (AC)

Cálculo instantâneo de:

**PV** (Planned Value)

**EV** (Earned Value)

**AC** (Actual Cost)

**CV** (Cost Variance)

**SV** (Schedule Variance)

**CPI** (Cost Performance Index)

**SPI** (Schedule Performance Index)

**Status** (OK ou Atenção)

Visualização de Resultados
Métricas da última sprint em cards
Histórico completo em tabela
Status visual com cores (verde = OK, amarelo = atenção)

🚫 Fora de Escopo

Integração com ERPs financeiros

Integração automática com ferramentas de gestão (Jira, Azure DevOps, etc.)

Controle de folha de pagamento

📊 Indicadores de Sucesso

Cálculo automático de BAC, PV, EV e AC

Geração correta de CPI e SPI

Visualização clara do status (OK / Atenção)

Registro histórico completo de sprints
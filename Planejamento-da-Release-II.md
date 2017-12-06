## 1. Planejamento da _Release_

Duração da <i>Release</i>: 30/09 a 13/12

Quantidade de <i>Sprints</i>: 10 <i>sprints</i>

| Sprint | Data Inicio | Data Fim | Foco |
|-----------|-----------| ---- | --- |
| 0 | 30/09 | 06/10 | Planejamento da equipe de GPP e Desenvolvimento de dívidas técnicas |
| 1 | 07/10 | 13/10 | Criação e listagem da base de dados (Medicamentos, Doenças, Princípios ativos) |
| 2 | 14/10 | 20/10 | Criação do receituário |
| 3 | 22/10 | 28/10 | Criação do receituário |
| 4 | 29/10 | 04/11 | Aprimoramento do chat |
| 5 | 05/11 | 11/11 | Aprimoramento do receituário |
| 6 | 12/11 | 18/11 | Aprimoramento do receituário e impressão do mesmo |
| 7 | 19/11 | 25/11 | Personalização do receituário e interação com o paciente |
| 8 | 26/11 | 07/12 | Sugestão de prescrição e finalização do PDF|

## 2. _Sprint Planning_, _Sprint Review_ e _Sprint Retrospective_

* <p align = "justify">Os encontros para se fazer o planejamento, revisão e retrospectiva serão feitos no mesmo dia em detrimento da inviabilidade da equipe se reunir em dias diferentes para estas atividades. Este encontro deve ser preferencialmente presencial e será feito no último dia de cada <i>sprint</i>.</p>

* Agenda:

| Dia | Horário | Meio | |
|-----------|-----------| ---- | --- |
| 02/09 | 14:00  | Presencial | Planejamento da sprint 0 |
| 06/10 | 14:00  | Presencial | Revisão e retrospectiva da sprint 0 e Planejamento da sprint 1 |
| 13/10 | 09:00 | Não presencial - Hangout | Revisão e retrospectiva da sprint 1 e Planejamento da sprint 2 |
| 20/10 | 14:00 | Presencial | Revisão e retrospectiva da sprint 2 e Planejamento da sprint 3 |
| 27/10 | 09:00 | Presencial | Revisão e retrospectiva da sprint 3 |
| 29/10 | 19:00 | Não presencial - Hangout | Planejamento da Sprint 4 |
| 03/11 | 08:30 | Não presencial - Hangout | Revisão e retrospectiva da sprint 4 e Planejamento da Sprint 5 |
| 10/11 | 14:00 | Presencial  | Revisão e retrospectiva da sprint 5 e Planejamento da Sprint 6 |
| 18/11 | 13:00 | Presencial  | Revisão e retrospectiva da sprint 6 e Planejamento da Sprint 7 |
| 24/11 | 13:00 | Presencial  | Revisão e retrospectiva da sprint 7 e Planejamento da Sprint 8 |
| 01/12 | 13:00 | Presencial  | Revisão e retrospectiva do projeto e planejamento final |


## 3. _Daily Meeting_

* <p align = "justify">O <i>daily meeting</i> acontecerá todos os dias em que não houver reunião presencial, preferencialmente pessoalmente.</p>

| Dia da semana | Horário | Meio |
|-----------|-----------| ---- |
| Segunda | 20:00  | Não presencial - Hangout |
| Terça | 16:05 | Presencial - Fga|
| Quarta | 20:00 | Não presencial - Hangout |
| Quinta | 16:05 | Presencial - Fga |
| Sexta | 20:00 | Não presencial - Hangout |

> Conforme o semestre foi passando, o time começou a adotar puramente os dailys por hangouts, pois os horários durante o dia na faculdade não batiam.

## 4. Papéis

### 4.1 _Scrum Master_

* <p align = "justify">Será representado a cada <i>sprint</i> por um membro, preferencialmente de GPP. O <i>Scrum Master</i> é o principal responsável por fazer o time seguir os princípios do <i>Scrum</i> e também por aplicar as melhorias reportadas nas retrospectivas das <i>sprints</i> anteriores e previnir os riscos oriundos da <i>sprint</i>.</p>

### 4.2 _Product Owner_

* <p align = "justify">Será representado a cada <i>sprint</i> por um membro, preferencialmente de GPP. O <i>Product Owner</i> é o representando direto do cliente e gerencia o <i>backlog</i> da <i>release</i>, priorizando-o, atualizando-o e criando os seus critérios de aceitação.</p>

* <p align = "justify">Durante o decorrer da <i>sprint</i> 2 o cliente do projeto se propôs a participar mais ativamente da criação de novas histórias, priorização de histórias e escrita dos critérios de aceitação. Havendo uma reunião presencial por semana para este fim.</p>

### 4.3 Time de desenvolvimento

* <p align = "justify">Será representado pela equipe de GPP e MDS. O Time é responsável por desenvolver as histórias, testá-las, coletar e analisar métricas de código a fim de garantir a qualidade do produto, se auto-gerenciar através dos eventos do <i>Scrum</i> (Planejamento, Retrospectiva, Revisão da <i>Sprint</i> e Reunião Diária) e dos <i>Kanbans</i>, quadros de conhecimento, pareamento, presença, entre outros.</p>

## 5. Definições de pronto.

Uma história de usuário está pronta quando as seguintes atividades forem finalizadas:

| Atividade | Validação |
|-----------|-----------|
| Critérios de Aceitação | Todos os critérios de aceitação definidos pelo P.O foram devidamente implementados |
| Cobertura de código | A funcionalidade implementada deve ter a cobertura de testes acima de 90%. |
| Build | A build do projeto realizada pela ferramenta de integração contínua deve estar com o estado **passando**. |
| Issues do CodeClimate | O código deve seguir os padrões de qualidade definidos no <a href="https://github.com/FGA-MED/MedeMais_2017-2/wiki">Gerenciamento de Qualidade.</a>  |

> Caso alguma das atividades definidas pela equipe não seja finalizada, uma justificativa deve ser feita para efetuar a validação da História de Usuário.

## 6. Pontuação das histórias

<p align = "justify">A pontuação de uma história para a nossa equipe é a quantidade de esforço estimado para se concluir a atividade, de acordo com a definição de pronto, no qual o trabalho que fosse realizado de forma exclusiva, sem interrupções e tudo que você precisasse estivesse disponível.</p>

>  Para se ter uma base para a pontuação das histórias, elas são pontuadas em relação a outras histórias. Como por exemplo, uma listagem simples que é avaliada em 2 pontos.

<p align = "justify">Os pontos que utilizamos, são baseados principalmente na regra de Fibonacci. Sendo: 0, 1, 2, 3, 5, 8, 13 e 21. A carta com valor ‘0’ (zero) indica que uma estória está finalizada ou é tão pequena que pode ser resolvida em questão de minutos. A carta com ‘?’ (interrogação) indica que o participante não tem o conhecimento apropriado para estimar o esforço necessário para a estória. Não é frequentemente utilizada, mas se for, a equipe precisa trabalhar a respeito da estória para tentar chegar a um melhor consenso entre os membros da equipe.</p>

<p align = "justify">Como é inviável uma dupla de pareamento conseguir realizar uma história de 21 pontos em uma semana o máximo de ponto possíveis para uma história em uma <i>sprint</i> de uma semana será 13 pontos. Caso uma história seja pontuada com 21 pontos ou mais, será feito uma <i>sprint</i> de duas semanas para conclusão das histórias ou a história em questão sofrerá um <i>rework</i>.</p>

## 7. _Product Backlog_

[_Product backlog_](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Product-Backlog)

## 8. _Roadmap_

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/planejamento/roadmap.png)

> No inicio do projeto foram planejadas 10 sprints (0 à 9), entretanto o dia da nossa apresentação foi adiantado em uma semana e então foi acordado entre o time que a sprint 8 teria uma duração maior, logo não teremos um sprint 9.

## 9. Quadro de conhecimento Inicial

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/planejamento/quadro_conhecimento_inicial.png)



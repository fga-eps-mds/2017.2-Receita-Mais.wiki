## Histórico de Revisões 

|Data|Versão|Descrição|Autor(es)|
|:---:|:---:|:---:|:---:|
|28/08/2017|0.1|Introdução|Ronyell Henrique|
|28/08/2017|0.2|Processos de Gerenciamento de Tempo|Ronyell Henrique|
|29/08/2017|0.3|Medição do desempenho/ Cronograma|Ronyell Henrique|
|30/08/2017|0.4|Desenho do processo|Marcelo Augusto e João Paulo|
|30/08/2017|1.0|Revisão|Thiago Nogueira|

---

# Sumário

[1. Introdução](#1-introdu%C3%A7%C3%A3o)

* [1.1 Objetivos](#11-objetivos)
  
* [1.2 Referências](#12-refer%C3%AAncias)

[2. Modelo do cronograma do projeto](#2-modelo-do-cronograma-do-projeto)

* [2.1 Abordagem](#21-abordagem)
  
* [2.2 Ferramenta](#22-ferramenta)

[3. Processos de gerenciamento de tempo](#3-processos-de-gerenciamento-de-tempo)

* [3.1 Definir as atividades](#31-definir-as-atividades)
  
* [3.2 Sequenciar as atividades](#32-sequenciar-as-atividades)

* [3.3 Estimar os recursos das atividades](#33-estimar-os-recursos-das-atividades)

* [3.4 Estimar as durações das atividades](#34-estimar-as-dura%C3%A7%C3%B5es-das-atividades)

* [3.5 Desenvolver o cronograma](#35-desenvolver-o-cronograma)

* [3.6 Controlar o cronograma](#36-controlar-o-cronograma)

[4. Medição do desempenho](#4-medi%C3%A7%C3%A3o-do-desempenho)

[5. Cronograma](#5-cronograma)

---

# 1. Introdução

## 1.1 Objetivos 

<p align = "justify">O objetivo deste documento é determinar como será gerenciado o tempo para que o projeto seja concluído no período de tempo disponível. Tem como principal artefato o cronograma estabelecendo como o cronograma será desenvolvido, gerenciado e controlado.</p>

## 1.2 Referências

> PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

# 2. Modelo do cronograma do projeto

## 2.1 Abordagem
<p align = "justify">O cronograma será desenvolvido a partir da < Estrutura Analítica do Projeto > e incluirá as datas previstas para início e conclusão das atividades, responsáveis por cada uma delas e os insumos necessários, ou seja, as dependências necessárias para realização da atividade.</p>

<p align = "justify">As atividades executadas serão registradas e comparadas com o que se foi planejado com a finalidade de agir sobre atrasos ou mudanças, isto é, a interpretação da performance nas atividades será executada para a aplicação do controle de riscos, tentando garantir o desenvolvimento correto do projeto.</p>

## 2.2 Ferramenta
<p align = "justify">A ferramenta utilizada para o desenvolvimento do cronograma foi a ferramenta Gantter. A escolha foi feita em virtude da possibilidade de utilização síncrona, atribuição de precedência entre as atividades e delimitação de recursos necessários para o desenvolvimento da tarefa, além disso, a experiência da equipe com a ferramenta foi um dos fatores para a escolha desta ferramenta.</p>

# 3. Processos de gerenciamento de tempo

![Processo](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_tempo/processotempo.png)

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_tempo/processotempo.png)

## 3.1 Definir as atividades

<p align = "justify">As atividades são definidas tendo como base a Estrutura Analítica do Projeto, onde cada atividade micro se encaixa em alguma das atividades macro. As entregas são subdivididas com o objetivo de serem mais facilmente gerenciáveis, portanto, a EAP tem como objetivo tornar o processo de gerência menos complexo.</p>

<p align = "justify">A organização do cronograma será baseado nas subdivisões geradas através da EAP, logo, as atividades serão alocadas em pacotes de trabalho, estes pacotes de trabalho são representações de valor para o cliente que pode acompanhar o desenvolvimento do projeto.</p>

## 3.2 Sequenciar as atividades

<p align = "justify">As atividades são colocadas em sequência de execução, considerando a ordem precedência e dependência entre as atividades, caso exista alguma. Desta forma, as atividades serão inter-relacionadas para determinar restrições nas datas de execução de cada atividade.</p>

<p align = "justify">Nesse contexto será usada a técnica de cálculo do caminho crítico que objetiva determinar qual a sequenciação de atividades que devem ser feitas para a que o projeto seja concluído obedecendo o prazo estipulado.</p>

## 3.3 Estimar os recursos das atividades

<p align = "justify">A estimativa de recursos para as atividades é feita para identificar quais recursos serão necessários para a realização da atividade, sejam eles materiais, humanos, equipamentos ou suprimentos.</p>

<p align = "justify">No contexto do projeto, entende-se que a utilização de recursos como equipamentos, materiais e suprimentos já estejam implícitos, desta forma, esses recursos não serão explicitados. Apesar disso, serão alocados os recursos humanos para algumas das atividades, mais precisamente quando estes forem recursos fundamentais para a conclusão da atividade.</p>

## 3.4 Estimar as durações das atividades

<p align = "justify">Segundo o PMBOK, a precisão das estimativas de duração de uma atividade pontual pode ser aperfeiçoada considerando-se o seu grau de incerteza e risco. Como a equipe ainda é inexperiente em avaliar durações será utilizada a técnica de revisão e avaliação de programa que usa três estimativas para definir uma faixa aproximada  para duração de atividades.</p>

<p align = "justify">A estimativa de duração de cada atividade será feita a partir da estimativa beta, onde é dada a estimativa mais provável, a estimativa do otimista e a estimativa do pessimista para o cálculo do tempo estimado, que é calculado da seguinte forma:</p>

**Tempo estimado = (Estimativa do Otimista + 4*Estimativa mais Provável + Estimativa do Pessimista)/6**

O tempo estimado será a média das estimativas feitas pelos membros da equipe de Gerência de Projeto.

## 3.5 Desenvolver o cronograma

<p align = "justify">O desenvolvimento do cronograma será feito com após a conclusão dos processos anteriores, consequentemente a elaboração do cronograma será feita fundamentado nestes, bem como a fragmentação dos pacotes, sequenciação, estimativas de tempo e recursos. Portanto, o cronograma tentará dispor do sincronismo para que as atividades sejam feitas de forma paralela.</p>

## 3.6 Controlar o cronograma

<p align = "justify">O desenvolvimento do projeto será monitorado para garantir que as atividades sejam concluídas de acordo com o que foi planejado. O controle será feito com base nos valores definidos pela equipe conforme a tabela abaixo:</p>

|Porcentagem (%)|Descrição|
|:---:|:---:|
|0%|Atividade não iniciada|
|50%|Atividade iniciada|
|100%|Atividade concluída |

<p align = "justify">Existem três situações de entrega de uma atividade, são elas: entrega no período planejado, entrega antecipada e entrega atrasada. Caso a entrega ocorra no período planejado não há nenhuma medida a se tomar.</p>

<p align = "justify">Caso a entrega da atividade aconteça com antecipação, os integrantes responsáveis por esta atividade devem prosseguir no desenvolvimento de outras atividades alocadas a eles, desde que não exista dependência ou precedência de tarefas na qual este foi alocado.</p>

<p align = "justify">Na situação de se entregar a atividade atrasada, a atividade deve ser replanejada, tentando identificar quais as causas do atraso, com a meta de cumprir o prazo final de entrega do projeto. Deve-se tentar alcançar o menor caminho crítico possível com esse replanejamento.</p>

# 4. Medição do desempenho

<p align = "justify">Segundo o PMBOK, gerenciamento do valor agregado (GVA) é uma  metodologia que combina escopo, cronograma, e medições de recursos para avaliar o desempenho e progresso do projeto. Esse método será utilizado para este propósito. O gerenciamento do valor agregado tem como linha de base a variação de prazos (VPR) e índice de desempenho de prazo (IDP).</p>

<p align = "justify">A variação de prazos (VPR) é uma medida de desempenho do cronograma que é expresso pela diferença entre o valor agregado (VA) e o valor planejado (VP), portanto, a variação de prazos será igualado a zero quando o projeto terminar.</p>

**VPR = VA - VP**

<p align = "justify">O índice de desempenho de prazo (IDP) é uma medida de eficiência do cronograma, que pode ser expresso pela razão entre o valor agregado (VA) e o valor planejado (VP).</p>

**IDP = VA / VP**

* IDP > 1, indica que mais trabalho foi executado que o planejado

* IDP = 1, indica que o trabalho executado foi igual ao planejado

* IDP < 1, indica que foi executado menos trabalho que o planejado  

# 5. Cronograma

O cronograma pode ser visto no <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Relat%C3%B3rio-de-Tempo">Relatório de tempo</a>.


------

[1. Indicadores de Qualidade do Processo](#1-indicadores-de-qualidade-do-processo)

* [1.1 Fechamento da _Release_](#11-fechamento-da-release)
* [1.2 _Burndown final_](#12-burndown-final)
* [1.3 Gráfico de _commits_ da _Release_](#13-gr%C3%A1fico-de-commits-da-release)
* [1.4 _Velocity_ final](#14-velocity-final)
* [1.5 Quadros de Conhecimento](#15-quadros-de-conhecimento)
  * [1.5.1 Inicial](#15-quadros-de-conhecimento)
  * [1.5.1 Final](#15-quadros-de-conhecimento)
* [1.6 Retrospectiva da release](#16-retrospectiva-da-release)

[2. Indicadores de Qualidade do Código](#2-indicadores-de-qualidade-do-código)

[3. EVM](#3-evm)
* [3.1 Pontos Planejados x Pontos Adicionados](#31-pontos_planejados_x_pontos_adicionados)
* [3.2 Avaliação da EVM](#32-avaliação_da_EVM)  
* [3.3 Dados](#33-dados)
* [3.4 Gráficos](#34-gr%C3%A1ficos) 

------

## 1. Indicadores de Qualidade do Processo

### 1.1 Fechamento da _Release_

<p align="justify">O fechamento da <i>release</i> pode ser visto de forma detalhada no documento <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Release-Notes-da-Release-II"><i>Release notes</i>.</a></p>

### 1.2 _Burndown_ final

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/resultadoR2/burndownFinal.png)

<p align="justify"></p>

### 1.3 Gráfico de _commits_ da _Release_

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/resultadoR2/commitFinal.png)

### 1.4 _Velocity_ final

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_08/velocity.png)

<p align="justify"></p>

### 1.5 Quadros de Conhecimento

#### 1.5.1 Inicial
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/planejamento/quadro_conhecimento_inicial.png)

#### 1.5.2 Final

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_08/quadro-conhecimento.png)

### 1.6 Retrospectiva da release

<p align="justify">A opiniões, experiências e aprendizados da release pode ser melhor vista no <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Postmortem-Release-II"><i>Postmortem</i>.</p>

## 2. Indicadores de Qualidade do Código

<p align="justify">As métricas de qualidade de código do final da release estão especificadas e analisadas na página <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/M%C3%A9tricas-de-C%C3%B3digo-Sprint-8">Métricas do final da <i>release</i> II</a>. Pode-se perceber que é a mesma análise feita para a sprint 8, pois essa foi a última sprint.</p>

## 3. EVM

<p align="justify">Para a aplicação da EVM no contexto ágil foram feitas adaptações para encaixar nesse contexto. A primeira adaptação é a utilização de pontos de história para o calculo de esforço, diferente de horas trabalhadas que são utilizadas no contexto tradicional.</p>

<p align="justify">Decidimos utilizar o planejamento <i>just-in-time</i>, onde as histórias são planejadas e priorizadas a cada <i>sprint</i>. No entanto, foi feito um <i>road-map</i> inicial onde mostrava uma visão geral do produto mas este não foi, de fato, seguido.</p>

<p align="justify">O custo estava baseado em pontos planejados e pontos adicionados a <i>sprint</i> e pelo motivo de ser <i>just-in-time</i> os pontos planejados da <i>Release</i> e a porcentagem concluída por <i>sprint</i> só será conhecida ao final da <i>Release</i>.</p>

### 3.1 Pontos Planejados x Pontos Adicionados

<p align="justify"><b>Pontos planejados:</b> São pontos das histórias que são planejadas de <i>sprint</i> a <i>sprint</i> durante o planejamento da <i>sprint</i>.</p>

<p align="justify"><b>Pontos adicionados:</b> São pontos das histórias que ficam de dívida das <i>sprints</i> anteriores ou histórias que derivam de outras histórias pelo planejamento equivocado.</p>

### 3.2 Avaliação da EVM

<p align="justify">Observa-se que na especificação adotada o valor planejado(VP) e o custo real(AC) são equivalentes sempre, o que varia é o valor agregado(VA). O valor agregado é variável devido às histórias adicionadas à cada <i>sprint</i>.</p>

<p align="justify">Uma vez que os custos são feitos por <i>sprint</i> e  a variação de prazo é feito com base no período das <i>sprints</i> e estas são <i>time box</i>, a variação de custo(CV) e a variação de prazo(SV) se mantém juntas. Da mesma forma que na <i>Release I</i>, caso a variação de custos(CV) se encontre acima de zero o projeto está com lucro, caso esteja abaixo de zero significa que existe um <i>deficit</i>. No caso da variação de prazo(SV) caso esteja acima de zero significa que o projeto está adiantado, caso esteja abaixo atrasado e caso seja zero o projeto está conforme o planejado.</p>

<p align="justify">O índice de desempenho de custos(IDC) maior que um indica que o custo está mais baixo que o planejado, igual a um indica que está igual ao planejado e caso esteja menor indica que o custo é maior que o planejado. Vale o mesmo para o índice de desempenho de prazo(IDP) mas em relação ao prazo. Assim como na variação de custo(CV) e variação de prazo(SV), o índice de desempenho de custos(IDC) e o índice de desempenho de prazo(IDP) caminham juntos.</p>

### 3.3 Dados

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_08/finaltable.png)

<p align="justify">A EVM completa pode ser acessada na seguinte <a href="https://drive.google.com/open?id=1SyX1g4rAK9uImA_mzjlLp-hB5XSStznp3VyNDKYFOzc">planilha</a>.</p>

### 3.4 Gráficos

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_08/pvacev_sprint8.png)

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_08/cvsv_sprint8.png)

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_08/cpispi_sprint8.png)

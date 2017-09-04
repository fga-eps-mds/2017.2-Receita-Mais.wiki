## Histórico de Revisão

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 01/09/2017 | 0.1 | Criação da estrutura do documento | Ronyell Henrique |
| 01/09/2017 | 0.2 | Introdução|Marcelo Augusto |
| 01/09/2017 | 0.3 | Processo de gerência de riscos|Ronyell Henrique |
| 02/09/2017 | 0.4 | Criação do processo de gerência de riscos | Thiago Nogueira |
| 02/09/2017 | 0.5 | Matriz de prioridades | Ronyell Henrique |
| 03/09/2017 | 1.0 | Documentação dos Riscos / Papéis e Responsabilidades/ Controle dos riscos | Ronyell Henrique |

## 1. Introdução

### 1.1 Objetivos 
O Gerenciamento de Riscos do Projeto se preocupa em identificar os riscos e planejar (no sentido de se preparar) para os riscos potenciais que possam causar algum impacto no projeto. Normalmente as organizações combinam vários destes processos em apenas um passo. 

O mais importante é que todos os riscos sejam identificados, e para aqueles que possam causar grandes consequências (negativas) aos objetivos do projeto, sempre exista uma ação de resposta apropriada que reduza ou elimine o impacto do risco caso ele ocorra ou possa ocorrer. Também devemos nos preocupar aqui em aumentar o impacto ou probabilidade de um risco positivo e da mesma forma, ter uma ação de resposta.

### 1.2 Referências
> PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

> MACEDO, M; SALGADO E. Gerenciamento de risco aplicado ao desenvolvimento de software. 2015. Disponível em: <[http://www.revistasg.uff.br/index.php/sg/article/download/V10N1A13/SGV10N1A13](http://www.revistasg.uff.br/index.php/sg/article/download/V10N1A13/SGV10N1A13)>.

## 2. Processo de Gerência de Riscos

+_Imagem_+

### 2.1 Planejar Gerenciamento de Riscos

O planejamento do gerenciamento de riscos será feito para descrever as como atividades de gerenciamento de riscos serão estruturadas e executadas a durante o projeto. Nesta atividade será descrita a estrutura analítica dos riscos (EAR), definições de escala de impacto, através da matriz de prioridades, formato de documentação dos riscos e como será feito monitoramento e controle que será seguido.

### 2.2 Identificar Riscos

A identificação dos riscos será feita com base nas características observadas na equipe, no escopo do projeto, na tecnologia utilizada e afins. Os riscos serão caracterizados, permitindo que estas sejam analisadas nas atividades seguintes. Alguns métodos utilizados para o reconhecimento dos riscos que serão usados: comparação análoga, determinação de fatores de riscos e o uso da análise SWOT. 

### 2.3 Realizar Análise Qualitativa dos Riscos

A análise qualitativa, que consiste em priorização de risco através da avaliação e combinação de sua probabilidade de ocorrência e impacto, será feita com o auxílio da matriz de probabilidade e impacto. Além disso, a análise será feita com a assistência da estrutura analítica de riscos (EAR).

### 2.4 Realizar Análise Quantitativa dos Riscos 

Após a análise qualitativa dos riscos será feita a análise quantitativa dos riscos, que consiste em avaliar os efeitos da ocorrência do risco no projeto. Essa atividade é importante para que exista uma  relevância maior para as decisões tomadas sobre o projeto.

### 2.5 Planejar Resposta aos Riscos

As respostas ao riscos serão planejadas antes que estes aconteçam, dessa forma essa atividade ocorrerá após a análise dos riscos. Além de planejar a resposta ao risco será necessário planejar quem atuar sobre esse risco, portanto, serão delegados papéis e responsabilidades relacionadas aos riscos. 

### 2.6 Controlar Riscos

Essa atividade será feita para que haja um acompanhamento dos riscos identificados, e caso ocorram, aplicar o que foi planejado na atividade anterior. Essa atividade também é responsável pela identificação de novos riscos, replanejar e avaliar a eficácia do processo de gerenciamento de riscos do projeto.

## 3. Matriz de Prioridades

A matriz de prioridades será utilizada para qualificar os riscos segundo sua prioridade. Dessa forma, a matriz de prioridades utiliza dois atributos: probabilidade, que corresponde a chance de ocorrência do risco, e o impacto, que refere-se ao provável impacto do risco no projeto. Ambas medidas serão estipuladas pela equipe de gerência de projeto levando em consideração custo, escopo, tempo  e qualidade. 

Os subtópicos abaixo especificam como será estimado a prioridade de cada risco e como estes devem ser categorizados. 

### 3.1 Probabilidade

A probabilidade (P) é dado pela estimativa da equipe de gerência. Este atributo verifica a possibilidade de ocorrência com base nos aspectos mais relevantes do projeto.

  |**Probabilidade**   |**Intervalo(%)**  | **Peso**|
  |------------------- |----------------- |----------|
  |Muito Baixa         |De 0% a 20%          |  1|
  |Baixa               |De 21% a 40%        |   2|
  |Média               |De 41% a 60%        |    3|
  |Alta                |De 61% a 80%       |     4|
  |Muito Alta          |De 81% a 100%     |      5|

### 3.2 Impacto

Assim como a probabilidade é dada pela estimativa da equipe de gerência, o impacto é dado, também, pela estimativa da equipe de gerência analisando as principais variáveis do projeto.

  |**Impacto**   |**Descrição**                                       |**Peso**|
  |------------- |--------------------------------------------------- |----------|
  |Muito Baixo   |Quase imperceptível para o projeto                  |1|
  |Baixo         |Emite pouco impacto sobre o projeto                 |2|
  |Médio         |Existe um impacto considerável, mas é recuperável   |3|
  |Alto          |Existe grande impacto no projeto                    |4|
  |Muito Alto    |Impede o prosseguimento do projeto                  |5|


### 3.3 Prioridade

A prioridade é calculada com base no produto entre probabilidade (P)  e o impacto (I). Este atributo determina a ordenação mais indicada para o tomada de decisão relacionada aos riscos do projeto.

 | **P / I**    | Muito Baixo  | Baixo  | Médio   |Alto   |Muito Alto|
 | -------------| -------------| -------| ------- |------ |------------|
 | Muito Baixa |  1            | 2      | 3       |4      |5|
 | Baixa       |  2            | 4      | 6       |8      |10|
 | Média       |  3            | 6      | 9       |12     |15|
 | Alta        |  4            | 8      | 12      |16     |20|
 | Muito Alta  |  5            | 10     | 15      |20     |25|

#### 3.3.1 Nível de Prioridade

| Nível de Prioridade | Intervalo | 
| -------------| -------------|
| Baixa | De 1 a 4 |
| Média | De 6 a 12 |
| Alta | De 15 a 25 |


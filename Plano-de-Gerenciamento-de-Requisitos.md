### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 01/09/2017 | 1.0 | Introdução e Processo de coleta | Marcelo Augusto |
| 01/09/2017 | 1.1 | Descrição das fases do processo de coleta | Marcelo Augusto |
| 01/09/2017 | 1.2 | Processo priorização e fases | Marcelo Augusto |

# Sumário

[1. Introdução](#1-introdu%C3%A7%C3%A3o)

[2. Processo de coleta de requisitos](#2-processo-de-coleta-de-requisitos)

* [2.1 Definir técnicas de elicitação](#21-definir-t%C3%A9cnicas-de-elicita%C3%A7%C3%A3o)
  
* [2.2 Planejar reunião](#22-planejar-reuni%C3%A3o)
  
* [2.3 Elicitar os requisitos](#23-elicitar-requisitos)

* [2.4 Análise e negociação dos requisitos](#24-an%C3%A1lise-e-negocia%C3%A7%C3%A3o-dos-requisitos)

* [2.5 Documentar requisitos](#25-documentar-requisitos)

* [2.6 Validar requisitos](#26-validar-requisitos)

[3. Processo de priorização de requisitos](#3-processo-de-prioriza%C3%A7%C3%A3o-de-requisitos-no-rup)

* [3.1 Elaborar a matriz de rastreabilidade](#31-elaborar-a-matriz-de-rastreabilidade)
  
* [3.2 Priorizar requisitos](#32-priorizar-requisitos)
  
* [3.3 Fazer iteração](#33-fazer-itera%C3%A7%C3%A3o)

[4. Referências](#4-refer%C3%AAncias-bibliogr%C3%A1ficas)

---

# 1. Introdução

<p align="justify">O plano de gerenciamento dos requisitos é um componente do plano de gerenciamento do projeto que vai descrever como os requisitos serão analisados, documentados e gerenciados.</p>

<p align="justify">Esse plano irá fornecer o processo que será usado em todo o processo Coletar os requisitos do plano de gerenciamento de escopo, a fim de definir e documentar as necessidades das partes interessadas.</p>

<p align="justify">Neste plano irão ser detalhados os pontos:</p>

* Processo de coleta de requisitos

* Como as atividades dos requisitos serão planejadas, rastreadas e relatadas;

* Processo de priorização dos requisitos;

* Estrutura de rastreabilidade que reflita que atributos dos requisitos serão capturados na matriz de rastreabilidade.

# 2. Processo de coleta de requisitos

![Processo de coleta de requisitos](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/gerenciamentoRequisitos.png)

<a href="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/gerenciamentoRequisitos.png">Processo de coleta de requisitos - Ampliar Imagem</a>

### 2.1 Definir técnicas de elicitação

<p align="justify">Nesta parte do processo serão definidas as técnicas que serão utilizadas para se fazer a elicitação dos requisitos junto aos <i>steakholders</i>.</p>

### 2.2 Planejar reunião

<p align="justify">Nesta parte do processo será feito o planejamento da reunião, onde serão elaborados os questionários, entrevistas e outros dados necessários de acordo com as técnicas de elicitação escolhidas.</p>

### 2.3 Elicitar Requisitos

<p align="justify">Nesta parte do processo serão aplicada as técnicas de elicitação junto aos <i>steakholders</i> para identificar e entender as necessidades dos usuários com o objetivo de criar uma pré-rastreabilidade para o que posteriormente se transformará em requisitos funcionais e requisitos de qualidade da solução proposta.</p>

### 2.4 Análise e negociação dos requisitos

<p align="justify">Não é raro os clientes e usuários solicitarem mais do que pode ser realizado ou então diferentes steakholders solicitarem requisitos conflitantes, e é para resolver esses problemas que serve esta fase do processo.
Então, com os requisitos elicitados será analisado a consistência dos requisitos com todos os demais, a omissão ou ambiguidade nos mesmos, haverá também a priorização dos requisitos com base nas necessidades dos envolvidos além de haver a negociação do escopo com os envolvidos.</p>

### 2.5 Documentar Requisitos

<p align="justify">Dentro dessa etapa será construído o documento de visão e a matriz de rastreabilidade com os requisitos funcionais, a especificação suplementar descrevendo os requisitos de qualidade, além de ser implementado os protótipos de baixa e alta fidelidade para melhor entendimento do sistema.</p>

### 2.6 Validar Requisitos

<p align="justify">Por fim, haverá a validação dos requisitos que deverá ocorrer junto ao cliente. Onde o mesmo poderá, ou não, aceitar os requisitos e levantar novos requisitos acerca do sistema.</p>

# 3. Processo de priorização de requisitos no RUP

![Processo de priorização de requisitos](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/priorizacao.png)

<a href="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/priorizacao.png">Processo de priorização de requisitos - Ampliar Imagem</a>

### 3.1 Elaborar a matriz de rastreabilidade

<p align="justify">O primeiro passo do processo é realizar a confecção da matriz de rastreabilidade dos requisitos do nosso sistema, artefato que irá auxiliar o time a ter uma visão de todos os requisitos do sistema, assim como de onde cada um deles veio.</p>

A matriz de rastreabilidade seguirá o modelo abaixo:

* P = Problema
* N = Necessidade
* C = Característica
* R = Requisito
* UC = User Case ou Caso de Uso

<p align="justify">Onde cada problema pode resultar em uma ou mais necessidades, que pode resultar em uma ou mais características, que pode resultar em um ou mais requisitos que por fim, pode resultar em um ou mais casos de uso.</p>

![Exemplo matriz de rastreabilidade](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/exemplo-matriz.png)

<a href="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/exemplo-matriz.png">Exemplo matriz de rastreabilidade - Ampliar Imagem</a>

<p align="justify">Também será feito uma tabela de descrição de cada elemento da matriz de rastreabilidade seguindo o formato:</p>

| <b>ID</b> | <b>Descrição</b> |
| :---: | :---: |
| P1 | O problema um é... |
| P2 | O problema dois é... |

### 3.2 Priorizar Requisitos

<p align="justify">Nesta fase do processo ocorre a priorização. A priorização será feita pela equipe de gerência do projeto tomando como base a matriz de rastreabilidade. Após ser feita a priorização dos requisitos, os mesmos serão detalhados pela equipe de desenvolvimento.</p>

### 3.3 Fazer iteração

<p align="justify">Nesta fase irá ocorrer a iteração da metodologia de desenvolvimento, ao final desta iteração pode haver ou não uma repriorização dos requisitos com base nos resultados e mudanças obtidas durante a iteração.</p>

# 4. Referências Bibliográficas

> <p align = "justify"> PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - _EUA: Project Management Institute_, 2013.</p>

> <p align = "justify">ANGELO, Paulo. Dissertação de engenharia de requisitos, disponível em: <a href="http://www2.dbd.puc-rio.br/pergamum/tesesabertas/0521479_08_cap_02.pdf">Dissertação</a>, acesso em: 01 de setembro de 2017. </p>

> <p align = "justify">GitHub, Trezentos - Disponível em: <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Plano-de-Gerenciamento-dos-Requisitos">Plano de Gerenciamento de Requisitos</a>. Acessado em: 31 de agosto de 2017.</p>
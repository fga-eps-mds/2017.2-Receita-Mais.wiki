# Histórico de Revisão

|    Data    | Versão |        Descrição        |       Autor     |
|:----------:|:------:|:-----------------------:|:---------------:|
|  |  1.0   |  Adição das técnicas de elicitação utilizadas  |  Marcelo Augusto  |
|  |  1.1   |  Adição da documentação dos casos de uso  |  Marcelo Augusto  |
|  |  1.2   |  Adição da priorização dos casos de uso  |  Marcelo Augusto  |
|  |  1.3   |  Adição do planejamento para o questionário  |  Marcelo Augusto  |
|  |  1.4   |  Adição do planejamento para a prototipação  |  Marcelo Augusto  |
|  |  1.5   |  Adição da matriz de pré-rastreabilidade dos requisitos  |  Marcelo Augusto  |
|  |  1.6   | Adição da matriz de rastreabilidade vertical | Marcelo Augusto |


# Índice

# 1. Introdução

<p align="justify">O relatório dos requisitos é um artefato que é necessário para auxiliar o plano de gerenciamento de requisitos, relatando quais as decisões de projeto acerca dos requisitos foram tomadas no decorrer do projeto, decisões que ajudarão a analisar, documentar e gerenciar os requisitos.</p>

# 2. Técnicas de elicitação utilizadas

<p align="justify">A escolha de técnicas de elicitação varia em relação a vários fatores, como tipo da aplicação, habilidade da equipe, contexto, escala do problema, tecnologia usada, etc. A combinação de técnicas ajuda a diminuir riscos relacionados ao projeto, onde pontos fracos de uma técnica podem ser supridas por uso de outra técnica que a complemente. Dessa forma foram selecionadas três técnicas: entrevista, <i>brainstorming</i> e prototipação. As técnicas serão utilizadas de forma conjunta, quando necessário.</p>

### 2.1 Entrevista

<p align="justify">O objetivo da entrevista é o entendimento do problema. É necessário conhecer o cliente, quem serão os usuários e quais são as necessidades antes de propor soluções aos <i>stakeholders</i>. Nesta técnica foram aplicadas questões livres de contexto nos primeiros contatos com o cliente.</p>

<p align="justify">A técnica exige que haja uma definição prévia de assuntos ou roteirização dos temas a serem debatidos durante a entrevista, para que não haja desvio de foco e desperdício de tempo, questões essas que foram definidas na fase planejar reunião do processo de coleta de requisitos, também é importante a documentação das respostas às indagações durante a entrevista.</p>

<p align="justify">A técnica de entrevista foi escolhida por ter como característica o entendimento do real problema dos usuários. Ela nos dá uma compreensão global sobre o que os stakeholders fazem.</p>

<p align="justify">Não somente objetiva a percepção global mas funciona para obter informações sobre aspectos específicos. A técnica será usada como primeiro contato com o cliente e para obtenção de informações específicas sobre os requisitos.</p>

### 2.2 _Brainstorm_

<p align="justify">O <i>brainstorming</i> é uma técnica baseada na criatividade onde são reunidos os <i>stakeholders</i> e coletados ideias durante algum período de tempo sem nenhuma crítica ou debate. Os participantes podem desenvolver ideias de outros participantes ou criar novas ideias, normalmente as ideias são registradas em uma lousa ou em papel.</p>

<p align="justify">Após a fase de sugestões as ideias serão processadas e analisadas, assim elas serão discutidas com todo o grupo onde algumas serão escolhidas e priorizadas. A estimulação da criatividade é uma das consequências do <i>brainstorming</i> que induz a participação dos <i>stakeholders</i> durante todo o seu ciclo.</p>

<p align="justify"><i>Brainstorming</i> foi escolhido para suprir a necessidade de cooperação entre os <i>stakeholders</i> e desenvolver a criatividade em relação aos requisitos. O <i>brainstorming</i> é uma técnica criativa e tem a capacidade de desenvolver requisitos inovadores com o intuito de projetar uma visão inicial do sistema.</p>

### 2.3 Prototipação

<p align="justify">A técnica de prototipação baseia-se na implementação de parte do sistema para auxiliar os próprios desenvolvedores e clientes para que ambas as partes entendam melhor os requisitos do sistemas. Os protótipos podem ser construídos em diversas situações, como por exemplo, encontrar requisitos funcionais adicionais e validação de requisitos.</p>

<p align="justify">Existem dois grandes benefícios nesta técnica, o primeiro refere-se às necessidades confusas onde a prototipação tenta esclarecê-las e o segundo relaciona-se às novas necessidades que podem ser encontradas.</p>

<p align="justify">A prototipação pode melhorar o entendimento de necessidades confusas, desse modo a prototipação visa desenvolver requisitos definidos anteriormente ou estabelecer novos requisitos, por esse aspecto a prototipação foi selecionada. Outro motivo pelo qual a prototipação foi escolhida é a oportunidade de validação de requisitos com o cliente, por essa característica a prototipação será usada após o <i>brainstorming</i>.</p>

# 3. Planejamento das reuniões

### 3.1 Planejamento para a entrevista

<p align="justify">Para a entrevista, foi elaborado uma série de perguntas a serem feitas para o cliente:</p>

<p align="justify"><b>Perguntas para elicitar requisitos do sistema</b></p>

1. O que seria o projeto?
2. Qual a motivação da criação do sistema? Por que? Por que? ...
3. Onde e por quem o sistema será utilizado?
4. O que, se existe, facilita ou dificulta o seu trabalho?
5. Em que plataformas esse sistema será utilizado?
6. Qual a base de dados, se existe, será usada?
7. Qual o nome do projeto?

<p align="justify"><b>Avaliando Necessidades (needs) de Segurança, Desempenho e Suportabilidade</b></p>

1. Existem requisitos especiais de licenciamento?
2. Quais são suas expectativas sobre a segurança?
3. Quais são suas expectativas sobre o desempenho?
4. O sistema deverá funcionar todos os dias da semana?
5. Existe algum requisito legal, de regulação ou de padronização que deva ser atendido?
6. Existe alguma identidade visual a ser seguida?

<p align="justify">Juntamente com a entrevista poderá ser utilizado um <i>brainstorm</i>, ou seja, conforme o cliente for respondendo as perguntas ele pode ir dando novas ideias acerca do desenvolvimento do projeto, e após as suas ideias serem exploradas a equipe de elicitação verá quais outras perguntas do questionário acima foram respondidas e dará continuidade com as perguntas até então não respondidas.</p>

### 3.2 Planejamento para a prototipação

<p align="justify">Foi elaborado um <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Prot%C3%B3tipo-de-Baixa-Fidelidade">protótipo de baixa fidelidade</a>, com o intuito de auxiliar o time de desenvolvimento no desenvolvimento do protótipo de alta fidelidade.</p>

<p align="justify">Após a elaboração do protótipo de baixa fidelidade foi elaborado a <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Prot%C3%B3tipo-de-Alta-Fidelidade-V1">primeira versão do protótipo de alta fidelidade </a>, que foi levada para ser validada juntamento com o cliente.</p>

<p align="justify">Após a validação da primeira versão do protótipo de alta fidelidade, foi elaborado a <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Prot%C3%B3tipo-de-Alta-Fidelidade-V2">segunda versão do protótipo de alta fidelidade</a>, seguindo os apontamentos dados pelo cliente acerca da versão inicial.</p>

# 4. Elicitação dos Requisitos

<p align="justify">Nesta parte serão expostos de onde cada requisito surgiu, ou seja, a sua pré-rastreabilidade.</p>

|    Requisito    | Entrevista |        <i>Brainstorm</i>        |       Prototipação     |
|:----------:|:------:|:-----------------------:|:---------------:|
|Gerenciar e manter usuários.|<b>X</b>|||
|Facilitar a prescrição de medicamentos e exames.|<b>X</b>|<b>X</b>|<b>X</b>|
|Facilitar a realização de orientações quanto ao que foi prescrito a seus pacientes.|<b>X</b>|<b>X</b>||
|Otimizar o tempo gasto pelo usuário profissional da saúde.|<b>X</b>|<b>X</b>||
|Disponibilizar ao profissional da saúde as informações referentes a cada paciente.|<b>X</b>|<b>X</b>||
|Possibilitar ao profissional da saúde a criação de um padrão personalizado de receita.|<b>X</b>|<b>X</b>|<b>X</b>|
|Permitir a realização de pesquisas sobre medicamentos, exames e receitas prescritas por outros profissionais.|<b>X</b>|||
|Dar ao profissional de saúde a possibilidade de marcar como favoritas receitas já prescritas.|<b>X</b>|<b>X</b>|<b>X</b>|
|Permitir que o profissional de saúde convide pacientes para ter acesso à plataforma e participe do círculo de comunicação.|<b>X</b>|||
|Oferecer suporte aos pacientes, com possibilidade de gerar feedbacks sobre atendimentos, medicações e comunicação direta entre os profissionais de saúde e paciente.|<b>X</b>||<b>X</b>|
|Garantir o acompanhamento de todas as receitas por parte dos pacientes.|<b>X</b>|<b>X</b>|<b>X</b>|
|Permitir que o paciente envie exames ao profissionais de saúde, de acordo com o que se fizer necessário.|<b>X</b>||<b>X</b>|

# 5. Documentação dos Requisitos

<p align="justify">Os requisitos do projeto foram documento no <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Documento-de-Vis%C3%A3o#5-recursos-do-produto">Documento de visão</a> e na matriz de rastreabilidade vertical do projeto mostrada abaixo:</p>

### 5.1 Matriz de rastreabilidade

<p align="justify">Foram levantados três problemas principais de acordo com as técnicas de elicitação utilizadas junto ao cliente, e a partir dos problemas foram levantadas as necessidades, características, requisitos e por fim os casos de uso. Segue abaixo a rastreabilidade de cada um dos problemas.</p>

![Problema 1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/matrizp1.png)

![Problema 2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/matrizp2.png)

![Problema 3](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/matrizp3.png)

Para visualizar a matriz completa <a href="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_req/matriz.png">clique aqui</a>.

# 6. Priorização dos requisitos

Os casos de uso priorizados para a Release 1 foram:

### 6.1 <a name="2.1">[UC01 - Manter Profissional da Saúde](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/UC01----Manter-Profissional-da-Sa%C3%BAde)</a>

### 6.2 <a name="2.2">[UC02 - Manter Paciente](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/UC02-Manter-Paciente)</a>

### 6.3 <a name="2.3">[UC03 - Realizar Login](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/UC03-Realizar-login)</a>
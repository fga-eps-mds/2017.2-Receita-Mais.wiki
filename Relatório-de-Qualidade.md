### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 23/09/2017 | 1.0 | Adição dos resultados da primeira Coleta | Marcelo Augusto |
| 23/09/2017 | 1.1 | Adição das análises da primeira Coleta | Marcelo Augusto|
| 23/09/2017 | 1.2 | Adição do dicionário | Marcelo Augusto|

---

# 1. Introdução

<p align = "justify">Este relatório técnico tem como principal objetivo apresentar as medições feitas e análises propostas, anteriormente, no plano de medição.</p>

# 2. Dicionário

* AMCC - Complexidade ciclomática média de McCabe.
* LOC - Linhas por classe.
* AMLOC - Linhas por método
* CD - Densidade de comentários
* NLM - Métodos por classe

# <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Coleta-I">Coleta 1</a>

<p align = "justify">Na release 1, em detrimento da metodologia só foram coletados as métricas em relação ao <b>Objetivo 02 (Código Fonte)</b> do plano de qualidade pelo motivo de que as métricas do <b>Objetivo 01 (Equipe do Projeto Receituário Médico (GPP/MDS))</b> são feitas através de artefatos que serão coletados apenas no desenvolvimento  ágil.</p>

## 3.1 Resultados

* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/amccdevel1.png)

<p align = "justify">Complexidade ciclomática é o número de caminhos independentes que um software pode seguir em sua execução, logo quanto menos caminhos independentes mais manutenível é o <i>software</i>.</p>

<p align = "justify">Como pode ser visto na tabela acima, a maior parte das classes está em um nível <b>EXCELENTE</b>, entretanto temos mais uma vez as classes <i>UserForm</i>, <i>PatienteForm</i> e <i>UpdateUserForm</i> em um nível preocupante. Como já dito na análise da métrica AMLOC estas classes devem ser refatoradas, refatorando os métodos responsáveis por essa complexidade, na tentativa de o dividir em outros métodos, dando menos responsabilidade e evitando o uso de grandes estruturas de decisão.</p>

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/locdevel1.png)

<p align = "justify">A quantidade de linhas por classe, em detrimento da pouca complexidade das funcionalidades até então, não há problemas e todas estão no nível <b>ÓTIMO</b> que nos diz que as classes estão com poucas responsabilidades. Conforme o <i>software</i> for crescendo é preciso ter mais atenção nessa métrica.</p>

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/amlocdevel1.png)

<p align = "justify">Quanto mais atómico um método, mais fácil será fazer manutenção e testas os mesmos. Quando se encontram métodos em que o nível seja considerado <b>Regular</b> ou <b>Preocupante</b> a ação a ser tomada conforme o  <a href="https://github.com/FGA-MED/MedeMais_2017-2/wiki/M%C3%A9tricas#m%C3%A9tricas-objetivo-02-c%C3%B3digo-fonte">plano de qualidade</a> é refatorar os métodos da classe em questão, dividindo-o em funções atômicas para que eles se tornem mais manuteníveis.</p>

<p align = "justify">Entretanto, ao se analisar as classes <i>UserForm</i>, <i>PatienteForm</i> e <i>UpdateUserForm</i> pode-se perceber que a quantidade de linha dessas classes crescem conforme a quantidade de dados que serão utilizadas para se cadastrar o usuário ou paciênte crescem. Mas ainda dá para se enxergar alguns pontos passíveis de refatoração.</p>

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/cddevel1.png)

<p align = "justify">O código também é um documento do projeto, portanto, deve ser legível. Considerando que a linguagem é de tipagem dinâmica os comentários são muito importantes para o entendimento do mesmo.</p>

<p align = "justify">Mais uma vez, em detrimento da falta de experiência da equipe de desenvolvimento (MDS), a quantidade de comentários foi extremamente preocupante em boa parte das classes. Conforme especificado no <a href="https://github.com/FGA-MED/MedeMais_2017-2/wiki/M%C3%A9tricas#m%C3%A9tricas-objetivo-02-c%C3%B3digo-fonte">plano de qualidade</a> cabe-se definir para a <i>Release 2</i> uma política de aceitação de das funcionalidades apenas quando o mesmo estiver bem documentado, ou seja, com uma quantidade satisfatório de comentários por clase.</p>

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/nlmdevel1.png)

<p align = "justify">Ao se coletar a métrica de número de métodos por classe, pode-se ver que todas as classes tem um resultado <b>ÓTIMO</b>, assim como indicado na métrica LOC elas estão tendo uma responsabilidade única conforme o desejado.</p>

* **Duplicação de código**

<p align = "justify">Para a ferramenta utilizada <i>(CodeClimate)</i> um código é duplicado quando a massa é maior ou igual 32, ela é calculada pela arvore sintática que vai vendo se existe ou não similaridade.</p>

<p align = "justify">Existem dois tipos de código duplicado, os idênticos e o similares(mesma estrutura, mas o conteúdo em si é diferente).</p>

![Duplicação1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/duplication1devel1.png)

![Duplicação2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/duplication2devel1.png)

![Duplicação3](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/duplication3devel1.png)

<p align = "justify">Durante o desenvolvimento inicial de sistemas por equipes menos experiêntes é muito comum haver duplicação de códigos, como pode ser visto nas fíguras acima. Foram encontradas <b>QUATRO</b> ocorrências de duplicação de código sendo que duas delas estão em uma classe já considerada problemática em relação as métricas AMLOC e AMCC, ou seja, pode-se melhorar tanto a métrica de AMLOC quanto a métrica de CD refatorando a classe <i>UserForm</i>.

<p align = "justify">A providência a ser tomada é modularizar classes em que se encontram essas duplicidades, ou seja, deve-se deve-se refatorar o código fonte seguindo o princípio <i>Do not Repeat Yourself</i> (DRY), conforme especificado no 
<a href="https://github.com/FGA-MED/MedeMais_2017-2/wiki/M%C3%A9tricas#m%C3%A9tricas-objetivo-02-c%C3%B3digo-fonte">plano de qualidade</a>.</p>

* **Cobertura**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coberturadevel1.png)

<p align = "justify">Durante o desenvolvimento dos casos de uso na primeira iteração de desenvolvimento, em função da falta de conhecimento do time de desenvolvimento (MDS), não foram cobrados que os mesmos fizessem testes automatizados para a aplicação. Em função disso a cobertura do código está em 0%, que é considerado uma situação <b>MUITO CRÍTICA</b> quando se trata do desenvolvimento de um <i>software</i>.</p>

<p align = "justify">Entretanto, esta foi uma situação planejada no começo da iteração, pois após a iteração de desenvolvimento dos casos de uso, haverá uma refatoração do código e teste dos mesmo, previdência esta definida no <a href="https://github.com/FGA-MED/MedeMais_2017-2/wiki/M%C3%A9tricas#m%C3%A9tricas-objetivo-02-c%C3%B3digo-fonte">plano de qualidade</a>, com o auxilio da equipe de GPP antes da entrega da <i>Release</i> 1 e serão coletadas as métricas novamente após esta refatoração.</p>


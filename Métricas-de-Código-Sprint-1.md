---

<p allign="justify">Ao contrário da <i>sprint</i> passada, na <i>sprint</i> 1 houve o acréscimo de novas funcionalidades. Portanto, o acréscimo de novas classes  proporcionando um aumento relativamente grande em relação a iteração anterior. Além disso foram observadas algumas pendência técnicas muito relacionadas ao entendimento e complexidade do código fonte. No geral, as métricas ao final dessa <i>sprint</i> se mostraram de forma mais coesa em comparação com as iterações anteriores. Em contrapartida com essa afirmação algumas outras se mostraram com uma leve queda, como a cobertura de código.</p>

---

## Resultados

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/loc.png)

<p align="justify">O LOC da grande maioria das classes permanece Ótimo, seguindo os parâmetros utilizados. Excetua-se a classe de validação dos campos referentes ao usuário <i>UserValidator</i> que apresenta um LOC considerado BOM, não é necessário nenhum tipo de intervenção pois a métrica indica uma provável facilidade de manutenibilidade do código fonte, mesmo piorando um pouco.</p>

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/amloc.png)

<p align="justify">A métrica de AMLOC mostrou-se mais coerente ao final dessa <i>sprint</i>. Observa-se, pela tabela acima que classes que estavam sobrecarregadas, com média de muitas linhas por método, foram refatoradas como as classes <i>HealthProfessionalForm</i> e <i>PatientForm</i>, as validações foram transferidas para outras classes.</p>
<p align="justify">Assim como as classes <i>HealthProfessionalForm</i> e <i>PatientForm</i> outras classes se encontram em nível REGULAR, não é necessário ações de controle sobre essas classes, todavia é necessário uma atenção para que estas não se tornem muito complexas nas próximas iterações.</p>

* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/amcc.png)

<p align="justify">A métrica AMCC, assim como a métrica AMLOC, se mostrou mais aceitável. As classes críticas da <i>sprint</i> anterior foram refatoradas, como citado acima, as validações foram transferidas das classes de formulários para classes de validação.</p>
<p align="justify">A classe <i>HealthProfessionalForm</i> caiu de TRINTA para UM de AMLOC, representando maior manutenibilidade em relação a iteração passada, de forma semelhante as duas outras classes cŕiticas <i>PatientForm</i> e <i>UpdateUserForm</i> se mostraram também mais manuteníveis nesse quesito. Como foi transferido a responsabilidade de validação para classes de validação,estas se encontram com valores mais altos de Complexidade ciclomática, no entanto bem mais aceitáveis que as classes vistas na <i>sprint</i> precedente.
 Não necessitando de intervenções, apenas um acompanhamento mais atencioso.</p>

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/cd.png)

<p align="justify">Essa métrica se mostrou mais aceitável em relação as <i>sprints</i> passadas. Foi inserido em algumas das classes do tipo <i>docstring</i> que documentam melhor o código fonte. Tal como a iteração passada vale ressaltar a que algumas dessas classes são muito pequenas e os integrantes do grupo julgaram não necessitar de comentários.<p>

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/nlm.png)

<p align="justify">As classes continuam com um número ótimo de métodos. Verifica-se uma alta coesão e provavelmente uma alta granularidade das classes e, provavelmente, um relevante índice de manutenibilidade do código fonte.<p>

* **Duplicação de código**

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/duplication01.png)

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/duplication02.png)

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/duplication03.png)

* **Cobertura**

![CR1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/coverage.png)

![CR3](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/coveragecritic.png)

<p align="justify"> Com a adição de novas funcionalidades relacionadas a autenticação dos usuários que englobam requisições de e-mail a cobertura do código decresceu em torno de 1% em relação a iteração anterior, muito pelo fato da falta de conhecimento da equipe em "mockar" tal requisição. Dessa forma alguns arquivos arquivos,como confirmpasswordview.py, resetpasswordview e loginview , relacionados a essa funcionalidade não conseguiram atingir o valor esperado.</p>
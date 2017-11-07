---

<p align="justify"></p>

---

## Resultados

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_04/loc_sprint4.png)

<p align="justify">O LOC da grande maioria das classes permanece Ótimo, seguindo os parâmetros utilizados. Excetua-se a classe de criação da prescrição na <i>view</i> <i>CreatePrescriptionView</i> que apresenta um LOC considerado REGULAR, sendo necessário ter uma atenção maior à mesma. É aconselhado que o time dê uma revisada na mesma, para caso enxergue alguma funcionalidade que não deva pertencer a classe. </p>

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_04/amloc_sprint4.png)

<p align="justify">A métrica de AMLOC mostrou-se coerente ao final dessa <i>sprint</i>. Pode ser observado algumas classes com um nível REGULAR, ou seja, que precisa de uma atenção maior conforme o decorrer das próximas <i>sprints</i>. Dessas classes julgadas como REGULAR, temos a <i>ComposeView</i> que por conta de se ter muitos atributos para serem inicializados ao se criar uma mensagem, teve um acréscimo na métrica, e a <i>ConfirmPasswordForm</i> que por mais que a métrica aponte o resultado 24 para a mesma, esse número é acrescido por conta de algumas variáveis da classe que não são colocadas em métodos, se formos contar as linhas da classe realmente, teriamos um AMLOC de 9.</p>

<p align="justify">Por fim, vale ressaltar que o time vem mantendo um nível BOM ou ÓTIMO no restante das classes.</p>

* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_04/amcc_sprint4.png)

<p align="justify">A métrica AMCC, assim como a métrica AMLOC, se mostrou mais aceitável. As classes críticas da <i>sprint</i> anterior foram refatoradas, como citado acima, as validações foram transferidas das classes de formulários para classes de validação.</p>
<p align="justify">A classe <i>HealthProfessionalForm</i> caiu de TRINTA para UM de AMLOC, representando maior manutenibilidade em relação a iteração passada, de forma semelhante as duas outras classes cŕiticas <i>PatientForm</i> e <i>UpdateUserForm</i> se mostraram também mais manuteníveis nesse quesito. Como foi transferido a responsabilidade de validação para classes de validação,estas se encontram com valores mais altos de Complexidade ciclomática, no entanto bem mais aceitáveis que as classes vistas na <i>sprint</i> precedente.
 Não necessitando de intervenções, apenas um acompanhamento mais atencioso.</p>

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_04/cd_sprint4.png)

<p align="justify">Essa métrica se mostrou mais aceitável em relação as <i>sprints</i> passadas. Foi inserido em algumas das classes do tipo <i>docstring</i> que documentam melhor o código fonte. Tal como a iteração passada vale ressaltar a que algumas dessas classes são muito pequenas e os integrantes do grupo julgaram não necessitar de comentários.<p>

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_04/nlm_sprint4.png)

<p align="justify">As classes continuam com um número ótimo de métodos. Verifica-se uma alta coesão e provavelmente uma alta granularidade das classes e, provavelmente, um relevante índice de manutenibilidade do código fonte.<p>

* **Duplicação de código**


* **Cobertura**

![CR1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_04/coverage_sprint4.png)

<p align="justify"> Com a adição de novas funcionalidades relacionadas a autenticação dos usuários que englobam requisições de e-mail a cobertura do código decresceu em torno de 1% em relação a iteração anterior, muito pelo fato da falta de conhecimento da equipe em "mockar" tal requisição. Dessa forma alguns arquivos arquivos,como confirmpasswordview.py, resetpasswordview e loginview , relacionados a essa funcionalidade não conseguiram atingir o valor esperado.</p>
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

<p align="justify">O time vem mantendo um nível BOM ou ÓTIMO nesta métrico na maior parte das classes. Temos duas classes com o nível REGULAR, entretanto esse nível é obtido pela natureza dos métodos de validação, que tem um nível de complexidade ciclomática maior.</p>

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_04/cd_sprint4.png)

<p align="justify"><p>

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_04/nlm_sprint4.png)

<p align="justify">As classes continuam com um número ótimo de métodos. Verifica-se uma alta coesão e provavelmente uma alta granularidade das classes e, provavelmente, um relevante índice de manutenibilidade do código fonte.<p>

* **Duplicação de código**


* **Cobertura**

![CR1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_04/coverage_sprint4.png)

<p align="justify"> O time de desenvolvimento vem mantendo um ótimo nível de cobertura de teste durante toda a <i>Release</i> II, isso se dá por conta do critério de pronto adotado nas histórias onde uma história só pode ser aceita se mantiver a cobertura de código anterior. Entretanto podemos ver ainda algumas classes com o nível de cobertura bem pequeno <i>ConfirmPasswordView</i> e <i>UpdatePasswordView</i>, isso se dá por conta da dificuldade que a equipe vem tendo em testar a requisição de <i>email</i>.</p>
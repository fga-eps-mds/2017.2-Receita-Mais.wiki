---

<p align="justify">Como ocorreu na sprint <i>sprint</i> passada, na <i>sprint</i> 2 houve o acréscimo de novas funcionalidades. Portanto, o acréscimo de novas classes  proporcionando um aumento relativamente grande em relação a iteração anterior. Além disso foram observadas algumas pendência técnicas muito relacionadas ao entendimento e complexidade do código fonte. No geral, as métricas ao final dessa <i>sprint</i> se mostraram de forma mais coesa em comparação com as iterações anteriores. Em contrapartida com essa afirmação algumas outras se mostraram com uma leve queda, como a cobertura de código.</p>

---

## Resultados

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_02/loc.png)

<p align="justify">O LOC da grande maioria das classes permanece em Excelente, seguindo os parâmetros utilizados. Excetua-se a classe de validação dos campos referentes ao usuário <i>UserValidator</i> que apresenta um LOC considerado BOM, não é necessário nenhum tipo de intervenção pois a métrica indica uma provável facilidade de manutenibilidade do código fonte, mesmo piorando um pouco.</p>

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_02/amloc.png)

<p align="justify">Assim como as classes <i>HealthProfessionalForm</i> e <i>PatientForm</i>, que as classes continuam a se encontram em nível REGULAR, não é necessário ações de controle sobre essas classes, todavia é necessário uma atenção para que estas não se tornem muito complexas nas próximas iterações.</p>

* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_02/amcc.png)

<p align="justify">A métrica AMCC, assim como a métrica AMLOC, se mostrou mais aceitável. As classes críticas da <i>sprint</i> anterior foram refatoradas, como citado acima, as validações foram transferidas das classes de formulários para classes de validação.</p>

<p align="justify">Grande parte das classes do sistema encontram-se na classificação Excelente quando refere-se a métrica AMCC.Porém duas classes necessitam de mais atenção pois se enquadram na classificação regular, sendo estas: <i>CustomExamValidator</i> e <i>HealthProfessionalValidator</i>.</p>

<p align="justify">Porém mesmo ambas se enquadrando nessa classificação, as duas não representam um grande perigo para o projeto por ter seus problemas conhecidos pela equipe de desenvolvimento, e uma melhor solução não foi encontrada para resolver o problema até o momento.</p>

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_02/cd.png)

<p align="justify">Essa métrica se mostrou mais aceitável em relação as <i>sprints</i> passadas. Foi inserido em algumas das classes do tipo <i>docstring</i> que documentam melhor o código fonte. Tal como a iteração passada vale ressaltar a que algumas dessas classes são muito pequenas e os integrantes do grupo julgaram não necessitar de comentários.<p>

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_02/nlm.png)

<p align="justify">As classes continuam com um número ótimo de métodos. Verifica-se uma alta coesão e provavelmente uma alta granularidade das classes e, provavelmente, um relevante índice de manutenibilidade do código fonte.<p>

* **Duplicação de código**
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_02/codeclimate.png)

* **Cobertura**
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_02/cobertura.png)

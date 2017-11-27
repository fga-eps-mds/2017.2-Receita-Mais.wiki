---

---

## Resultados

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/loc.png)

<p align="justify">O LOC da grande maioria das classes permanece Ótimo, seguindo os parâmetros utilizados. Excetua-se a classe de validação dos campos referentes ao usuário <i>UserValidator</i> que permanece com um LOC considerado BOM, não é necessário nenhum tipo de intervenção pois a métrica indica uma provável facilidade de manutenibilidade do código fonte, mesmo piorando um pouco.</p>

<p align="justify">A única classe com problema é a <i>CreatePrescriptionView</i>, ela apresenta um nível preocupante, no entanto é observado que ela é o <i>core</i> da aplicação e por isso é uma classe que tende a ser, relativamente, maior que as demais.</p>

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/amloc.png)

<p align="justify">A métrica de AMLOC se manteve da mesma forma da <i>sprint</i> anterior. Sendo que grande parte das classes que estão em nível REGULAR são responsáveis por validação de campos de formulários. Recomeda-se, que as demais classes, como as <i>views</i> relacionadas ao chat sejam revistas para que não se tornem um gargalo para a aplicação.</p>

* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/amcc.png)

<p align="justify">A métrica AMCC permanece em nível BOM sendo que as classes que apresentam um nível REGULAR são aquelas, que assim como na métrica anterior, responsáveis pela validação dos campos de formulários, utilizando vários caminhos para que se possa verifica os campos.</p>

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/cd.png)

<p align="justify">Após uma análise de aplicações relacionadas a tecnologia utilizada temos uma conclusão simples: Não existe uma quantidade ideal de comentários por classe. Analisando duas aplicações, apenas as classes, django e flask não é possível concluir qual o nível de comentários recomendados.</p>


![django](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/django-cd.png)

![flask](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/flask-cd.png)

<p>Os resultados da submissão tanto do django quanto do flask se encontram no seguinte link: <a href=""https://drive.google.com/open?id=1blnjj15NzaQG77yA0UJsL7blWUp9MEDbd17LTsSaiAY>https://drive.google.com/open?id=1blnjj15NzaQG77yA0UJsL7blWUp9MEDbd17LTsSaiAY</a>.</p>

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/nlm.png)

<p align="justify">As classes continuam com um número ótimo de métodos. Verifica-se uma alta coesão e provavelmente uma alta granularidade das classes e, provavelmente, um relevante índice de manutenibilidade do código fonte.

</p>

* **Cobertura**

![CR1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/coverage.png)

![CR3](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/coveragecritic.png)

<p align="justify">O projeto continua com um nível de cobertura de código aceitável para a entrega. Logo, o time continua mantendo o nível de cobertura de testes ótimo. Porém existem alguns arquivos continuam com nível crítico de cobertura como confirmpasswordview.py e resetpasswordview.py , relacionados ao uso de e-mail essa funcionalidade não conseguiram atingir o valor esperado.</p>
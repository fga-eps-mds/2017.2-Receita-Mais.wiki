---

<p align="justify"> As métricas de código em sua maioria se mantiveram de forma aceitável durante essa <i>sprint</i>. No entanto, algumas das métricas em classes específicas foram de BOM para PÉSSIMO, muito por conta dos módulos serem muito importantes e agirem como uma fachada reunindo muitas responsabilidades. A densidade de código continua sendo o maior gargalo das métricas listadas.</p>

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

<p align="justify">No django o máximo de densidade de comentário encontrado foi de 85.71%, muito além dos 20% que era recomendado. A média é de 16.05% o que não oferece dados muito exatos pelo fato de o desvio padrão estar em torno de 18%, também foi encontrado o ponto central dessa medida em 10.6%, isso não significa que as classes que estejam nos 50% inferior a estejam com densidade de comentários baixa.</p>

<p align="justify">Por fim, utilizando a escala definida anteriormente temos os seguintes dados: 48.92% das classes analisadas estão abaixo do nível de 10%, portanto se encontram em nível crítico, 12.38% se encontram entre 10% e 20% e 36.25% possuem densidade maior ou igual a 20%. Uma observação relevante é que 40% das classes analisadas estão com 0% de comentários. Dessa forma, a partir dos dados coletados sobre código, este estaria comprometido.</p>

![flask](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/flask-cd.png)

<p align="justify">No flask o máximo de densidade de comentário encontrado foi de 75.00%, bem mais que os 20% que era recomendado. A média é de 30.10% o que não oferece dados muito exatos pelo fato de o desvio padrão estar em torno de 21%, também foi encontrada uma mediana de 30.23%, isso não significa que as classes que estejam nos 50% inferior a estejam com densidade de comentários baixa.</p>

<p align="justify">Assim como no django no flask utilizaremos a escala definida anteriormente. Temos os seguintes dados: 23.40% das classes analisadas estão abaixo do nível de 10%, portanto se encontram em nível crítico, 8.51% se encontram entre 10% e 20% e 68.09% possuem densidade maior ou igual a 20%. Uma observação relevante é que 14.89% das classes analisadas estão com 0% de comentários. Outra observação é que, como a ferramenta apenas traz dados de densidade relacionada a classes tanto o flask como o django não são analisados como um todo, muito pelo fato desses frameworks manterem funções ao invés de classes. Ao contrário do django o flask atende, em sua maioria, os dados são positivos.</p>

<p>Os resultados da submissão tanto do django quanto do flask na ferramenta se encontram no seguinte link: <a href="https://drive.google.com/open?id=1blnjj15NzaQG77yA0UJsL7blWUp9MEDbd17LTsSaiAY">https://drive.google.com/open?id=1blnjj15NzaQG77yA0UJsL7blWUp9MEDbd17LTsSaiAY</a>.</p>

* **Conclusões**

<p align="justify">No geral não foi possível retirar conclusões muito detalhadas, mas foi possível mapear algumas coisas com análise do django, por exemplo um código auto explicativo é melhor que um código amplamente poluído com comentários. No flask os comentários são mais densos mas é relevante ressaltar que pouco é codificado em classes nele e por isso não é possível realizar uma análise completa da ferramenta em relação a  característica de densidade de comentários por classe. Logo, é possível afirmar poucas coisas como Docstring é algo amplamente utilizado tanto no django quanto no flask assim essa é uma indicação que este é uma boa prática.</p>

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/nlm.png)

<p align="justify">As classes continuam com um número ótimo de métodos. Verifica-se uma alta coesão e provavelmente uma alta granularidade das classes e, provavelmente, um relevante índice de manutenibilidade do código fonte.

</p>

* **Cobertura**

![CR1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/coverage.png)

![CR3](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_05/coveragecritic.png)

<p align="justify">O projeto continua com um nível de cobertura de código aceitável para a entrega. Logo, o time continua mantendo o nível de cobertura de testes ótimo. Porém existem alguns arquivos continuam com nível crítico de cobertura como confirmpasswordview.py e resetpasswordview.py , relacionados ao uso de e-mail essa funcionalidade não conseguiram atingir o valor esperado.</p>
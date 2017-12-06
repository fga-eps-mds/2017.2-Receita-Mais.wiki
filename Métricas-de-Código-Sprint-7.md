---

<p align="justify">O time de desenvolvimento vem mantendo um bom nível de manutenibilidade do código olhando as métricas no geral. Essas métricas servem para que o time mantenha um nível mínimo de qualidade no código, pois sabe-se que esse projeto será evoluído no fúturo.</p>

---

## Resultados

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/LOC.png)

[Ampliar imagem](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/LOC.png)

<p align="justify">Nesta <i>sprint</i> o LOC da classe <i>PrintPrescription</i> encontra-se com LOC PREOCUPANTE, isso se da por conta da quantidade de configuraçóes feitas para formatação do PDF. A classe foi dividida em duas outras, mesmo assim o LOC está alto, isso ocorre porque a maneira com que o PDF foi implementada complica a divisão em várias classes.</p>

<p align="justify"> Nas outras classes não é identificado nenhum problema com o LOC pois o mesmo se mantem na faixa de BOM, ÓTIMO.</p>

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/AMLOC.png)

[Ampliar Imagem](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/AMLOC.png)

<p align="justify">A métrica de AMLOC, como no LOC, a classe <i>PrintPrescription</i> encontra-se PREOCUPANTE, como explicado anteriormente essa classe é complicada de dividir em classes, e também em se dividir em funções, entretando é identificado que esta classe precisa de atenção e é necessária uma refatoração.</p>

<p align="justify">Por fim, vale ressaltar que o time vem mantendo um nível BOM ou ÓTIMO no restante das classes.</p>

* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/AMCC.png)

[Ampliar imagem](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/AMCC.png)

<p align="justify">O AMCC da classe <i>PrintPrescription</i> encontra-se PREOCUPANTE nessa métrica também, o que reforça a necessidade de refatoração da mesma. Nesta métrica a classe <i>CreateCopyPrescription</i> encontra-se regular por conta da natureza da busca no banco.</p>

<p align="justify">Nas outras classes o AMCC encontra-se ÓTIMO ou BOM, mantendo como nas outras <i>sprints</i>.</p>

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/CD.png)

[Ampliar Imagem](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/CD.png)

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/NLM.png)

[Ampliar Imagem](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_07/NLM.png)

<p align="justify">As classes continuam com um número ótimo de métodos. Verifica-se uma alta coesão e provavelmente uma alta granularidade das classes e, provavelmente, um relevante índice de manutenibilidade do código fonte.<p>

* **Cobertura**

|Cobertura|
|-|
|**95%**|

<p align="justify"> O time de desenvolvimento vem mantendo um ótimo nível de cobertura de teste durante toda a <i>Release</i> II, isso se dá por conta do critério de pronto adotado nas histórias onde uma história só pode ser aceita se mantiver a cobertura de código anterior.</p>

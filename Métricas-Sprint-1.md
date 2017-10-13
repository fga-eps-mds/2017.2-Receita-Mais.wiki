---

<p align="justify">A <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Coleta-I">Coleta I</a> trouxe como principais resultados código duplicados, pouco documentado através de comentários, algumas classes com média de complexidade elevada e com uma média de linhas por método também elevada.</p>
<p align="justify">Mesmo com esses fatores, foi considerado algumas boas práticas e alguns erros que atrapalhariam o andamento do projeto. Como em Django, por padrão, as classes models são escritas em um mesmo arquivo(models.py), as views em outro(views.py) e os testes em outro(tests.py), foi nessário a divisão desses arquivos em pastas (models, views e test) onde foram criados arquivos individuais para cada uma das classes. Além disso, foi observado a presença de métodos avulsos, que não pertenciam a classe alguma, e nesses casos foram criadas novas classes. </p>

---
## 4.1 Resultados

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/loc.png)

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/amloc.png)


* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/amcc.png)


* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/cd.png)

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/nlm.png)


* **Duplicação de código**

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/duplicationmaster1.png)

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/duplicationmaster2.png)

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/duplicationmaster3.png)

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/duplicationmaster4.png)

<p align="justify"> A duplicação de código é algo recorrente para programadores inexperientes, os principais problemas da duplicação são o retrabalho e a dificuldade de manutenção desse código. Com isso em alguns lugares é recomendado que utilize alguma estratégia para diminuir essa replicação de código, podendo ser herança para as <i>views</i> ou alguma outra técnica que permita esta diminuição.</p>
<p align="justify"> Diante disso a ferramenta <i>code climate</i> detectou <b>DEZ</b> trechos de código duplicados. Recomenda-se que separem em métodos trechos que são usados em uma mesma classe, e se fizer sentido,
 a utilização de herança caso trechos de código estejam duplicados em classes diferentes.</p>

* **Cobertura**

![CR1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coveragemaster1.png)

<p align="justify"> Os testes tem como objetivo garantir a qualidade de um </i>software<i>. A meta de cobertura de testes para a <i>Release I</i>   é de 30% de código, mas foram testados 90% do código fonte. Exatamente o objetivo da <i>Release II</i>. Para que esse objetivo fosse alcançado os integrantes de GPP auxiliaram os integrantes de MDS na execução dos casos de teste.</p>

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coveragemaster2.png)

![CR3](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coveragemaster3.png)

<p align="justify"> Mesmo que a cobertura de testes esteja em torno de 90% alguns arquivos ainda são críticos e devem submetidos a testes. Principalmente os arquivos <i>confirmpasswordview</i>, <i>usermanager</i> e <i>resetpasswordview</i>. Recomenda-se que estes sejam testados para que o sistema tenha uma boa cobertura de testes.</p>
---

<p align="justify">A <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Coleta-I">Coleta I</a> trouxe como principais resultados código duplicados, pouco documentado através de comentários, algumas classes com média de complexidade elevada e com uma média de linhas por método também elevada.</p>
<p align="justify">Mesmo com esses fatores, foi considerado algumas boas práticas e alguns erros que atrabalhariam o andamento do projeto. Como em Django, por padrão, as classes models são escritas em um mesmo arquivo(models.py), as views em outro(views.py) e os testes em outro(tests.py), foi nessário a divisão desses arquivos em pastas (models, views e test) onde foram criados arquivos individuais para cada uma das classes. Além disso, foi observado a presença de métodos avulsos, que não pertenciam a classe alguma, e nesses casos foram criadas novas classes. </p>

---
## 4.1 Resultados

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/locmaster1.png)

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/amlocmaster1.png)

* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/amccmaster1.png)

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/cdmaster1.png)

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/nlmmaster1.png)

* **Duplicação de código**

* **Cobertura**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coveragemaster1.png)

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coveragemaster2.png)

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coveragemaster3.png)

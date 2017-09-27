---

<p align="justify">A <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Coleta-I">Coleta I</a> trouxe como principais resultados código duplicados, pouco documentado através de comentários, algumas classes com média de complexidade elevada e com uma média de linhas por método também elevada.</p>
<p align="justify">Mesmo com esses fatores, foi considerado algumas boas práticas e alguns erros que atrabalhariam o andamento do projeto. Como em Django, por padrão, as classes models são escritas em um mesmo arquivo(models.py), as views em outro(views.py) e os testes em outro(tests.py), foi nessário a divisão desses arquivos em pastas (models, views e test) onde foram criados arquivos individuais para cada uma das classes. Além disso, foi observado a presença de métodos avulsos, que não pertenciam a classe alguma, e nesses casos foram criadas novas classes. </p>

---
## 4.1 Resultados

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/locmaster1.png)

<p align="justify">O LOC de todas as classes permanece Ótimo, seguindo os parametros utilizados. Observa-se a adição de novas classes, como explicitado na introdução deste documento foi necessário a modularização dos arquivos gerais de <i>models</i>, <i>views</i> e <i>tests</i> para pastas com arquivos específicos para cada classe.</p>

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/amlocmaster1.png)

<p align="justify"> Observa-se que grande parte das classe continuam com AMLOC aceitável, a classe <i>UserForm</i> estava em um nível crítico mas agora está em nível excelente, no entanto as responsabilidades foram transferidas para a classe filha <i>HealthProfessionalForm</i> que agora está em nível preocupante.</p>
<p align="justify"> Tanto a classe <i>HealthProfessionalForm </i> quanto a <i>PatientForm</i> estão em níveis críticos quanto a média de linhas por método da classe, recomenda-se que a classe o método <i>clean</i>, o único método da classe, seja quebrado em outros métodos.</p>

* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/amccmaster1.png)

<p align="justify"> Com o decorrer do projeto classes com muitas decisões a serem tomadas se tornam de difícil entendimento e manutenção, portanto, a complexidade média de uma classe deve permanecer em níveis controlados. No momento as classes críticas para o projeto são :  <i>HealthProfessionalForm </i>, <i>PatientForm</i> e <i>UpdateUserForm</i>. </p>
<p align="justify"> As classes <i>HealthProfessionalForm </i>, <i>PatientForm</i> e <i>UpdateUserForm</i> estão nesses níveis por conta da validação de entrada, com a necessidade de várias estruturas de decisão. Recomenda-se que as validações sejam quebradas em outras métodos para que a complexidade ciclomática média da classe diminua.</p>

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/cdmaster1.png)



* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/nlmmaster1.png)

* **Duplicação de código**

* **Cobertura**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coveragemaster1.png)

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coveragemaster2.png)

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_qualidade/coveragemaster3.png)

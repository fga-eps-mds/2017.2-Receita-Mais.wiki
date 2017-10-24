---

<p allign="justify"> Após o término da <i> Release I</i> foi notado uma série de pendências. As pendências priorizadas envolviam a aplicação de técnicas de programação e algumas dívidas técnicas. Como os membros de GPP não participaram do desenvolvimento durante a <i>sprint</i> de refatoração, não houveram muitas mudanças no quadro geral da qualidade do <i>software</i>. </p>

---

## Resultados

* **LOC**

![LOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/loc.png)

<p align="justify">O LOC de todas as classes permanece Ótimo, seguindo os parâmetros utilizados. A sprint de refatoração e de dividas técnicas não trouxe muitas alterações nesse quesito.</p>

* **AMLOC**

![AMLOC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/amloc.png)

<p align="justify">Observa-se que grande parte das classe continuam com AMLOC aceitável. As classes <i>HealthProfessionalForm</i> e <i>PatientForm</i> aumentaram a quantidade média de linhas por método,de forma oposta, outras classes como a <i>UpdateUserForm</i> melhoraram em relação a essa métrica.</p>

<p align="justify">Em relação as classes em nível crítico foi constatado a necessidade de novas validações nos campos presentes, por isso mais código foi inserido nessas classes, as tornando maiores, e por consequência os métodos também ficaram maiores. Recomenda-se que as classes nesse nível de criticidade sejam refatoradas, com atribuição de métodos para validação de cada campo, ou que as validações dos campos sejam atribuídas a outras classes.</p>

* **AMCC**

![AMCC](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/amcc.png)

<p align="justify">Observa-se que grande parte das classe continuam com AMCC aceitável. As classes <i>HealthProfessionalForm</i>, <i>PatientForm</i> e <i>UpdateUserForm</i> aumentaram a complexidade ainda mais.</p>

<p align="justify">Como relatado no tópico acima, a complexidade também aumentou pela necessidade de novas validações nos formulários. Da mesma maneira citada acima,  recomenda-se que as classes nesse nível de criticidade sejam refatoradas, com atribuição de métodos para validação de cada campo, ou que as validações dos campos sejam atribuídas a outras classes.</p>

* **CD**

![CD](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/cd.png)

<p align="justify">As classes continuam com nível crítico em relação à porcentagem de comentários. Mesmo que a maioria esteja em estado crítico, observa-se que algumas dessas classes são muito pequenas e os integrantes do grupo julgaram não necessitar de comentários.</p>

<p align="justify">Mesmo que algumas classes não precisem de comentários, alguns comentários padrões, como comentários de classe, são necessários para um melhor entendimento do código.</p>

* **NLM**

![NLM](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/nlm.png)

<p align="justify">As classes continuam com um número ótimo de métodos. Mesmo assim deve-se verificar a necessidade da dissolução de métodos muito complexos ou criação de novas classes, como classes de validação, visto que algumas das métricas acima continuam em estado crítico por conta da atribuição de muita responsabilidade a um único método, o sobrecarregando.</p>

* **Duplicação de código**

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/duplication01.png)

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/duplication02.png)

![CR2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/duplication03.png)

<p align="justify">Com a utilização do <i>codeclimate</i> foi coletado os trechos de código que estão duplicados, existem <b>NOVE</b> trechos de código duplicados. Alguns desses trechos são trechos de código comentados, portanto, não é tão relevante para que seja considerado crítico.</p>

* **Cobertura**

![CR1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/coverage.png)

![CR3](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_0/coveragecritic.png)

<p align="justify"> Em relação a cobertura observada no final da <i>Release II</i> a cobertura cresceu em torno de 5%, todavia, observou-se a dificuldade de testar requisição de e-mail para criação da conta. Dessa forma os arquivos,como <i>confirmpasswordview.py, resetpasswordview e loginview</i> , relacionados a essa funcionalidade não conseguiram atingir o valor esperado .</p>
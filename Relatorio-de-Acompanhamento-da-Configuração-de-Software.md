---

# Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 26/09 | 1.0 | Introdução, acompanhamento da política de commits e uso de issues | Marcelo Augusto |

---

## 1. Introdução

<p align = "justify">Este relatório tem como objetivo dispor como se ocorreu o acompanhamento dos seguintes pontos:</p>

* Política de <i>commits</i>
* Política de <i>branches</i>
* Uso de <i>issues</i>

---

## 2. Política de <i>commits</i>

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_gcs/commits.png)

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_gcs/commits.png)

<p align = "justify">Foi cobrado do grupo de desenvolvimento que todos os <i>commits</i> deveriam ter a estrutura definida no plano de gerenciamento de configuração de <i>software</i>. Como pode-se ver na imagem acima, por exemplo, os <i>commits</i> da <i>UC02-MainTainPatient</i> seguiram a estrutura especificada. Caso houvessem algum <i>commit</i> identificado de forma não padrão, o membro que fez o dado <i>commit</i> recebia uma advertência.</p>

## 3. Política de <i>branches</i>
![Branchs](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_gcs/networkBranchs.png)
[Imagem Ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_doc_gcs/networkBranchs.png)
<p align = "justify"> A política de <i>branch</i> foi monitorada pela equipe de GPP durante a execução de todo o projeto. As branchs foram criadas a partir da <i>devel</i> e em seguida a equipe de MDS passou a utilizar uma <i>branch</i> para cada caso de uso. Sendo até o presente momento desta imagem o projeto conta com 7 <i>branchs</i>.</p>

<p align = "justify">As <i>branchs</i> que existem até o momento são as duas principias <i>master</i> que é a <i>branch</i> de produção e <i>devel</i> que é a <i>branch</i> de desenvolvimento onde ocorreu todos os <i>merges</i> dos casos de uso para depois de passarem nos testes e na integração contínua serem enviados para a <i>branch</i> de produção. As outras <i>branchs</i> representam os casos de uso manter paciente, manter profissional de saúde e login. A equipe de GPP necessitou criar outras duas <i>branchs</i> uma delas a <i>Refactoring</i> que foi onde a equipe durante a última(22/09). A necessidade desta <i>branch</i> se deu para explicar os testes para equipe de MDS, explicar e corrigir quais foram os erros encontrados nos códigos da equipe de MDS.</p>

<p align ="justify">A última <i>branch</i> a ser criada no projeto foi a Template, o motivo da criação desta é devido a necessidade de aplicar o templete escolhido pela equipe de GPP/MDS para seguir o protótipo de alta fidelidade validado pelo cliente. Apenas a equipe de GPP <i>commitou<i> nesta <i>branch</i>, pois o template foi aplicado durante uma reunião para que os membros de MDS pudessem ver e aprender como seriam aplicados os próximos.</p>

<p aligun="justify">Alguns <i>commits</i> foram removidos por GPP devido aos mesmos ferirem a política de <i>branch</i>, todos os commits que foram removidos foram previamente avisado a quem tinha realizado. Um exemplo de <i>commit</i> que foi removido porque o mesmo estava dando um <i>merge</i> da <i>devel</i> na <i>branch</i> de caso de uso, sendo que o correto é o <i>merge</i> ir da <i>branch</i> do caso de uso para a <i>devel</i>. Alguns <i>commits</i> feriram a política de <i>branch</i>, mas a equipe de GPP julgou que não seria necessário remove-los. Um <i>commit</i> que não está de acordo com a política é o <i>commit</i> que o integrante de MDS por não ter dado o <i>pull</i> antes de inserir novas modificações foi necessário realizar um <i>merg</i>e dentro da <i>branch</i>. Esse último exemplo foi julgado pela equipe de GPP com um impacto mínimo no projeto por isso não foi removido, mas o membro que realizou este <i>merge</i> foi alertado e orientado de como deveria proceder para que isso não acontecesse de novo.</p>

## 4. Uso de <i>issues</i>

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_gcs/issues1.png)

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/images_rel_gcs/issues1.png)

<p align = "justify">Como especificado no plano de gerenciamento de configuração de <i>software</i>, deveriam ser feita uma <i>issue</i> para caso de uso na <i>Release</i> 1. Além destas <i>issues</i> foi criada uma outra <i>issue</i> para refatoração, <i>issue</i> que foi necessária para que fossem aplicadas as refatorações indicadas no relatório de qualidade <a href="https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Coleta-I">Coleta 1</a>.</p>





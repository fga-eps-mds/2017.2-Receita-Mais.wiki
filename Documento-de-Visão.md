# Histórico de Revisões

|Data|Versão|Descrição|Autor
-|-|-|-
22/08|0.01|Adição dos artefatos do documento de visão|Felipe Borges, Hiroshi
22/08|0.02|Construção escopo da Descrição da Parte Interessada|Guilherme
22/08|0.03|Construção escopo da Introdução|Hiroshi
22/08|0.04|Adição Visão geral do Produto|Felipe Borges
22/08|0.05|Adição dos Recursos do Produto|Natália Rodrigues
22/08|0.06|Adição do Posicionamento do Produto|Mateus Nóbrega
24/08|0.07|Atualização dos Recursos do Produto|Natália Rodrigues
24/08|0.08|Correção Introdução|Hiroshi
24/08|0.09|Definição de precedência e prioridade|Michel M. Camargo
24/08|0.10|Atualizando Descrição da Parte Interessada|Guilherme 
24/08|0.11|Adição das restrições do produto |Lucas Kishima
25/08|0.12|Reescrevendo tópico 4 em 4.1 e 4.2|Felipe Borges
25/08|0.13|Adição de alguns pontos no tópico 5|Natália Rodrigues
26/08|0.14|Revisão do Documento de Visão|Guilherme, Felipe Borges, Hiroshi
26/08|0.15|Adição das Restrições de Segurança|Lucas Kishima
26/08|0.16|Revisão do Posicionamento|Mateus Nóbrega
26/08|0.17|Revisão do Documento de Visão e passagem para Wiki|Guilherme, Felipe Borges,Natália ,Mateus e Hiroshi 

# Sumário

1. [Introdução](#introducao)
2. [Posicionamento](#posicionamento)
3. [Descrições da parte interessada e dos Usuários](#descricao)
4. [Visão Geral do Produto](#visao_geral)
5. [Recursos do Produto](#recursos)
6. [Restrições](#restricoes)

### 1. <a name="introducao">Introdução</a>

##### 1.1	Propósito

Os objetivos deste documento são auxiliar na obtenção de informações dos usuários acerca do software proposto, ajudar a os stakeholders a ter uma visão alinhada sobre o escopo e validar com o cliente a visão da equipe.

##### 1.2	Escopo

Este projeto tem como finalidade suprir a necessidade de controle, gerenciamento de receitas médicas e de contato pós-consulta de forma rápida e eficiente.

O objetivo é manter a integração entre os profissionais de saúde e os pacientes. 

##### 1.3	Definições, acrônimos e abreviações

FGA - Faculdade do Gama (UnB)
UnB - Universidade de Brasília
MDS - Métodos de Desenvolvimento de Software
GPP - Gestão de Portfólios e Projetos de Software
Profissionais de saúde - A quem compete prescrever medicamentos e exames 

##### 1.4	Referências:


IBM Knowledge Center - Documento de Visão: A estrutura de tópicos do documento de visão. Disponível em: https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_3.0.1/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.htm. Acesso em: 22 ago. 2017;

FREIRE, Thiago; OLIVEIRA, Rodrigo; MORENO, Augusto; NASCIMENTO, Josué; AUGUSTO, Marcelo. Projeto WikiLegis: Documento de Visão. Disponível em: https://github.com/fga-gpp-mds/2016.2-WikiLegis/wiki. Acesso em 22 ago. 2017;

SILVA, Ana; DINIZ, Arthur; OLIVEIRA, Bruna; SILVA, Guilherme; LACERDA, GuilhermE. Projeto Trezentos: Documento de Visão. 
Disponível em: https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki. Acesso em 22 ago. 2017;

BATISTA, Matheus; ARAÚJO, Igor; WILLER, Guilherme; OLIVEIRA, Vinícius; BARCELOS, Filipe; SOUSA, André. Projeto Escola X: Documento de Visão. Disponível em: https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki. Acesso em 22 ago. 2017;

##### 1.5	Visão geral
 Este documento é dividido em 7 tópicos descrevendo os detalhes das características do software proposto.
Sendo dividido em:
* **Introdução:** no qual é introduzido os detalhes gerais sobre a visão do projeto;
* **Posicionamento:** descrevendo o problema e a oportunidade de negócio;
* **Descrições dos Envolvidos e dos Usuários:** esta seção descreve o perfil das partes interessadas no projeto;
* **Visão Geral do Produto:** Esta seção fornece uma visualização de alto nível das capacidades do produto, interfaces para outros aplicativos e configurações dos sistemas;
* **Recursos do Produto:** breve descrição dos recursos do produto;
* **Restrições:** as restrições de design, restrições externas, como requisitos operacionais ou regulamentares;
* **Precedência e Prioridade:** define as prioridades do sistema;
___
### 2. <a name="posicionamento">Posicionamento</a>

##### 2.1 Oportunidade de Negócio
Atualmente, um profissional de saúde usa uma quantia considerável de tempo em uma consulta escrevendo uma prescrição. O paciente também pode acumular muitas receitas e gerenciá-las pode se tornar trabalhoso.

Nosso projeto oferecerá uma automatização da geração de prescrições e possibilitará que o paciente entre em contato com o profissional de saúde numa eventual necessidade de acompanhamento ou esclarecimento de dúvidas

##### 2.2 Descrição do problema

|**O problema de**|redigir receitas manualmente|
|:---|:---|
|**afeta**| o tempo da consulta e o controle do histórico do paciente|
|**cujo impacto é**| o prolongamento do tempo de consulta |
|**uma boa solução seria**| um sistema que auxilia na criação e controle das prescrições.|

##### 2.3 Instrução de Posição do Produto

|**Para** |profissionais de saúde e pacientes |
|:---|:---|
|**Que** |necessitam de uma ferramenta que auxilie no gerenciamento de prescrições de profissionais de saúde |
|**O Receituário Médico**|é um sistema |
|**Que**|faz o gerenciamento de prescrições e fornece uma interface de contato entre o profissional de saúde e o paciente |
|**Diferente de**| prescrições manuais e aplicações como Euprescrevo e *Docsnote*|
|**Nosso produto**|é uma solução que une as funções de prescrever e manter o contato com o paciente. |
___
### 3. <a name="descricao">Descrições da parte interessada e dos Usuários</a>
___
### 4. <a name="visao_geral">Visão Geral do Produto</a>
___
O sistema irá oferecer uma plataforma de interação entre profissional de saúde e pacientes através de uma sistema web. O usuário profissional da saúde contará com ferramentas que irá auxiliá-lo a criar receitas, analisar como é usualmente tratado doenças por outros profissionais de saúde e se comunicar com seus pacientes, enquanto o usuário paciente terá acesso a suas receitas e contato com seu médico de forma rápida.

### 5. <a name="recursos">Recursos do Produto</a>
___
### 6. <a name="restricoes">Restrições</a>
___

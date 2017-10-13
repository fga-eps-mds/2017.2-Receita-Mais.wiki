**Número da _Sprint_**: 1

**Data de Início**: 06/10/2017

**Data de Término**: 13/10/2017

**Duração**: Uma Semana

**Pontos Planejados**: 60

**Pontos Adicionados**: 0

**Pontos Totais**: 60

-------
[1. Papéis](#1-papéis)

[2. Pareamento](#2-pareamento)

[3. Agenda de pareamento](#3-agenda-de-pareamento)

[4. Priorização](#4-priorização)

[5. Mudanças](#4-mudanças)

[6. Histórias da _Sprint_](#5-histórias-da-sprint)

-------

## 1. Papéis

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/papeis.png)

## 2. Pareamento

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/pareamento.png)

## 3. Agenda de Pareamento

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_01/agenda.png)

## 4. Priorização

<p align="justify"> A priorização das histórias da <i>sprint</i> foi baseada na dependência das outras funcionalidades com as funcionalidades implementadas durante esta <i>sprint</i>. Portando, o manter medicamento, manter exame, manter doença e manter princípio ativo foram priorizados. Além dessas histórias, as histórias relacionadas a autenticação dos usuários também foram priorizadas.</p>

<p align="justify"> Como na <i>sprint 1</i> existiram alguns empecilhos para a conclusão das histórias, como o adoecimento de alguns integrantes, a ausência dos membros de GPP e o planejamento falho de uma <i>sprint</i> incomum, algumas histórias foram passadas como dívida técnica.</p>

## 5. Mudanças

<p align="justify"> Como relatado na <i>sprint 0</i>, uma das maiores dificuldades foi a incompatibilidade de horários, dessa forma, foi adotado o uso da agenda de pareamentos para aumentar a produtividade da equipe ajustando para os melhores horários disponíveis dos membros da equipe, uma vez que será cobrado que os membros cumpram o combinado com o pareamento.</p>

<p align="justify"> A equipe de GPP entrará só agora para o time, esse fato se deu pela prova de Desenho de <i>Software</i> ter ocorrido durante a <i>sprint</i> passada. Os membros da equipe de GPP formarão pares, preferencialmente, com algum membro da equipe de MDS. Isso ocorre para que seja difundido o conhecimento entre os membros do time, alinhando o conhecimento e tentando, ao máximo, eliminar "especialistas" no time.</p>

## 6. Histórias da _Sprint_

**US01** - Eu, como usuário, desejo ativar minha conta para ter acesso as funcionalidades disponíveis no sistema.

**Critérios de aceitação:**

- [ ] Ao se cadastrar o usuário deve receber um email de confirmação.
- [ ] O usuário deve clicar no _link_ para ativar a conta.
- [ ] O usuário só pode acessar a conta caso tenha sido ativada.

**Responsáveis:** João Paulo e Natália.
<br><br><br>


**US02** - Eu, como administrador, desejo popular a tabela de exames para ter os exames disponíveis no banco.

**Critérios de Aceitação:**
- [ ] Criar _parser_ para cadastro de exames.
- [ ] Cadastrar principais exames.

_**Tasks:**_

- [ ] Verificar a existência de alguma base de dados com os principais exames disponíveis (ANS/OMS).
- [ ] Caso não exista verificar dados referente aos planos de saúde ou clínicas.

**Responsáveis:** Guilherme e Lucas Hiroshi.
<br><br><br>


**US03** - Eu, como profissional de saúde, desejo visualizar a tabela de exames para ter conhecimento dos exames cadastrados no sistema.

**Critérios de Aceitação:**
- [ ] Criar página de visualização dos exames gerais.
- [ ] Aplicar _template_ para listagem dos exames.
- [ ] Paginar listagem a partir de 20 itens.

**Responsáveis:** Guilherme e Lucas Hiroshi.
<br><br><br>

**US04** - Eu, como profissional de saúde, desejo registrar um exame personalizado para ter o exame disponível em meus exames.

**Critérios de Aceitação:**
- [ ] Criar exame personalizado (herança).
- [ ] Permitir que apenas profissionais de saúde cadastrem exames personalizados.

**Responsáveis:** Guilherme e Lucas Hiroshi.
<br><br><br>


**US05** - Eu, como profissional de saúde, desejo editar um exame personalizado para atualizar as informações de um exame personalizado.

**Critérios de Aceitação:**
- [ ] Criar botão ou _link_  para editar exame específico .
- [ ] Permitir que o exame seja editável apenas para o profissional de saúde que o registrou.

**Responsáveis:** Guilherme e Lucas Hiroshi.
<br><br><br>

**US06** - Eu, como profissional de saúde, desejo visualizar meus exames personalizados para poder visualizar os exames personalizados cadastrados no sistema.

**Critérios de Aceitação:**
- [ ] Listar todos os exames personalizados cadastrados pelo profissional de saúde.
- [ ] Paginar listagem a partir de 20 itens.

**Responsáveis:** Guilherme e Lucas Hiroshi.
<br><br><br>


**US07** - Eu, como administrador, desejo popular a tabela de medicamentos para ter os medicamentos disponíveis no banco.

**Critérios de Aceitação:**
- [ ] Criar _parser_ para cadastro de medicamentos.
- [ ] Cadastrar principais medicamentos.
- [ ] Utilizar material disponibilizado pelo cliente.

**Responsáveis:** Felipe e Mateus.
<br><br><br>


**US08** - Eu, como profissional de saúde, desejo visualizar a tabela de medicamentos para ter conhecimento dos medicamentos cadastrados no sistema.

**Critérios de Aceitação:**
- [ ] Criar página de visualização dos medicamentos gerais.
- [ ] Aplicar _template_ para listagem dos medicamentos.
- [ ] Paginar listagem a partir de 20 itens.

**Responsáveis:** Felipe e Mateus.
<br><br><br>


**US09** - Eu, como profissional de saúde, desejo registrar um medicamento personalizado para ter o medicamento disponível em meus exames.

**Critérios de Aceitação:**
- [ ] Criar medicamento personalizado.
- [ ] Permitir que apenas profissionais de saúde cadastrem medicamentos personalizados.

**Responsáveis:** Felipe e Mateus.
<br><br><br>


**US10** - Eu, como profissional de saúde, desejo editar um medicamento manipulado para atualizar as informações de um exame manipulado.

**Critérios de Aceitação:**
- [ ] Criar botão ou _link_  para editar medicamento específico .
- [ ] Permitir que o medicamento seja editável apenas para o profissional de saúde que o registrou.

**Responsáveis:** Felipe e Mateus.
<br><br><br>


**US11** - Eu, como profissional de saúde, desejo visualizar meus medicamentos manipulados para poder visualizar os medicamentos  manipulados cadastrados no sistema.

**Critérios de Aceitação:**
- [ ] Listar todos os medicamentos  manipulados cadastrados pelo profissional de saúde.
- [ ] Paginar listagem a partir de 20 itens.

**Responsáveis:** Felipe e Mateus.
<br><br><br>

**US12** - Eu, como administrador, desejo popular a tabela de doenças (CID) para ter as doenças disponíveis no banco.

**Critérios de Aceitação:**
- [ ] Criar _parser_ para cadastro de doenças.
- [ ] Cadastrar principais doenças.

_**Tasks:**_

- [ ] Verificar a existência de alguma base de dados com as doenças disponíveis (ANS/OMS).

**Responsáveis:** Marcelo e Michel.
<br><br><br>


**US13** - Eu, como profissional de saúde, desejo visualizar a tabela de medicamentos para ter conhecimento das doenças cadastradas no sistema.

**Critérios de Aceitação:**
- [ ] Criar página de visualização das doenças.
- [ ] Aplicar _template_ para listagem de doenças.
- [ ] Paginar listagem a partir de 20 itens.

**Responsáveis:** Marcelo e Michel.
<br><br><br>



**US14** - Eu, como administrador, desejo popular a tabela de princípios ativos para ter os princípios ativos disponíveis no banco.

**Critérios de Aceitação:**
- [ ] Criar _parser_ para cadastro de princípios ativos.
- [ ] Cadastrar principais princípios ativos.

_**Tasks:**_

- [ ] Verificar a existência de alguma base de dados com os principais princípios ativos disponíveis (ANS/OMS).
- [ ] Caso não exista verificar dados referente aos planos de saúde ou clínicas.

**Responsáveis:** Thiago e Lucas Kishima.
<br><br><br>



**US15** - Eu, como profissional de saúde, desejo visualizar a tabela de princípios ativos para ter conhecimento dos princípios ativos cadastrados no sistema.

**Critérios de Aceitação:**
- [ ] Criar página de visualização dos princípios ativos gerais.
- [ ] Aplicar _template_ para listagem dos princípios ativos.
- [ ] Paginar listagem a partir de 20 itens.

**Responsáveis:** Thiago e Lucas Kishima.
<br><br><br>



**US16** - Eu, como profissional de saúde, desejo registrar um princípio ativo personalizado para ter o princípio ativo disponível em meus exames.

**Critérios de Aceitação:**
- [ ] Criar princípio ativo personalizado.
- [ ] Permitir que apenas profissionais de saúde cadastrem princípios ativos personalizados.

**Responsáveis:** Thiago e Lucas Kishima.
<br><br><br>



**US17** - Eu, como profissional de saúde, desejo editar um princípio ativo personalizado para atualizar as informações de um princípio ativo personalizado.

**Critérios de Aceitação:**
- [ ] Criar botão ou _link_  para editar princípio ativo específico .
- [ ] Permitir que o princípio ativo seja editável apenas para o profissional de saúde que o registrou.

**Responsáveis:** Thiago e Lucas Kishima.
<br><br><br>



**US18** - Eu, como profissional de saúde, desejo visualizar meus princípios ativos personalizados para poder visualizar os princípios ativos personalizados cadastrados no sistema.

**Critérios de Aceitação:**
- [ ] Listar todos os princípios ativos personalizados cadastrados pelo profissional de saúde.
- [ ] Paginar listagem a partir de 20 itens.

**Responsáveis:** Thiago e Lucas Kishima.
<br><br><br>

**TS02** - Eu, como desenvolvedor, desejo inserir um sistema de _logging_ para conseguir monitorar o funcionamento do sistema.

**Critérios de aceitação:**

- [ ] Criar sistema de _logging_.
- [ ] Utilizar sistema de _logging_ em todas as classes criadas até então.

**Responsáveis:** Ronyell.
<br><br><br>

**TS07** - Eu, como usuário desejo trocar a minha senha para ter mais segurança.

**Critérios de aceitação:**

- [ ] Permitir que somente o usuário modifique sua senha.
- [ ] Utilizar dois campos para mudança de senha (nova senha e confirmação da nova senha).
- [ ] Solicitar ao usuário a senha atual para a confirmação da mudança de senha.

**Responsáveis:** João Paulo e Natália.
<br><br><br>


**TS08** - Eu, como desenvolvedor, desejo refatorar a validação dos dados para que o sistema fique menos complexo.

**Critérios de Aceitação:**
- [ ] Criar classes para validação.
- [ ] Padronizar dados validados de forma semelhante.

**Responsáveis:** Ronyell.
<br><br><br>



**TS09** - Eu, como desenvolvedor, desejo aplicar _template_ nas páginas que ainda não estão com o padrão para padronizar a visualização do sistema.

**Critérios de aceitação:**

- [ ] Aplicar _template_ nas páginas que não estão padronizadas.

**Responsáveis:** Marcelo e Michel.

**Número da _Sprint_**: 0

**Data de Início**: 29/09/2017

**Data de Término**: 06/10/2017

**Duração**: Uma Semana

**Pontos Planejados**: 16 

**Pontos Adicionados**: 0

**Pontos Totais**: 16

-------
[1. Papéis](#1-papéis)

[2. Pareamento](#2-pareamento)

[3. Priorização](#3-priorização)

[4. Histórias da _Sprint_](#4-histórias-da-sprint)

-------

## 1. Papéis

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_00/papeis.png)

## 2. Pareamento

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_00/pareamento.png)

## 3. Priorização

<p align="justify"> A priorização das histórias da <i>sprint</i> foi baseada nas dividas técnicas provenientes da release 1. Assim, foram priorizadas as histórias técnicas consideradas fundamentais para o andamento do projeto.</p>

## 4. Histórias da _Sprint_

**TS01** - Eu, como desenvolvedor, desejo que o usuário insira sua senha ao editar suas informações, para garantir a autenticidade dos dados informados.

**Critérios de aceitação:**

- [ ] Criar _template_ de _login_  para o paciente.
- [ ] Aplicar _template_ no _login_ do paciente.
- [ ] Criar _template_ da _dashboard_ para o paciente.
- [ ] Aplicar _template_ no _dashboard_ do paciente.

**Responsáveis:** Mateus e Natália
<br><br><br>


**TS03** - Eu, como desenvolvedor, desejo garantir que todas as validações estão sendo realizadas de acordo com as regras de negócio para garantir a integridade dos dados no sistema.

**Critérios de Aceitação:**

- [ ] Testar todos os campos de registro do paciente segundo as regras de negócio do caso de uso referente. Nesse ponto deve ser testado tanto as classes de equivalência válidas, assim como as inválidas, e também devem ser feito testes nos valores limites.
- [ ] Caso encontre algum erro nos testes de registro do paciente, modificar a validação referente à esse erro no código.
- [ ] Testar todos os campos de registro do profissional de saúde segundo as regras de negócio do caso de uso referente. Nesse ponto deve ser testado tanto as classes de equivalência válidas, assim como as inválidas, e também devem ser feito testes nos valores limites.
- [ ] Caso encontre algum erro nos testes de registro do profissional de saúde, modificar a validação referente à esse erro no código.
- [ ] Testar todos os campos de login do paciente segundo as regras de negócio do caso de uso referente. Nesse ponto deve ser testado tanto as classes de equivalência válidas, assim como as inválidas, e também devem ser feito testes nos valores limites.
- [ ] Caso encontre algum erro nos testes de login do paciente, modificar a validação referente à esse erro no código.
- [ ] Testar todos os campos de login do profissional de saúde segundo as regras de negócio do caso de uso referente. Nesse ponto deve ser testado tanto as classes de equivalência válidas, assim como as inválidas, e também devem ser feito testes nos valores limites.
- [ ] Caso encontre algum erro nos testes de login do profissional de saúde, modificar a validação referente à esse erro no código.
- [ ] Testar todos os campos de edição do paciente segundo as regras de negócio do caso de uso referente. Nesse ponto deve ser testado tanto as classes de equivalência válidas, assim como as inválidas, e também devem ser feito testes nos valores limites.
- [ ] Caso encontre algum erro nos testes de edição do paciente, modificar a validação referente à esse erro no código.
- [ ] Testar todos os campos de edição do profissional de saúde segundo as regras de negócio do caso de uso referente. Nesse ponto deve ser testado tanto as classes de equivalência válidas, assim como as inválidas, e também devem ser feito testes nos valores limites.
- [ ] Caso encontre algum erro nos testes de edição do profissional de saúde, modificar a validação referente à esse erro no código.

**Responsáveis:** Lucas Kishima e Lucas Hiroshi.
<br><br><br>

**TS04** - Eu, como desenvolvedor, desejo criar outro fluxo de páginas para o paciente para garantir a diferenciação entre os usuários.

**Critérios de aceitação:**

- [ ] Criar _template_ de _login_  para o paciente.
- [ ] Aplicar _template_ no _login_ do paciente.
- [ ] Criar _template_ da _dashboard_ para o paciente.
- [ ] Aplicar _template_ no _dashboard_ do paciente.

**Responsáveis:** Felipe e Guilherme
<br><br><br>


**TS05** - Eu, como desenvolvedor, desejo aplicar as técnicas de programação para garantir uma melhor manutenabilidade do código.

**Critérios de aceitação:**

- [ ] Todos os atributos e variáveis devem seguir as regras da [folha de estilo](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Folha-de-Estilo#1-nomea%C3%A7%C3%A3o).
- [ ] O código deve estar formatado seguindo a folha de estilo [folha de estilo](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Folha-de-Estilo#2-formata%C3%A7%C3%A3o).
- [ ] Aplicar comentários em todas as classes, seguindo a [folha de estilo](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Folha-de-Estilo#3-coment%C3%A1rios).
- [ ] Em todos os testes deve se usar assertRaisesMessage() em vez de assertRaises() para que a mensagem de exceção possa ser checada.
- [ ] Os _imports_ devem ser separados conforme a [folha de estilo](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Folha-de-Estilo#5-imports).
- [ ] Todas os _templates_ devem seguir o estilo definido na [folha de estilo](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Folha-de-Estilo#6-estilo-do-template).
- [ ] Todas as _views_ devem seguir o estilo definido na [folha de estilo](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Folha-de-Estilo#7-estilo-da-view).
- [ ] Todas as _models_ devem seguir o estilo definido na [folha de estilo](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Folha-de-Estilo#8-estilo-da-model).
- [ ] Todas as estruturas de decisão devem seguir o padrão da [folha de estilo](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Folha-de-Estilo#10-estruturas-de-decis%C3%A3o).
- [ ] Todas as classes devem ter **90%** de cobertura, no **mínimo**.
- [ ] Refatorar as classes identificadas como **regular** ou **preocupante** no [relatório da coleta II](https://github.com/fga-gpp-mds/2017.2-Receituario-Medico/wiki/Coleta-II#41-resultados) de modo que a métrica 6 e 7 dos objetivo 02 do [plano de gerenciamento de qualidade](https://github.com/FGA-MED/MedeMais_2017-2/wiki/M%C3%A9tricas#m%C3%A9tricas-objetivo-02-c%C3%B3digo-fonte) seja classificada como excelente ou boa.

**Responsável:** Michel
<br><br><br>

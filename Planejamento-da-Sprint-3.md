**Número da _Sprint_**: 3

**Data de Início**: 22/10/2017

**Data de Término**: 29/10/2017

**Duração**: Uma Semana

**Pontos Planejados**: 65

**Pontos Adicionados**: 0

**Pontos Totais**: 65

-------
[1. Papéis](#1-papéis)

[2. Pareamento](#2-pareamento)

[3. Agenda de pareamento](#3-agenda-de-pareamento)

[4. Priorização](#4-priorização)

[5. Mudanças](#4-mudanças)

[6. Histórias da _Sprint_](#5-histórias-da-sprint)

-------

## 1. Papéis

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_03/papeis.png)

## 2. Pareamento

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Receituario-Medico/imagens/sprint_03/pareamento.png)

## 3. Agenda de Pareamento
<p align="justify"> A agenda de pareamento não foi possível de ser utilizada nessa <i>sprint</i> devido ao membros do time de desenvolvimento estarem em semana universitária o que dificultou o planejamento prévio de quando iriam trabalhar. Os membros decidiram entre si qual seria o melhor horário.</p>

## 4. Priorização

<p align="justify"> A priorização das histórias da <i>sprint</i> foi baseada na reunião que foi realizada com o cliente e o mesmo priorizou a continuação do desenvolvimento do receituário médico nessa <i>sprint</i>. Para o cliente o que agrega mais valor ao produto final é o médico conseguir utilizar o sistema para prescrever um receituário, com base nisso a equipe de desenvolvimento trouxe para o <i>backlog</i> da <i>sprin</i> histórias que agregassem valor neste ponto.</p>

## 5. Mudanças

<p align="justify"> Como relatado na <i>sprint 2</i>, uma das maiores dificuldades foi a comunicação e como está semana é a semana universitária os membros da equipe não terão aula por isso ficará inviável <i>daily meeting</i>, dessa forma, foi adotado o que essas reuniões ocorrerão pelo <i>hangout</i>. As reuniões visão que mesmo sem estarem indo pra faculdade que os membros do time de desenvolvimento saibam o que está sendo desenvolvido, aumentando assim a disseminação do conhecimento do projeto como um todo.</p>

## 6. Histórias da _Sprint_

**US18** - Eu, como desenvolvedor, desejo restringir o acesso dos usuários as páginas para melhorar a segurança da aplicação.

**Critérios de aceitação:**

- [ ] Aplicar padrão de projeto decorator nas classes onde é necessário. (Exemplo: @LoginRequired)
- [ ] Restringir acesso de usuários não autorizados as páginas.
- [ ] Restringir que o paciente tenha acesso apenas a páginas de pacientes.
- [ ] Restringir que o profissional de saúde tenha acesso apenas as páginas de profissionais de saúde.

**Responsáveis:** Marcelo e Lucas Kishima.
<br><br><br>

**US23** - Eu, profissional de saúde, desejo enviar mensagens para o paciente para acompanhar o quadro clínico do usuário.

**Critérios de aceitação:**

- [ ] As mensagens só poderão ser enviadas a pacientes que possuam a conta ativada.
- [ ] O layout da página de mensagens deve seguir o disponível no drive.
- [ ] O profissional de saúde deverá poder visualizar foto e nome do paciente em que deseja se comunicar.


**Responsáveis:** Felipe e Lucas Hiroshi.
<br><br><br>

**US24** - Eu, profissional de saúde, desejo receber mensagens do paciente para acompanhar o quadro clínico do usuário.

**Critérios de aceitação:**

- [ ] O profissional de saúde poderá ver as mensagens enviadas a ele.
- [ ] O profissional de saúde deve poder observar claramente quem enviou a mensagem.Podendo ver o nome e foto do paciente.
- [ ] O profissional de saúde deverá ser informado, no campo destinado a isso, que possui uma nova mensagem de um paciente.
- [ ] O layout destinado a mensagem deve seguir o disponível no drive.

**Responsáveis:** Felipe e Lucas Hiroshi.
<br><br><br>

**US25** - Eu, profissional de saúde, desejo vincular paciente para estabelecer relação com o paciente.

**Critérios de aceitação:**

- [ ] O profissional de saúde deve poder vincular o paciente ao seus contatos.
- [ ] O convite deve ser feito utilizando o email do paciente.
- [ ] Caso o usuário já tenha sua conta ativada, a vinculação deve acontecer automaticamente.
- [ ] Caso o usuário não possua uma conta no sistema, um email deverá ser enviado com um convite para o registro do mesmo, e quando o paciente realizar o registro este é vinculado com o médico.


**Responsáveis:** Natália e Lucas Kishima.
<br><br><br>

**US26** - Eu, como profissional de saúde, desejo criar um receituário para poder realizar minhas prescrições de medicamentos.

**Critérios de aceitação:**

**Responsáveis:** Matheus e Ronyell.
<br><br><br>

**US27** - Eu, como profissional de saúde, desejo criar um receituário para poder realizar minhas prescrições de exames.

**Critérios de aceitação:**

**Responsáveis:** Guilherme e Marcelo.
<br><br><br>


**US28** - Eu, como profissional de saúde, desejo criar um receituário para poder realizar minhas prescrições de recomendações.

**Critérios de aceitação:**

**Responsáveis:** João Paulo e Michel.
<br><br><br>



**TS12** - Eu, como desenvolvedor, desejo atualizar dados cadastrais do paciente para obter informações mais relevantes.

**Critérios de aceitação:**

- [ ] O campo RG deve ser trocado pelo campo CPF.
- [ ] As validações do formato CPF devem ser feitas.
- [ ] Devem ser adicionados campos referentes a localização do paciente. Sendo estes: Endereço, Complemento e CEP.

**Responsável:** Thiago.
<br><br><br>

**TS13** - Eu, como desenvolvedor, desejo padronizar os arquivos de teste do código para manter uma boa qualidade do código.

**Critérios de aceitação:**

- [ ] Todos os arquivos de teste devem ser padronizados.
- [ ] Todos os testes devem ter o nome iniciado com teste.

**Responsável:** Thiago.
<br><br><br>

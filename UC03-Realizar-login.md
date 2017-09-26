## Sumário

1. [UC03 - Realizar login](#1)
  - 1.1 [Breve Descrição](#1.1)
  - 1.2 [Principais Atores](#1_2)
2. [Fluxo de Eventos](#2)
  - 2.1 [Fluxo Básico](#2_1)
  - 2.2 [Fluxos Alternativos](#2_2)
    - 2.2.1 [FA01 - Usuário logado é paciente](#2_2_1)
    - 2.2.2 [FA02 - Realizar logout](#2_2_2)
    - 2.2.3 [FA03 - Dados de login incorretos](#2_2_3)
    - 2.2.4 [FA04 - Recuperar senha de acesso](#2_2_4)
3. [Condições Prévias](#3)
4. [Condições Posteriores](#4)
5. [Regras de Negócio](#5)
___
## 1. <a name="1"> UC03 - Realizar login</a>

### <a name="1_1">1.1 Breve Descrição</a>

<p align = "justify">O objetivo deste caso de uso é permitir que o usuário, independente do perfil, efetue login no sistema.</p>

### <a name="1_2">1.2 Principais Atores</a>

<p align = "justify">Os atores deste caso de uso são o profissional de saúde e paciente.</p>

___
## 2. <a name="2">Fluxos de Eventos</a>

### 2.1 <a name="2_1">Fluxo Básico</a>

<p align = "justify">O fluxo se inicia quando o usuário profissional de saúde acessa a página inicial do sistema.</p>

1. O usuário acessa a página inicial do sistema sem estar logado;
2. O usuário clica em “Entrar” na barra superior da página;
3. O usuário é direcionado para uma página com os campos a serem preenchidos.
4. O usuário preenche os dados de login (ver item 6. Regras de negócio) solicitados e clica em “login”;
5. Os dados do usuário são validados; Estando corretos os dados o fluxo segue normalmente, caso contrário o fluxo segue para o fluxo alternativo 03(FA03).
6. O usuário é logado no sistema e redirecionado para a página do receituário.

### 2.2 <a name="2_2">Fluxos Alternativos</a>

#### 2.2.1 <a name="2_2_1">FA01 - Usuário logado é paciente</a>

<p align = "justify">O fluxo se inicia quando o usuário paciente acessa a página inicial do sistema.</p>

1. O usuário acessa a página inicial do sistema sem estar logado;
2. O usuário clica em “Entrar” na barra superior da página;
3. O usuário é direcionado para uma página com os campos a serem preenchidos.
4. O usuário preenche os dados de login (ver item 6. Regras de negócio) solicitados e clica em “login”;
5. Os dados do usuário são validados; Estando corretos os dados o fluxo segue normalmente, caso contrário o fluxo segue para o fluxo alternativo 03(FA03).
6. O usuário é encaminhado para a página inicial de paciente.


#### 2.2.2 <a name="2_2_2">FA02 - Realizar logout</a>

<p align = "justify">O fluxo é iniciado quando o usuário está logado e deseja realizar logout do sistema.</p>

1. O usuário logado clica em “Log Out” em qualquer página da aplicação na barra superior.
2. O sistema realiza o procedimento de logout e retorna para a página inicial.

#### 2.2.3 <a name="2_2_3">FA03 - Dados de login incorretos</a>

<p align = "justify">O fluxo é iniciado quando o sistema detecta dados de login incorretos apresentados no fluxo básico.</p>

1. Uma mensagem é exibida para o usuário informando que os dados informados são inválidos.
2. O fluxo retorna para o item 2.1.4 do fluxo básico.


#### 2.2.4 <a name="2_2_4">FA04 - Recuperar senha de acesso</a>

<p align = "justify">O fluxo é iniciado quando o usuário deseja recuperar a senha de login.</p>

1. O usuário executa o item 2.1.2 do fluxo básico;
2. O usuário clica em “Recuperar senha”
3. A página de recuperação de senha é carregada.
4. O usuário preenche os dados de recuperação solicitados e clica em “Recuperar”.
5. O sistema envia e-mail com link para alteração de senha para o endereço eletrônico cadastrado.
6. O usuário acessa o e-mail cadastrado e clica no link recebido.
7. A página de alteração de senha é carregada.
8. O usuário preenche os dados solicitados e clica em “Alterar”.
9. O sistema executa as ações para alteração de senha.
10. A página de login é carregada.

___
## 3. <a name="3">Condições Prévias</a>

<p align = "justify">O usuário, independentemente do perfil, deve estar previamente cadastrado no sistema.</p>

___
## 4. <a name="4">Condições Posteriores</a>

<p align = "justify">No final deste fluxo o usuário estará logado no sistema. O usuário será encaminhado para a página inicial correspondente ao seu perfil de acordo com os fluxos básico ou FA01.</p>

___
## 5. <a name="5">Regras de Negócio</a>

RN|Campo|Formato|Obrigatoriedade|Valor
-|-|-|-|-
**RN01** |Email|String (6 a 150 caracteres)|Sim|exemplo@exemplo.com
**RN02** |Senha|String (6 a 12 caracteres)|Sim|--
___

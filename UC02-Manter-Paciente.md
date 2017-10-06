## Sumário

1. [UC02 - Manter Paciente](#1)
  - 1.1 [Descrição](#1.1)
  - 1.2 [Atores](#1.2)
2. [Fluxo de Eventos](#2)
  - 2.1 [FP01 - Fluxo Principal](#2.1)
  - 2.2 [Fluxos Alternativos](#2.2)
    - 2.2.1 [FA01 - Visualizar Perfil](#2.2.1)
    - 2.2.2 [FA02 - Alterar Perfil](#2.2.2)
    - 2.2.3 [FA03 - Validação do Nome](#2.2.3)
    - 2.2.4 [FA04 - Validação da Data de Nascimento](#2.2.4)
    - 2.2.5 [FA05 - Validação do Documento de Identificação](#2.2.5)
    - 2.2.8 [FA06 - Validação da Número de Telefone](#2.2.6)
    - 2.2.6 [FA07 - Validação da Senha](#2.2.7)
    - 2.2.7 [FA08 - Validação da Confirmação de Senha](#2.2.8)
    - 2.2.8 [FA09 - Validação do Sexo](#2.2.9)
3. [Pré-condições](#3)
4. [Pós-condições](#4)
5. [Regras de Negócio](#5)
___
## 1. <a name="1">UC02 - Manter Paciente</a>

### 1.1. <a name="1.1">Descrição</a>

<p align = "justify">O objetivo deste caso de uso é cadastrar, visualizar ou alterar o perfil do paciente no sistema.</p>

### 1.2. <a name="1.2"> Atores</a>

<p align = "justify">Paciente.</p>

___
## 2. <a name="2"> Fluxos de Eventos</a>

### 2.1 <a name="2.1">FP01 - Fluxo Principal</a>

<p align = "justify">O fluxo se inicia quando o paciente deseja efetuar seu cadastro.</p>

1. Ao clicar no link enviado pelo médico, o paciente é direcionado à página de cadastro.
2. O sistema apresenta os campos necessários para o cadastro do paciente(RN01, RN02, RN03, RN04, RN05, RN06 E RN07).
3. O paciente preenche os campos necessários e solicita a confirmação do cadastro.
4. O sistema valida os campos preenchidos pelo paciente seguindo os seguintes fluxos alternativos: FA03, FA04, FA05, FA06, FA07, FA08 e FA09.
5. O sistema informa o paciente que seu cadastro foi realizado com sucesso.


### 2.2 <a name="2.2">Fluxos Alternativos</a>

#### 2.2.1 <a name="2.2.1">FA01 - Visualizar Perfil</a>

<p align = "justify">O fluxo se inicia quando o paciente deseja visualizar seu perfil.</p>

1. O paciente seleciona a opção “visualizar perfil”.
2. O sistema apresenta os dados do paciente.
3. A visualização do perfil é concluída.


#### 2.2.2 <a name="2.2.2">FA02 - Alterar Perfil</a>

<p align = "justify">O fluxo se inicia quando o paciente deseja alterar os dados do seu perfil.</p>

1. O paciente clica na opção “editar perfil”.
2. O sistema apresenta os campos RN01, RN02, RN03, RN04, RN05, RN06 E RN07 para o paciente.
3. O paciente altera os campos desejados.
4. O sistema valida os dados alterados pelo paciente seguindo os seguintes fluxos alternativos: FA03, FA04, FA05, FA06, FA07, FA08 e FA09.
5. O sistema informa que os dados foram alterados com sucesso.


#### 2.2.3 <a name="2.2.3">FA03 - Validação do Nome</a>

1. O paciente preenche o campo RN01 com um nome inválido ou deixa o campo em branco.
2. O sistema mostra uma mensagem de erro.
3. O paciente retorna ao preenchimento do campo.

#### 2.2.4 <a name="2.2.4">FA04 - Validação da Data de Nascimento</a>

1. O paciente preenche o campo RN02 com uma data inválida ou deixa o campo em branco.
2. O sistema mostra uma mensagem de erro.
3. O paciente retorna ao preenchimento do campo.

#### 2.2.5 <a name="2.2.5">FA05 - Validação do Documento de Identificação</a>

1. O paciente preenche o campo RN03 com um documento de identificação inválido ou deixa o campo em branco.
2. O sistema deve mostrar uma mensagem de erro.
3. O paciente retorna ao preenchimento do campo.

#### 2.2.6 <a name="2.2.6">FA06 - Validação do Número de Telefone</a>

1. O paciente preenche o campo “Número de Telefone” (RN04) com um número de telefone inválido.
2. O sistema exibe uma mensagem de erro;
3. O paciente retorna ao preenchimento do campo.

#### 2.2.7 <a name="2.2.7">FA07 - Validação da Senha</a>

1. O paciente preenche o campo RN05 com uma senha inválida ou deixa o campo em branco.
2. O sistema deve mostrar uma mensagem de erro.
3. O paciente retorna ao preenchimento do campo.


#### 2.2.8 <a name="2.2.8">FA08 - Validação da Confirmação de Senha</a>

1. O paciente preenche o campo RN06 com um conteúdo diferente do campo RN05 ou deixa o campo em branco.
2. O sistema deve mostrar uma mensagem de erro.
3. O paciente retorna ao preenchimento do campo.

#### 2.2.9 <a name="2.2.9">FA09 - Validação do Sexo</a>

1. O paciente não seleciona nenhuma das opções do campo RN07.
2. O sistema deve mostrar uma mensagem de erro.
3. O paciente retorna ao preenchimento do campo.

___
## 3. <a name="3">Pré-condições</a>

<p align = "justify">Para o efetuar o cadastro do paciente, o mesmo precisa ter recebido um convite enviado pelo seu médico. Para a visualização ou alteração do seu perfil, o paciente deve estar logado no sistema.</p>

___

## 4. <a name="4">Pós-condições</a>

<p align = "justify">No final do caso de uso o perfil do paciente será criado, alterado ou visualizado de acordo com o fluxo seguido pelo paciente.</p>

___

## 5. <a name="5">Regras de Negócio</a>

RN|Campo|Formato|Obrigatoriedade|Valor
-|-|-|-|-
**RN01** |Nome|String (5 a 50 caracteres)|Sim|--
**RN02** |Data de Nascimento|Data (10 caracteres)|Sim|dd/mm/yyyy
**RN03** |Documento de identificação(CPF, Certidão de nascimento ou RG)|String de até 32 caracteres|Sim|999.000.999-00
**RN04** |Número de Telefone|String (de 10 até 11 caracteres)|Não|6199999999
**RN05** |Senha|String (6 a 12 caracteres alfanuméricos)|Sim|--
**RN06** |Confirmação de Senha|String (6 a 12 caracteres alfanuméricos)|Sim|--
**RN07** |Sexo|Caixa de seleção|Sim|M ou F
___

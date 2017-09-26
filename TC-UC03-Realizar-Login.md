## TC UC 03 - Realizar Login

___
**TC 01 - Login realizado com sucesso**

* **Descrição**

<p align = "justify">Verifica se o login do usuário independentemente do perfil foi realizado com sucesso.</p>

* **Pré-Condições**

<p align = "justify">Usuário preencheu os campos necessários e os dados foram validados de acordo com a base de dados.</p>

* **Pós-Condições**

<p align = "justify">Usuário logado no sistema.</p>

* **Dados Necessários**

<p align = "justify">E-mail e senha.</p>

___
**TC 02 - Login não realizado/senha incorreta**

* **Descrição**

<p align = "justify">Verifica se o login do usuário não foi realizado por motivo de senha incorreta.</p>

* **Pré-Condições**

<p align = "justify">Usuário preencheu os dados necessários, porém a senha não corresponde com senha registrada na base de dados.</p>

* **Pós-Condições**

<p align = "justify">Usuário não é logado no sistema e recebe mensagem de senha incorreta.</p>

* **Dados Necessários**

<p align = "justify">E-mail e senha.</p>

___
**TC 03 - Login não realizado/usuário não encontrado**

* **Descrição**

<p align = "justify">Verifica se os dados informados pelo usuário estão cadastrados na base de dados.</p>

* **Pré-Condições**

<p align = "justify">Usuário preencheu os dados necessários, porém o e-mail informado não foi localizado na base de dados.</p>

* **Pós-Condições**

<p align = "justify">Usuário não é logado no sistema e recebe aviso de não existência de usuário.</p>

* **Dados Necessários**

<p align = "justify">E-mail e senha.</p>

___
**TC 04 - Senha e/ou e-mail não informados**

* **Descrição**

<p align = "justify">Verifica se o usuário preencheu os campos e-mail e senha.</p>

* **Pré-Condições**

<p align = "justify">Usuário tenta efetuar login sem preencher dados de login.</p>

* **Pós-Condições**

<p align = "justify">Usuário não é logado no sistema e recebe notificação de não preenchimento.</p>

* **Dados Necessários**

<p align = "justify">E-mail e senha.</p>

___
**TC 05 - Perfil logado encaminhado para a página correta**

* **Descrição**

<p align = "justify">Verifica se a página carregada após login é a página correta para o perfil(profissional da saúde ou paciente).</p>

* **Pré-Condições**

<p align = "justify">Usuário realizar login com sucesso no sistema.</p>

* **Pós-Condições**

<p align = "justify">Após o login ser efetuado com sucesso, a página de receituário é carregada para o profissional da saúde ou a página do paciente é carregada para o paciente.</p>

* **Dados Necessários**

<p align = "justify">E-mail e senha validados.</p>

___
**TC 06 - Login não realizado/senha inválida**

* **Descrição**

<p align = "justify">Verifica se a senha inserida é válida de acordo com a regra de negócio.</p>

* **Pré-Condições**

<p align = "justify">Usuário preencheu os dados necessários porém a senha não está de acordo com a regra de negócio.</p>

* **Pós-Condições**

<p align = "justify">Usuário não é logado no sistema e recebe mensagem de senha inválida.</p>

* **Dados Necessários**

<p align = "justify">E-mail e senha.</p>

___
**TC 07 - Login não realizado/e-mail inválido**

* **Descrição**

<p align = "justify">Verifica se o e-mail inserido é válido de acordo com a regra de negócio.</p>

* **Pré-Condições**

<p align = "justify">Usuário preencheu os dados necessários porém o e-mail não está de acordo com a regra de negócio.</p>

* **Pós-Condições**

<p align = "justify">Usuário não é logado no sistema e recebe mensagem de e-mail inválido.</p>

* **Dados Necessários**

<p align = "justify">E-mail e senha.</p>
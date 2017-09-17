## TC UC 03 - Realizar Login
___
**TC 01 - Login realizado com sucesso**

* **Descrição**

Verifica se o login do usuário independentemente do perfil foi realizado com sucesso.

* **Pré-Condições**

Usuário preencheu os campos necessários e os dados foram validados de acordo com a base de dados.

* **Pós-Condições**

Usuário logado no sistema.

* **Dados Necessários**

E-mail e senha.
___

**TC 02 - Login não realizado/senha inválida**

* **Descrição**

Verifica se o login do usuário não foi realizado por motivo de senha inválida.

* **Pré-Condições**

Usuário preencheu os dados necessários, porém a senha não corresponde com senha registrada na base de dados.

* **Pós-Condições**

Usuário não é logado no sistema e recebe mensagem de senha inválida.

* **Dados Necessários**

Senha.
___

**TC 03 - Login não realizado/usuário não encontrado**

* **Descrição**

Verifica se os dados informados pelo usuário estão cadastrados na base de dados.

* **Pré-Condições**

Usuário preencheu os dados necessários, porém o e-mail informado não foi localizado na base de dados.

* **Pós-Condições**

Usuário não é logado no sistema e recebe aviso de não existência de usuário.

* **Dados Necessários**

E-mail.
___

**TC 04 - Senha e/ou e-mail não informados**

* **Descrição**

Verifica se o usuário preencheu os campos e-mail e senha.

* **Pré-Condições**

Usuário tenta efetuar login sem preencher dados de login.

* **Pós-Condições**

Usuário não é logado no sistema e recebe notificação de não preenchimento.

* **Dados Necessários**

E-mail e senha.
___

**TC 05 - Perfil logado encaminhado para a página correta**

* **Descrição**

Verifica se a página carregada após login é a página correta para o perfil(profissional da saúde ou paciente)

* **Pré-Condições**

Usuário realizar login com sucesso no sistema.

* **Pós-Condições**

Após o login ser efetuado com sucesso, a página de receituário é carregada para o profissional da saúde ou a página do paciente é carregada para o paciente.

* **Dados Necessários**

E-mail e senha validados.
___

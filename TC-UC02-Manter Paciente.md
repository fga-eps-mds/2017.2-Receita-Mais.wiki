## TC UC 02 - Manter Paciente


**TC 01 - Paciente cadastrado com sucesso**

* **Descrição**

    O caso de teste verifica se o cadastro do paciente no sistema foi realizado com sucesso.
* **Pré-condições**

	O paciente precisa estar conectado à internet e ter preenchido todos os campos de forma válida.

* **Pós-condições**

	Um paciente é adicionado ao banco de dados.

* **Dados Necessários**

	Nome, Data de nascimento, CPF, Número de telefone, Sexo, Senha e Confirmação de Senha.

**TC 02 - Falha no cadastro do paciente**

* **Descrição**

	O caso de teste verifica se o cadastro do paciente no sistema não foi realizado com sucesso.

* **Pré-condições**

	Preenchimento dos campos feita pelo paciente de forma inválida, tentativa de cadastro de um paciente já registrado no sistema ou falha na conexão com a internet.

* **Pós-condições**

	O sistema irá exibir uma mensagem de erro.

* **Dados Necessários**

	Nome, Data de nascimento, CPF, Número de telefone, Sexo, Senha e Confirmação de Senha.

**TC 03 - Dados do paciente editados com sucesso**

* **Descrição**

	O caso de teste verifica se os dados do paciente foram alterados no sistema com sucesso.

* **Pré-condições**

	O paciente deve estar logado no sistema e os dados que o paciente queira alterar estejam preenchidos de forma válida.

* **Pós-condições**

	Um paciente é alterado no banco de dados.

* **Dados Necessários**

	Nome, Data de Nascimento, Número de telefone, Sexo e Senha.

**TC 04 - Falha ao editar dados do paciente**

* **Descrição**

	O caso de teste verifica se a alteração de dados do paciente no sistema não foi realizada com sucesso.

* **Pré-condições**

	O paciente deve estar logado no sistema, os dados que o paciente queira alterar estejam preenchidos de forma inválida ou falha na conexão com a internet.

* **Pós-condições**

	O sistema irá exibir uma mensagem de erro e indicará quais campos foram preenchidos incorretamente, para que o usuário os altere de forma correta.

* **Dados Necessários**

    Nome, Data de Nascimento, Número de telefone, Sexo e Senha.

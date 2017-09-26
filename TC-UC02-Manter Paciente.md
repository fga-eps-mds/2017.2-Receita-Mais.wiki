## TC UC 02 - Manter Paciente

___
**TC 01 - Paciente cadastrado com sucesso**

* **Descrição**

<p align = "justify">O caso de teste verifica se o cadastro do paciente no sistema foi realizado com sucesso.</p>

* **Pré-condições**

<p align = "justify">O paciente precisa estar conectado à internet e ter preenchido todos os campos de forma válida.</p>

* **Pós-condições**

<p align = "justify">Um paciente é adicionado ao banco de dados.</p>

* **Dados Necessários**

<p align = "justify">Nome, Data de nascimento, documento de identificação, Número de telefone, Sexo, Senha e Confirmação de Senha.</p>

___
**TC 02 - Falha no cadastro do paciente**

* **Descrição**

<p align = "justify">O caso de teste verifica se o cadastro do paciente no sistema não foi realizado com sucesso.</p>

* **Pré-condições**

<p align = "justify">Preenchimento dos campos feita pelo paciente de forma inválida, tentativa de cadastro de um paciente já registrado no sistema ou falha na conexão com a internet.</p>

* **Pós-condições**

<p align = "justify">O sistema irá exibir uma mensagem de erro.</p>

* **Dados Necessários**

<p align = "justify">Nome, Data de nascimento, documento de identificação, Número de telefone, Sexo, Senha e Confirmação de Senha.</p>

___
**TC 03 - Dados do paciente editados com sucesso**

* **Descrição**

<p align = "justify">O caso de teste verifica se os dados do paciente foram alterados no sistema com sucesso.</p>

* **Pré-condições**

<p align = "justify">O paciente deve estar logado no sistema e os dados que o paciente queira alterar estejam preenchidos de forma válida.</p>

* **Pós-condições**

<p align = "justify">Um paciente é alterado no banco de dados.</p>

* **Dados Necessários**

<p align = "justify">Nome, Data de Nascimento, Número de telefone, Sexo e Senha.</p>

___
**TC 04 - Falha ao editar dados do paciente**

* **Descrição**

<p align = "justify">O caso de teste verifica se a alteração de dados do paciente no sistema não foi realizada com sucesso.</p>

* **Pré-condições**

<p align = "justify">O paciente deve estar logado no sistema, os dados que o paciente queira alterar estejam preenchidos de forma inválida ou falha na conexão com a internet.</p>

* **Pós-condições**

<p align = "justify">O sistema irá exibir uma mensagem de erro e indicará quais campos foram preenchidos incorretamente para que o usuário os altere de forma correta.</p>

* **Dados Necessários**

<p align = "justify">Nome, Data de Nascimento, Número de telefone, Sexo e Senha.</p>

___

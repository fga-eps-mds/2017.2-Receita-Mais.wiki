## TC UC 01 - Manter Profissional da Saúde

___
**TC 01 - Profissional da saúde cadastrado com sucesso**

* **Descrição**

<p align = "justify">Testa se o cadastro do profissional da saúde foi realizado com sucesso.</p>

* **Pré-Condições**

<p align = "justify">O profissional de saúde precisa estar conectado à internet e ter preenchido todos os campos de forma válida.</p>

* **Pós-Condições**

<p align = "justify">O profissional da saúde poderá visualizar, editar e excluir sua conta.</p>

* **Dados Necessários**

<p align = "justify">Número do CRM, UF do CRM, Nome, Email, Data de Nascimento, Número de Telefone, Senha e Confirmação de Senha.</p>

**TC 02 - Falha no cadastro do Profissional da saúde**

* **Descrição**

<p align = "justify">Testa se o cadastro não foi realizado com sucesso.</p>

* **Pré-Condições**

<p align = "justify">Não preenchimento dos campos de forma válida pelo profissional da saúde, ou preenchimento com dados já cadastrados no sistema, ou falha na conexão com a internet.</p>

* **Pós-Condições**

<p align = "justify">Exibir uma mensagem de erro, indicando os campos que foram preenchidos de forma inválida.</p>

* **Dados Necessários**

<p align = "justify">Número do CRM, UF do CRM, Nome, Email, Data de Nascimento, Número de Telefone, Senha e Confirmação de Senha.</p>

___
**TC 03 - Dados editados com sucesso**

* **Descrição**

<p align = "justify">Testa se os dados do profissional da saúde foram alterados com sucesso.</p>

* **Pré-Condições**

<p align = "justify">É necessário que o profissional esteja logado no sistema, preencha os campos que ele deseja alterar de forma válida e esteja conectado à internet.</p>

* **Pós-Condições**

<p align = "justify">Os dados são alterados com sucesso.</p>

* **Dados Necessários**

<p align = "justify">Nome, Email,  Data de Nascimento, Número de Celular e Senha. Os outros dados não são necessários pois eles não podem ser alterados.</p>

___
**TC 04 - Falha ao editar dados**

* **Descrição**

<p align = "justify">Testa se os dados não foram alterados.</p>

* **Pré-Condições**

<p align = "justify">O profissional da saúde precisa estar logado no sistema e durante a alteração dos seus dados, preencher os dados de forma inválida, ou com dados já registrados no banco de dados do sistema, ou perder a conexão com a internet.</p>

* **Pós-Condições**

<p align = "justify">O sistema deve exibir um aviso indicando que os dados não foram alterados e mostrar quais campos foram preenchidos de forma inválida ou já presente no sistema, para que o usuário os altere de forma correta.</p>

* **Dados Necessários**

<p align = "justify">Nome, Email,  Data de Nascimento, Número de Celular e Senha. Os outros dados não são necessários pois eles não podem ser alterados.</p>


___
**TC 05 - Conta excluída com sucesso**

* **Descrição**

<p align = "justify">Testa se a conta do profissional da saúde foi deletada.</p>

* **Pré-Condições**

<p align = "justify">Estar conectado à internet, logado no sistema e ter preenchido o campo de confirmação de senha ao tentar excluir sua conta.</p>

* **Pós-Condições**

<p align = "justify">O sistema deve informar que o perfil foi excluído com sucesso e redirecionar o profissional da saúde para a página inicial.</p>

* **Dados Necessários**

<p align = "justify">Nenhum.</p>

___
**TC 06 - Conta não excluída por inserção de senha inválida**

* **Descrição**

<p align = "justify">Testa se a conta do profissional da  saúde não pode ser deletada.</p>

* **Pré-Condições**

<p align = "justify">Estar logado no sistema e durante a exclusão da conta ter preenchido o campo de confirmação de senha de forma **inválida**, ou ter perdido sua conexão com à internet.</p>

* **Pós-Condições**

<p align = "justify">O sistema deve exibir uma mensagem informando que a conta não foi excluída e que a senha informada no campo confirmação de senha não é válida.</p>

* **Dados Necessários**

<p align = "justify">Nenhum.</p>

___

**TC 07 - Conta não excluída por inserção de senha errada**

* **Descrição**

<p align = "justify">Testa se a conta do profissional da  saúde não pode ser deletada.</p>

* **Pré-Condições**

<p align = "justify">Estar logado no sistema e durante a exclusão da conta ter preenchido o campo de confirmação de senha de forma **incorreta**, ou ter perdido sua conexão com à internet.</p>

* **Pós-Condições**

<p align = "justify">O sistema deve exibir uma mensagem informando que a conta não foi excluída e que a senha informada no campo confirmação de senha não está correta (não bate com o que foi inserido no campo de senha).</p>

* **Dados Necessários**

<p align = "justify">Nenhum.</p>

___

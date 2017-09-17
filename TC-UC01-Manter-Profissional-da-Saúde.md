## TC UC 01 - Manter Profissional da Saúde

**TC 01 - Profissional da Saúde cadastrado com sucesso**

* **Descrição**
Testa se o cadastro do profissional da saúde foi realizado com sucesso.

* **Pré-Condições**
O profissional precisa estar conectado à internet e ter preenchido todos os campos de forma válida. 

* **Pós-Condições**
O profissional da saúde poderá visualizar, editar e excluir sua conta.

* **Dados Necessários**
Número do CRM, UF do CRM, Nome, Email, Data de Nascimento, Número de Telefone, Senha e Confirmação de Senha.

**TC 02 - Falha no cadastro do Profissional da saúde**

* **Descrição**
Testa se o cadastro não foi realizado com sucesso.

* **Pré-Condições**
Não preenchimento dos campos de forma válida pelo profissional da saúde, ou preenchimento com dados já cadastrados no sistema, ou falha na conexão com a internet. 

* **Pós-Condições**
Exibir uma mensagem de erro, indicando os campos que foram preenchidos de forma inválida.

* **Dados Necessários**
Número do CRM, UF do CRM, Nome, Email, Data de Nascimento, Número de Telefone, Senha e Confirmação de Senha.

**TC 03 - Dados editados com sucesso**

* **Descrição**
Testa se os dados do profissional da saúde foram alterados com sucesso.

* **Pré-Condições**
É necessário que o profissional esteja logado no sistema, preencha os campos que ele deseja alterar de forma válida e esteja conectado à internet. 

* **Pós-Condições**
Os dados são alterados com sucesso.

* **Dados Necessários**
Nome, Email,  Data de Nascimento, Número de Celular e Senha. Os outros dados não são necessários pois eles não podem ser alterados.

**TC 04 - Falha ao editar dados**

* **Descrição**
Testa se os dados não foram alterados.

* **Pré-Condições**
O profissional da saúde precisa estar logado no sistema e durante a alteração dos seus dados, preencher os dados de forma inválida, ou com dados já registrados no banco de dados do sistema, ou perder a conexão com a internet. 

* **Pós-Condições**
O sistema deve exibir um aviso indicando que os dados não foram alterados e mostrar quais campos foram preenchidos de forma inválida ou já presente no sistema, para que o usuário os altere de forma correta. 

* **Dados Necessários**
Nome, Email,  Data de Nascimento, Número de Celular e Senha. Os outros dados não são necessários pois eles não podem ser alterados.

**TC 05 - Conta excluída com sucesso**

* **Descrição**
Testa se a conta do profissional da saúde foi deletada.

* **Pré-Condições**
Estar conectado à internet, logado no sistema e ter preenchido o campo de confirmação de senha ao tentar excluir sua conta.

* **Pós-Condições**
O sistema deve informar que o perfil foi excluído com sucesso e redirecionar o profissional da saúde para a página inicial.

* **Dados Necessários**
Nenhum.

**TC 06 - Conta não excluída**

* **Descrição**
Testa se a conta do profissional da  saúde não pode ser deletada.

* **Pré-Condições**
Estar logado no sistema e durante a exclusão da conta ter preenchido o campo de confirmação de senha de forma incorreta, ou ter perdido sua conexão com à internet.

* **Pós-Condições**
O sistema deve exibir uma mensagem informando que a conta não foi excluída e que a senha informada no campo confirmação de senha não é válida.

* **Dados Necessários**
Nenhum.




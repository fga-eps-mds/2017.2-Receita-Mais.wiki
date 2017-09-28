___

## Classes de Equivalência

Classes de Equivalência|Entrada|Válidas|Inválidas
-|-|-|-
CE01|Nome|String com no mínimo 5 e no máximo 50 caracteres alfabéticos. Caracteres de A-Z, a-z.|String nula (campo não preenchido), string com tamanho inferior a 5 caracteres ou com tamanho superior a 50 caracteres.
CE02|Email|Email com no mínimo 6 e no máximo 150 caracteres alfanuméricos. Caracteres A-Z, a-z, 0-9. Além desses, é permitido usar: “-”, “_”, “.”, “+”, “@”.|Espaços em branco, campo nulo, preenchido com e-mail previamente registrado, com tamanho inferior a 6 caracteres ou superior a 150 caracteres. A inexistência de pelo menos um "@" e um ".". A inexistência de pelo menos 1 caractere alfanumérico antes e depois dos caracteres “@” e “.”
CE03|Data de Nascimento|Data no formato: dd/mm/yyyy|Campo nulo (não preenchido), a inexistência de uma “/” após o dia e mês.
CE04|Número de Telefone|String com no máximo 11 caracteres numéricos ou string nula (campo não preenchido). Caracteres 0-9.|String com caracteres não numéricos ou string com tamanho superior a 11 caracteres.
CE05|Sexo|String de 1 caractere (opção “Feminino” ou “Masculino”)|String nula (campo não preenchido) ou string com valor diferente de “M” ou “F”.
CE06|Número do CRM|String de 5 caracteres numéricos. Caracteres 0-9.|String nula (campo não preenchido), campo preenchido com string já cadastrada no sistema, string com tamanho diferente de 5 caracteres ou string com caracteres não numéricos.
CE07|UF do CRM|String de 2 caracteres alfabéticos (opção entre as siglas dos estados brasileiros).|String nula (campo não preenchido) ou string com valor diferente dos valores disponíveis entre as opções de preenchimento.
CE08|Senha|String com no mínimo 6 e no máximo 12 caracteres alfanuméricos.|String nula (campo não preenchido), string com tamanho inferior a 6 caracteres ou com tamanho superior a 12 caracteres.
CE09|Confirmação de Senha|String com no mínimo 6 e no máximo 12 caracteres alfanuméricos. String igual à entrada inserida no campo de “Senha” (correta).|String nula (campo não preenchido), string com tamanho inferior a 6 caracteres, com tamanho superior a 12 caracteres ou string diferente do que foi inserido no campo “Senha” (errada).

___

## Resultados

Caso de Teste|Entrada|Resultado Esperado|Resultado Obtido|Status
-|-|-|-|-
TC 01 - Profissional da Saúde Cadastrado com Sucesso.|O usuário selecionou a opção de cadastrar nova conta e os campos para cadastro foram preenchidos de maneira **válida**. (CE01, CE02, CE03, C0E4, CE05, CE06, CE07, CE08, CE09).|Profissional da saúde cadastrado com sucesso no sistema.|O novo usuário profissional da saúde foi cadastrado com sucesso no sistema.|Sucesso.
TC 02 - Falha no Cadastro do Profissional da Saúde.|O usuário selecionou a opção de cadastrar nova conta os campos para cadastro foram preenchidos de maneira **inválida**. (CE01, CE02, CE03, C0E4, CE05, CE06, CE07, CE08, CE09)|Mensagens de erro referentes às possíveis falhas ocorridas no cadastramento de novo usuário.|As mensagens de erro referentes à maioria das falhas ocorridas foram exibidas, porém, as mensagens referentes ao cadastro de usuários com “Número de Telefone” que possui caracteres não numéricos e com “Nome” que possui caracteres não alfabéticos não foram exibidas e o usuário foi cadastrado com tais informações inválidas (CE01, CE04). A mensagem de erro referente a “Número de CRM” já existente não está sendo exibida, embora o usuário não consiga se cadastrar com tal dado inválido (CE06).|Falha.
TC 03 - Dados Editados com Sucesso.|O usuário selecionou a opção de alteração de conta e os campos disponíveis para edição foram preenchidos de maneira **válida**. (CE01, CE02, CE03, C0E4, CE08, CE09)|Dados do perfil do usuário profissional da saúde alterados com sucesso.|Os novos dados do perfil do profissional da saúde foram editados e salvos no sistema com sucesso.|Sucesso.
TC 04 - Falha ao Editar Dados.|O usuário selecionou a opção de alteração de conta e os campos disponíveis  para edição foram preenchidos de maneira **inválida**. (CE01, CE02, CE03, C0E4, CE08, CE09)|Mensagens de erro referentes às possíveis falhas na edição do perfil do usuário profissional da saúde.|As mensagens de erro referentes à maioria das falhas ocorridas foram exibidas, porém, as mensagens referentes à edição de dados de usuários com “Número de Telefone” que possui caracteres não numéricos e com “Nome” que possui caracteres não alfabéticos não foram exibidas e o perfil do usuário foi alterado com tais informações inválidas. (CE01, CE04)|Falha.
TC 05 - Conta Excluída com Sucesso.|O usuário selecionou a opção de exclusão de conta e o campo de confirmação de senha foi preenchido de maneira **válida**. (C09)|Perfil do usuário profissional da saúde excluído com sucesso.|O perfil do usuário profissional da saúde foi excluído com sucesso.|Sucesso.
TC 06 - Conta Não Excluída por Inserção de Senha Inválida.|O usuário selecionou a opção de exclusão de conta e o campo de confirmação de senha foi preenchido de maneira **inválida**. (C09)|Perfil do usuário profissional da saúde não excluído.|Não está disponível para o usuário o campo “Confirmação de Senha” a ser preenchido para fazer a exclusão da conta.|Falha.
TC 07 - Conta Não Excluída por Inserção de Senha Errada.|O usuário selecionou a opção de exclusão de conta e o campo de confirmação de senha foi preenchido de maneira **errada**.(C09)|Perfil do usuário profissional da saúde não excluído.|Não está disponível para o usuário o campo “Confirmação de Senha” a ser preenchido para fazer a exclusão da conta.|Falha.

___

Caso de teste|Entrada|Classes de equivalência válidas|Classes de equivalência inválidas
-|-|-|-
TC UC03|E-mail|Formato: exemplo@exemplo.com;permitidos caracteres alfanuméricos e os caracteres especiais(‘.’,’ _’, ‘-’, ‘@’, ‘+’) ;String entre 6 e 150 caracteres;| Campo nulo ou vazio e string com caracteres especiais que não sejam os especificados na coluna anterior; espaço em branco; String com menos de 6 ou mais de 150 caracteres.
TC UC03|Senha|String entre 6 e 12 caracteres;Caracteres alfanuméricos e/ou caracteres especiais.|Campo nulo ou vazio e string com menos de 6 caracteres ou mais de 12 caracteres;

Caso de teste|Entrada|Resultado esperado|Resultado obtido|Status
-|-|-|-|-
TC01 - Login realizado com sucesso|O usuário (paciente ou profissional da saúde) digita dados de login válidos. |Dados validados e o usuário é logado no sistema.|Usuário logado no sistema.|Sucesso.
TC02 - Login não realizado/senha incorreta|O usuário (paciente ou profissional da saúde) digita e-mail válido e senha incorreta.|Dados validados. Usuário não é logado e recebe mensagem de senha incorreta.|Usuário não logado, recebe a mensagem “usuário não none” para ambos os perfis. Deve receber a mensagem de senha incorreta.|Falhou.
TC 03 - Login não realizado/usuário não encontrado|O usuário (paciente ou profissional da saúde) digita e-mail não cadastrado.|Dados validados. Usuário não é logado no sistema e recebe mensagem de usuário não existente.|Usuário recebe a mensagem “usuário não none”. Deveria receber a mensagem de usuário não existente.|Falhou.
TC 04 - Senha e/ou e-mail não informados|O usuário tenta realizar login sem preencher campos e-mail e/ou senha.|O usuário ao clicar em “Login” recebe mensagem de que um ou outro campo não foi preenchido.|O usuário ao clicar em “Login” recebe mensagem de que um ou outro campo não foi preenchido.|Sucesso.
TC 05 - Perfil logado encaminhado para a página correta|O usuário, independente do perfil tenta realizar login com dados válidos.|O usuário é encaminhado para a página receituário(profissional de saúde) ou página do paciente(paciente).|Ambos os perfis são encaminhados para a página .../user/home com o botão “Criar Profissional de Saúde”|Falhou.
TC06 - Login não realizado/senha inválida|O usuário (paciente ou profissional da saúde) digita e-mail válido e senha inválida(senha com menos de 6 ou mais de 12 caracteres).|Dados verificados. Usuário não é logado e recebe mensagem de senha inválida de acordo com as regras de negócio.|Usuário não logado, sistema não apresenta a mensagem de senha inválida.|Falhou.
TC07 - Login não realizado/e-mail inválido|O usuário (paciente ou profissional da saúde) digita e-mail inválido.|Dados verificados. Usuário não é logado e recebe mensagem de e-mail inválido de acordo com as regras de negócio.|Usuário não logado, sistema não apresenta a mensagem de e-mail inválido.|Sucesso.






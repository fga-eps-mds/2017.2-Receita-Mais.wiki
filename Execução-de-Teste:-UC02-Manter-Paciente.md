## Classes de equivalência

**Casos de teste**|**Entrada**|**Classes de equivalências válidas**|**Classes de equivalências inválidas**
-|-|-|-|
TC UC 02|Nome|Texto com no mínimo 5 e no máximo 50. Caracteres de a-z, A-Z.|Espaços em branco, campo nulo, caracteres numéricos ou especiais. Nomes com menos de 5 caracteres ou com mais de 50 caracteres.|
TC UC 02|E-mail|E-mail com no mínimo 6 caracteres. Esses caracteres podem ser alfanuméricos ou especiais.|Espaços em branco, campo nulo ou preenchido com e-mail previamente registrado. A inexistência de pelo menos um "@" e um ".". A inexistência de pelo menos 1 caractere alfanumérico antes e depois do caractere “@”. A inexistência de pelo menos 2 caracteres alfanuméricos apoś o “.”.| 
TC UC 02|Data de Nascimento|Data no formato: dia/mês/ano. Os caracteres devem ser numéricos ou “/”.|Espaços em branco, campo nulo, caracteres alfabéticos e formato inválido. A inexistência de uma “/” após o dia e mês .|
TC UC 02|Documento de Identificação(CPF, Certidão de Nascimento e RG)|Texto com no máximo 32 caracteres numéricos.| Espaços em branco, campo nulo. Documentos de identificação com mais de 32 caracteres.|
TC UC 02|Número de Telefone|Campo sem preenchimento ou com texto de no máximo 11 caracteres numéricos.|Números de telefone com mais de 11 caracteres.|
TC UC 02|Senha|Texto com no mínimo 6 e no máximo 12 caracteres alfanuméricos.|Espaços em branco, campo nulo, caracteres especiais e senhas com menos de 6 caracteres ou com mais de 12 caracteres.|
TC UC 02|Confirmação de Senha|Texto com no mínimo 6 e no máximo 12 caracteres alfanuméricos.|Espaços em branco, campo nulo, caracteres especiais, confirmação de senha diferente do campo senha e senhas com menos de 6 caracteres ou com mais de 12 caracteres.|
TC UC 02|Sexo|Seleção da opção “Masculino” ou “Feminino”. ||

## Resultados


Casos de teste|Entrada|Resultado Esperado|Resultado Obtido|Status
-|-|-|-|-
TC 01 - Paciente cadastrado com sucesso|Cadastrar paciente com informações válidas.|Paciente cadastrado e nenhuma mensagem de erro é mostrada ao paciente.|Quando o tamanho do campo documento de identidade é menor que 10 caracteres, o paciente não é cadastrado e o sistema mostra uma mensagem de erro. Nos demais casos o cadastro funciona normalmente, porém a validação dos tipos de caracteres dos campos nome, documento de identidade, número de telefone, senha e confirmação de senha ainda não é realizada.|Falhou
TC 02 - Falha no cadastro do paciente|Cadastrar paciente com informações inválidas|O sistema indica os campos inválidos e aguarda por novas entradas|O sistema indica os campos inválidos e aguarda por novas entradas|Sucesso
TC 03 - Dados do paciente editados com sucesso|Editar paciente com informações válidas|Paciente editado e nenhuma mensagem de erro é mostrada ao paciente.|Paciente editado e nenhuma mensagem de erro é mostrada ao paciente, porém a validação dos tipos de caracteres dos campos nome, número de telefone, senha e confirmação de senha ainda não é realizada.|Falhou
TC 04 - Falha ao editar dados do paciente|Editar paciente com informações inválidas|O sistema indica os campos inválidos e aguarda por novas entradas|O sistema indica os campos inválidos e aguarda por novas entradas|Sucesso




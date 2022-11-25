# 1. Testes de Casos de Uso

## 1.1 - E1: Adicionar Aluno
### 1.1.1 - Possíveis Cenários
Cenários	|Sequência de Fluxos
Cenário 01	|Fluxo principal	
Cenário 02	|Fluxo principal	Fluxo alternativo 4.1
Cenário 03	|Fluxo principal	Fluxo alternativo 4.2

### 1.1.2 - Tabela de Decisão
Tabela de Decisão
Cenário	01	02	03
Registro Cbj	Válido	Válido	
Nome	Válido	Válido	Válido
CPF	Válido	Inválido	Não preenchido
RG	Válido	Inválido	Válido
Órgão Emissor	Válido	Válido	Válido
E-mail	Válido	Inválido	Válido
Data de nascimento	Válido	Válido	Válido
Telefone 1	Válido	Válido	Válido
Telefone 2	Válido	Válido	Válido
Pós-condição	Cadastrado
Emite carteira de filiado.	Erro: dados inválidos
Solicita que os dados inválidos sejam corrigidos.	Erro: dados obrigatórios faltantes
Solicita que os dados obrigatórios sejam preenchidos.
1.1.3 - Roteiro de Teste
1.1.3.1 - Cenário 01
Assegurar que o sistema esteja iniciado na tela principal.
Selecionar a opção "Cadastrar Aluno"
Após exibir a tela de cadastro de aluno:
Verificar se os campos estão vazios
Preencher o campo "Registro Cbj" = 1123
Preencher o campo "Nome" = Carlos Araújo
Preencher o campo "CPF" = 421.400.500-70
Preencher o campo "RG" = 50.057.060-7
Preencher o campo "Órgão Emissor" = SSP
Preencher o campo "E-mail" = [carlos.araujo@hotmail.com](mailto:carlos.araujo@hotmail.com)
Preencher o campo "Data de nascimento" = 05/03/1986
Preencher o campo "Telefone 1" = (94) 2576-4833
Preencher o campo "Telefone 2" = (79) 2717-5668
Selecionar a opção "Confirmar cadastro"
Verificar se foi retornada uma mensagem confirmando a filiação do aluno e fornecendo o seu número de filiado.
1.1.3.2 - Cenário 02
Assegurar que o sistema esteja iniciado na tela principal.
Selecionar a opção "Cadastrar Aluno"
Após exibir a tela de cadastro de aluno:
Verificar se os campos estão vazios
Preencher o campo "Registro Cbj" = 1123
Preencher o campo "Nome" = Carlos Araújo
Preencher o campo "CPF" = 42040.500-70
Preencher o campo "RG" = 50.057.060-7
Preencher o campo "Órgão Emissor" = SSP
Preencher o campo "E-mail" = 123carlos.araujo@hotmail
Preencher o campo "Data de nascimento" = 05/03/1986
Preencher o campo "Telefone 1" = (94) 2576-4833
Preencher o campo "Telefone 2" = (79) 2717-5668
Selecionar a opção "Confirmar cadastro"
Verificar se foi retornada uma mensagem informando que dados inválidos foram inseridos e que é preciso corrigi-los.
1.1.3.3 - Cenário 03
Assegurar que o sistema esteja iniciado na tela principal.
Selecionar a opção "Cadastrar Aluno"
Após exibir a tela de cadastro de aluno:
Verificar se os campos estão vazios
Manter vazio o campo "Registro Cbj" = ""
Preencher o campo "Nome" = Carlos Araújo
Manter vazio o campo "CPF" = ""
Preencher o campo "RG" = 50057.060-7
Preencher o campo "Órgão Emissor" = SSP
Preencher o campo "E-mail" = 123carlos.araujo@hotmail
Preencher o campo "Data de nascimento" = 05/03/1986
Preencher o campo "Telefone 1" = (94) 2576-4833
Preencher o campo "Telefone 2" = (79) 2717-5668
Selecionar a opção "Confirmar cadastro"
Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.

## 1.2 - E2: Atualizar Aluno
### 1.2.1 - Possíveis Cenários
Cenários	Sequência de Fluxos
Cenário 01	Fluxo principal	
Cenário 02	Fluxo principal	Fluxo alternativo 3.1
Cenário 03	Fluxo principal	Fluxo alternativo 6.1
Cenário 04	Fluxo principal	Fluxo alternativo 6.2
1.2.2 - Decisão
Tabela de Decisão
Cenário	01	02	03	04
Registro Cbj	Válido	Não preenchido	Válido	Válido
Nome	Válido	Válido	Inválido	Não preenchido
Pós-condição	Atualizado	Atualizado	Erro: dados inválidos
Solicita que os dados inválidos sejam corrigidos.	Erro: dados obrigatórios faltantes
Solicita que os dados obrigatórios sejam preenchidos.
1.2.3 - Roteiro de Teste
Considerar nos roteiros de teste desse caso de uso que apenas o aluno abaixo está cadastrado:

Nome: José da Silva
Registro Cbj: 1123
CPF: 421.400.500-70
E-mail: [jose.silva@hotmail.com](mailto:jose.silva@hotmail.com)
RG: 38.573.379-3
Órgão Expedidor: SSP
Data de Nascimento: 15/01/1992
Telefone 1: (11) 2784-1150
Telefone 2: (11) 2785-1130
1.2.3.1 - Cenário 01
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o aluno tenha sido cadastrado previamente.
Selecionar a opção "Atualizar Aluno"
Após exibir a tela de atualização de aluno:
Verificar se o campo "Registro Cbj" não está preenchido
Preencher o campo "Registro Cbj" = 1123
Verificar se foram retornados os dados do aluno José da Silva
Atualizar o registro do aluno fornecendo os novos dados:
Preencher o campo "Nome" = José da Silva Oliveira
Selecionar a opção "Atualizar Dados"
Verificar se foi retornada uma mensagem confirmando a atualização dos dados do aluno.
1.2.3.2 - Cenário 02
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o aluno tenha sido cadastrado previamente.
Selecionar a opção "Atualizar Aluno"
Após exibir a tela de atualização de aluno:
Verificar se o campo de número de registro do aluno não está preenchido
Selecionar a opção "Procurar Aluno"
Após exibir a tela de busca de aluno:
Verificar se os campos estão vazios
Preencher o campo "Nome" = José da Silva
Selecionar a opção "Buscar"
Verificar se o aluno José da Silva consta na lista de possíveis alunos retornada
Selecionar o aluno José da Silva
Após exibir a tela de atualização do aluno:
Verificar se foram retornados os dados do aluno José da Silva
Atualizar o registro do aluno fornecendo os dados atualizados:
Preencher o campo "Nome" = Jose da Silva Oliveira
Selecionar a opção "Atualizar Dados"
Verificar se foi retornada uma mensagem confirmando a atualização dos dados do aluno.
1.2.3.3 - Cenário 03
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o aluno tenha sido cadastrado previamente.
Selecionar a opção "Atualizar Aluno"
Após exibir a tela de atualização de aluno:
Verificar se o campo "Registro Cbj" não está preenchido
Preencher o campo "Registro Cbj" = 1123
Verificar se foram retornados os dados do aluno José da Silva
Atualizar o registro do aluno fornecendo os novos dados:
Preencher o campo "Nome" = $Joao 123
Selecionar a opção "Atualizar Dados"
Verificar se foi retornada uma mensagem informando que foram fornecidos dados inválidos e que eles precisam ser corrigidos.
1.2.3.4 - Cenário 04
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o aluno tenha sido cadastrado previamente.
Selecionar a opção "Atualizar Aluno"
Após exibir a tela de atualização de aluno:
Verificar se o campo "Registro Cbj" não está preenchido
Preencher o campo "Registro Cbj" = 1123
Verificar se foram retornados os dados do aluno José da Silva
Atualizar o registro do aluno fornecendo os novos dados:
Deixar vazio o campo "Nome" = ""
Selecionar a opção "Atualizar Dados"
Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.


1.3 - E4: Buscar Aluno
1.3.1 - Tabela de Cenários
Cenários	Sequência de Fluxos
Cenário 01	Fluxo principal	
Cenário 02	Fluxo principal	Fluxo alternativo 4.a
1.3.2 - Tabela de Decisão
Tabela de Decisão
Cenário	01	02
Registro Cbj	Não preenchido	Não Preenchido
Nome	Preenchido	Preenchido
Pós-condição	Retorna lista de possíveis alunos procurados.	Erro: Nenhum aluno foi encontrado com os dados fornecidos
1.3.3 - Roteiro de Teste
Considerar nos roteiros de teste desse caso de uso que apenas o aluno abaixo está cadastrado:

Nome: José da Silva
Registro Cbj: 1123
CPF: 421.400.500-70
E-mail: [jose.silva@hotmail.com](mailto:jose.silva@hotmail.com)
RG: 38.573.379-3
Órgão Expedidor: SSP
Data de Nascimento: 15/01/1992
Telefone 1: (11) 2784-1150
Telefone 2: (11) 2785-1130
1.3.3.1 - Cenário 01
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o aluno tenha sido cadastrado previamente.
Selecionar a opção "Pesquisar Aluno"
Após exibir a tela de busca de aluno:
Verificar se os campos estão vazios
Manter vazio o campo "Registro Cbj" = ""
Preencher o campo "Nome" = José da Silva
Selecionar a opção "Buscar"
Verificar se foi retornada uma lista de possíveis alunos procurados.
1.3.3.2 - Cenário 02
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o aluno tenha sido cadastrado previamente.
Selecionar a opção "Pesquisar Aluno"
Após exibir a tela de busca de aluno:
Verificar se os campos estão vazios
Manter vazio o campo "Registro Cbj" = ""
Preencher o campo "Nome" = Joaquim Mendes
Selecionar a opção "Buscar"
Verificar se foi retornada uma mensagem informando que não foram encontrados alunos com os dados fornecidos.


1.4 - E5: Adicionar Professor
1.4.1 - Tabela de Cenários
Cenários	Sequência de Fluxos
Cenário 01	Fluxo principal	
Cenário 02	Fluxo principal	Fluxo alternativo 3.a
Cenário 03	Fluxo principal	Fluxo alternativo 6.a
Cenário 04	Fluxo principal	Fluxo alternativo 6.b
1.4.2 - Tabela de Decisão
Tabela de Decisão
Cenário	01	02	03	04
Professor já possui registro como aluno	Não	Sim	Não	Não
Registro Cbj	Válido	Válido	Válido	Não preenchido
Nome	Válido	Válido	Inválido	Válido
CPF	Válido	Válido	Inválido	Não preenchido
RG	Válido	Válido	Inválido	Válido
Órgão Emissor	Válido	Válido	Válido	Válido
E-mail	Válido	Válido	Válido	Válido
Data de nascimento	Válido	Válido	Válido	Válido
Telefone 1	Válido	Válido	Válido	Válido
Telefone 2	Válido	Válido	Válido	Válido
Telefone 2	Válido	Válido	Válido	Válido
Entidades	Válido	Válido	Válido	Válido
Pós-condição	Cadastrado	Cadastrado	Erro: dados inválidos
Solicita que os dados inválidos sejam corrigidos.	Erro: dados obrigatórios faltantes
Solicita que os dados obrigatórios sejam preenchidos.
1.4.3 - Roteiro de Teste
Considerar nos roteiros de teste desse caso de uso que:

Apenas o aluno abaixo está cadastrado:
Nome: Reginaldo Borba
Registro Cbj: 1532
CPF: 373.229.570-24
E-mail: [reginaldo.borba@gmail.com](mailto:reginaldo.borba@gmail.com)
RG: 34.497.982-9
Órgão Expedidor: SSP
Data de Nascimento: 20/05/1976
Telefone 1: (95) 2249-1294
Telefone 2: (98) 3422-5862
Apenas a entidade abaixo está cadastrada
Nome: Escola de Judô de SP
CNPJ: 53.557.364/0001-33
Fone 1: (88) 2236-7495
Fone 2: (62) 2873-3737
1.4.3.1 - Cenário 01
Assegurar que o sistema esteja iniciado na tela principal.
Selecionar a opção "Cadastrar Professor"
Após exibir a tela de cadastro de professor:
Verificar se os campos estão vazios
Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno
Negar a mensagem retornada selecionando a opção "Não"
Preencher o campo "Registro Cbj" = 1583
Preencher o campo "Nome" = Leandro Souza
Preencher o campo "CPF" = 869.559.830-67
Preencher o campo "RG" = 12.405.733-0
Preencher o campo "Órgão Emissor" = SSP
Preencher o campo "E-mail" = [leandro.souza@gmail.com](mailto:leandro.souza@gmail.com)
Preencher o campo "Data de nascimento" = 20/05/2002
Preencher o campo "Telefone 1" = (65) 2736-1335
Preencher o campo "Telefone 2" = (99) 3566-8584
Selecionar as entidades em que o professor ministra aulas = Escola de Judô de SP
Selecionar a opção "Confirmar cadastro"
Verificar se foi confirmado o cadastro do professor e se o seu número de filiado foi fornecido.
1.4.3.2 - Cenário 02
Assegurar que o sistema esteja iniciado na tela principal.
Selecionar a opção "Cadastrar Professor"
Após exibir a tela de cadastro de professor:
Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno
Confirmar a mensagem retornada selecionando a opção "Sim"
Selecionar a opção "Buscar Aluno"
Após exibir a tela de busca do aluno a ser promovido a professor:
Verificar se os campos estão vazios
Preencher o campo "Nome" = Reginaldo Borba
Selecionar a opção "Buscar"
Verificar se o aluno Reginaldo Borba consta na lista de possíveis alunos retornada
Selecionar o aluno Reginaldo Borba
Após exibir a tela de cadastro de professor:
Verificar se os campos estão atualizados com os dados do aluno
Selecionar as entidades em que o professor ministra aulas = Escola de Judô de SP
Selecionar a opção "Confirmar Cadastro"
Verificar se foi confirmado o cadastro do professor e se o seu número de filiado foi fornecido.
1.4.3.3 - Cenário 03
Assegurar que o sistema esteja iniciado na tela principal.
Selecionar a opção "Cadastrar Professor"
Após exibir a tela de cadastro de professor:
Verificar se os campos estão vazios
Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno
Negar a mensagem retornada selecionando a opção "Não"
Preencher o campo "Registro Cbj" = 1583
Preencher o campo "Nome" = @L3andro S0uza
Preencher o campo "CPF" = 869559.830-67a
Preencher o campo "RG" = 12405.7330
Preencher o campo "Órgão Emissor" = SSP
Preencher o campo "E-mail" = [leandro.souza@gmail.com](mailto:leandro.souza@gmail.com)
Preencher o campo "Data de nascimento" = 20/05/2002
Preencher o campo "Telefone 1" = (65) 2736-1335
Preencher o campo "Telefone 2" = (99) 3566-8584
Selecionar as entidades em que o professor ministra aulas = Escola de Judô de SP
Selecionar a opção "Confirmar cadastro"
Verificar se foi retornada uma mensagem informando que dados inválidos foram inseridos e que é preciso corrigi-los.
1.4.3.4 - Cenário 04
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o professor não tenha sido cadastrado previamente.
Selecionar a opção "Cadastrar Professor"
Após exibir a tela de cadastro de professor:
Verificar se os campos estão vazios
Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno
Negar a mensagem retornada selecionando a opção "Não"
Manter vazio o campo "Registro Cbj" = ""
Preencher o campo "Nome" = Leandro Souza
Preencher o campo "CPF" = ""
Preencher o campo "RG" = 12.405.733-0
Preencher o campo "Órgão Emissor" = SSP
Preencher o campo "E-mail" = [leandro.souza@gmail.com](mailto:leandro.souza@gmail.com)
Preencher o campo "Data de nascimento" = 20/05/2002
Preencher o campo "Telefone 1" = (65) 2736-1335
Preencher o campo "Telefone 2" = (99) 3566-8584
Selecionar as entidades em que o professor ministra aulas = Escola de Judô de SP
Selecionar a opção "Confirmar cadastro"
Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.


1.5 - E6: Atualizar Professor
1.5.1 - Tabela de Cenários
Cenários	Sequência de Fluxos
Cenário 01	Fluxo principal	
Cenário 02	Fluxo principal	Fluxo alternativo 3.a
Cenário 03	Fluxo principal	Fluxo alternativo 7.a
Cenário 04	Fluxo principal	Fluxo alternativo 7.b
1.5.2 - Tabela de Decisão
Tabela de Decisão
Cenário	01	02	03
Registro Cbj	Válido	Não preenchido	Válido	Válido
Nome	Válido	Válido	Inválido	Não informado
CPF	Válido	Válido	Inválido	Não informado
Pós-condição	Atualizado	O secretário busca pelo professor.
Atualizado.
Erro: dados inválidos
Solicita que os dados inválidos sejam corrigidos	Erro: dados obrigatórios faltantes
Solicita que os dados obrigatórios sejam preenchidos.
1.5.3 - Roteiro de Teste
Considerar nos roteiros de teste desse caso de uso que apenas o Professor abaixo está cadastrado:

Registro Cbj: 10
Nome: Bueno
CPF: 102.503.479-82
1.5.3.1 - Cenário 01
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o professor tenha sido cadastrado previamente.
Selecionar a opção "Atualizar Professor"
Após exibir a tela de atualização de professores:
Verificar se os campos estão vazios
Preencher o campo "Nome" = Bueno
Selecionar a opção "Buscar"
Verificar se os campos foram preenchidos com os dados do professor Bueno
Preencher o campo "Nome" = Jorge
Preencher o campo "CPF" = 390.503.479-82
Selecionar a opção “Atualizar Dados”
Verificar se foi retornada uma mensagem confirmando a atualização dos dados do professor.
1.5.3.2 - Cenário 02
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o professor tenha sido cadastrado previamente.
Selecionar a opção "Atualizar Professor"
Após exibir a tela de atualização de professores:
Verificar se os campos estão vazios
Preencher o campo "Registro Cbj" = 10
Selecionar a opção "Buscar"
Verificar se os campos foram preenchidos com os dados do professor Bueno
Preencher o campo "Nome" = Jorge!@#
Preencher o campo "CPF" = 39050347982!@#$
Selecionar a opção “Atualizar Dados”
Verificar se foi retornada uma mensagem informando que dados inválidos foram inseridos e que é preciso corrigi-los.
1.5.3.3 - Cenário 03
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o professor tenha sido cadastrado previamente.
Selecionar a opção "Atualizar Professor"
Após exibir a tela de atualização de professores:
Verificar se os campos estão vazios
Preencher o campo "Registro Cbj" = 10
Selecionar a opção "Buscar"
Verificar se os campos foram preenchidos com os dados do professor Bueno
Manter vazio o campo "Nome" = ""
Manter vazio o campo "CPF" = ""
Selecionar a opção “Atualizar Dados”
Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.


1.6 - E8: Buscar Professor
1.6.1 - Tabela de Cenários
Cenários	Sequência de Fluxos
Cenário 01	Fluxo principal	
Cenário 02	Fluxo principal	Fluxo alternativo 4.a
1.6.2 - Tabela de Decisão
Tabela de Decisão
Cenário	01	02
Registro Cbj	Não preenchido	Não Preenchido
Nome	Preenchido	Preenchido
Pós-condição	O sistema retorna uma lista de professores.	Erro: Nenhum professor foi encontrado com os dados fornecidos.
1.6.3 - Roteiro de Teste
Considerar nos roteiros de teste desse caso de uso que apenas o aluno abaixo está cadastrado:

Nome: Reginaldo Borba
Registro Cbj: 1532
CPF: 373.229.570-24
E-mail: [reginaldo.borba@gmail.com](mailto:reginaldo.borba@gmail.com)
RG: 34.497.982-9
Órgão Expedidor: SSP
Data de Nascimento: 20/05/1976
Telefone 1: (95) 2249-1294
Telefone 2: (98) 3422-5862
1.6.3.1 - Cenário 01
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o professor tenha sido cadastrado previamente.
Selecionar a opção "Pesquisar Professor"
Após exibir a tela de busca de professor:
Verificar se os campos estão vazios
Manter vazio o campo "Registro Cbj" = ""
Preencher o campo "Nome" = Reginaldo Borba
Selecionar a opção "Buscar"
Verificar se foi retornada uma lista de possíveis professores procurados.
1.6.3.2 - Cenário 02
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que o professor tenha sido cadastrado previamente.
Selecionar a opção "Pesquisar Professor"
Após exibir a tela de busca de professor:
Verificar se os campos estão vazios
Manter vazio o campo "Registro Cbj" = ""
Preencher o campo "Nome" = Edevaldo Borda
Selecionar a opção "Buscar"
Verificar se foi retornada uma mensagem informando que não foram encontrados professores com os dados fornecidos.


1.7 - E9: Adicionar Entidade
1.7.1 - Tabela de Cenários
Cenários	Sequência de Fluxos
Cenário 01	Fluxo principal	
Cenário 02	Fluxo principal	Fluxo alternativo 4.a
Cenário 03	Fluxo principal	Fluxo alternativo 4.b
1.7.2 - Tabela de Decisão
Tabela de Decisão
Cenário	01	02	03
Nome	Válido	Inválido	Não preenchido
CNPJ	Válido	Inválido	Não preenchido
Pós-condição	Cadastrado	Erro: O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos.	Erro: O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos.
1.7.3 - Roteiro de Teste
Considerar que não existe nenhuma entidade cadastrada no sistema.

1.7.3.1 - Cenário 01
Assegurar que a entidade não esteja cadastrada.
Selecionar botão "Cadastrar Entidade"
Após exibir a tela de cadastro de entidades:
Verificar se os campos estão vazios
Preencher o campo "Nome" da entidade = Escola de Judô de SP
Preencher o campo "CNPJ" da entidade = 53.557.364/0001-33
Seleciona a opção "Confirmar Cadastro"
Verificar foi confirmado o cadastro da entidade.
1.7.3.2 - Cenário 02
Assegurar que a entidade não esteja cadastrada.
Selecionar botão "Cadastrar Entidade"
Após exibir a tela de cadastro de entidades:
Verificar se os campos estão vazios
Preencher o campo "Nome" da entidade = "@#judo sp"
Preencher o campo "CNPJ" da entidade = 13347016000117-+/
Clicar no botão de "Confirmar cadastro"
Verificar se foi retornada uma mensagem informando que dados inválidos foram inseridos e que é preciso corrigi-los.
1.7.3.3 - Cenário 03
Assegurar que a entidade não esteja cadastrada.
Selecionar botão "Cadastrar Entidade"
Após exibir a tela de cadastro de entidades:
Selecionar botão "Cadastrar Entidade"
Verificar se os campos estão vazios
Clicar no botão de "Confirmar cadastro"
Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.


1.8 - E10: Atualizar Entidade
1.8.1 - Tabela de Cenários
Cenários	Sequência de Fluxos
Cenário 01	Fluxo principal	
Cenário 02	Fluxo principal	Fluxo alternativo 10.a
Cenário 03	Fluxo principal	Fluxo alternativo 10.b
1.8.2 - Tabela de Decisão
Tabela de Decisão
Cenário	01	02	03
Nome	Válido	Inválido	Válido
CNPJ	Válido	Inválido	Inválido
Pós-condição	Atualiza Entidade.	Erro: O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos.
O sistema retorna à tela de "Atualizar Entidade".	Erro: O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos.
O sistema retorna à tela de "Atualizar Entidade".
1.8.3 - Roteiro de Teste
Considerar nos roteiros de teste desse caso de uso que apenas a Entidade abaixo está cadastrada:

Nome: Escola de Judô de SP
CNPJ: 53.557.364/0001-33
Telefone 1: (88) 2236-7495
Telefone 2: (62) 2873-3737
1.8.3.1 - Cenário 01
Assegurar que a entidade esteja cadastrada.
Selecionar a opção “Atualizar Entidade”
Após exibir a tela de busca da entidade a ser atualizada:
Verificar se os campos estão vazios
Preencher o campo "Nome" = Escola de Judô de SP
Verificar se a entidade consta consta na lista de possíveis entidades retornada
Selecionar a entidade Escola de Judô de SP
Após exibir a tela de atualização de entidades:
Verificar se os campos foram preenchidos com os dados da entidade selecionada
Preencher o campo "Nome" = Escola de Judô do RJ
Preencher o campo "CNPJ" = 53.557.364/0001-33
Selecionar opção "Atualizar Dados"
Verificar se foi retornada uma mensagem confirmando a atualização da entidade.
1.8.3.2 - Cenário 02
Assegurar que a entidade esteja cadastrada.
Selecionar a opção “Atualizar Entidade”
Após exibir a tela de busca da entidade a ser atualizada:
Verificar se os campos estão vazios
Preencher o campo "Nome" = Escola de Judô de SP
Verificar se a entidade consta consta na lista de possíveis entidades retornada
Selecionar a entidade Escola de Judô de SP
Após exibir a tela de atualização de entidades:
Verificar se os campos foram preenchidos com os dados da entidade selecionada
Preencher o campo "Nome" = "Judo rj!@#"
Preencher o campo "CNPJ" = 53557364000133!@#$
Selecionar opção "Atualizar Dados"
Verificar se foi retornada uma mensagem informando que dados inválidos foram inseridos e que é preciso corrigi-los.
1.8.3.3 - Cenário 03
Assegurar que a entidade esteja cadastrada.
Selecionar a opção “Atualizar Entidade”
Após exibir a tela de busca da entidade a ser atualizada:
Verificar se os campos estão vazios
Preencher o campo "Nome = Escola de Judô de SP
Verificar se a entidade consta consta na lista de possíveis entidades retornada
Selecionar a entidade Escola de Judô de SP
Após exibir a tela de atualização de entidades:
Verificar se os campos foram preenchidos com os dados da entidade selecionada
Deixar vazio o campo "Nome" = ""
Deixar vazio o campo "CNPJ" = ""
Selecionar opção "Atualizar Dados"
Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.


1.9 - E12: Buscar Entidade
1.9.1 - Tabela de Cenários
Cenários	Sequência de Fluxos
Cenário 01	Fluxo principal	
Cenário 02	Fluxo principal	Fluxo alternativo 4.a
1.9.2 - Tabela de Decisão
Tabela de Decisão
Cenário	01	02
Nome	Preenchido	Preenchido
Pós-condição	Retorna lista de possíveis entidades procuradas.	Erro: Nenhuma entidade foi encontrada com os dados fornecidos.
1.9.3 - Roteiro de Teste
Considerar nos roteiros de teste desse caso de uso que apenas a entidade abaixo está cadastrada

Nome: Escola de Judô de SP
CNPJ: 53.557.364/0001-33
Telefone 1: (88) 2236-7495
Telefone 2: (62) 2873-3737
1.9.3.1 - Cenário 01
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que a entidade tenha sido cadastrada previamente.
Selecionar a opção "Pesquisar Entidades"
Após exibir a tela de busca de entidades:
Verificar se os campos estão vazios
Preencher o campo "Nome" = Escola de Judô de SP
Selecionar a opção "Buscar"
Verificar se foi retornada uma lista de possíveis entidades procurados.
1.9.3.2 - Cenário 02
Assegurar que o sistema esteja iniciado na tela principal.
Assegurar que a entidade tenha sido cadastrada previamente.
Selecionar a opção "Pesquisar Entidades"
Após exibir a tela de busca de entidades:
Verificar se os campos estão vazios
Preencher o campo "Nome" = Academia de Judô do Amazonas
Selecionar a opção "Buscar"
Verificar se foi retornada uma mensagem informando que não foram encontradas entidades com os dados fornecidos.
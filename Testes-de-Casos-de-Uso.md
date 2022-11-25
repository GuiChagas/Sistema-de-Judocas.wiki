Testes de Casos de Uso

# 1 - Testes adicionar aluno
Cenários: Cenário 01 - Fluxo principal;  
Cenário 02 - Fluxo principal - Fluxo alternativo 4.1;
Cenário 03 - Fluxo principal - Fluxo alternativo 4.2;

Cenário | 01 | 02 | 03
-- | -- | -- | --
Registro Cbj | Válido | Inválido | Não preenchido
Nome | Válido | Válido | Válido
CPF | Válido | Válido | Válido 
RG | Válido | Válido | Válido
Órgão Emissor | Válido | Válido | Válido
E-mail | Válido | Válido | Válido
Data de nascimento | Válido | Válido | Válido
Telefone 1 | Válido | Válido | Válido
Telefone 2 | Válido | Válido | Válido
Pós-condição | filiado cadastrado. | Erro: dados inválidos. | Erro: dados obrigatórios estão faltando.

## 1.2 - Testes
### 1.2.1 - Cenário 01
Sistema está na tela inicial;
Selecionar a opção "Cadastrar Aluno";
Após exibir a tela de cadastro de aluno:
Verificar se os campos estão vazios
Preencher o campo "Registro Cbj" = 1111
Preencher o campo "Nome" = Diego Souza
Preencher o campo "CPF" = 123.456.789-10
Preencher o campo "RG" = 12.345.678-9
Preencher o campo "Órgão Emissor" = SSP
Preencher o campo "E-mail" = dsouzaa@gmail.com
Preencher o campo "Data de nascimento" = 01/01/1911
Preencher o campo "Telefone 1" = (11) 1111-1111
Preencher o campo "Telefone 2" = (11) 1111-1111
Selecionar a opção "Confirmar cadastro"
Verificar se foi retornada uma mensagem confirmando a filiação do aluno e fornecendo o seu número de filiado.

### 1.2.2 - Cenário 02
Sistema está na tela inicial;
Selecionar a opção "Cadastrar Aluno";
Após exibir a tela de cadastro de aluno:
Verificar se os campos estão vazios;
Preencher o campo "Registro Cbj" = aaaa;
Preencher o campo "Nome" = Diego Souza;
Preencher o campo "CPF" = 123.456.789-10;
Preencher o campo "RG" = 121.345.678-9;
Preencher o campo "Órgão Emissor" = SSP;
Preencher o campo "E-mail" = dsouzaa@gmail.com;
Preencher o campo "Data de nascimento" = 01/01/1911;
Preencher o campo "Telefone 1" = (11) 1111-1111;
Preencher o campo "Telefone 2" = (11) 1111-1111;
Selecionar "Confirmar cadastro";
Verificar se o retorno foi uma mensagem informando que há dados inválidos inseridos;

### 1.2.3 - Cenário 03
Sistema está na tela inicial;
Selecionar a opção "Cadastrar Aluno";
Após exibir a tela de cadastro de aluno:
Verificar se os campos estão vazios;
Preencher o campo "Registro Cbj" = null;
Preencher o campo "Nome" = Diego Souza;
Preencher o campo "CPF" = 123.456.789-10;
Preencher o campo "RG" = 121.345.678-9;
Preencher o campo "Órgão Emissor" = SSP;
Preencher o campo "E-mail" = dsouzaa@gmail.com;
Preencher o campo "Data de nascimento" = 01/01/1911;
Preencher o campo "Telefone 1" = (11) 1111-1111;
Preencher o campo "Telefone 2" = (11) 1111-1111;
Selecionar "Confirmar cadastro";
Verificar se o retorno foi uma mensagem informando que há dados inválidos inseridos.

# 2 - Testes atualizar aluno

Cenários: Cenário 01 - Fluxo principal;	
Cenário 02 - Fluxo principal - Fluxo alternativo 3.1;
Cenário 03 - Fluxo principal - Fluxo alternativo 6.1;
Cenário 04 - Fluxo principal - Fluxo alternativo 6.2;

Cenário | 01 | 02 | 03 | 04
-- | -- | -- | -- | --
Registro Cbj | Válido | Não preenchido | Válido | Válido
Nome         | Válido | Válido | Inválido | Não preenchido
Pós-condição | Sucesso | Sucesso| Erro: dados inválidos | Erro: dados obrigatórios estão faltando.

## 2.1 - Testes

### 2.1.1 Cenário 01
Sistema iniciado na tela principal;
Ter um aluno cadastrado;
Selecionar a opção "Atualizar Aluno";
Verificar se o campo "Nome" não está preenchido;
Preencher o campo "Nome" = João Gomes;
Verificar se todos os dados foram retornados;
Atualizar o nome do aluno;
Preencher o campo "Nome" = João da Silva Gomes;
Selecionar "Atualizar Dados";
Verificar se a mensagem de sucesso foi retornada.

### 2.1.2 Cenário 02
Sistema iniciado na tela principal;
Ter um aluno cadastrado;
Selecionar a opção "Atualizar Aluno";
Verificar se o campo "Registro Cbj" não está preenchido;
Selecionar "Atualizar Dados";
Verificar se a mensagem de sucesso foi retornada.

### 2.1.3 - Cenário 03
Sistema iniciado na tela principal;
Ter um aluno cadastrado;
Selecionar a opção "Atualizar Aluno";
Verificar se o campo "Nome" não está preenchido;
Preencher o campo "Nome" com %#$$1231
Selecionar "Atualizar Dados";
Verificar se a mensagem de erro foi retornada.

### 2.1.4 - Cenário 04
Sistema iniciado na tela principal;
Ter um aluno cadastrado;
Selecionar a opção "Atualizar Aluno";
Verificar se o campo "Nome" não está preenchido;
Selecionar "Atualizar Dados";
Verificar se a mensagem de erro foi retornada.


# 3 - Testes buscar aluno
Cenários: Cenário 01 - Fluxo principal;	
Cenário 02 - Fluxo principal - Fluxo alternativo 4.1.

Cenário | 01 | 02
Registro Cbj | Não preenchido | Não Preenchido
Nome | Preenchido | Preenchido
Pós-condição | Retorna lista de possíveis alunos procurados. | Erro: Nenhum aluno foi encontrado com os dados fornecidos

## 3.1 - Testes
Considerar nos roteiros de teste desse caso de uso que apenas o aluno abaixo está cadastrado:

### 3.1.1 - Cenário 01
Sistema iniciado na tela principal;
Ter um aluno cadastrado;
Selecionar "Pesquisar Aluno";
Verificar se os campos estão vazios
Manter vazio o campo "Registro Cbj";
Preencher o campo "Nome" com "Jefferson";
Selecionar "Buscar";
Verificar se a lista de alunos com o mesmo nome foi retornada.

### 3.1.2 - Cenário 02
Sistema iniciado na tela principal;
Ter um aluno cadastrado;
Selecionar "Pesquisar Aluno";
Verificar se os campos estão vazios
Manter vazio o campo "Registro Cbj";
Preencher o campo "Nome" com "Jefferson";
Selecionar "Buscar";
Verificar se a mensagem de erro de que nenhum aluno foi encontrado seja exibida.

# 4 - Testes adicionar professor
Cenários: Cenário 01 - Fluxo principal;	
Cenário 02 - Fluxo principal	- Fluxo alternativo 3.1;
Cenário 03 - Fluxo principal	- Fluxo alternativo 6.1;
Cenário 04 - Fluxo principal	- Fluxo alternativo 6.2;

Cenário | 01 | 02 | 03 | 04
-- | -- | -- | -- | --
Professor já possui registro como aluno | Não | Sim | Não | Não
Registro Cbj | Válido | Válido | Válido | Não preenchido
Nome | Válido | Válido | Inválido | Válido
CPF | Válido | Válido | Inválido | Não preenchido
RG | Válido | Válido | Inválido | Válido
Órgão Emissor | Válido | Válido | Válido | Válido
E-mail | Válido | Válido | Válido | Válido
Data de nascimento | Válido | Válido | Válido | Válido
Telefone 1 | Válido | Válido | Válido | Válido
Telefone 2 | Válido | Válido | Válido | Válido
Telefone 2 | Válido | Válido | Válido | Válido
Entidades | Válido | Válido | Válido | Válido
Pós-condição | Cadastrado | Cadastrado | Erro: Dados inválidos. | Erro: Dados obrigatórios estão faltando.


## 4.1 - Testes

### 4.1.1 - Cenário 01
Sistema iniciado na tela principal;
Selecionar "Cadastrar Professor";
Verificar se os campos estão vazios;
Verificar se o professor já possui registro de aluno;
Selecionar a opção "Não";
Preencher os campos "Registro Cbj" = 1583;
"Nome" = José Roberto de Jesus;
"CPF" = 111.222.333-45;
"RG" = 12.405.733-0;
"Órgão Emissor" = SSP;
"E-mail" = [zeroberto.jesus@gmail.com](zeroberto.jesus@gmail.com);
"Data de nascimento" = 11/12/2000;
"Telefone 1" = (11) 1111-2222;
"Telefone 2" = (11) 3333-4444;
Selecionar as entidades nas quais o professor dá aula = Escola de Judô de SP;
Selecionar "Confirmar cadastro";
Verificar se o cadastro do professor foi um sucesso e se seu número de registro foi fornecido.


### 4.1.2 - Cenário 02
Sistema iniciado na tela principal;
Selecionar "Cadastrar Professor";
Confirmar que o professor já possui registro de aluno a partir da mensagem exibida na tela;
Confirmar selecionando a opção "Sim";
Selecionar a opção "Buscar Aluno";
Verificar se os campos estão vazios;
Preencher o campo "Nome" = José Roberto de Jesus;
Selecionar "Buscar";
Verificar se o aluno está na lista de alunos cadastrados;
Selecionar o aluno José Roberto de Jesus
Verificar se os campos estão atualizados com os dados do aluno
Selecionar as entidades nas quais o professor dá aula = Escola de Judô de SP;
Selecionar a opção "Confirmar Cadastro"
Verificar se foi confirmado o cadastro do professor e se o seu número de filiado foi fornecido.


### 4.1.3 - Cenário 03
Sistema iniciado na tela principal;
Selecionar "Cadastrar Professor";
Verificar se os campos estão vazios;
Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno
Negar a mensagem retornada selecionando a opção "Não"
Preencher os campos "Registro Cbj" = 1583;
"Nome" = José Roberto de Jesus;
"CPF" = abc.222.333-45;
"RG" = 12405.733-0;
"Órgão Emissor" = SSP;
"E-mail" = [zeroberto.jesus@gmail.com](zeroberto.jesus@gmail.com);
"Data de nascimento" = 11/12/2000;
"Telefone 1" = (11) 1111-2222;
"Telefone 2" = (11) 3333-4444;
Selecionar as entidades nas quais o professor dá aula = Escola de Judô de SP;
Selecionar "Confirmar cadastro";
Verificar se a mensagem informando que dados inválidos foram fornecidos é exibida.

### 4.1.4 - Cenário 04
Sistema iniciado na tela principal;
Selecionar "Cadastrar Professor";
Verificar se os campos estão vazios;
Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno;
Negar a mensagem selecionando "Não";
Deixar vazio o campo "Registro Cbj" = ""
"Nome" = José Roberto de Jesus;
"CPF" = "";
"RG" = 12.405.733-0;
"Órgão Emissor" = SSP;
"E-mail" = [zeroberto.jesus@gmail.com](zeroberto.jesus@gmail.com);
"Data de nascimento" = 11/12/2000;
"Telefone 1" = (11) 1111-2222;
"Telefone 2" = (11) 3333-4444;
Selecionar as entidades nas quais o professor dá aula = Escola de Judô de SP;
Selecionar "Confirmar cadastro";
Verificar se a mensagem informando que dados obrigatórios estão faltando foi retornada.


# 5 - Testes atualizar professor
Cenários: Cenário 01 - Fluxo principal;
Cenário 02 - Fluxo principal - Fluxo alternativo 3.1;
Cenário 03 - Fluxo principal - Fluxo alternativo 7.1;
Cenário 04 - Fluxo principal - Fluxo alternativo 7.2;

Cenário | 01 | 02 | 03 | 04
-- | -- | -- | --
Registro Cbj | Válido | Não preenchido | Válido | Válido
Nome | Válido | Válido | Inválido | Não informado
CPF | Válido | Válido | Inválido | Não informado
Pós-condição | Atualizado | O secretário busca pelo professor que foi atualizado. | Erro: dados inválidos | Erro: dados obrigatórios estão faltando

## 5.1 - Teste
Considerar nos roteiros de teste desse caso de uso que apenas o Professor abaixo está cadastrado:

### 5.1.1 Cenário 01
Sistema iniciado na tela principal;
Assegurar que o professor tenha sido cadastrado previamente;
Selecionar "Atualizar Professor";
Verificar se os campos estão vazios;
Selecionar a opção "Buscar" com o nome "José" preenchido;
Preencher o campo "Nome" = Zé;
Preencher o campo "CPF" = 122.342.953-16;
Selecionar “Atualizar Dados”;
Verificar se foi retornada uma mensagem confirmando a atualização dos dados.

### 5.1.2 Cenário 02
Sistema iniciado na tela principal;
Assegurar que o professor tenha sido cadastrado previamente;
Selecionar "Atualizar Professor";
Verificar se os campos estão vazios;
Selecionar a opção "Buscar" com o nome "Registro Cbj" preenchido com valor "1";
Verificar se os campos foram preenchidos com os dados do professor José;
Preencher o campo "Nome" = Zé do hex@!;
Preencher o campo "CPF" = arroz;
Selecionar “Atualizar Dados”;
Verificar se a mensagem informando que dados inválidos foram fornecidos é exibida.

### 5.1.3 Cenário 03
Sistema iniciado na tela principal;
Assegurar que o professor tenha sido cadastrado previamente;
Selecionar "Atualizar Professor";
Verificar se os campos estão vazios;
Selecionar a opção "Buscar" com o nome "Registro Cbj" preenchido com valor "1";
Verificar se os campos foram preenchidos com os dados do professor José;
Não preencher o campo "Nome";
Não preencher o campo "CPF";
Selecionar “Atualizar Dados”;
Verificar se a mensagem informando que dados obrigatórios estão faltando foi retornada.


# 6 - E8: Buscar Professor

Cenários: Cenário 01 - Fluxo principal;
Cenário 02 - Fluxo principal - Fluxo alternativo 4.1.

Cenário | 01 | 02
-- | -- | --
Registro Cbj | Não preenchido | Não Preenchido
Nome | Preenchido | Preenchido
Pós-condição | O sistema retorna uma lista de professores. | Erro: Nenhum professor foi encontrado com os dados fornecidos.

## 6.1 - Testes
Considerar nos roteiros de teste desse caso de uso que apenas o aluno abaixo está cadastrado:

### 6.1.1 Cenário 01
Sistema iniciado na tela principal;
Assegurar que o professor tenha sido cadastrado previamente;
Selecionar "Pesquisar Professor";
Verificar se os campos estão vazios;
Deixar "Registro Cbj" vazio;
Preencher o "Nome" com "José";
Selecionar "Buscar";
Verificar se forma retornados os professores procurados.

### 6.1.2 Cenário 02
Sistema iniciado na tela principal;
Assegurar que o professor tenha sido cadastrado previamente;
Selecionar "Pesquisar Professor";
Verificar se os campos estão vazios;
Deixar "Registro Cbj" vazio;
Preencher o "Nome" com "Stifferson";
Selecionar a opção "Buscar";
Verificar se a mensagem de erro de que nenhum professor foi encontrado seja exibida.


# 7 - Testes adicionar entidade

Cenários: Cenário 01 - Fluxo principal;
Cenário 02 - Fluxo principal - Fluxo alternativo 4.1;
Cenário 03 - Fluxo principal - Fluxo alternativo 4.2;

Cenário | 01 | 02 | 03
-- | -- | -- | --
Nome | Válido | Inválido | Não preenchido
CNPJ | Válido | Inválido | Não preenchido
Pós-condição | Cadastrado | Erro: Dados inválidos fornecidos. | Erro: Dados obrigatórios não fornecidos.

## 7.1 - Testes

### 7.1.1 Cenário 01
Verificar se a entidade não foi cadastrada;
Selecionar "Cadastrar Entidade";
Verificar se os campos estão vazios;
Preencher o campo "Nome" com "Escola de Judô de SP";
"CNPJ" com 12.345.678/0005-99;
Selecionar "Confirmar cadastro";
Verificar foi confirmado o cadastro da entidade.

### 7.1.2 Cenário 02
Verificar se a entidade não foi cadastrada;
Selecionar "Cadastrar Entidade";
Verificar se os campos estão vazios;
Preencher "Nome" com "$$$$$$$$$$$$$$$";
"CNPJ" da entidade com 670$!;
Selecionar "Confirmar cadastro";
Verificar se o retorno foi uma mensagem de erro informando que há dados inválidos;

### 7.1.3 Cenário 03
Verificar se a entidade não foi cadastrada;
Selecionar "Cadastrar Entidade";
Verificar se os campos estão vazios;
Selecionar "Confirmar cadastro";
Verificar se o retorno foi uma mensagem de erro de que dados obrigatórios não foram fornecidos.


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
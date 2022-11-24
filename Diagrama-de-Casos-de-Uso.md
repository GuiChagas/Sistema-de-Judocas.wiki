# Casos de Uso

## Esquemático
![image](https://user-images.githubusercontent.com/56607025/203866715-2d819bcc-005a-4138-bf83-a8e8b7692d83.png)

## Formulário de casos de uso

Caso de Uso | E1 - Adicionar Aluno
-- | --
Descrição | Registra dados do aluno no sistema
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições / Suposições | 1. O secretário está com o sistema iniciado na tela principal.
Trigger |  
Fluxo de Eventos | 1) O Secretário seleciona a opção de “Cadastrar Aluno”. 2) A tela de cadastro é exibida. 3) O Secretário insere os dados do aluno e confirma o cadastro. 4) O Sistema fornece o número de filiado depois de confirmar a solicitação de cadastro.
Fluxo Alternativo | 4.1) Dados inválidos no cadastro. 4.1.1) O Sistema informa que os dados inseridos não são válidos e solicita a correção. 4.1.2) Retorna para o passo 2. 4.2) Dados obrigatórios não foram fornecidos. 4.2.1) O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos. 4.2.2) Retorna para o passo 2.
Pós-condições | 1. O Sistema emitir carteira de filiado
Requisitos não-funcionais relacionados | E1-1. Usabilidade / E1-2. Confiabilidade


Caso de Uso | E2 - Atualizar Aluno
-- | --
Descrição | Atualiza os dados pessoais de um aluno previamente cadastrado no sistema.
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições | 1. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema; 2. O secretário está com o sistema iniciado na tela principal.
Trigger | 
Fluxo de Eventos | 1. O Secretário seleciona a opção “Atualizar Aluno” no sistema; 2. O Sistema exibe a tela de atualização de alunos; 3. O Secretário fornece ao sistema o número de registro do Aluno a ser atualizado; 4. O Sistema exibe os dados do Aluno a ser atualizado; 5. O Secretário fornece os novos dados do Aluno; 6. O Secretário seleciona a opção “Atualizar Dados”; 7. O Sistema confirma a atualização dos dados do Aluno;
Fluxo Alternativo | 3.1) O Secretário não sabe o número de registro do Aluno; 3.1.1) O Secretário seleciona a opção “Procurar Aluno”; 3.1.2) O Sistema mostra a tela de busca de alunos; 3.1.3) O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno; 3.1.4) O Secretário seleciona a opção “Buscar”; 3.1.5) De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando; 3.1.6) O Secretário seleciona o Aluno que procura atualizar; 3.1.7) O Sistema retorna para a tela de atualização do Aluno; 3.1.8) Retorna para o passo 4; 6.1) Dados inválidos foram fornecidos; 6.1.1) O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; 6.1.2) Retorna para o passo 3; 6.2) Dados obrigatórios não foram fornecidos; 6.2.1) O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; 6.2.2) Retorna para o passo 3.
Pós-condições | ...
Requisitos não-funcionais relacionados | E1-1. Usabilidade / E1-2. Confiablidade 

Caso de Uso | E4 - Buscar Aluno
-- | --
Descrição | Pesquisa por alunos cadastrados no sistema
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições / Suposições | 1. Já existem alunos cadastrados no sistema; 2. O secretário já sabe qual aluno vai buscar e algumas dados sobre ele; 3. O secretário está com o sistema iniciado na tela principal.
Trigger |  O Secretário necessita dos dados de um aluno; Atualização de aluno;
Fluxo de Eventos | 1) O Secretário seleciona a opção “Pesquisar Aluno” no sistema; 2) O Sistema exibe a tela de busca de alunos; 3) O Secretário fornece ao sistema os dados de número de filiado ou nome que já se sabe sobre o aluno; 4) O Secretário seleciona a opção “Buscar”; 5) De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.
Fluxo Alternativo | 4.1) O Sistema não encontrou nenhum Aluno com os dados informados; 4.1.1) O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos; 4.1.2) Retorna para o passo 2.
Pós-condições | 
Requisitos não-funcionais relacionados | E1-1. Performance


Caso de Uso | E5 - Adicionar Professor
-- | --
Descrição | Registra um professor no sistema
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições | 1. O secretário está com o sistema iniciado na tela principal.
Trigger |  
Fluxo de Eventos | 1) O Secretário seleciona a opção “Cadastrar Professor”; 2) O Sistema exibe a tela de cadastro de professores; 3) O Secretário informa que o professor não possui registro de Aluno; 4) O Secretário fornece os dados do Professor ao Sistema; 5) O Secretário insere as Entidades em que o professor ministra aulas; 6) O Secretário seleciona a opção “Confirmar Cadastro”; 7) O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo;
Fluxo Alternativo | 3.1) O Professor possui registro de Aluno; 3.1.1) O Secretário seleciona a opção “Buscar Aluno”; 3.1.2) O Sistema mostra a tela de busca de alunos; 3.1.3) O Secretário informa os dados que sabe sobre o Aluno que será promovido a Professor; 3.1.4) O Secretário seleciona a opção “Buscar”; 3.1.5) O Sistema mostra uma lista de possíveis Alunos; 3.1.6) O Secretário seleciona o Aluno a ser promovido a Professor; 3.1.7) O Sistema retorna para a tela de cadastro de professores; 3.1.8) O Sistema exibe os dados do Aluno a ser promovido a professor; 3.1.9) Retorna para o passo 5; 6.1) Dados inválidos foram fornecidos; 6.1.1) O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; 6.1.2) Retorna para o passo 2; 6.2) Dados obrigatórios não foram fornecidos; 6.2.1) O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; 6.2.2) Retorna para o passo 2;
Pós-condições | 
Requisitos não-funcionais relacionados | E1-1. Usabilidade / E1-2. Confiabilidade


Caso de Uso | E6 – Atualizar Professor
-- | --
Descrição | Atualiza os dados pessoais de um professor previamente cadastrado no sistema.
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições / Suposições | 1. O Secretário sabe o número de registro do Professor, ou sabe outras informações para que possa localizá-lo no sistema;2. O Secretário está com o sistema iniciado na tela principal.
Trigger |  
Fluxo de Eventos | 1. O Secretário seleciona a opção “Atualizar Professor” no sistema;2. O Sistema exibe a tela de atualização de professores;3. O Secretário fornece ao sistema os dados conhecidos do Professor a ser atualizado;4. O Secretario seleciona a opção "Buscar"5. O Sistema exibe os dados do Professor a ser atualizado;6. O Secretário fornece os novos dados do Professor;7. O Secretário seleciona a opção “Atualizar Dados”8. O Sistema confirma a atualização dos dados do Professor;
Fluxo Alternativo | 3.a. O Secretário não sabe o número de registro do Professor3.a.1 O Secretário seleciona a opção “Procurar Professor”3.a.2 O Sistema mostra a tela de busca de professores;3.a.3 O Secretário fornece ao sistema os dados conhecidos sobre o professor;3.a.4 O Secretário seleciona a opção “Buscar”;3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores;3.a.6 O Secretário seleciona o Professor que está procurando.3.a.7 O Sistema retorna para a tela de atualização de professores.3.a.8. Retorna para o passo 47.a Dados inválidos foram fornecidos7.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;7.a.2 Retorna para o passo 2.7.b Dados obrigatórios não foram fornecidos7.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;7.b.2 Retorna para o passo 2.
Pós-condições |  
Requisitos não-funcionais relacionados | E1-1. UsabilidadeE1-2. Confiabilidade


Caso de Uso | E8 - Buscar Professor
-- | --
Descrição | Pesquisa por professores cadastrados no sistema
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições / Suposições | 1. Já existem professores cadastrados no sistema;2. O secretário já sabe qual professor vai buscar e algumas dados sobre ele;3. O secretário está com o sistema iniciado na tela principal.
Trigger | O Secretário necessita dos dados de um professor; Atualização de professor;
Fluxo de Eventos | 1. O Secretário seleciona a opção “Pesquisar Professor” no sistema;2. O Sistema exibe a tela de busca de professores;3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;4. O Secretário seleciona a opção “Buscar”;5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando.
Fluxo Alternativo | 4.a O Sistema não encontrou nenhum Professor com os dados informados4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos;4.a.2 Retorna para o passo 2.
Pós-condições |  
Requisitos não-funcionais relacionados | E1-1. Performance


Caso de Uso | E9 - Adicionar Entidade
-- | --
Descrição | Registra uma Entidade no sistema
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições / Suposições | 1. O secretário está com o sistema iniciado na tela principal.2. O secretário possui as informações necessárias da entidade que o professor ministra aulas e ainda não está cadastrada no sistema
Trigger | Uma nova entidade oferecer prática de Judô;
Fluxo de Eventos | 1. O Secretário seleciona a opção “Cadastrar Entidade” no sistema;2. O Sistema exibe a tela de cadastro de entidades;3. O Secretário insere os dados da Entidade no Sistema;4. O Secretário seleciona a opção “Confirmar Cadastro”;5. O Sistema confirma o cadastro da Entidade.
Fluxo Alternativo | 4.a Dados inválidos foram fornecidos4.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;4.a.2 Retorna para o passo 2.4.b Dados obrigatórios não foram fornecidos4.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;4.b.2 Retorna para o passo 2.
Pós-condições |  
Requisitos não-funcionais relacionados | E1-1. UsabilidadeE1-2. Confiabilidade


Caso de Uso | E10 – Atualizar Entidade
-- | --
Descrição | Atualiza os dados de uma Entidade previamente cadastrada no sistema.
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições / Suposições | 1. O Secretário está com o sistema iniciado na tela principal.
Trigger | Mudanças nos dados da Entidade são notificados ao Secretário.
Fluxo de Eventos | 1. O Secretário seleciona a opção “Atualizar Entidade” no sistema;2. O Sistema exibe a tela de busca de entidades;3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade a ser atualizada;4. O Secretário seleciona a opção "Buscar";5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades;6. O Secretário seleciona a Entidade que está procurando;7. O Sistema exibe a tela de atualização de entidades;8. O Sistema exibe os dados da Entidade a ser atualizada selecionada;9. O Secretário fornece os novos dados da Entidade;10. O Secretário seleciona a opção “Atualizar Dados”;11. O Sistema confirma a atualização dos dados da Entidade;
Fluxo Alternativo | 10.a Dados inválidos foram fornecidos10.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;10.a.2 Retorna para o passo 2.10.b Dados obrigatórios não foram fornecidos10.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;10.b.2 Retorna para o passo 2.
Pós-condições |  
Requisitos não-funcionais relacionados | E1-1. UsabilidadeE1-2. Integridade de Dados


Caso de Uso | E12 - Buscar Entidade
-- | --
Descrição | Pesquisa por entidades cadastradas no sistema
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições / Suposições | 1. Já existem entidades cadastradas no sistema;2. O secretário já sabe qual entidade vai buscar e algumas dados sobre ela;3. O secretário está com o sistema iniciado na tela principal.
Trigger | O Secretário necessita dos dados de uma entidade; Atualização de entidade;
Fluxo de Eventos | 1. O Secretário seleciona a opção “Pesquisar Entidades” no sistema;2. O Sistema exibe a tela de busca de entidades;3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;4. O Secretário seleciona a opção “Buscar”;5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidadees que o Secretário estava procurando.
Fluxo Alternativo | 4.a O Sistema não encontrou nenhuma Entidade com os dados informados4.a.1 O Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos;4.a.2 Retorna para o passo 2.
Pós-condições |  
Requisitos não-funcionais relacionados | E1-1. Performance

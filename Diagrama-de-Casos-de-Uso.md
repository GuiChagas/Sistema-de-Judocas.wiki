# Casos de Uso

## Esquemático
![image](https://user-images.githubusercontent.com/56607025/203490767-316e7de4-c23b-4641-84b4-54063fe361b6.png)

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

Caso de Uso | E2 - Buscar Aluno
-- | --
Descrição | Pesquisa por alunos cadastrados no sistema
Ator(es) | Secretário
Prioridade | Alta
Risco | Baixo
Pré-condições / Suposições | 1. Já existem alunos cadastrados no sistema;
                           | 2. O secretário já sabe qual aluno vai buscar e algumas dados sobre ele;
                           | 3. O secretário está com o sistema iniciado na tela principal.
Trigger |  
Fluxo de Eventos | 1) O Secretário seleciona a opção de “Cadastrar Aluno”. 2) A tela de cadastro é exibida. 3) O Secretário insere os dados do aluno e confirma o cadastro. 4) O Sistema fornece o número de filiado depois de confirmar a solicitação de cadastro.
Fluxo Alternativo | 4.1) Dados inválidos no cadastro. 4.1.1) O Sistema informa que os dados inseridos não são válidos e solicita a correção. 4.1.2) Retorna para o passo 2. 4.2) Dados obrigatórios não foram fornecidos. 4.2.1) O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos. 4.2.2) Retorna para o passo 2.
Pós-condições | 1. O Sistema emitir carteira de filiado
Requisitos não-funcionais relacionados | E1-1. Usabilidade / E1-2. Confiabilidade
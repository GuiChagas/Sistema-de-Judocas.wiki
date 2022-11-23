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
Fluxo de Eventos | 1. O Secretário seleciona a opção “Cadastrar Aluno” do sistema;2. O Sistema exibe a tela de cadastro de alunos;3. O Secretário insere os dados do Aluno no sistema;4. O Secretário seleciona a opção “Confirmar Cadastro”;5. O Sistema confirma a filiação do Aluno e fornece o número de filiado;
Fluxo Alternativo | 4.a Dados inválidos foram fornecidos4.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;4.a.2 Retorna para o passo 2.4.b Dados obrigatórios não foram fornecidos4.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;4.b.2 Retorna para o passo 2.
Pós-condições | 1. O Sistema emitir carteira de filiado
Requisitos não-funcionais relacionados | E1-1. UsabilidadeE1-2. Confiabilidade


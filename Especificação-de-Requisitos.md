# 1 INTRODUÇÃO
## 1.1 Propósito
Este documento define os requisitos específicos para o Sistema para a Federação Piauiense de Judô e detalha as especificações das funcionalidades, capacidades, atributos críticos e outras características do sistema proposto.

##  1.2 Escopo
O Sistema proposto irá ajudar na parte administrativa da Federação Piauiense de Judô (FPIJ), sendo responsável por manter dados cadastrais de alunos e professores filiados à mesma, bem como das entidades e outras entidades que oferecem prática de Judô no estado do Piauí. Será responsável também por gerenciar e emitir a carteira de filiado da Federação.

Atualmente a FPIJ já utiliza um pequeno banco de dados desenvolvido com a tecnologia Microsoft Access que armazena do registro dos filiados da federação. Este projeto visa realizar uma remodelagem do sistema existente e a migração dos dados já existentes, minimizando a inconsistência e a redundância de dados do sistema atual.

## 1.3 Stakeholders Principais
Durante as entrevistas foram encontrados os seguintes Stakeholders:

Presidente da Federação Piauiense de Judô.
Secretário da Federação Piauiense de Judô.
Os atletas e professores filiados à Federação.

<html>
<body>
<!--StartFragment--><h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">1.4 Acrônimos e Abreviações</h3>

Acrônimos/Abreviação | Termo Expandido
-- | --
FPIJ | Federação Piauiense de Judô do Piauí
SGBD | Sistema Gerenciador de Banco de Dados
RF | Requisito Funcional
RNF | Requisito Não Funcional
Banco de Dados Embarcado | Banco de dados embutido na aplicação, sem a necessidade de uma instalação à parte
GUI | Interface Gráfica de Usuário (Graphical User Interface)

# 2. RESTRIÇÕES

## 2.1 Restrições de Equipe e Processo de Desenvolvimento
Uma restrição é o fato de a equipe ser formada por apenas dois desenvolvedores, que ficaram responsáveis tanto pela parte de projeto do sistema, quanto pela administração do banco de dados e pela implementação do sistema.

## 2.2 Restrições Ambientais e de Tecnologia
Pelo fato de a Federação não poder bancar os custos da compra de ambientes integrados para desenvolvimento e sistemas de gerenciamento de banco de dados proprietários, a implementação do sistema proposto deverá ser baseada em software livre.

## 2.3 Restrições de Entrega e Implantação
Deve-se preferencialmente optar pela utilização de um SGBD embarcado, evitando assim que o usuário tenha necessidade de instalar e configurar o mesmo além da própria instalação da aplicação.

# 3. RISCOS
## 3.1 Riscos Tecnológicos
O principal risco é a migração de dados, sujeita a conflitos de generalização (quando um atributo ou classe assume valor de muitos atributos ou representa várias classes em outro banco de dados) e conflitos de tipos de dados (um tipo de dado difere de outro tipo de dado do atributo com mesmo significado em outro banco de dados). A aplicação atual é totalmente baseada no Microsoft Access que é uma tecnologia proprietária. O Sistema proposto deverá utilizar um Sistema Gerenciador de Banco de Dados (SGBD) livre que melhor se adeque ao problema. As adaptações podem representar também riscos no que diz respeito ao prazo de entrega.

## 3.2 Riscos de Habilidades e Recursos
Apesar do time de desenvolvedores ter familiaridade com Java, existe o fato de não terem antes executado migração de dados de tabelas não normalizadas.

# 4.REQUISITOS FUNCIONAIS
## 4.1 Funcionalidades Principais
### 4.1.1 Características Essenciais
Cadastro de Alunos (Inserção, Atualização, Busca e Deleção)
Cadastro de Professores (Inserção, Atualização, Busca e Deleção)
Cadastro de Entidades (Inserção, Atualização, Busca e Deleção)
### 4.1.2 Características de Alto Valor
Emissão de relatórios de Alunos, Entidades e Professores
Emissão da Carteira de Filiado
Relatório de aniversariantes do mês
## 4.2 Atores
<html>
<body>
<!--StartFragment-->

Nome do Ator | Descrição
-- | --
Secretário | Responsável pela utilização direta do sistema, cadastrando aluno, professores, entidades e emitindo carteira de filiados.

4.2.1 Ator: Secretário
Esta pessoa é responsável pela utilização direta do sistema, cadastrando alunos, professores, entidades e emitindo carteira de filiados.

A esta pessoa não é necessário ter um alto grau de escolaridade, bastando um grau equivalente ao Ensino Médio. Mas é preciso que tenha familiaridade com o sistema operacional Microsoft Windows, além de habilidades de digitação. Esta pessoa será treinada para utilizar o sistema.


## 4.3 Casos de Uso

<html>
<body>
<!--StartFragment-->

Nome do Caso de Uso | Prioridade | N° | Descrição
-- | -- | -- | --
Adicionar Aluno | E | 1 | Este caso de uso permite ao Secretário adicionar um novo aluno no sistema.
Atualizar Aluno | E | 2 | Este caso de uso permite ao Secretário atualizar os dados de um aluno.
Apagar Aluno | E | 3 | Este caso de uso permite ao Secretário apagar do sistema o registro de um aluno.
Buscar Aluno | E | 4 | Este caso de uso permite ao Secretário buscar dados de alunos a partir de seu número de registro.
Adicionar Professor | E | 5 | Este caso de uso permite ao Secretário adicionar um novo professor no sistema.
Atualizar Professor | E | 6 | Este caso de uso permite ao Secretário atualizar os dados de um professor.
Apagar Professor | E | 7 | Este caso de uso permite ao Secretário apagar do sistema o registro de um professor.
Buscar Professor | E | 8 | Este caso de uso permite ao Secretário buscar dados de professor a partir de seu número de registro.
Adicionar Entidade | E | 9 | Este caso de uso permite ao Secretário adicionar uma nova entidade no sistema.
Atualizar Entidade | E | 10 | Este caso de uso permite ao Secretário atualizar os dados de uma entidade.
Apagar Entidade | E | 11 | Este caso de uso permite ao Secretário apagar do sistema o registro de uma entidade.
Buscar Entidade | E | 12 | Este caso de uso permite ao Secretário buscar dados de uma entidade a partir de seu CNPJ.
Emitir Relatórios | H | 13 | Permite emitir relatórios referentes a Alunos, Professores e Entidades.
Emitir Carteira de Filiado | H | 14 | Permite emissão de primeira ou segunda via da carteira de filiado(Professor ou Aluno).
Relatório de aniversariantes do mês | H | 15 | Permite a emissão de relatório do filiados que aniversariam no mês corrente.

<!--EndFragment-->
</body>
</html>

## 4.4 Aplicações


FFIJ-App: Aplicação desktop para gerenciar as transações de inserção, edição, busca e deleção de Filiados e Entidades.
Utiliza os Casos de Uso: E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, H13, H14, H15.

## 4.5 Requisitos detalhados de Casos de Uso

### 4.5.1 
<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Esta seção lista todos os requisitos detalhados para FPIJ-App</p>

Cód. do Requisito | Descrição
-- | --
E-1.1 | O sistema deve permitir o secretário a cadastrar alunos
E-1.2 | O Sistema deve permitir ao secretário selecionar um aluno, uma entidade relacionada a ele e um professor
E-1.3 | No cadastro, o sistema deve permitir a geração do número de registro de um aluno
E-1.4 | Após cadastrar um novo aluno, o sistema deve emitir a carteira de filiado
E-2.1 | O sistema deve permitir ao secretário atualizar os dados dos alunos cadastrados
E-2.2 | O sistema deve buscar os dados de alunos através do que foi especificado no Requisito E-3
E-3.1 | O sistema deve permitir ao Secretário obter dados de alunos por meio de seu número de registro ou nome
E-3.2 | O sistema deve retornar todos os alunos cadastrados se, no filtro, o número de registro e nome estiverem vazios
E-4.1 | O sistema deve permitir que o secretário insira novos professores por meio de dados cadastrais
E-4.2 | O sistema deve permitir que o secretário insira novas entidades relacionadas a um professor, conforme especificado no requisito E-7
E-4.3 | No cadastro, o sistema deve permitir a geração do número de registro do Professor
E-4.4 | Depois de realizado o cadastro do novo aluno, o sistema deve emitir sua carteira de filiado conforme especificado no requisito E-11
E-5.1 | O sistema deve permitir a atualização dos dados de professores por parte do secretário
E-5.2 | O sistema deve retornar os dados de professores conforme especificado no requisito E-6
E-6.1 | O sistema deve permitir que o secretário busque dados de professores por meio de seu número de registro ou nome
E-6.2 | O sistema deve retornar todos os professores cadastrados se, no filtro, o número de registro e nome estiverem vazios
E-7 | O sistema deve permitir que o secretário insira entidades que serão exibidas conforme os requisitos E-1 e E-4
E-8.1 | O sistema deve permitir que o secretário atualize dados de entidades
E-8.2 | O sistema deve retornar os dados das entidades conforme especificado no requisito E-9
E-9.1 | O sistema deve permitir que o secretário consiga buscar entidades por meio de seu nome
E-9.2 | Caso o filtro de nome no campo de busca esteja vazio, o sistema deve retornar todas as entidades no sistema
E-10 | O sistema deve permitir a impressão e visualização de relatórios de alunos, entidades e professores no sistema por parte do secretário
E-12.1 | O sistema deve permitir emissão da carteira de filiado depois de realizado o cadastro, conforme especificado nos requisitos E-1 e E-4
E-12.2 | Somente serão emitidas outras vias da carteira de filiado em casos onde se comprove a perda, roubo ou ilegibilidade dos dados

<!--EndFragment-->
</body>
</html>
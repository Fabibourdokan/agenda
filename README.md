# Agenda - Sistema de Cadastro de Contatos

Sistema desktop desenvolvido em C# com Windows Forms para gerenciamento de contatos, 
permitindo cadastrar, consultar, alterar e excluir registros de forma simples e organizada. 
O projeto utiliza banco de dados local (SQLite) para persistência dos dados.

Este trabalho é uma evolução do [projeto-base de Agenda](https://github.com/claupimentel/Agenda-Windows-Form) 
fornecido pela professora Claudia Pimentel, com a implementação de melhorias de usabilidade, 
validação de dados, organização do código e experiência do usuário, mantendo a estrutura 
original do banco de dados.

## Funcionalidades

- **Cadastro de contatos**: inserção de ID, Nome e Telefone.
- **Listagem em grade**: visualização de todos os contatos cadastrados em um DataGridView 
  somente leitura, com seleção de linha inteira.
- **Preenchimento automático**: ao selecionar um contato na grade, seus dados são carregados 
  automaticamente nos campos de edição.
- **Validação de dados**: o sistema impede o cadastro de registros com nome ou telefone 
  vazios, e exige um número mínimo de dígitos para o telefone.
- **Máscara de telefone**: campo de telefone com formatação automática no padrão 
  `(00) 00000-0000`.
- **Confirmação de exclusão**: antes de remover um contato, o sistema solicita confirmação 
  do usuário.
- **Busca por ID**: localização de um contato específico através do campo ID.
- **Interface organizada**: campos agrupados visualmente, com identidade visual customizada 
  no cabeçalho da grade.

## Tecnologias utilizadas

- C# / .NET
- Windows Forms
- SQLite (banco de dados local)

## Como executar

1. Clone este repositório.
2. Abra o arquivo `.sln` no Visual Studio.
3. Compile e execute o projeto (F5).
4. O banco de dados e a tabela de contatos são criados automaticamente na primeira execução.

## Autores

Alan Mohr - Fabiana Bourdokan - Gabriel Brito - Natália Almeida

## Disciplina

Trabalho desenvolvido para a disciplina Desenvolver Sistemas de Informação ministrada pela professora Claudia Pimentel.

<img width="619" height="434" alt="image" src="https://github.com/user-attachments/assets/39426894-fcc2-4277-a63d-9f69a8f2ff38" />


# 📂 Projeto: Sistema de Gerenciamento de Locadora (SQL & Cloud)
Este projeto demonstra a implementação de um banco de dados relacional para uma locadora de filmes, desenvolvido originalmente com base nos roteiros da Fundação Bradesco e adaptado para o ecossistema PostgreSQL.

## 🎯 Objetivo
Estruturar um banco de dados robusto que suporte transações de locação, garantindo a integridade dos dados e permitindo análises de negócio (Business Intelligence).

## 🛠️ Tecnologias Utilizadas

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![pgAdmin4](https://img.shields.io/badge/pgAdmin4-336791?style=for-the-badge&logo=pgadmin&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

Conceitos: DDL (Criação), DML (Carga de Dados), DQL (Consultas complexas) e Relacionamentos (FKs).

## 🏗️ Estrutura e Relacionamentos
O banco foi normalizado para evitar redundância. Abaixo, as principais conexões implementadas:

Clientes ↔ Pedidos: Um cliente pode realizar várias locações.

Funcionários ↔ Pedidos: Registro de quem realizou o atendimento.

Filmes ↔ Gêneros: Categorização correta para busca eficiente.

Pedidos ↔ Detalhes: Onde os itens locados são vinculados ao cabeçalho da venda.

Print Sugerido: Vá no pgAdmin, clique com o botão direito no Banco de Dados > ERD Tool e tire um print do diagrama gerado automaticamente.

## 🛡️ Desafios Superados: Integridade Referencial
Durante o desenvolvimento, implementamos Foreign Keys (Chaves Estrangeiras) que garantem a segurança do sistema.

Exemplo de aprendizado: Ao tentar inserir um item na tabela detalhes_pedido antes de criar o pedido correspondente, o PostgreSQL retornou o erro: ERROR: insert or update on table "detalhes_pedido" violates foreign key constraint.

Solução: Implementação de uma hierarquia rígida de carga de dados (Cadastro -> Transação -> Detalhe), garantindo que nunca existam "dados órfãos".

## 📊 Consultas de Inteligência de Negócio

```
SELECT 
    p.cod_pedido AS "Nº Pedido",
    c.nome_cliente AS "Cliente",
    f.nome_funcionario AS "Vendedor",
    fil.titulo_filme AS "Filme",
    dp.quantidade AS "Qtd",
    dp.valor_unitario AS "Unitário",
    (dp.quantidade * dp.valor_unitario) AS "Subtotal"
FROM pedido p
INNER JOIN cliente c ON p.cod_cliente = c.cod_cliente
INNER JOIN funcionario f ON p.cod_funcionario = f.cod_funcionario
INNER JOIN detalhes_pedido dp ON p.cod_pedido = dp.cod_pedido
INNER JOIN filme fil ON dp.cod_produto = fil.cod_filme;
```

## ☁️ Visão Cloud (AWS Focus)
Este projeto foi desenhado pensando em escalabilidade:

Amazon RDS: A estrutura é 100% compatível com instâncias RDS PostgreSQL da AWS.

Segurança: O uso de Chaves Estrangeiras reduz a necessidade de limpeza de dados em larga escala (Data Cleaning).

Escalabilidade: Tabelas normalizadas permitem que o banco cresça em volume de dados sem perda de performance.

---

## O Diagrama (ERD)

Durante a fase de modelagem, utilizei o ERD Tool do pgAdmin para validar visualmente as chaves estrangeiras. Garanti que todas as restrições (Constraints) fossem aplicadas via script SQL, priorizando a integridade referencial entre as tabelas de Clientes e Pedidos, mesmo diante de limitações de renderização visual de ferramentas de interface.

![DER]<img width="570" height="539" alt="diagrama-relacionamentos-tbls" src="https://github.com/user-attachments/assets/f317d006-b22a-4d48-81ca-488c460de7d8" />


---

## 📝 Resumo Final

Migração de Tecnologia: Adaptei o projeto da Fundação Bradesco (originalmente SQL Server) para PostgreSQL, ajustando tipos de dados e sintaxe.

Solução de Problemas de Integridade: Gerenciei erros de Foreign Key garantindo a ordem lógica de inserção (Pai -> Filho).

Modelagem Relacional: Implementei relacionamentos complexos entre Pedidos, Clientes, Funcionários e Filmes.

Pronto para Cloud: Estrutura testada e validada para ambientes de produção em Amazon RDS (PostgreSQL).


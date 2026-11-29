# Banco de Dados

## 00 - O que é um banco de dados?

Os bancos de dados são coleções organizadas de dados,
geralmente armazenados e acessados eletronicamente a partir
de um sistema de computador.

### Tipos de Bancos de dados

Existem vários tipos de bancos de dados, incluindo relacionais,
não relacionais, orientados a objetos e muito mais. O tipo mais
comum é o banco de dados relacional, que organiza os dados
em tabelas.

### O papel do SGBD

Os sistemas de Gerenciamento de Banco de Dados (SGBD) são
softwares que interagem com o usuário, outras aplicações e o
próprio banco de dados para capturar e analisar os dados.
Existem muitos SGBDs disponíveis no merdaco, alguns dos
mais populares incluem: MySQL, PostgreSQL, SQLite, Oracle
Database, Microsoft SQL Server e MariaDB.

## 01 - Introdução aos Banco de Dados Relacionais

Um banco de dados relacional é um tipo de banco de dados
que organiza os dados em tabelas. Cada tabela é composta de
linhas, que representam registros individuais, e colunas, que
representam campos de dados.

### Chaves estrangeiras

Por exemplo, em uma tabela 'Pedidos', podemos ter
um campo 'ClienteID' que seja uma chave estrangeira
apontando para a chave primária da tabela 'Clientes'.
Isso cria um relacionamento entre 'Pedidos' e 'Clientes',
permitindo que cada pedido seja associado a um cliente
específico.

### Relacionamento entre tabelas

Os bancos de dados relacionais permitem estabelecer
relações entre tabelas. As relações podem ser 'um para
um', 'um para muitos', ou 'muitos para muitos'. Estas
relações permitem efetuar consultas complexas que
unem dados de várias tabelas.

## SQL (Structured Query Language)

O SQL é a linguagem usada para interagir com bancos
de dados relacionais. Com SQL, podemos criar tabelas,
inserir, atualizar e deletar registros, bem como executar
consultas para buscar dados.

### Atualizando registros

A operação UPDATE do SQL e usada para modificar registros
existentes. É importante ser específico ao usar o UPDATE para
evitar alterar mais registros do que o planejado.

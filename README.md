# 🍃 Estudos de MongoDB - Banco de Dados NoSQL

Este repositório reúne minhas anotações e exercícios práticos de **MongoDB**, desenvolvidos durante o curso de **Ciência de Dados para Negócios na FATEC Sebrae** e nos estudos pela **Alura**. O objetivo é documentar o aprendizado sobre bancos de dados **não relacionais**: como pensar em documentos em vez de tabelas e como consultar e analisar esses dados.

---

## 📝 Conteúdo dos Estudos

### 1️⃣ Fundamentos de NoSQL
- **SQL x NoSQL:** Diferenças entre o modelo relacional (tabelas, esquema rígido) e o modelo de documentos (JSON/BSON, esquema flexível).
- **Tipos de Dados BSON:** `String`, `Number`, `Boolean`, `Array`, `Object` (documentos aninhados), `ObjectId`, `Date`/`ISODate` e `null`.
- **Ambiente:** Bancos e coleções padrão do MongoDB, uso do **MongoDB Compass** (interface gráfica) e do **mongosh** (terminal).

### 2️⃣ CRUD (Criar, Ler, Atualizar e Apagar)
- **Criação:** Bancos e coleções com `use` e `createCollection()`, e remoção com `drop()`.
- **Inserção:** `insertOne()` e `insertMany()`, incluindo importação de arquivos JSON e CSV pelo Compass.
- **Consulta:** `find()` e `findOne()` com projeção de campos, `sort()`, `limit()` e `skip()`.
- **Atualização:** `updateOne()`, `updateMany()` e `replaceOne()`, com os operadores `$set`, `$unset` e `$push`.
- **Remoção:** `deleteOne()` e `deleteMany()`, com atenção ao uso sem filtro.

### 3️⃣ Operadores de Consulta
- **Comparação:** `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in` e `$nin`.
- **Lógicos:** `$and`, `$or`, `$nor` e `$not`.
- **Elemento e Avaliação:** `$exists`, `$type`, `$regex` (busca por texto) e `$mod`.
- **Arrays:** `$all`, `$size` e `$elemMatch`.

### 4️⃣ Aggregation Pipeline (Agregação)
- **Estágios:** `$match`, `$group`, `$project`, `$sort`, `$unwind`, `$addFields` e `$out` (salvar o resultado em uma nova coleção).
- **Expressões:** `$sum`, `$avg`, `$max`, `$multiply`, `$subtract` e `$concat`.
- **Datas:** `$dateToString` e `$hour`, ajustando o fuso horário para Brasília.

---

## 🚚 Projeto Prático: Velotech E-Commerce & Logística

Projeto em dupla da disciplina **Banco de Dados II** (FATEC Sebrae), com Caio Esteves. Criamos o banco `db_velotech_analytics` com pedidos de uma loja virtual fictícia. Cada pedido é um documento que guarda, dentro dele, o **cliente**, os **itens comprados** e os dados da **entrega**.

**O que o script faz:**
- **Pesquisas:** Filtros com operadores de comparação, lógicos, de texto e de arrays (ex.: pedidos acima de R$ 500, clientes de SP ou RJ, pedidos com algum item de Calçados acima de R$ 350).
- **Agregações:** Faturamento por categoria, clientes que mais gastam e desempenho das transportadoras (quantas entregas atrasaram em cada uma).
- **Série temporal:** Vendas por mês (salvas em uma nova coleção com `$out`) e pedidos por hora do dia.
- **Atualização e remoção:** Ajustes de status com `updateOne`, limpeza de campos com `updateMany` + `$unset` e exclusão com `deleteOne`.

O script pode ser rodado várias vezes sem duplicar dados, porque começa apagando e recriando a coleção.

---

## 🛠️ Tecnologias e Ferramentas

- **MongoDB** (banco de dados NoSQL orientado a documentos)
- **mongosh** (terminal do MongoDB, com sintaxe JavaScript)
- **MongoDB Compass** (interface gráfica para visualizar e consultar os dados)

---

## 📂 Organização do Repositório

```text
.
├── MongoDB anotações.js                        # Guia de estudos: conceitos, CRUD, operadores e agregação
├── VELOTECH E-COMMERCE - P1 BANCO DE DADOS II.js  # Projeto prático em dupla (FATEC Sebrae)
├── .gitignore                                  # Exclusão de arquivos de instalação e materiais locais
└── README.md                                   # Documentação oficial do repositório
```

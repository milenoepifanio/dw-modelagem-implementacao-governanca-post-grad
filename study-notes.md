# Modelagem, Implementação e Governança de Data Warehouses

## Sobre

Este documento reúne anotações gerais da disciplina **Modelagem, Implementação e Governança de Data Warehouses**, com foco nos principais conceitos, arquiteturas, técnicas e ferramentas utilizadas para projetar, implementar e governar ambientes analíticos de dados.

O objetivo é servir como material de consulta sobre:

- fundamentos de Data Warehouse;
- SQL aplicado à Engenharia de Dados;
- modelagem dimensional;
- tabelas fato e dimensão;
- Star Schema e Snowflake Schema;
- granularidade e métricas;
- ETL e ELT;
- Airbyte;
- Data Warehouse local;
- Data Warehouse na nuvem;
- Amazon Redshift;
- Google BigQuery;
- Terraform aplicado à infraestrutura de dados;
- governança de dados;
- qualidade de dados;
- Great Expectations;
- otimização e manutenção de Data Warehouses;
- migração de ambientes locais para a nuvem;
- ETL Reverso.

---

# 1. Introdução

## 1.1 Dados e Tomada de Decisão

Dados são utilizados pelas organizações para compreender operações, acompanhar indicadores, identificar padrões e apoiar decisões.

Sistemas operacionais normalmente produzem dados através de atividades como:

```text
Vendas
   +
Pedidos
   +
Clientes
   +
Produtos
   +
Financeiro
   +
Estoque
```

Esses dados podem estar distribuídos entre diferentes sistemas:

```text
ERP ──────────┐
CRM ──────────┤
E-commerce ───┤
Arquivos ─────┼──→ Dados Organizacionais
APIs ─────────┤
Planilhas ────┤
Outros DBs ───┘
```

Para análise, normalmente é necessário integrar esses dados em uma estrutura adequada para consultas analíticas.

---

## 1.2 Sistemas Transacionais

Sistemas transacionais são desenvolvidos principalmente para executar as operações do negócio.

Exemplos:

- registrar uma venda;
- cadastrar um cliente;
- processar um pagamento;
- atualizar estoque;
- criar um pedido.

Esses sistemas são frequentemente classificados como **OLTP — Online Transaction Processing**.

Um sistema OLTP normalmente precisa realizar muitas operações pequenas:

```text
INSERT
UPDATE
DELETE
SELECT
```

com baixa latência e alta concorrência.

---

## 1.3 Sistemas Analíticos

Sistemas analíticos são utilizados para consultar e analisar grandes volumes de dados.

Exemplos:

```text
Qual foi o faturamento dos últimos 5 anos?

Quais produtos possuem maior crescimento?

Qual região apresenta maior margem?

Como o comportamento dos clientes mudou ao longo do tempo?
```

Essas consultas normalmente:

- processam muitas linhas;
- realizam agregações;
- combinam diferentes fontes;
- analisam períodos históricos;
- possuem menor frequência de escrita.

Esse tipo de processamento é associado a **OLAP — Online Analytical Processing**.

---

## 1.4 OLTP x OLAP

| Característica | OLTP | OLAP |
|---|---|---|
| Objetivo | Operações do negócio | Análise |
| Dados | Atuais | Históricos |
| Operações | INSERT, UPDATE, DELETE | Principalmente SELECT |
| Consultas | Pequenas e específicas | Complexas e agregadas |
| Modelagem | Normalizada | Frequentemente dimensional |
| Usuários | Sistemas e operações | Analistas, BI, Data Science |
| Volume por consulta | Pequeno | Potencialmente grande |

Fluxo comum:

```text
OLTP
 ↓
Dados Operacionais
 ↓
Integração
 ↓
Data Warehouse
 ↓
OLAP
 ↓
Analytics / BI
```

---

## 1.5 Data Warehouse

Um **Data Warehouse (DW)** é um ambiente de dados desenvolvido para integrar, armazenar e disponibilizar informações principalmente para análise.

Arquitetura simplificada:

```text
Fontes de Dados
│
├── ERP
├── CRM
├── APIs
├── Arquivos
└── Bancos de Dados
        ↓
   ETL / ELT
        ↓
 Data Warehouse
        ↓
├── BI
├── Dashboards
├── Analytics
└── Data Science
```

O Data Warehouse separa as cargas analíticas dos sistemas responsáveis pelas operações diárias.

---

## 1.6 Características de um Data Warehouse

Tradicionalmente, um Data Warehouse é descrito como:

### Orientado por Assunto

Os dados são organizados em torno de áreas importantes do negócio.

Exemplos:

```text
Clientes
Vendas
Produtos
Estoque
Financeiro
```

### Integrado

Dados provenientes de diferentes sistemas são padronizados.

Exemplo:

```text
Sistema A → "RN"
Sistema B → "Rio Grande do Norte"
Sistema C → "R. G. Norte"

           ↓

Data Warehouse → "RN"
```

### Variável no Tempo

O Data Warehouse mantém informações históricas.

```text
2023
 ↓
2024
 ↓
2025
 ↓
2026
```

Isso permite analisar mudanças ao longo do tempo.

### Não Volátil

Dados históricos normalmente são preservados para análise.

O ambiente analítico possui um comportamento diferente de sistemas transacionais, onde registros são constantemente modificados.

---

## 1.7 Por que utilizar um Data Warehouse?

Sem uma camada analítica centralizada:

```text
Dashboard A → ERP
Dashboard B → CRM
Dashboard C → Arquivos
Dashboard D → API
```

Cada consumidor precisa interpretar e integrar os dados.

Com um Data Warehouse:

```text
ERP ─────┐
CRM ─────┤
API ─────┼──→ Data Warehouse ──→ BI
Arquivos ┘                     ├──→ Analytics
                              └──→ Data Science
```

Benefícios:

- centralização;
- integração;
- histórico;
- padronização;
- melhor desempenho analítico;
- reutilização;
- governança;
- consistência entre relatórios.

---

# 2. Configuração do Ambiente de Trabalho

## 2.1 Componentes do Ambiente

Durante o desenvolvimento de soluções de Data Warehouse podem ser utilizadas diferentes ferramentas.

```text
Ambiente
│
├── Banco de Dados
├── SQL
├── Docker
├── Airbyte
├── Terraform
├── Cloud
└── Ferramentas de Data Quality
```

As ferramentas possuem responsabilidades diferentes dentro da arquitetura.

---

## 2.2 SQL

SQL é uma das principais linguagens utilizadas em ambientes de Data Warehouse.

Pode ser utilizado para:

- consultar dados;
- transformar dados;
- criar tabelas;
- agregar informações;
- validar resultados;
- implementar regras de negócio.

Fluxo:

```text
Dados
 ↓
SQL
 ↓
Transformação
 ↓
Informação
```

---

## 2.3 Docker

Docker pode ser utilizado para criar ambientes locais reproduzíveis.

Exemplo:

```text
Máquina Local
     ↓
   Docker
     ↓
Containers
├── Banco de Dados
├── Airbyte
└── Outros Serviços
```

Isso permite executar componentes do ambiente sem instalar cada ferramenta diretamente no sistema operacional.

---

## 2.4 Cloud

Data Warehouses também podem ser executados através de serviços gerenciados na nuvem.

Exemplos estudados:

```text
AWS
 └── Amazon Redshift

Google Cloud
 └── BigQuery
```

Serviços gerenciados reduzem parte da responsabilidade operacional sobre a infraestrutura.

---

# 3. SQL Para Engenheiros de Dados — Parte 1

## 3.1 SQL

SQL significa **Structured Query Language**.

É utilizada para trabalhar com bancos de dados relacionais e diversas plataformas analíticas.

Uma consulta básica possui estrutura semelhante a:

```sql
SELECT
    coluna_1,
    coluna_2
FROM tabela
WHERE condicao;
```

---

## 3.2 SELECT

`SELECT` define as colunas que serão retornadas.

```sql
SELECT
    customer_id,
    customer_name
FROM customers;
```

Evitar utilizar `SELECT *` sem necessidade.

```sql
SELECT *
FROM customers;
```

Selecionar somente as colunas necessárias melhora:

- legibilidade;
- manutenção;
- clareza;
- redução do volume de dados transferidos;
- eficiência em determinados workloads.

---

## 3.3 WHERE

`WHERE` filtra registros antes do resultado final.

```sql
SELECT
    customer_id,
    customer_name
FROM customers
WHERE status = 'ACTIVE';
```

Fluxo conceitual:

```text
Tabela
  ↓
WHERE
  ↓
Linhas Filtradas
```

---

## 3.4 Operadores

Operadores comuns:

```text
=
<>
>
<
>=
<=
```

Operadores lógicos:

```text
AND
OR
NOT
```

Exemplo:

```sql
SELECT
    order_id,
    order_amount
FROM orders
WHERE order_amount > 1000
  AND status = 'COMPLETED';
```

---

## 3.5 DISTINCT

`DISTINCT` remove duplicidades do resultado.

```sql
SELECT DISTINCT
    state
FROM customers;
```

Entretanto, não deve ser utilizado simplesmente para esconder problemas de duplicidade causados por modelagem ou JOINs incorretos.

---

## 3.6 ORDER BY

Ordena o resultado.

```sql
SELECT
    customer_id,
    total_amount
FROM sales
ORDER BY total_amount DESC;
```

---

## 3.7 CASE

`CASE` permite criar lógica condicional.

```sql
SELECT
    customer_id,
    total_amount,

    CASE
        WHEN total_amount >= 10000 THEN 'HIGH'
        WHEN total_amount >= 5000 THEN 'MEDIUM'
        ELSE 'LOW'
    END AS customer_segment

FROM sales;
```

---

# 4. SQL Para Engenheiros de Dados — Parte 2

## 4.1 Funções de Agregação

Funções de agregação resumem conjuntos de dados.

Principais:

```text
COUNT()
SUM()
AVG()
MIN()
MAX()
```

Exemplo:

```sql
SELECT
    SUM(order_amount) AS total_sales
FROM orders;
```

---

## 4.2 GROUP BY

`GROUP BY` agrupa linhas que possuem valores em comum.

```sql
SELECT
    customer_id,
    SUM(order_amount) AS total_amount
FROM orders
GROUP BY
    customer_id;
```

Fluxo:

```text
Orders
  ↓
GROUP BY customer_id
  ↓
Customer A → SUM(...)
Customer B → SUM(...)
Customer C → SUM(...)
```

O resultado possui uma linha para cada grupo.

---

## 4.3 HAVING

`HAVING` filtra resultados depois da agregação.

```sql
SELECT
    customer_id,
    SUM(order_amount) AS total_amount
FROM orders
GROUP BY
    customer_id
HAVING SUM(order_amount) > 10000;
```

Diferença:

```text
WHERE
 ↓
Filtra linhas antes da agregação

HAVING
 ↓
Filtra grupos depois da agregação
```

---

## 4.4 JOIN

JOIN combina dados provenientes de diferentes tabelas.

Exemplo:

```text
customers
    +
orders
    ↓
customer_id
    ↓
Resultado
```

SQL:

```sql
SELECT
    c.customer_name,
    o.order_id,
    o.order_amount
FROM customers AS c
INNER JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

---

## 4.5 INNER JOIN

Retorna somente registros com correspondência.

```text
Tabela A     Tabela B
    \           /
     \         /
      Matching
        Rows
```

---

## 4.6 LEFT JOIN

Mantém todas as linhas da tabela esquerda.

```text
Tabela A
   ↓
Todas as linhas
   +
Correspondências de B
```

Quando não existe correspondência, as colunas da tabela direita retornam `NULL`.

---

## 4.7 Duplicação causada por JOIN

JOINs podem alterar a granularidade do resultado.

Considere:

```text
customers

customer_id
1
```

e:

```text
orders

customer_id | order
1           | A
1           | B
1           | C
```

Após o JOIN:

```text
customer_id | order
1           | A
1           | B
1           | C
```

A linha do cliente aparece três vezes porque existem três correspondências.

Antes de realizar JOINs é importante compreender:

- granularidade;
- cardinalidade;
- chave;
- quantidade de correspondências.

---

## 4.8 Subqueries

Uma Subquery é uma consulta utilizada dentro de outra consulta.

```sql
SELECT
    customer_id,
    customer_name
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE order_amount > 1000
);
```

---

## 4.9 CTE

**Common Table Expression (CTE)** cria um conjunto de resultados temporário nomeado.

```sql
WITH customer_sales AS (

    SELECT
        customer_id,
        SUM(order_amount) AS total_amount
    FROM orders
    GROUP BY
        customer_id

)

SELECT
    customer_id,
    total_amount
FROM customer_sales;
```

CTEs podem melhorar:

- legibilidade;
- organização;
- manutenção;
- decomposição de consultas complexas.

---

# 5. SQL Para Engenheiros de Dados — Parte 3

## 5.1 Window Functions

Uma **Window Function** executa cálculos sobre um conjunto de linhas relacionadas sem agrupá-las em uma única linha.

Estrutura:

```sql
<FUNCTION> OVER (
    PARTITION BY <column>
    ORDER BY <column>
)
```

---

## 5.2 GROUP BY x Window Function

Com `GROUP BY`:

```text
Customer | Amount

A        | 100
A        | 200
A        | 300

     ↓ GROUP BY

A        | 600
```

Com Window Function:

```text
Customer | Amount | Total

A        | 100    | 600
A        | 200    | 600
A        | 300    | 600
```

As linhas originais continuam disponíveis.

---

## 5.3 PARTITION BY

`PARTITION BY` divide os dados em janelas independentes.

```sql
SUM(order_amount) OVER (
    PARTITION BY customer_id
)
```

Conceitualmente:

```text
Dataset
│
├── Customer A
│   └── Window
│
├── Customer B
│   └── Window
│
└── Customer C
    └── Window
```

---

## 5.4 ORDER BY na Janela

Define a ordem das linhas dentro da janela.

```sql
SUM(order_amount) OVER (
    PARTITION BY customer_id
    ORDER BY order_date
)
```

Isso permite criar cálculos acumulados.

---

## 5.5 ROW_NUMBER

```sql
ROW_NUMBER() OVER (
    PARTITION BY customer_id
    ORDER BY order_date DESC
)
```

Exemplo:

```text
Customer | Order | Row Number

A        | 2026  | 1
A        | 2025  | 2
A        | 2024  | 3
```

Pode ser útil para localizar o registro mais recente de cada entidade.

---

## 5.6 RANK e DENSE_RANK

`RANK()` permite ranking com saltos em caso de empate.

```text
100 → 1
90  → 2
90  → 2
80  → 4
```

`DENSE_RANK()` não cria o salto:

```text
100 → 1
90  → 2
90  → 2
80  → 3
```

---

## 5.7 LAG e LEAD

`LAG()` acessa valores de linhas anteriores.

```sql
LAG(order_amount) OVER (
    PARTITION BY customer_id
    ORDER BY order_date
)
```

`LEAD()` acessa valores posteriores.

Essas funções são úteis para:

- comparação temporal;
- variação;
- análise sequencial.

---

## 5.8 Performance e Boas Práticas

### Evitar SELECT *

Selecionar somente os dados necessários.

### Filtrar cedo

Quando apropriado, reduzir o volume de dados antes de operações mais pesadas.

```text
Dataset
  ↓
Filtro
  ↓
JOIN / Aggregation
```

### Validar JOINs

Verificar:

- chave;
- cardinalidade;
- granularidade;
- duplicação.

### Legibilidade

Preferir:

```sql
SELECT
    c.customer_id,
    c.customer_name,
    SUM(o.order_amount) AS total_amount
FROM customers AS c
INNER JOIN orders AS o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_id,
    c.customer_name;
```

em vez de consultas sem padronização e difíceis de manter.

---

# 6. Checkpoint de Conhecimento

## 6.1 Fluxo Lógico de uma Consulta

De forma conceitual, uma consulta pode ser compreendida através de etapas como:

```text
FROM / JOIN
     ↓
WHERE
     ↓
GROUP BY
     ↓
HAVING
     ↓
SELECT
     ↓
ORDER BY
```

Essa ordem lógica ajuda a compreender o comportamento de consultas mais complexas.

---

## 6.2 SQL na Engenharia de Dados

SQL não é utilizado somente para consultas.

Em Engenharia de Dados pode participar de:

```text
Ingestão
   ↓
Staging
   ↓
Transformação
   ↓
Data Warehouse
   ↓
Data Mart
   ↓
Analytics
```

Por isso, compreender:

- granularidade;
- JOINs;
- agregações;
- Window Functions;
- performance;

é essencial para construção de pipelines confiáveis.

---

# 7. Modelagem Dimensional Para Data Warehouses

## 7.1 Modelagem de Dados

Modelagem representa a estrutura e os relacionamentos existentes entre os dados.

Em um Data Warehouse, o modelo deve facilitar principalmente:

- análise;
- agregação;
- navegação;
- interpretação dos dados;
- desempenho das consultas.

---

## 7.2 Modelagem Dimensional

A Modelagem Dimensional organiza dados em torno de **processos de negócio**.

Seus principais componentes são:

```text
Dimensões
    ↓
Tabela Fato
    ↑
Dimensões
```

A tabela fato registra eventos ou medições.

As dimensões fornecem contexto para esses eventos.

---

## 7.3 Processo de Negócio

O primeiro passo é identificar o processo que será analisado.

Exemplos:

```text
Vendas
Pedidos
Entregas
Pagamentos
Estoque
Atendimentos
```

O modelo dimensional deve representar um processo de negócio claramente definido.

---

## 7.4 Granularidade

A **granularidade**, ou **grain**, define exatamente o que cada linha da tabela fato representa.

Exemplo:

```text
Uma linha da fato_vendas
        =
Um produto
        +
Vendido em uma transação
        +
Para um cliente
        +
Em determinada data
```

Outro exemplo:

```text
Uma linha
    =
Saldo diário
    +
Por produto
    +
Por depósito
```

A definição da granularidade deve acontecer antes da definição das métricas da tabela fato.

---

## 7.5 Tabela Fato

Tabela fato armazena eventos mensuráveis.

Exemplo:

```text
fato_vendas
│
├── data_key
├── cliente_key
├── produto_key
├── loja_key
│
├── quantidade
├── valor_unitario
├── desconto
└── valor_total
```

Normalmente contém:

```text
Foreign Keys
     +
Measures
```

---

## 7.6 Dimensões

Dimensões armazenam contexto descritivo.

Exemplo:

```text
dim_produto
│
├── produto_key
├── produto_id
├── nome
├── marca
├── categoria
├── subcategoria
└── fornecedor
```

Esses atributos permitem responder perguntas como:

```text
Vendas por categoria
Vendas por marca
Vendas por fornecedor
Vendas por produto
```

---

## 7.7 Star Schema

No **Star Schema**, a tabela fato se relaciona diretamente com dimensões.

```text
                 dim_data
                    │
                    │
dim_cliente ─── fato_vendas ─── dim_produto
                    │
                    │
                 dim_loja
```

Características:

- estrutura simples;
- poucas relações;
- facilidade para consultas;
- adequado para ferramentas de BI;
- fácil entendimento pelo negócio.

---

## 7.8 Snowflake Schema

No **Snowflake Schema**, dimensões podem ser normalizadas.

```text
                fato_vendas
                     │
                dim_produto
                     │
               dim_categoria
                     │
            dim_departamento
```

Isso reduz determinadas redundâncias, mas aumenta:

- número de tabelas;
- quantidade de JOINs;
- complexidade.

---

## 7.9 Star Schema x Snowflake Schema

```text
Star Schema

Fact
├── Dimension
├── Dimension
└── Dimension
```

```text
Snowflake

Fact
 ↓
Dimension
 ↓
Subdimension
```

A escolha depende dos requisitos da solução.

---

## 7.10 Chave Natural

Uma **Natural Key** é um identificador proveniente do domínio ou sistema de origem.

Exemplo:

```text
customer_id = C000123
```

---

## 7.11 Surrogate Key

Uma **Surrogate Key** é um identificador criado no Data Warehouse.

Exemplo:

```text
customer_key = 58291
```

Estrutura:

```text
dim_customer

customer_key
customer_id
customer_name
...
```

Onde:

```text
customer_key → Surrogate Key
customer_id  → Natural / Business Key
```

---

## 7.12 Por que utilizar Surrogate Keys?

Elas ajudam a desacoplar o modelo analítico dos identificadores dos sistemas de origem.

Também facilitam cenários como:

- integração de múltiplas fontes;
- alterações históricas;
- Slowly Changing Dimensions;
- controle interno de versões.

---

## 7.13 Dimensão Data

Uma dimensão de data permite análises temporais.

```text
dim_data
│
├── data_key
├── data
├── dia
├── mes
├── nome_mes
├── trimestre
├── semestre
├── ano
└── dia_semana
```

Permite consultas como:

```text
Vendas por mês
Vendas por trimestre
Vendas por ano
Comparação anual
```

---

## 7.14 Dimensões Conformadas

Uma dimensão conformada pode ser utilizada de maneira consistente entre diferentes processos de negócio.

Exemplo:

```text
               dim_cliente
                /       \
               /         \
      fato_vendas       fato_suporte
```

Isso permite que diferentes fatos compartilhem a mesma definição de cliente.

---

## 7.15 Slowly Changing Dimensions

Dimensões podem mudar ao longo do tempo.

Exemplo:

```text
Cliente
Cidade = Mossoró

        ↓ mudança

Cliente
Cidade = Natal
```

Dependendo do requisito, pode ser necessário:

- sobrescrever;
- preservar histórico;
- manter valores anteriores.

---

## 7.16 SCD Tipo 1

Sobrescreve o valor anterior.

```text
Antes:

Cliente A → Mossoró

Depois:

Cliente A → Natal
```

O histórico anterior não é preservado.

---

## 7.17 SCD Tipo 2

Cria uma nova versão do registro.

```text
customer_key | customer_id | city    | start_date | end_date

101          | A           | Mossoró | 2024-01-01 | 2026-05-10
205          | A           | Natal   | 2026-05-11 | NULL
```

O histórico é preservado.

---

# 8. Projeto 1 — Data Warehouse Local — Modelagem

## 8.1 Processo de Modelagem

Um processo de modelagem dimensional pode seguir:

```text
Requisitos de Negócio
        ↓
Identificar Processo
        ↓
Definir Granularidade
        ↓
Identificar Dimensões
        ↓
Identificar Fatos
        ↓
Definir Métricas
        ↓
Criar Modelo
        ↓
Validar com o Negócio
```

---

## 8.2 Requisitos

Antes de criar tabelas, é necessário entender as perguntas que o Data Warehouse deverá responder.

Exemplo:

```text
Qual o faturamento mensal?

Quais produtos vendem mais?

Quais clientes possuem maior receita?

Qual região possui maior volume?
```

Essas perguntas ajudam a identificar:

- fatos;
- dimensões;
- métricas;
- granularidade.

---

## 8.3 Definição da Granularidade

Exemplo:

```text
Processo:
Venda

Grão:
Uma linha por produto vendido em cada pedido.
```

A partir disso:

```text
Pedido 100
├── Produto A → Linha 1
├── Produto B → Linha 2
└── Produto C → Linha 3
```

A fato terá três linhas para esse pedido.

---

## 8.4 Identificação das Dimensões

Perguntas do tipo:

```text
Quem?
O quê?
Onde?
Quando?
Como?
```

podem ajudar a identificar dimensões.

Exemplo:

```text
Quem?   → Cliente
O quê?  → Produto
Onde?   → Loja
Quando? → Data
```

---

## 8.5 Identificação das Métricas

Exemplos:

```text
Quantidade
Valor Bruto
Desconto
Valor Líquido
Custo
Margem
```

Essas métricas devem ser compatíveis com a granularidade definida.

---

## 8.6 Modelo Resultante

```text
                 dim_data
                    │
                    │
dim_cliente ─── fato_vendas ─── dim_produto
                    │
                    │
                 dim_loja
```

---

# 9. Projeto 1 — Data Warehouse Local — Implementação

## 9.1 Da Modelagem para Implementação

Após definir o modelo lógico/dimensional, ele precisa ser representado fisicamente no banco de dados.

```text
Modelo Dimensional
        ↓
DDL
        ↓
Tabelas
        ↓
Constraints
        ↓
Carga
        ↓
Data Warehouse
```

---

## 9.2 DDL

DDL — **Data Definition Language** — é utilizada para definir estruturas.

Exemplo:

```sql
CREATE TABLE dim_customer (
    customer_key INTEGER PRIMARY KEY,
    customer_id VARCHAR(50),
    customer_name VARCHAR(200),
    city VARCHAR(100),
    state VARCHAR(50)
);
```

---

## 9.3 Criação da Tabela Fato

Exemplo conceitual:

```sql
CREATE TABLE fact_sales (
    date_key INTEGER,
    customer_key INTEGER,
    product_key INTEGER,
    quantity INTEGER,
    total_amount DECIMAL(18, 2)
);
```

A implementação real deve considerar:

- tipos de dados;
- constraints;
- índices;
- distribuição;
- particionamento;
- características do banco utilizado.

---

## 9.4 Integridade Referencial

Relacionamentos devem preservar a consistência entre fatos e dimensões.

```text
fact_sales.customer_key
          ↓
dim_customer.customer_key
```

Uma chave presente na fato deve representar corretamente uma linha da dimensão correspondente.

---

## 9.5 Camadas

Uma arquitetura pode utilizar camadas para separar responsabilidades.

```text
Source
  ↓
Staging
  ↓
Transformation
  ↓
Data Warehouse
```

### Staging

Recebe dados intermediários ou provenientes das fontes.

### Data Warehouse

Contém estruturas preparadas para consumo analítico.

---

# 10. ETL com Airbyte e SQL — Parte 1

## 10.1 ETL

ETL significa:

```text
Extract
   ↓
Transform
   ↓
Load
```

Em português:

```text
Extração
   ↓
Transformação
   ↓
Carga
```

---

## 10.2 Extract

A extração coleta dados dos sistemas de origem.

Exemplos:

```text
Database
API
CSV
Excel
SaaS
ERP
CRM
```

---

## 10.3 Transform

A transformação prepara os dados.

Pode envolver:

- conversão de tipos;
- limpeza;
- padronização;
- JOINs;
- agregações;
- deduplicação;
- regras de negócio;
- validação.

Exemplo:

```text
"Rio Grande do Norte"
"RN"
"R.N."

      ↓

     "RN"
```

---

## 10.4 Load

Carga envia os dados para o destino.

```text
Source
  ↓
Extract
  ↓
Transform
  ↓
Load
  ↓
Data Warehouse
```

---

## 10.5 ELT

No ELT:

```text
Extract
   ↓
Load
   ↓
Transform
```

Os dados são carregados antes da transformação principal.

Arquiteturas modernas utilizam ELT com frequência porque plataformas analíticas possuem capacidade computacional para executar as transformações.

---

## 10.6 ETL x ELT

```text
ETL

Source
  ↓
Transform
  ↓
Warehouse
```

```text
ELT

Source
  ↓
Warehouse
  ↓
Transform
```

A escolha depende da arquitetura, requisitos e ferramentas utilizadas.

---

## 10.7 Airbyte

Airbyte é uma plataforma de integração de dados.

Sua função principal é mover dados entre fontes e destinos através de conectores.

```text
Source
   ↓
Connector
   ↓
Airbyte
   ↓
Connector
   ↓
Destination
```

---

## 10.8 Source

Source representa a origem.

Exemplos:

- PostgreSQL;
- MySQL;
- APIs;
- arquivos;
- aplicações SaaS.

---

## 10.9 Destination

Destination representa o destino.

Exemplos:

- banco de dados;
- Data Warehouse;
- Data Lake;
- Cloud Storage.

---

## 10.10 Connection

Uma Connection relaciona:

```text
Source
   ↓
Connection
   ↓
Destination
```

Ela define como os dados serão sincronizados.

---

# 11. ETL com Airbyte e SQL — Parte 2

## 11.1 Pipeline de Dados

Um pipeline completo pode seguir:

```text
Source Systems
      ↓
Airbyte
      ↓
Raw / Staging
      ↓
SQL Transformations
      ↓
Dimensional Model
      ↓
Data Warehouse
      ↓
Analytics
```

---

## 11.2 Full Load

Uma carga completa processa novamente todo o conjunto.

```text
Source

1
2
3
4
5

 ↓ Full Load

Destination

1
2
3
4
5
```

Pode ser simples, mas se torna custosa com grandes volumes.

---

## 11.3 Incremental Load

Uma carga incremental processa somente novos dados ou alterações relevantes.

```text
Destination possui:

1
2
3

Source possui:

1
2
3
4
5

Incremental:

4
5
```

Benefícios:

- menor processamento;
- menor transferência;
- menor tempo;
- melhor escalabilidade.

---

## 11.4 Identificação de Incrementos

Uma estratégia pode utilizar:

```text
updated_at
created_at
sequence_id
CDC
```

Exemplo:

```sql
SELECT
    *
FROM source_table
WHERE updated_at > :last_execution;
```

---

## 11.5 Idempotência

Um pipeline idempotente deve evitar gerar resultados incorretos quando reexecutado.

Exemplo problemático:

```text
Execução 1 → 100 registros
Execução 2 → adiciona os mesmos 100
Resultado → 200 registros
```

Uma implementação adequada deve considerar:

- chaves;
- deduplicação;
- MERGE;
- UPSERT;
- controle de execução.

---

## 11.6 Validação da Carga

Depois da carga, podem ser verificadas métricas como:

```text
Source Count
     ↓
Destination Count

NULL Count
Duplicate Count
Min / Max Date
Sum of Measures
```

A validação ajuda a identificar perdas ou duplicações durante o pipeline.

---

# 12. Consultoria na Área de Dados com Agentes de IA

## 12.1 IA como Ferramenta de Apoio

Modelos de IA podem auxiliar atividades relacionadas à Engenharia de Dados.

Exemplos:

- levantamento inicial de requisitos;
- geração de SQL;
- documentação;
- explicação de código;
- análise de schemas;
- modelagem dimensional;
- troubleshooting;
- geração de testes.

---

## 12.2 IA na Modelagem Dimensional

Um fluxo possível:

```text
Requisitos de Negócio
        ↓
Contexto fornecido à IA
        ↓
Sugestão de Modelo
        ↓
Validação Humana
        ↓
Modelo Revisado
```

A etapa de validação continua necessária.

---

## 12.3 Informações Sensíveis

Não é adequado enviar indiscriminadamente:

- dados pessoais;
- credenciais;
- secrets;
- dados confidenciais;
- informações proprietárias;

para ferramentas externas sem considerar as políticas e controles da organização.

---

## 12.4 Validação

Conteúdo gerado por IA deve ser revisado.

Especialmente:

```text
SQL
Schemas
Relacionamentos
Granularidade
Regras de Negócio
Segurança
Performance
```

A IA funciona como apoio ao processo, não como substituição da validação técnica e de negócio.

---

# 13. Data Warehouse na Nuvem com Amazon Redshift e Terraform

## 13.1 Data Warehouse Cloud

Em vez de manter toda a infraestrutura localmente:

```text
Empresa
  ↓
Servidor
  ↓
Storage
  ↓
Database
  ↓
Data Warehouse
```

podemos utilizar infraestrutura Cloud:

```text
Empresa
  ↓
Cloud Provider
  ↓
Data Warehouse Service
```

---

## 13.2 Amazon Redshift

Amazon Redshift é um serviço de Data Warehouse da AWS voltado para processamento analítico.

Arquitetura conceitual:

```text
Data Sources
     ↓
Data Integration
     ↓
Amazon Redshift
     ↓
SQL Analytics
     ↓
BI / Analytics
```

---

## 13.3 Armazenamento Colunar

Workloads analíticos frequentemente acessam apenas algumas colunas de tabelas muito grandes.

Em armazenamento orientado a linhas:

```text
Row 1 → id, date, product, customer, amount
Row 2 → id, date, product, customer, amount
Row 3 → id, date, product, customer, amount
```

Em armazenamento colunar:

```text
id       → [...]
date     → [...]
product  → [...]
customer → [...]
amount   → [...]
```

Isso favorece consultas analíticas que precisam ler subconjuntos de colunas.

---

## 13.4 Processamento Distribuído

Uma consulta pode ser processada através de múltiplos recursos computacionais.

```text
Query
  ↓
Distributed Processing
├── Compute 1
├── Compute 2
├── Compute 3
└── Compute N
```

A distribuição permite paralelizar partes do processamento.

---

## 13.5 Terraform

Terraform permite representar a infraestrutura do projeto como código.

```text
Terraform Code
      ↓
AWS Provider
      ↓
AWS API
      ↓
Redshift Infrastructure
```

Workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

---

## 13.6 Arquitetura como Código

Sem IaC:

```text
Console AWS
    ↓
Configuração Manual
    ↓
Infraestrutura
```

Com IaC:

```text
Git
 ↓
Terraform
 ↓
AWS
 ↓
Infraestrutura
```

Isso oferece:

- versionamento;
- revisão;
- automação;
- rastreabilidade;
- reprodutibilidade.

---

# 14. Projeto 2 — Modelagem e Implementação — Parte 1

## 14.1 Arquitetura

Uma arquitetura de Data Warehouse na nuvem pode seguir:

```text
Data Sources
     ↓
Ingestion
     ↓
Staging
     ↓
Transformation
     ↓
Amazon Redshift
     ↓
Dimensional Model
     ↓
BI / Analytics
```

---

## 14.2 Modelagem

Os mesmos princípios dimensionais continuam válidos.

```text
Processo de Negócio
        ↓
Granularidade
        ↓
Dimensões
        ↓
Fatos
        ↓
Métricas
```

Cloud não elimina a necessidade de modelagem adequada.

---

## 14.3 Modelo

Exemplo:

```text
                 dim_date
                    │
                    │
dim_customer ── fact_sales ── dim_product
                    │
                    │
                 dim_store
```

---

## 14.4 Separação entre Infraestrutura e Dados

É importante diferenciar:

```text
Terraform
    ↓
Provisiona Infraestrutura
```

de:

```text
SQL / ETL
    ↓
Modela e Processa Dados
```

Terraform não substitui as transformações do Data Warehouse.

---

# 15. Projeto 2 — Modelagem e Implementação — Parte 2

## 15.1 Implementação

Depois do provisionamento:

```text
Infrastructure
      ↓
Schemas
      ↓
Dimensions
      ↓
Facts
      ↓
Data Load
      ↓
Validation
```

---

## 15.2 Schemas

Schemas podem ser utilizados para organizar objetos.

Exemplo:

```text
Data Warehouse
│
├── staging
│   ├── customers
│   └── orders
│
└── analytics
    ├── dim_customer
    ├── dim_product
    └── fact_sales
```

---

## 15.3 Carga das Dimensões

Conceitualmente:

```text
Staging Customer
      ↓
Clean / Standardize
      ↓
Surrogate Key
      ↓
dim_customer
```

---

## 15.4 Carga da Fato

A carga da fato normalmente precisa localizar as chaves das dimensões.

```text
Staging Sale
     ↓
Customer ID ──→ dim_customer ──→ customer_key
Product ID  ──→ dim_product  ──→ product_key
Date        ──→ dim_date     ──→ date_key
     ↓
fact_sales
```

---

## 15.5 Validação

Após a carga:

```text
Source
  ↓
Transform
  ↓
Warehouse
  ↓
Validation
```

Verificar:

- quantidade de registros;
- duplicidades;
- chaves ausentes;
- valores nulos;
- métricas agregadas;
- períodos;
- integridade entre fatos e dimensões.

---

# 16. Governança e Data Quality com Great Expectations

## 16.1 Governança de Dados

Governança de Dados define como os dados são gerenciados dentro da organização.

Pode envolver:

```text
Data Governance
│
├── Ownership
├── Policies
├── Standards
├── Security
├── Privacy
├── Metadata
├── Data Quality
└── Compliance
```

---

## 16.2 Data Ownership

Ownership define responsabilidades sobre conjuntos de dados.

Perguntas importantes:

```text
Quem é responsável pelo dado?

Quem define a regra?

Quem pode alterar?

Quem pode acessar?

Quem valida a qualidade?
```

---

## 16.3 Qualidade de Dados

Qualidade de Dados representa a adequação dos dados ao uso esperado.

Problemas comuns:

```text
NULL
Duplicidade
Formato Inválido
Valor Fora do Domínio
Relacionamento Inválido
Dado Desatualizado
```

---

## 16.4 Dimensões de Qualidade

### Completude

Os dados necessários estão preenchidos?

```text
customer_id = NULL
```

pode representar problema de completude.

### Unicidade

Registros que deveriam ser únicos estão duplicados?

```text
customer_id

100
100
```

### Validade

O valor pertence ao domínio esperado?

```text
status = "ABCXYZ"
```

quando os valores permitidos são:

```text
ACTIVE
INACTIVE
```

### Consistência

O mesmo conceito é representado de maneira coerente entre sistemas?

### Precisão

O dado representa corretamente a realidade?

### Atualidade

O dado está disponível dentro do prazo necessário?

---

## 16.5 Data Quality Pipeline

```text
Data
 ↓
Quality Rules
 ↓
Validation
 ↓
┌───────────────┐
│               │
Pass            Fail
│               │
↓               ↓
Pipeline      Alert / Reject
```

---

## 16.6 Great Expectations

Great Expectations é uma ferramenta voltada à validação e qualidade de dados.

O conceito central é definir **expectations** sobre os dados.

```text
Dataset
   ↓
Expectations
   ↓
Validation
   ↓
Result
```

---

## 16.7 Expectations

Exemplos conceituais:

```text
customer_id deve ser NOT NULL

customer_id deve ser UNIQUE

order_amount deve ser >= 0

status deve pertencer a uma lista de valores permitidos
```

Essas regras tornam expectativas sobre os dados explícitas e testáveis.

---

## 16.8 Data Quality como Parte do Pipeline

Em vez de validar apenas no final:

```text
Pipeline
   ↓
Data Warehouse
   ↓
Descobrir Problema
```

podemos incorporar validações:

```text
Extract
   ↓
Validate
   ↓
Transform
   ↓
Validate
   ↓
Load
   ↓
Validate
```

Isso permite identificar problemas mais cedo.

---

# 17. Otimização, Manutenção e Migração de Data Warehouse

## 17.1 Performance

O desempenho de um Data Warehouse depende de vários fatores.

```text
Performance
│
├── Modelagem
├── Volume
├── Queries
├── Storage
├── Particionamento
├── Distribuição
├── Estatísticas
└── Compute
```

Não existe uma única técnica responsável por toda a performance.

---

## 17.2 Seleção de Colunas

Evitar:

```sql
SELECT *
FROM fact_sales;
```

quando somente poucas colunas são necessárias.

Preferir:

```sql
SELECT
    date_key,
    product_key,
    total_amount
FROM fact_sales;
```

Isso é especialmente relevante em mecanismos colunares.

---

## 17.3 Filtros

Reduzir o conjunto processado quando possível:

```sql
SELECT
    date_key,
    total_amount
FROM fact_sales
WHERE date_key >= 20260101;
```

---

## 17.4 JOINs

JOINs sobre grandes volumes podem ser operações custosas.

Antes de otimizar, compreender:

```text
Tamanho das Tabelas
        +
Cardinalidade
        +
Distribuição
        +
Filtros
        +
Chaves
```

---

## 17.5 Particionamento

Particionamento divide logicamente ou fisicamente grandes conjuntos de dados.

Exemplo conceitual:

```text
fact_sales
│
├── 2024
├── 2025
└── 2026
```

Uma consulta somente de 2026 pode evitar processar dados de outros períodos, dependendo da tecnologia utilizada.

---

## 17.6 Monitoramento

Um Data Warehouse deve ser monitorado.

Exemplos:

```text
Monitoring
│
├── Query Duration
├── Storage
├── Pipeline Duration
├── Failures
├── Data Quality
├── Resource Usage
└── Costs
```

---

## 17.7 Manutenção

Atividades podem incluir:

- monitoramento;
- otimização de consultas;
- atualização de estatísticas;
- gerenciamento de armazenamento;
- validação de qualidade;
- análise de custos;
- revisão de pipelines;
- revisão de acessos.

---

## 17.8 Migração para Nuvem

Migração não significa simplesmente copiar tabelas.

Fluxo:

```text
Data Warehouse Local
        ↓
Assessment
        ↓
Architecture
        ↓
Migration Strategy
        ↓
Data Migration
        ↓
Validation
        ↓
Cutover
        ↓
Cloud Data Warehouse
```

---

## 17.9 Assessment

Antes da migração, analisar:

- volume;
- crescimento;
- workloads;
- queries;
- dependências;
- integrações;
- SLAs;
- segurança;
- custos;
- compatibilidade.

---

## 17.10 Estratégias de Migração

Dependendo do ambiente, a migração pode envolver:

```text
Lift and Shift
Replatform
Refactor
```

Nem sempre reproduzir exatamente a arquitetura local na nuvem é a melhor opção.

Serviços Cloud podem permitir arquiteturas diferentes.

---

## 17.11 Validação da Migração

Comparar origem e destino.

```text
Local DW
   ↓
Migration
   ↓
Cloud DW
   ↓
Validation
```

Validações podem envolver:

```text
Row Count
NULL Count
Distinct Count
Aggregations
Business Metrics
Query Results
Performance
```

---

# 18. Avaliação e Revisão Geral

## 18.1 Data Warehouse

```text
Operational Systems
        ↓
Integration
        ↓
Data Warehouse
        ↓
Analytics
```

O Data Warehouse centraliza dados históricos e integrados para consumo analítico.

---

## 18.2 Modelagem Dimensional

```text
Business Process
      ↓
Grain
      ↓
Dimensions
      ↓
Facts
      ↓
Measures
      ↓
Star Schema
```

A granularidade é uma das decisões mais importantes da modelagem.

---

## 18.3 Tabela Fato

```text
Fact Table
│
├── Foreign Keys
└── Measures
```

Representa eventos ou medições de um processo de negócio.

---

## 18.4 Dimensão

```text
Dimension
│
├── Surrogate Key
├── Business Key
└── Descriptive Attributes
```

Fornece contexto para análise dos fatos.

---

## 18.5 ETL

```text
Extract
   ↓
Transform
   ↓
Load
```

---

## 18.6 ELT

```text
Extract
   ↓
Load
   ↓
Transform
```

---

## 18.7 Airbyte

```text
Source
  ↓
Airbyte
  ↓
Destination
```

Responsável principalmente pela integração e movimentação dos dados.

---

## 18.8 Data Warehouse Cloud

```text
Data Sources
     ↓
Integration
     ↓
Cloud Data Warehouse
     ↓
Analytics
```

Amazon Redshift e BigQuery são exemplos de tecnologias voltadas para workloads analíticos na nuvem.

---

## 18.9 Infrastructure as Code

Terraform permite representar a infraestrutura necessária como código.

```text
Git
 ↓
Terraform
 ↓
Cloud Provider
 ↓
Data Infrastructure
```

---

## 18.10 Governança

```text
Governance
│
├── Ownership
├── Policies
├── Security
├── Privacy
├── Metadata
└── Quality
```

Governança estabelece responsabilidades e controles sobre os dados.

---

## 18.11 Data Quality

```text
Data
 ↓
Rules
 ↓
Validation
 ↓
Reliable Data
```

Qualidade deve fazer parte do pipeline, e não somente de verificações manuais posteriores.

---

# Estudo de Caso — ETL Reverso

## O que é ETL Reverso?

Pipelines tradicionais movimentam dados dos sistemas operacionais para plataformas analíticas.

```text
CRM ───────┐
ERP ───────┤
API ───────┼──→ Data Warehouse
Aplicações ┘
```

Depois das transformações, o Data Warehouse contém informações enriquecidas.

Exemplos:

```text
Segmentação de Cliente
Customer Lifetime Value
Score de Churn
Recomendação
Indicadores
```

Essas informações podem ser úteis também nos sistemas operacionais.

---

## Fluxo do ETL Reverso

```text
Data Warehouse
      ↓
Dados Modelados
      ↓
Reverse ETL
      ↓
Operational Systems
├── CRM
├── Marketing
├── Customer Success
└── Applications
```

---

## Exemplo

O Data Warehouse calcula:

```text
Customer 123
      ↓
Segment = High Value
```

A informação pode ser enviada para o CRM:

```text
Data Warehouse
      ↓
Reverse ETL
      ↓
CRM
      ↓
Sales Team
```

Assim, o resultado de análises pode ser operacionalizado.

---

## ETL x ETL Reverso

```text
ETL

Operational Systems
       ↓
Data Warehouse
```

```text
Reverse ETL

Data Warehouse
       ↓
Operational Systems
```

Eles resolvem problemas diferentes e podem coexistir na mesma arquitetura.

---

# Projeto 1 — Data Warehouse em Ambiente Local

## Objetivo

Modelar e implementar um Data Warehouse local.

Fluxo:

```text
Requirements
     ↓
Dimensional Modeling
     ↓
Database
     ↓
ETL
     ↓
Data Warehouse
     ↓
Validation
```

---

## Arquitetura

```text
Source Systems
      ↓
Airbyte / Extraction
      ↓
Staging
      ↓
SQL Transformations
      ↓
Dimensions + Facts
      ↓
Local Data Warehouse
```

---

## Principais Etapas

```text
1. Compreender requisitos
2. Definir processo de negócio
3. Definir granularidade
4. Identificar dimensões
5. Identificar fatos
6. Criar modelo dimensional
7. Implementar tabelas
8. Carregar dimensões
9. Carregar fatos
10. Validar dados
```

---

# Projeto 2 — Data Warehouse na Nuvem com Amazon Redshift e Terraform

## Objetivo

Construir uma arquitetura de Data Warehouse na AWS utilizando Amazon Redshift e Terraform.

```text
Terraform
    ↓
AWS
    ↓
Amazon Redshift
    ↓
Data Warehouse
```

---

## Separação de Responsabilidades

```text
Terraform
    ↓
Infraestrutura

SQL
    ↓
Modelagem / Transformação

Pipeline
    ↓
Movimentação dos Dados

Redshift
    ↓
Armazenamento / Processamento Analítico
```

---

## Fluxo Completo

```text
Requirements
     ↓
Architecture
     ↓
Terraform Code
     ↓
AWS Infrastructure
     ↓
Amazon Redshift
     ↓
Schemas
     ↓
Dimensions
     ↓
Facts
     ↓
Data Load
     ↓
Validation
     ↓
Analytics
```

---

# Lab 1 — Terraform e BigQuery

## Objetivo

Automatizar infraestrutura relacionada ao ambiente de consultas SQL no Google Cloud Platform utilizando Terraform.

Arquitetura conceitual:

```text
Terraform
    ↓
Google Cloud Provider
    ↓
Google Cloud
    ↓
BigQuery
```

---

## BigQuery

BigQuery é uma plataforma analítica gerenciada do Google Cloud.

Fluxo:

```text
Data
 ↓
BigQuery
 ↓
SQL
 ↓
Analytics
```

Terraform permite automatizar a criação e configuração de recursos relacionados ao ambiente.

---

# Lab 2 — Modelo Dimensional com ChatGPT

## Objetivo

Utilizar IA como apoio ao processo de modelagem dimensional.

Fluxo:

```text
Business Requirements
        ↓
Context
        ↓
ChatGPT
        ↓
Model Suggestion
        ↓
Human Review
        ↓
Validated Model
```

---

## Cuidados

A utilização de IA não elimina a necessidade de validar:

- granularidade;
- fatos;
- dimensões;
- cardinalidade;
- regras de negócio;
- segurança;
- privacidade.

---

# Lab 3 — Airbyte e SQL Para ETL

## Arquitetura

```text
Source
  ↓
Airbyte
  ↓
Staging
  ↓
SQL
  ↓
Data Warehouse
```

Airbyte executa principalmente a movimentação.

SQL executa as transformações necessárias para o modelo analítico.

---

# Lab 4 — Governança e Qualidade de Dados

## Fluxo

```text
Dataset
   ↓
Data Quality Rules
   ↓
Great Expectations
   ↓
Validation
   ↓
Quality Result
```

O objetivo é transformar requisitos de qualidade em regras verificáveis.

---

# Lab 5 — Migração de Data Warehouse Local Para Nuvem

## Fluxo

```text
Local Data Warehouse
        ↓
Assessment
        ↓
Migration
        ↓
Cloud Data Warehouse
        ↓
Validation
```

A validação é essencial para garantir que a migração não alterou incorretamente:

- registros;
- métricas;
- relacionamentos;
- histórico;
- regras de negócio.

---

# Cheat Sheet — SQL Para Data Warehouse

## Seleção

```sql
SELECT
    column_1,
    column_2
FROM table_name;
```

---

## Filtro

```sql
SELECT
    column_1,
    column_2
FROM table_name
WHERE condition;
```

---

## Agregação

```sql
SELECT
    dimension,
    SUM(measure) AS total
FROM fact_table
GROUP BY
    dimension;
```

---

## JOIN

```sql
SELECT
    f.measure,
    d.attribute
FROM fact_table AS f
INNER JOIN dimension_table AS d
    ON f.dimension_key = d.dimension_key;
```

---

## CTE

```sql
WITH base AS (

    SELECT
        column_1,
        column_2
    FROM table_name

)

SELECT
    *
FROM base;
```

---

## Window Function

```sql
SUM(measure) OVER (
    PARTITION BY dimension
    ORDER BY date
)
```

---

## ROW_NUMBER

```sql
ROW_NUMBER() OVER (
    PARTITION BY entity_id
    ORDER BY updated_at DESC
)
```

---

# Cheat Sheet — Modelagem Dimensional

## Processo

```text
1. Identificar o processo de negócio
2. Definir a granularidade
3. Identificar dimensões
4. Identificar fatos
5. Identificar métricas
6. Definir relacionamentos
7. Validar o modelo
```

---

## Star Schema

```text
                 Dimension
                     │
                     │
Dimension ──────── Fact ──────── Dimension
                     │
                     │
                 Dimension
```

---

## Tabela Fato

```text
Fact
│
├── Dimension Key
├── Dimension Key
├── Dimension Key
├── Measure
├── Measure
└── Measure
```

---

## Dimensão

```text
Dimension
│
├── Surrogate Key
├── Business Key
├── Attribute
├── Attribute
└── Attribute
```

---

## SCD Tipo 1

```text
Old Value
    ↓
Overwrite
    ↓
New Value
```

Sem histórico.

---

## SCD Tipo 2

```text
Old Version
     +
New Version
     ↓
Historical Records
```

Com histórico.

---

# Cheat Sheet — Data Quality

## Principais Dimensões

```text
Data Quality
│
├── Completude
├── Unicidade
├── Validade
├── Consistência
├── Precisão
└── Atualidade
```

---

## Validações Comuns

```text
NOT NULL

UNIQUE

VALUE >= 0

VALUE BETWEEN X AND Y

VALUE IN (...)

FOREIGN KEY EXISTS

DATE <= CURRENT_DATE
```

---

# Boas Práticas de Data Warehouse

## 1. Definir a Granularidade Antes das Métricas

Evitar começar o modelo diretamente pelas colunas.

Primeiro:

```text
Processo
   ↓
Grão
   ↓
Dimensões
   ↓
Métricas
```

---

## 2. Manter Granularidade Consistente

Uma tabela fato deve possuir granularidade claramente definida.

Misturar diferentes granularidades pode gerar agregações incorretas.

---

## 3. Utilizar Dimensões para Contexto

Evitar armazenar repetidamente grandes quantidades de atributos descritivos na fato quando eles pertencem a dimensões.

---

## 4. Validar JOINs

Antes:

```text
Tabela A
+
Tabela B
```

verificar:

```text
Qual é a chave?

Qual é a cardinalidade?

Existe duplicação?

A granularidade será alterada?
```

---

## 5. Evitar SELECT *

Selecionar somente as colunas necessárias.

---

## 6. Implementar Data Quality no Pipeline

Preferir:

```text
Pipeline
 ↓
Validation
 ↓
Data
```

em vez de depender somente de validações manuais depois que os dados já foram consumidos.

---

## 7. Preservar Histórico Quando Necessário

Perguntar:

```text
Precisamos saber somente o valor atual?

ou

Precisamos saber qual era o valor em cada período?
```

Essa decisão influencia a estratégia de Slowly Changing Dimensions.

---

## 8. Separar Staging e Camada Analítica

```text
Source
  ↓
Staging
  ↓
Transformation
  ↓
Data Warehouse
```

Isso reduz o acoplamento entre fonte e modelo final.

---

## 9. Documentar Regras de Negócio

Uma coluna como:

```text
net_revenue
```

deve possuir uma definição clara.

Por exemplo:

```text
Net Revenue
=
Gross Revenue
-
Discount
-
Returns
```

A definição deve ser consistente entre pipelines e consumidores.

---

## 10. Monitorar o Ambiente

Monitorar:

- pipelines;
- consultas;
- qualidade;
- armazenamento;
- custos;
- falhas;
- tempo de processamento.

---

# Estrutura Conceitual de um Data Warehouse

```text
Data Sources
│
├── ERP
├── CRM
├── APIs
├── Files
└── Databases
        │
        ▼
Data Integration
│
├── Airbyte
├── ETL
└── ELT
        │
        ▼
Staging
        │
        ▼
Transformation
│
└── SQL
        │
        ▼
Data Warehouse
│
├── Dimensions
│   ├── Customer
│   ├── Product
│   ├── Date
│   └── Location
│
└── Facts
    ├── Sales
    ├── Orders
    └── Inventory
        │
        ▼
Data Quality
        │
        ▼
Consumption
│
├── BI
├── Dashboards
├── Analytics
└── Data Science
```

---

# Mapa Mental da Disciplina

```text
Data Warehouse
│
├── Fundamentos
│   ├── OLTP
│   ├── OLAP
│   ├── Dados Históricos
│   └── Integração
│
├── SQL
│   ├── SELECT
│   ├── WHERE
│   ├── JOIN
│   ├── GROUP BY
│   ├── CTE
│   └── Window Functions
│
├── Modelagem Dimensional
│   │
│   ├── Processo de Negócio
│   ├── Granularidade
│   │
│   ├── Dimensões
│   │   ├── Surrogate Key
│   │   ├── Business Key
│   │   └── SCD
│   │
│   ├── Fatos
│   │   └── Métricas
│   │
│   ├── Star Schema
│   └── Snowflake Schema
│
├── Integração
│   ├── ETL
│   ├── ELT
│   ├── Full Load
│   ├── Incremental Load
│   └── Airbyte
│
├── Data Warehouse Local
│   ├── Staging
│   ├── SQL
│   ├── Dimensions
│   └── Facts
│
├── Cloud
│   │
│   ├── AWS
│   │   └── Amazon Redshift
│   │
│   ├── Google Cloud
│   │   └── BigQuery
│   │
│   └── Terraform
│
├── Governança
│   ├── Ownership
│   ├── Policies
│   ├── Security
│   ├── Privacy
│   └── Metadata
│
├── Data Quality
│   ├── Completude
│   ├── Unicidade
│   ├── Validade
│   ├── Consistência
│   ├── Precisão
│   ├── Atualidade
│   └── Great Expectations
│
├── Operação
│   ├── Performance
│   ├── Monitoramento
│   ├── Manutenção
│   └── Migração
│
└── Reverse ETL
    ├── Data Warehouse
    ├── Dados Analíticos
    └── Sistemas Operacionais
```

---

# Resumo Final

Um Data Warehouse existe para transformar dados distribuídos em uma estrutura integrada e adequada para análise.

```text
Operational Data
       ↓
Integration
       ↓
Transformation
       ↓
Data Warehouse
       ↓
Analytics
       ↓
Business Decisions
```

A modelagem dimensional organiza os dados através de fatos e dimensões:

```text
Dimensions
    ↓
Fact Table
    ↑
Dimensions
```

O processo começa pela definição do processo de negócio e da granularidade:

```text
Business Process
      ↓
Grain
      ↓
Dimensions
      ↓
Facts
      ↓
Measures
```

O **Star Schema** oferece uma estrutura simples para consumo analítico:

```text
                 dim_date
                    │
                    │
dim_customer ── fact_sales ── dim_product
                    │
                    │
                 dim_store
```

ETL e ELT são responsáveis pela movimentação e transformação dos dados:

```text
ETL

Extract
   ↓
Transform
   ↓
Load
```

```text
ELT

Extract
   ↓
Load
   ↓
Transform
```

Airbyte pode atuar na integração entre fontes e destinos:

```text
Source
  ↓
Airbyte
  ↓
Destination
```

SQL pode então transformar os dados em estruturas adequadas ao Data Warehouse:

```text
Raw / Staging
      ↓
SQL
      ↓
Dimensions + Facts
```

Na nuvem, serviços como Amazon Redshift e BigQuery fornecem plataformas voltadas para workloads analíticos.

```text
Data
 ↓
Cloud Data Warehouse
 ↓
Distributed / Analytical Processing
 ↓
Analytics
```

Terraform permite que a infraestrutura necessária também seja tratada como código:

```text
Git
 ↓
Terraform
 ↓
Cloud
 ↓
Data Infrastructure
```

A qualidade deve fazer parte do pipeline:

```text
Data
 ↓
Quality Rules
 ↓
Validation
 ↓
Trusted Data
```

Great Expectations permite representar regras de qualidade como expectativas verificáveis.

```text
Dataset
 ↓
Expectations
 ↓
Validation
 ↓
Result
```

Governança complementa a arquitetura ao definir responsabilidades, políticas e controles:

```text
Data
├── Ownership
├── Security
├── Privacy
├── Metadata
├── Quality
└── Policies
```

O ciclo completo pode ser resumido como:

```text
Business Requirements
        ↓
Data Modeling
        ↓
Infrastructure
        ↓
Data Integration
        ↓
Transformation
        ↓
Data Warehouse
        ↓
Data Quality
        ↓
Governance
        ↓
Optimization
        ↓
Analytics
```

A ideia central é que um Data Warehouse não é apenas um banco de dados com informações históricas.

Ele combina:

```text
Data Warehouse
│
├── Arquitetura
├── Modelagem
├── Engenharia de Dados
├── SQL
├── Infraestrutura
├── Qualidade
├── Governança
└── Operação
```

para transformar dados provenientes de diferentes sistemas em uma camada analítica **consistente, histórica, governada e preparada para consumo**.
# Modelagem, Implementação e Governança de Data Warehouses

> Material de revisão baseado na ementa da Data Science Academy (DSA). As explicações, diagramas e exemplos são complementos didáticos, não transcrições das aulas. Exemplos SQL usam PostgreSQL, salvo indicação contrária.

## Sumário

1. [Fundamentos de Data Warehousing](#01-fundamentos)
2. [SQL para Engenharia de Dados](#02-sql)
3. [Programação de banco de dados](#03-programacao)
4. [Modelagem de dados](#04-modelagem)
5. [Modelagem dimensional](#05-dimensional)
6. [Slowly Changing Dimensions](#06-scd)
7. [ETL e ELT](#07-etl)
8. [Implementação local](#08-local)
9. [BigQuery e Terraform](#09-bigquery)
10. [Amazon Redshift e Terraform](#10-redshift)
11. [Governança e qualidade](#11-governanca)
12. [Great Expectations](#12-gx)
13. [Otimização e manutenção](#13-otimizacao)
14. [Migração e Reverse ETL](#14-migracao)
15. [Laboratórios, projetos e consultoria](#15-projetos)
16. [Checklist e referências](#16-revisao)

<a id="01-fundamentos"></a>
## 1. Fundamentos de Data Warehousing

Um **Data Warehouse (DW)** é um repositório integrado de dados voltado à análise, ao histórico e à tomada de decisão. Tradicionalmente é orientado por assunto, integrado, variante no tempo e não volátil (alterações controladas por processos de carga).

| Conceito | Finalidade |
|---|---|
| OLTP | Transações operacionais, inserções e atualizações frequentes |
| OLAP | Consultas analíticas, agregações e exploração histórica |
| Data Warehouse | Integração de dados de diferentes áreas |
| Data Mart | Recorte analítico orientado a uma área ou processo de negócio |
| Staging Area | Área intermediária para recepção e preparação dos dados |

```mermaid
flowchart LR
    A[ERP e CRM] --> B[Staging]
    C[APIs e arquivos] --> B
    B --> D[ETL ou ELT]
    D --> E[Data Warehouse]
    E --> F[Data Marts]
    F --> G[BI e relatórios]
```

A modelagem define o significado, as relações e a granularidade dos dados antes da implementação. Sem ela, indicadores podem apresentar resultados inconsistentes mesmo quando as consultas são tecnicamente corretas.

### OLTP x OLAP

| Critério | OLTP | OLAP |
|---|---|---|
| Operação típica | Transação curta | Consulta agregada |
| Modelagem | Frequentemente normalizada | Frequentemente dimensional |
| Dados | Estado operacional | Histórico integrado |
| Prioridade | Integridade transacional | Desempenho analítico |

<a id="02-sql"></a>
## 2. SQL para Engenharia de Dados

SQL permite definir estruturas, manipular registros, consultar dados e controlar transações.

| Categoria | Comandos |
|---|---|
| DDL | CREATE, ALTER, DROP |
| DML | INSERT, UPDATE, DELETE |
| DQL (classificação didática) | SELECT |
| TCL | COMMIT, ROLLBACK |
| DCL | GRANT, REVOKE |

A ementa agrupa SELECT com DML; algumas classificações o separam como DQL.

```sql
CREATE TABLE vendas (
    id BIGINT PRIMARY KEY,
    cliente_id BIGINT NOT NULL,
    valor NUMERIC(12,2) NOT NULL,
    data_venda DATE NOT NULL
);
INSERT INTO vendas VALUES (1, 10, 150.00, '2026-01-01');
ALTER TABLE vendas ADD COLUMN status VARCHAR(20);
UPDATE vendas SET status = 'PAGO' WHERE id = 1;
```

### Agregações

```sql
SELECT cliente_id, COUNT(*) AS quantidade, SUM(valor) AS receita
FROM vendas
WHERE status = 'PAGO'
GROUP BY cliente_id
HAVING SUM(valor) > 100;
```

`WHERE` filtra linhas antes da agregação; `HAVING` filtra grupos. `COUNT(coluna)` ignora nulos, enquanto `COUNT(*)` conta linhas.

### JOINs

| JOIN | Resultado |
|---|---|
| INNER | Registros com correspondência |
| LEFT | Todas as linhas da esquerda e correspondências da direita |
| RIGHT | Todas as linhas da direita e correspondências da esquerda |
| FULL | Todas as linhas de ambos os lados |
| CROSS | Produto cartesiano |

```sql
SELECT c.nome, SUM(v.valor) AS receita
FROM clientes c
LEFT JOIN vendas v ON c.id = v.cliente_id
GROUP BY c.id, c.nome;
```

A cardinalidade importa: uma junção muitos-para-muitos pode multiplicar linhas e inflar medidas. Valide a unicidade das chaves antes de agregar.

### CTEs e funções de janela

```sql
WITH receita AS (
    SELECT cliente_id, SUM(valor) AS total
    FROM vendas GROUP BY cliente_id
)
SELECT *, DENSE_RANK() OVER (ORDER BY total DESC) AS ranking
FROM receita;
```

CTEs organizam consultas em etapas; não garantem materialização nem ganho de performance. Funções de janela calculam valores sem reduzir a quantidade de linhas como GROUP BY.

<a id="03-programacao"></a>
## 3. Programação de banco de dados

| Objeto | Característica |
|---|---|
| View | Consulta armazenada, normalmente executada no acesso |
| Materialized View | Resultado persistido, sujeito a atualização |
| Stored Procedure | Rotina invocada explicitamente para executar operações |
| Function | Rotina que retorna um valor ou conjunto, conforme o SGBD |
| Trigger | Rotina disparada por evento no banco |

```sql
CREATE VIEW vw_receita AS
SELECT cliente_id, SUM(valor) AS receita FROM vendas GROUP BY cliente_id;

CREATE MATERIALIZED VIEW mv_receita AS SELECT * FROM vw_receita;
REFRESH MATERIALIZED VIEW mv_receita;
```

```sql
CREATE FUNCTION total_cliente(p_id BIGINT) RETURNS NUMERIC
LANGUAGE SQL AS $$
    SELECT COALESCE(SUM(valor), 0) FROM vendas WHERE cliente_id = p_id;
$$;
```

Triggers podem registrar alterações para auditoria, mas adicionam trabalho às transações e podem esconder dependências. Auditoria deve registrar autor, operação, momento e contexto, respeitando privacidade.

### Transações

```sql
BEGIN;
UPDATE vendas SET status = 'CANCELADO' WHERE id = 1;
ROLLBACK; -- desfaz a alteração não confirmada
```

ACID: atomicidade, consistência, isolamento e durabilidade. `COMMIT` confirma alterações; `ROLLBACK` desfaz alterações ainda não confirmadas.

<a id="04-modelagem"></a>
## 4. Modelagem de dados

| Modelo | Pergunta respondida |
|---|---|
| Conceitual | Quais entidades e regras existem no negócio? |
| Lógico | Como os atributos, chaves e relacionamentos se organizam? |
| Físico | Como implementar tipos, tabelas, índices e partições no SGBD? |
| Dimensional | Como representar processos de negócio para análise? |

### Processo de modelagem

1. Identificar objetivos e necessidades de relatórios.
2. Mapear fontes, entidades, atributos e relacionamentos.
3. Definir regras de negócio e validar com responsáveis.
4. Selecionar processos analíticos e granularidade.
5. Construir modelos dimensional, lógico e físico.
6. Estimar volumetria e documentar decisões.

Normalização reduz redundância e anomalias de atualização. Desnormalização pode simplificar consultas analíticas, com custo de armazenamento e manutenção.

<a id="05-dimensional"></a>
## 5. Modelagem dimensional

Uma tabela **fato** registra eventos ou medições de um processo de negócio. Uma **dimensão** descreve o contexto desses eventos (cliente, produto, tempo, loja).

### Granularidade (grain)

Define o que exatamente uma linha da fato representa. Exemplo: uma linha por item de pedido. Deve ser definida antes das dimensões e medidas; não misture vendas diárias agregadas com itens individuais na mesma fato.

```mermaid
erDiagram
    DIM_CLIENTE ||--o{ FATO_VENDA : cliente
    DIM_PRODUTO ||--o{ FATO_VENDA : produto
    DIM_TEMPO ||--o{ FATO_VENDA : data
    FATO_VENDA {
        bigint venda_item_id PK
        bigint cliente_sk FK
        bigint produto_sk FK
        int data_sk FK
        int quantidade
        decimal valor_total
    }
    DIM_CLIENTE {
        bigint cliente_sk PK
        bigint cliente_id
        string nome
    }
    DIM_PRODUTO {
        bigint produto_sk PK
        string nome
        string categoria
    }
    DIM_TEMPO {
        int data_sk PK
        date data
        int mes
        int ano
    }
```

### Star Schema x Snowflake Schema

| Critério | Star Schema | Snowflake Schema |
|---|---|---|
| Dimensões | Geralmente desnormalizadas | Normalizadas em tabelas relacionadas |
| JOINs | Menos | Mais |
| Redundância | Maior | Menor |
| Consumo analítico | Mais simples | Pode exigir maior complexidade |

Hierarquias permitem navegar entre níveis, como ano > trimestre > mês > dia. Dimensões conformadas são compartilhadas entre fatos com significado consistente.

### Medidas

| Tipo | Exemplo | Agregação |
|---|---|---|
| Aditiva | Receita de venda | Soma em todas as dimensões pertinentes |
| Semi-aditiva | Saldo de estoque | Soma entre produtos, não indiscriminadamente no tempo |
| Não aditiva | Margem percentual | Recalcular a razão a partir dos componentes |

Fatos transacionais registram eventos; snapshots periódicos registram estados em intervalos; snapshots acumulativos acompanham etapas de um processo. Uma fato sem medidas pode registrar ocorrência de eventos.

### Chaves

- Natural key: identificador de negócio na origem.
- Surrogate key: identificador técnico gerado no DW, independente da origem.
- Foreign key: referência à dimensão correspondente.

Surrogate keys facilitam integração de múltiplas fontes e histórico SCD2. Não substituem a necessidade de validar a chave de negócio.

```sql
CREATE TABLE dim_cliente (
    cliente_sk BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cliente_id BIGINT NOT NULL,
    nome TEXT NOT NULL,
    cidade TEXT,
    inicio_vigencia TIMESTAMP NOT NULL,
    fim_vigencia TIMESTAMP,
    atual BOOLEAN NOT NULL DEFAULT TRUE
);
CREATE UNIQUE INDEX ux_cliente_atual ON dim_cliente(cliente_id) WHERE atual;
```

<a id="06-scd"></a>
## 6. Slowly Changing Dimensions (SCD)

Estratégias para tratar mudanças nos atributos dimensionais ao longo do tempo.

| Tipo | Estratégia | Histórico |
|---|---|---|
| 1 | Sobrescrever atributo | Não preserva valor anterior |
| 2 | Criar nova versão com surrogate key | Preserva versões |
| 3 | Manter coluna de valor anterior | Histórico limitado |

Exemplo: cliente muda de Mossoró para Natal. No tipo 1, atualiza-se a cidade; no tipo 2, encerra-se a versão antiga e cria-se outra; no tipo 3, guarda-se cidade atual e anterior.

### SCD tipo 1

```sql
UPDATE dim_cliente SET cidade = 'Natal'
WHERE cliente_id = 10 AND atual;
```

### SCD tipo 2

```sql
BEGIN;
UPDATE dim_cliente
SET atual = FALSE, fim_vigencia = TIMESTAMP '2026-06-01 00:00:00'
WHERE cliente_id = 10 AND atual AND cidade IS DISTINCT FROM 'Natal';

INSERT INTO dim_cliente (cliente_id, nome, cidade, inicio_vigencia)
SELECT 10, 'Cliente A', 'Natal', TIMESTAMP '2026-06-01 00:00:00'
WHERE NOT EXISTS (SELECT 1 FROM dim_cliente WHERE cliente_id = 10 AND atual);
COMMIT;
```

Exemplo simplificado para uma mudança em ordem cronológica. Em produção, tratar concorrência, eventos atrasados, deduplicação, alterações múltiplas e reprocessamento. Use intervalos de vigência sem sobreposição, preferencialmente [início, fim).

| cliente_sk | cliente_id | cidade | início | fim | atual |
|---|---|---|---|---|---|
| 101 | 10 | Mossoró | 2025-01-01 | 2026-06-01 | false |
| 205 | 10 | Natal | 2026-06-01 | NULL | true |

A fato deve referenciar a versão válida na data do evento, e não necessariamente a versão atual.

```sql
SELECT s.*, d.cliente_sk
FROM staging_vendas s
JOIN dim_cliente d ON s.cliente_id = d.cliente_id
 AND s.data_venda >= d.inicio_vigencia
 AND (s.data_venda < d.fim_vigencia OR d.fim_vigencia IS NULL);
```

### SCD tipo 3

```sql
ALTER TABLE dim_cliente ADD COLUMN cidade_anterior TEXT;
UPDATE dim_cliente SET cidade_anterior = cidade, cidade = 'Recife'
WHERE cliente_id = 10 AND atual AND cidade IS DISTINCT FROM 'Recife';
```

<a id="07-etl"></a>
## 7. ETL e ELT

ETL transforma antes da carga no destino final. ELT carrega primeiro e transforma na plataforma de destino. Airbyte atua principalmente na extração e replicação; SQL pode executar as transformações.

```mermaid
flowchart TD
    A[Banco transacional] --> B[Airbyte]
    B --> C[Staging]
    C --> D[Limpeza e deduplicação SQL]
    D --> E[Dimensões]
    E --> F[Fatos]
    D --> F
    F --> G[Views e relatórios]
```

| Estratégia | Uso | Limitação |
|---|---|---|
| Full load | Carga inicial ou volume pequeno | Reprocessa todo o conjunto |
| Incremental | Novos registros e alterações | Exige controle de progresso |
| CDC | Captura mudanças, inclusive exclusões quando suportadas | Complexidade operacional |

### Carga incremental

```sql
SELECT * FROM origem_vendas
WHERE updated_at > :ultimo_watermark
  AND updated_at <= :limite_lote;
```

Parâmetros ilustrativos. Empates de timestamp podem exigir cursor composto ou janela de sobreposição com deduplicação. Avance o watermark apenas após sucesso da persistência. Trate exclusões separadamente se não houver CDC.

### Deduplicação e upsert

```sql
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY id ORDER BY updated_at DESC, ingestion_id DESC
    ) AS rn FROM staging_vendas
)
SELECT * FROM ranked WHERE rn = 1;
```

```sql
INSERT INTO vendas (id, cliente_id, valor, data_venda)
VALUES (1, 10, 200, '2026-01-01')
ON CONFLICT (id) DO UPDATE SET valor = EXCLUDED.valor;
```

Idempotência: repetir o mesmo lote não deve produzir duplicatas ou resultados diferentes indevidamente. Carregue dimensões antes de fatos, valide integridade e registre contagens e identificadores de lote.

<a id="08-local"></a>
## 8. Implementação local

Docker facilita ambientes reproduzíveis de desenvolvimento. Exemplo didático com PostgreSQL (defina POSTGRES_PASSWORD no ambiente antes de iniciar):

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: dw
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?defina a senha}
    ports:
      - '127.0.0.1:5432:5432'
    volumes:
      - dw_data:/var/lib/postgresql/data
volumes:
  dw_data:
```

```bash
docker compose up -d
docker compose ps
docker compose exec postgres psql -U postgres -d dw
```

### Organização sugerida

```text
data-warehouse/
├── docker-compose.yml
├── sql/
│   ├── 01_schemas.sql
│   ├── 02_dimensions.sql
│   ├── 03_facts.sql
│   ├── 04_load.sql
│   └── 05_views.sql
├── pipelines/
├── tests/
└── docs/
```

Planeje CPU, RAM, disco, crescimento, licenças, energia, suporte e backups. Documente dependências, regras de negócio, procedimentos de recuperação e handover.

<a id="09-bigquery"></a>
## 9. BigQuery e Terraform

BigQuery é um DW gerenciado do Google Cloud com separação de armazenamento e processamento. Datasets agrupam tabelas e views; consultas usam GoogleSQL. Custos dependem do modelo de cobrança, armazenamento e processamento.

```hcl
resource "google_bigquery_dataset" "dw" {
  dataset_id = "dw_analytics"
  location   = "US"
}
```

Trecho de configuração: requer provider Google, projeto, autenticação e permissões adequadas.

```sql
-- GoogleSQL
CREATE TABLE `meu_projeto.dw_analytics.vendas` (
  id INT64, data_venda DATE, cliente_id INT64, valor NUMERIC
)
PARTITION BY data_venda
CLUSTER BY cliente_id;
```

Particionamento reduz leitura quando filtros permitem pruning; clustering organiza blocos para melhorar consultas seletivas. Evite SELECT * em tabelas grandes e estime bytes processados antes de executar.

### Workflow IaC

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

Revise o plano e custos antes de aplicar. `terraform destroy` remove recursos gerenciados e pode excluir dados; execute apenas em ambiente autorizado, após avaliar retenção e backup.

<a id="10-redshift"></a>
## 10. Amazon Redshift e Terraform

Amazon Redshift é um DW analítico gerenciado pela AWS, com armazenamento colunar e processamento paralelo massivo (MPP). Pode operar com clusters provisionados ou modalidade serverless.

```mermaid
flowchart LR
    A[Fontes] --> B[Amazon S3]
    B -->|COPY| C[Amazon Redshift]
    C --> D[Data Marts e BI]
    E[Terraform] -.-> C
    E -.-> F[VPC e IAM]
    G[CloudWatch] -.-> C
```

### Infraestrutura

| Componente | Função |
|---|---|
| VPC | Rede virtual isolada |
| Subnets | Segmentação de rede |
| Route table | Define rotas de tráfego |
| Security group | Controla tráfego permitido |
| Subnet group | Define subnets elegíveis para o cluster |
| IAM role | Autoriza acesso a serviços como S3 |
| CloudWatch | Métricas, logs e alertas conforme configuração |

Um subnet group com múltiplas zonas não garante por si só um cluster Multi-AZ. Prefira acesso privado e menor privilégio; não exponha a porta do DW indiscriminadamente à internet.

```sql
-- Redshift: substituir placeholders e associar IAM role ao cluster
COPY staging_vendas
FROM 's3://meu-bucket/vendas/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftReadRole'
FORMAT AS PARQUET;
```

### Performance no Redshift

- Distribution style: controla distribuição de linhas entre nós/slices (AUTO, KEY, EVEN, ALL).
- Sort keys: favorecem eliminação de blocos em filtros adequados.
- WLM: gerenciamento de recursos e filas de consultas.
- ANALYZE: atualiza estatísticas; VACUUM: reorganiza dados e recupera espaço conforme operação e necessidade.

Redshift não usa índices tradicionais como PostgreSQL. Chaves primárias e estrangeiras são informativas, não impostas pelo motor; valide-as no pipeline.

### BigQuery x Redshift

| Aspecto | BigQuery | Redshift |
|---|---|---|
| Cloud | Google Cloud | AWS |
| Operação | Gerenciado, serverless | Provisionado ou serverless |
| Otimização | Partições e clustering | Distribuição, sort keys e WLM |
| Carga | Jobs de carga e integrações | COPY e integrações |

<a id="11-governanca"></a>
## 11. Governança e qualidade de dados

Governança estabelece responsabilidades, políticas e padrões para uso seguro, confiável e rastreável dos dados. Qualidade mede adequação ao uso.

| Dimensão de qualidade | Pergunta |
|---|---|
| Completude | Campos necessários estão preenchidos? |
| Unicidade | Existem duplicatas indevidas? |
| Validade | Valores respeitam formatos e domínios? |
| Consistência | Fontes e regras são compatíveis? |
| Acurácia | Dados refletem a realidade? |
| Atualidade | Dados estão disponíveis no prazo esperado? |
| Integridade referencial | Fatos referenciam dimensões válidas? |

Governança inclui catálogo, metadados, linhagem, controle de acesso, classificação de dados sensíveis, retenção, auditoria e responsáveis pelos dados. A LGPD exige avaliar finalidade, necessidade e proteção dos dados pessoais.

```sql
-- Duplicidade de chave de negócio na dimensão atual
SELECT cliente_id, COUNT(*) FROM dim_cliente
WHERE atual GROUP BY cliente_id HAVING COUNT(*) > 1;

-- Fatos órfãos
SELECT f.* FROM fato_venda f
LEFT JOIN dim_cliente d ON f.cliente_sk = d.cliente_sk
WHERE d.cliente_sk IS NULL;
```

<a id="12-gx"></a>
## 12. Great Expectations (GX)

Framework para definir expectativas verificáveis sobre dados, executar validações e documentar resultados. GX Core é a biblioteca; GX Cloud oferece recursos gerenciados de colaboração e monitoramento.

| Componente | Finalidade |
|---|---|
| Data Context | Gerencia configuração e recursos |
| Data Source / Asset | Define origem e conjunto de dados |
| Batch | Dados avaliados em uma execução |
| Expectation | Regra individual |
| Expectation Suite | Conjunto de regras |
| Validation Definition | Associa dados e suite |
| Checkpoint | Organiza validações e ações |
| Data Docs | Documentação de resultados quando configurada |

Exemplo de expectativas na API GX Core 1.x (trecho, requer suite e contexto configurados):

```python
import great_expectations as gx

suite = gx.ExpectationSuite(name="dim_cliente_suite")
suite.add_expectation(gx.expectations.ExpectColumnValuesToNotBeNull(column="cliente_sk"))
suite.add_expectation(gx.expectations.ExpectColumnValuesToBeUnique(column="cliente_sk"))
suite.add_expectation(gx.expectations.ExpectColumnValuesToBeInSet(
    column="atual", value_set=[True, False]
))
```

```mermaid
flowchart TD
    A[Dados carregados] --> B[Validação GX]
    B --> C{Regras críticas passaram?}
    C -->|Sim| D[Publicar dados]
    C -->|Não| E[Quarentena e alerta]
    E --> F[Corrigir e reprocessar]
    F --> B
```

Defina severidade por regra, registre resultados por lote e evite publicar dados inválidos. Testes de unicidade devem respeitar a granularidade; em SCD2, a chave natural pode repetir legitimamente.

<a id="13-otimizacao"></a>
## 13. Otimização e manutenção

```sql
CREATE INDEX idx_vendas_cliente_data ON vendas(cliente_id, data_venda);
EXPLAIN (ANALYZE, BUFFERS)
SELECT SUM(valor) FROM vendas WHERE cliente_id = 10;
```

Exemplo PostgreSQL: EXPLAIN ANALYZE executa a consulta. Índices podem reduzir leituras, mas aumentam custo de escrita e armazenamento. A escolha depende de seletividade, filtros, joins e plano de execução.

| Técnica | Objetivo |
|---|---|
| Particionamento | Eliminar partições irrelevantes |
| Índices | Acelerar acessos seletivos em motores compatíveis |
| Materialized views | Reutilizar resultados pré-calculados |
| Estatísticas | Melhorar estimativas do otimizador |
| Carga em lote | Reduzir overhead de operações individuais |

### Backup e recuperação

RPO define perda de dados tolerável em tempo; RTO define tempo tolerável de recuperação. Snapshots e backups devem ser testados por restauração, com retenção e proteção adequadas. Monitorar duração de consultas, falhas de carga, frescor, capacidade e custo.

<a id="14-migracao"></a>
## 14. Migração e Reverse ETL

Migração local para nuvem exige inventário, avaliação de dependências, conversão de esquema, transferência, validação, cutover e plano de rollback.

| Ferramenta | Uso |
|---|---|
| AWS SCT | Avaliação e conversão de esquemas compatíveis |
| AWS DMS | Migração e replicação de dados conforme endpoints suportados |
| S3 + COPY | Transferência por arquivos e carga no Redshift |
| Terraform | Provisionamento reproduzível |

Estratégias possíveis incluem migração integral, por etapas, execução paralela, replicação contínua e modernização do modelo. A ementa menciona dez estratégias, mas não enumera quais; esta lista é ilustrativa.

### Validação pós-migração

Compare contagens por período, somas de medidas, chaves distintas, nulos, amostras e regras de negócio. Valide relatórios, permissões, performance e custos. Desative o ambiente antigo somente após aceite e período de contingência.

### Reverse ETL

Leva dados tratados do DW para sistemas operacionais, como CRM ou plataformas de marketing. Exemplo: enviar segmentos de clientes do DW para um CRM, com controle de consentimento, mapeamento de chaves, idempotência e monitoramento.

```mermaid
flowchart LR
    A[CRM e ERP] --> B[Data Warehouse]
    B --> C[Segmentos analíticos]
    C -->|Reverse ETL| D[CRM e aplicações]
```

<a id="15-projetos"></a>
## 15. Laboratórios, projetos e consultoria

A tabela sintetiza os objetivos identificáveis na ementa, sem reproduzir os scripts originais.

| Atividade | Objetivo e revisão |
|---|---|
| Lab 1 | Provisionar BigQuery com Terraform, configurar fonte, consultar e gerar relatórios SQL, encerrar infraestrutura |
| Lab 2 | Construir modelo dimensional com apoio do ChatGPT, validando requisitos e evitando exposição de dados sensíveis |
| Projeto 1 | Modelar e implementar DW local: requisitos, modelos, surrogate keys, ETL, views, índices, SCD 1/2/3, backup e custos |
| Lab 3 | Replicar dados com Airbyte para staging, transformar em SQL, carregar dimensões e fatos e gerar relatórios |
| Projeto 2 | Provisionar Redshift com Terraform, configurar rede e IAM, modelar DW, carregar via S3/ETL, conectar BI e monitorar |
| Lab 4 | Validar dimensões e fato do DW com Great Expectations, automatizar expectativas e analisar relatórios |
| Lab 5 | Planejar migração local para nuvem, avaliar SCT, DMS e S3/COPY, testar, revisar custos e recuperação |
| Estudo de caso | Reverse ETL aplicado a e-commerce |

### Consultoria com agentes de IA

O módulo especial cobre discovery, definição de problema, proposta, precificação por projeto, contratos, engenharia de dados, ML, implantação, suporte e encerramento. O projeto demonstrativo envolve aplicação de analytics em tempo real, agentes, DeepSeek via Groq e deploy AWS.

Fluxo recomendado: requisitos → avaliação dos dados → arquitetura → estimativa e proposta → implementação → testes → aceite → handover e suporte. IA pode auxiliar na geração de código e documentação, mas resultados precisam de revisão humana, testes e controle de acesso. Não envie dados confidenciais a serviços externos sem autorização.

<a id="16-revisao"></a>
## 16. Checklist de revisão e referências

- [ ] Diferenciar OLTP, OLAP, DW, Data Mart e staging.
- [ ] Aplicar DDL, DML, JOINs, agregações, CTEs e transações.
- [ ] Diferenciar views, materialized views, funções, procedures e triggers.
- [ ] Construir modelos conceitual, lógico, físico e dimensional.
- [ ] Definir grain, fatos, dimensões, hierarquias e medidas.
- [ ] Comparar Star Schema e Snowflake Schema.
- [ ] Implementar surrogate keys e SCD tipos 1, 2 e 3.
- [ ] Planejar cargas full, incrementais e CDC.
- [ ] Orquestrar carga de dimensões antes de fatos.
- [ ] Provisionar BigQuery e Redshift com IaC.
- [ ] Entender IAM, VPC, subnets e segurança de acesso.
- [ ] Aplicar validações de qualidade e Great Expectations.
- [ ] Interpretar planos de execução e otimizar consultas.
- [ ] Planejar backup, RPO, RTO e migração para nuvem.
- [ ] Explicar Reverse ETL e governança de dados.

### Referências técnicas

- [PostgreSQL](https://www.postgresql.org/docs/)
- [Kimball Group — técnicas dimensionais](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/)
- [Docker](https://docs.docker.com/)
- [Airbyte](https://docs.airbyte.com/)
- [Terraform](https://developer.hashicorp.com/terraform/docs)
- [Google BigQuery](https://cloud.google.com/bigquery/docs)
- [Amazon Redshift](https://docs.aws.amazon.com/redshift/)
- [AWS DMS](https://docs.aws.amazon.com/dms/)
- [Great Expectations](https://docs.greatexpectations.io/)

> Os exemplos não foram executados e os links não foram verificados nesta elaboração. Adapte versões, credenciais, nomes de recursos e dialetos SQL ao ambiente utilizado. Não execute provisionamento em nuvem sem avaliar custos e permissões.

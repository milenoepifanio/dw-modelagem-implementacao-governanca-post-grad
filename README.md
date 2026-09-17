# Repositório de Data Warehouse e Bancos de Dados

Coleção de laboratórios e projetos práticos da pós-graduação, com foco em modelagem de dados, Data Warehouse, processos ETL, qualidade de dados, Docker e infraestrutura como código (IaC) para ambientes em nuvem.

## Visão geral

- **Objetivo:** praticar desde a modelagem conceitual até a implementação e consulta de Data Warehouses.
- **Principais tecnologias:** SQL, PostgreSQL, Amazon Redshift, Terraform, Docker, AWS CLI, Python e Great Expectations.
- **Conteúdos:** modelos conceitual, lógico, dimensional e físico; cargas de dimensões e fatos; relatórios; índices; SCD (Slowly Changing Dimensions); validação de qualidade de dados; e provisionamento de infraestrutura.

## Estrutura do repositório

### [Lab 1](Lab%201/)
Introdução à modelagem e ao ambiente de desenvolvimento. Contém dados de exemplo, relatórios, um `Dockerfile` e uma configuração Terraform em [Lab 1/Lab1/main.tf](Lab%201/Lab1/main.tf).

As instruções de criação da imagem e do container estão em [Lab 1/LEIAME.txt](Lab%201/LEIAME.txt).

### [Lab 2](Lab%202/)
Exercício de definição de um modelo dimensional para uma loja virtual. A pasta contém os modelos conceitual, lógico, dimensional e físico, além do cenário de negócio em [Lab 2/Lab2.txt](Lab%202/Lab2.txt).

### [Lab 3](Lab%203/)
Implementação de um Data Warehouse de vendas em SQL. Inclui:

- modelo físico do DW;
- cargas das dimensões tempo, cliente, produto e canal;
- cargas da tabela fato de vendas;
- relatórios para análise dos dados.

A execução sugerida segue a ordem numérica dos arquivos, começando por [Lab 3/04-modelo_fisico_dw_v2.sql](Lab%203/04-modelo_fisico_dw_v2.sql) e terminando nos relatórios [Lab 3/11-relatorio_dw_parte1.sql](Lab%203/11-relatorio_dw_parte1.sql) e [Lab 3/12-relatorio_dw_parte2.sql](Lab%203/12-relatorio_dw_parte2.sql).

### [Lab 4](Lab%204/)
Aprofundamento em ETL e qualidade de dados. Contém:

- scripts SQL de modelo físico e processo ETL em [Lab 4/Lab4](Lab%204/Lab4/);
- script Python do laboratório;
- dataset de validação;
- relatórios HTML gerados pelo Great Expectations em [Lab 4/DataQuality](Lab%204/DataQuality/).

As dependências de qualidade de dados estão registradas em [Lab 4/DataQuality/requirements.txt](Lab%204/DataQuality/requirements.txt).

### [Projeto 1](Projeto%201/)
Projeto completo de Data Warehouse, com criação de container, modelo físico, processo ETL, relatórios, índices e exemplos de dimensões que mudam ao longo do tempo:

- SCD Tipo 1: [Projeto 1/Projeto1/06-SCD-Tipo1.sql](Projeto%201/Projeto1/06-SCD-Tipo1.sql)
- SCD Tipo 2: [Projeto 1/Projeto1/07-SCD-Tipo2.sql](Projeto%201/Projeto1/07-SCD-Tipo2.sql)
- SCD Tipo 3: [Projeto 1/Projeto1/08-SCD-Tipo3.sql](Projeto%201/Projeto1/08-SCD-Tipo3.sql)

### [Projeto 2](Projeto%202/)
Implementação de um Data Warehouse na nuvem usando Amazon Redshift e Terraform. Os dados CSV ficam em [Projeto 2/dados](Projeto%202/dados/), enquanto a infraestrutura e o modelo físico estão em [Projeto 2/IaC](Projeto%202/IaC/).

A etapa 1 provisiona recursos do Redshift e uma role IAM. A etapa 2 contém o SQL do modelo físico e da carga a partir do Amazon S3. Consulte as instruções detalhadas em [Projeto 2/LEIAME.txt](Projeto%202/LEIAME.txt).

## Pré-requisitos

Instale, conforme o laboratório ou projeto:

- Docker;
- Terraform;
- cliente SQL compatível com o banco usado, como `psql`;
- AWS CLI, para o Projeto 2;
- Python 3 e `pip`, para os scripts de qualidade de dados;
- credenciais e permissões adequadas na AWS, quando aplicável.

Confira sempre os arquivos `LEIAME.txt`, `requirements.txt` e os comentários dos scripts antes da execução.

## Como usar

### Executar um fluxo Terraform

Entre na pasta que contém os arquivos `.tf` e execute:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Quando a tarefa usar um arquivo de variáveis, informe-o explicitamente:

```bash
terraform plan -var-file=terraform.tfvars
terraform apply -var-file=terraform.tfvars
```

### Executar scripts SQL

Conecte-se ao banco correspondente e execute os arquivos na ordem indicada pelo laboratório. Para o Lab 3, a sequência começa pela criação do modelo físico, passa pelas dimensões e pela fato, e termina nos relatórios.

Exemplo com PostgreSQL:

```bash
psql -h <host> -U <usuario> -d <banco> -f caminho/arquivo.sql
```

### Usar Docker

Quando houver um `Dockerfile`, execute os comandos a partir da pasta indicada nas instruções do laboratório:

```bash
docker build -t nome-da-imagem .
docker run -dit --name nome-do-container nome-da-imagem /bin/bash
```

No Windows, caminhos com espaços devem ser colocados entre aspas. Volumes também podem exigir o caminho absoluto da pasta local.

### Qualidade de dados

Para o fluxo do Lab 4, instale as dependências na pasta [Lab 4/DataQuality](Lab%204/DataQuality/):

```bash
python -m pip install -r requirements.txt
python dataquality.py
```

O comando pode variar conforme o ambiente e as configurações do script. Os relatórios HTML gerados ajudam a verificar as validações realizadas sobre as tabelas e o dataset.

## Projeto 2: atenção aos recursos AWS

O Projeto 2 pode criar recursos cobrados na AWS, como cluster Amazon Redshift, bucket S3 e role IAM. Antes de executar:

1. crie ou escolha o bucket S3 e faça o upload dos CSVs;
2. configure a AWS CLI com uma conta e região adequadas;
3. revise nomes de bucket, `ACCOUNT ID`, região, endpoint e credenciais nos arquivos;
4. execute `terraform plan` e revise as mudanças antes do `apply`;
5. ao terminar, execute `terraform destroy` e remova recursos que não forem mais necessários.

Nunca versione credenciais, senhas, arquivos `.tfvars` com segredos ou chaves privadas.

## Boas práticas

- Leia as instruções específicas de cada pasta antes de executar comandos.
- Execute `terraform plan` antes de aplicar alterações na infraestrutura.
- Use nomes e regiões distintos quando trabalhar com mais de um exercício na mesma conta.
- Faça backup dos dados e valide as cargas antes de executar atualizações destrutivas.
- Mantenha as dependências Python isoladas em um ambiente virtual.
- Destrua recursos de nuvem ao concluir os testes para evitar custos inesperados.

## Contribuição

Sugestões de melhoria, correções de instruções e exemplos adicionais podem ser registrados por issue ou enviados por pull request. Prefira alterações pequenas, documentadas e reproduzíveis.

## 🛢️ Mercado Brasileiro de Combustíveis Líquidos

### 📊 Fonte dos Dados

- Os dados utilizados neste projeto foram extraídos do Painel Dinâmico do Mercado Brasileiro de Combustíveis Líquidos, disponibilizado pela Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP).

- O painel fornece informações periódicas (dias 1º e 20 de cada mês) sobre a comercialização, distribuição e localização geográfica de agentes do setor de combustíveis líquidos no Brasil. A base de dados é pública e gratuita.

    - Para acessar os dados, [click aqui](https://www.gov.br/anp/pt-br/centrais-de-conteudo/paineis-dinamicos-da-anp/paineis-dinamicos-do-abastecimento/painel-dinamico-do-mercado-brasileiro-de-combustiveis-liquidos)

## 🎯 Objetivo

- O principal objetivo deste projeto foi praticar o uso de PySpark para extrair, padronizar, limpar e transformar grandes volumes de dados, seguindo a arquitetura em camadas (datalake).

        Observação: A visualização e geração de dashboards ainda não foram implementadas; o foco atual foi preparar a base de dados para análises futuras.

### 🗂️ Estrutura do Projeto
### 📁 Datalake (Armazenamento em camadas)

- landing/ — Dados brutos originais (.csv) baixados da fonte oficial.

- bronze/ — Dados convertidos para Parquet com padronização inicial.

- silver/ — Dados limpos, tratados e normalizados.

- gold/ — Dados agregados e prontos para análises futuras.

### ⚙️ Workflow (Pipeline de Processamento)

- Organização modular dos scripts em PySpark, seguindo etapas do processo:

    - Extração de arquivos

    - Padronização de colunas e conversão para Parquet

    - Limpeza e normalização dos dados

    - Criação de indicadores e métricas (camada Gold)

    - Geração de análises exploratórias e visualizações

### 🧪 Passo a Passo Técnico

1. 🧾 Extração e Armazenamento Inicial (Landing)

Bibliotecas: requests, zipfile, os, urllib3
Objetivo: Baixar e extrair os dados originais da ANP para a pasta landing/.

2. 📦 Padronização e Conversão (Bronze)

Bibliotecas: pyspark.sql.SparkSession, unicodedata, os
Objetivo: Padronizar nomes de colunas e converter CSV para Parquet, otimizando o processamento de grandes volumes de dados.

3. 🧹 Limpeza e Normalização (Silver)

Bibliotecas: pyspark.sql.functions (como to_date, when, col)
Objetivo: Remover linhas inválidas ou duplicadas e ajustar tipos de dados, garantindo consistência e integridade da base.

4. 📈 Geração de Indicadores e Agregações (Gold)

Bibliotecas: pyspark.sql.functions (regexp_replace, sum, lag, round, col)
Cálculo de tendências anuais de consumo.
Rankings de produtos por ano.
Identificação de polos de distribuição e fluxos regionais.

5. 📊 Visualizações e Análises Exploratórias

Bibliotecas: pandas, matplotlib, seaborn
Gráficos de tendência anual de consumo (linha).
Gráficos de variação percentual ano a ano (barras).
Gráficos de ranking de produtos por ano (barras agrupadas).
Mapas de calor exploratórios para fluxos entre estados.
Essas análises permitiram visualizar de forma clara os padrões de consumo de combustíveis líquidos no Brasil, facilitando a interpretação dos indicadores construídos na camada Gold.

🚀 Próximos Passos

Integrar as visualizações em dashboards interativos (ex.: Power BI ou Metabase).
Adicionar consultas SQL sobre os dados processados (Delta Lake + Trino).
Criar DAGs de orquestração com Apache Airflow para automatizar o pipeline.
# airbyte_log_etl  
Script em Python que extrai, atualiza e consolida logs de execução do Airbyte via API, criando uma base incremental pronta para análise e monitoramento.

---

## Visão Geral

Este projeto implementa um **ETL automatizado (Extract, Transform, Load)** que coleta e organiza os logs de execução (`jobs`) de uma conexão do **Airbyte** diretamente via API, transformando-os em uma base de dados incremental (CSV).  

Ele foi criado para facilitar o **acompanhamento das execuções** de pipelines no Airbyte, permitindo monitorar status, volume de dados transferidos, tempo de execução e outras métricas de performance.

---

## Funcionalidades Principais

- Conexão automática à API do Airbyte (`/jobs/list` e `/jobs/get`)  
- Extração incremental — evita duplicidades de `job_id`  
- Atualização automática de execuções “running”  
- Conversão e padronização de datas para o fuso de Brasília (UTC−3)  
- Geração de métricas derivadas (`megabytes_emitted`, `execution_time_minutes`)  
- Exportação incremental para CSV pronto para bancos ou BI  
- Logs de execução e relatório final no console  

---

## Estrutura do Projeto

| Seção | Descrição |
|-------|------------|
| **1. Configuração** | Define parâmetros como `TARGET_ID`, URLs e tokens |
| **2. Inicialização** | Lê o CSV existente e prepara o ambiente |
| **3. Coleta** | Faz paginação de chamadas à API `/jobs/list` |
| **4. Processamento** | Cria o `df_new` com novos jobs válidos |
| **5. Reconsultas** | Atualiza jobs com métricas zeradas e status antigos |
| **6. Consolidação** | Deduplica, formata e calcula métricas derivadas |
| **7. Exportação** | Salva CSV incremental e imprime resumo no console |

---

## Fluxo Simplificado do ETL

A[Início] --> B[Leitura do CSV existente]
B --> C[Consulta à API /jobs/list]
C --> D[Filtragem e criação do df_new]
D --> E[Reconsulta de jobs zerados ou antigos]
E --> F[Concatenação incremental com CSV]
F --> G[Cálculo de métricas e deduplicação]
G --> H[Exportação e relatório final]

--- 

## Observações

- O script é idempotente: não duplica execuções já registradas.
- Datas são salvas em formato ISO com offset −03:00 (America/Sao_Paulo).
- A base gerada pode ser usada diretamente em Power BI, BigQuery, PostgreSQL ou qualquer outra camada de análise.
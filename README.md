*Desafio de Dados — Pipeline Medallion no Databricks*

Pipeline de engenharia de dados construído no Databricks (Community/Free Edition), aplicando a arquitetura Medallion (Bronze → Silver → Gold) sobre o dataset público da Olist (e-commerce brasileiro), com foco em métricas de eficiência logística (prazo de entrega).

📌 Sobre o projeto
O notebook `NotebookDataBricks_Desafio_de_Dados_FilipeTerra.ipynb` implementa um fluxo completo de ETL utilizando PySpark e Spark SQL, transformando dados brutos de pedidos em indicadores de negócio prontos para análise, com persistência em tabelas Delta Lake.

🏗️ Arquitetura
```
CSV (raw) ──▶ BRONZE ──▶ SILVER ──▶ GOLD ──▶ Exportação CSV
            (ingestão)  (limpeza)  (KPIs)    (análise externa)
```

🥉 Camada Bronze
Ingestão do arquivo `olist_orders_dataset.csv` a partir de um Volume do Databricks.
Schema definido explicitamente (`StructType`) para as colunas de pedidos (`order_id`, `customer_id`, `order_status`, datas de compra/aprovação/entrega/estimativa).
Gravação como tabela Delta: `bronze_olist_orders`.

🥈 Camada Silver
Remoção de duplicados por `order_id`.
Conversão das colunas de data (string → `timestamp`).
Remoção de registros sem data de compra válida.
Gravação como tabela Delta: `silver_olist_orders`.

🥇 Camada Gold
Filtro de pedidos com status `delivered`.
Cálculo do desvio de prazo (`dias_desvio`): dias de atraso reais, zerando entregas no prazo ou antecipadas.
Agregação temporal por `ano_mes` (ano-mês da compra).
Window Functions:
Média móvel do desvio de prazo por período (`media_movel_desvio_3m`).
Ranking dos piores atrasos do mês (`rank_piores_atrasos_mes`).
Carga idempotente via `MERGE INTO` (upsert) na tabela `gold_eficiencia_logistica`.
Otimização da tabela com `OPTIMIZE ... ZORDER BY (ano_mes)`.
Query analítica final com métricas de volume de pedidos, status de prazo (Atrasado/No Prazo), média móvel de atraso e receita estimada bruta (totais e por período, usando window functions `OVER()`).

📤 Exportação
As três camadas (Bronze, Silver, Gold) são exportadas em CSV para um Volume, viabilizando análise externa (ex.: BI, Excel, dashboards) — etapa pensada para o ambiente Databricks Community/Free Edition.

🛠️ Tecnologias
Databricks (Community/Free Edition)
PySpark (DataFrame API, Window Functions)
Spark SQL
Delta Lake (tabelas Delta, `MERGE INTO`, `OPTIMIZE`, `ZORDER`)
Pandas (exportação para CSV)

📂 Estrutura de dados (Unity Catalog / Volumes)
```
desafio_dados_catalog.default
├── bronze_olist_orders
├── silver_olist_orders
└── gold_eficiencia_logistica

/Volumes/desafio_dados_catalog/default/desafio_dados/
├── olist_orders_dataset.csv
└── exports/
    ├── bronze_olist_orders.csv
    ├── silver_olist_orders.csv
    └── gold_eficiencia_logistica.csv
```

▶️ Como executar
Faça upload do dataset `olist_orders_dataset.csv` para um Volume no Unity Catalog do Databricks (caminho usado: `/Volumes/desafio_dados_catalog/default/desafio_dados/`).
Crie o catálogo/schema correspondente (`desafio_dados_catalog.default`) caso não exista.
Importe o notebook `NotebookDataBricks_Desafio_de_Dados_FilipeTerra.ipynb` em um workspace Databricks.
Execute as células em ordem (Bronze → Silver → Gold → SQL de carga/otimização → SQL de análise → Exportação).

> ⚠️ Os caminhos de catálogo e Volume estão fixos no notebook (`desafio_dados_catalog.default`). Ajuste-os conforme o seu ambiente, se necessário.
📊 Principais indicadores gerados
Volume de pedidos por mês e status de prazo.
Média móvel de dias de desvio (atraso) por período.
Receita estimada bruta (proxy de R$100 por pedido) e seus totais acumulados.
Ranking dos pedidos com piores atrasos por mês.
👤 Autor
Filipe Terra

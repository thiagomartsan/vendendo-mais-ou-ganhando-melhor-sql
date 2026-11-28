# Selling More or Selling More Profitably?

[Português (Brasil)](README.pt-BR.md)

## Commercial analytics with SQL and Power BI

This project uses a fictional commercial dataset to investigate whether higher sales translate into stronger profitability. It connects customer, product, order, sales channel and transaction data to identify combinations of products and channels that create economic value.

## Business question

Should a company prioritize the channels and products that generate the most revenue, or those that contribute most to gross profit?

Revenue alone can obscure low-margin channels, products with limited contribution to profit, and opportunities to scale higher-margin products. The project separates sales volume from economic contribution.

## Dataset

The fictional database simulates a business with multiple channels and a product portfolio.

| Table | Description |
|---|---|
| clientes | Customers |
| produtos | Products, categories, prices and costs |
| canais_venda | Sales channels |
| pedidos | Customer orders |
| itens_pedido | Order line items |

## Project structure

```text
data/empresa.db
outputs/insights_executivos.md
sql/
  01_create_tables.sql
  02_insert_data.sql
  03_receita_total.sql
  04_receita_por_canal.sql
  05_margem_por_canal.sql
  06_margem_por_produto.sql
  07_produto_por_canal.sql
  08_participacao_produto_canal.sql
  09_matriz_decisao_portfolio.sql
run_sql.py
setup_database.py
README.md
README.pt-BR.md
```

## Power BI dashboard

The project also includes a Power BI dashboard covering total revenue, gross profit, overall margin, revenue and gross profit by channel, channel margins, a product-by-channel matrix and gross profit by strategic classification.

The analysis illustrates why channels with the highest revenue may not generate the highest gross profit.

## Scope

This is a demonstration using fictional data, not a report of measured results at a real company. Its purpose is to show how SQL, business intelligence and commercial analysis can support portfolio and channel decisions.

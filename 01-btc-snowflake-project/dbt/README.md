# dbt project

Staging → intermediate → marts for the BTC pipeline. `profiles.yml` is git-ignored; configure your own target.

```text
models/
├── staging/        # sources, freshness, stg_btc_transactions
├── intermediate/   # flattened outputs, reusable logic
└── marts/          # fct_btc_transaction (incremental), dim_date, aggregates
```

# Bitcoin Transactions on Snowflake + dbt

> 🚧 **In progress.** Skeleton committed; build and results are added as each stage lands.

Batch pipeline that takes raw Bitcoin transaction files from cloud storage, loads them into Snowflake, and models them with dbt into analytics-ready tables for fees, volume and activity.

| | |
|---|---|
| **Source** | Date-partitioned Bitcoin transaction files (`transactions/date=YYYY-MM-DD`) exposed through a Snowflake external stage |
| **Warehouse** | Snowflake: database `BTC`, schema `BTC_SCHEMA` for the stage and RAW, separate schemas for staging and marts |
| **Transformation** | dbt: staging views, incremental fact, tests, source freshness |
| **Orchestration** | Snowflake Tasks for ingestion, dbt job for transformation |

---

## Architecture

```mermaid
flowchart LR
    S3["Cloud storage<br/>transactions/date=…"] -->|"external stage<br/>storage integration"| ST["@BTC_STAGE"]
    ST -->|"COPY INTO<br/>(Task, daily)"| RAW["RAW<br/>VARIANT + load metadata"]
    RAW -->|"dbt staging<br/>flatten, cast"| STG["STAGING<br/>stg_btc_transactions"]
    STG -->|"incremental merge"| F["MARTS<br/>fct_btc_transaction"]
    F --> A["Daily / hourly<br/>fee + volume aggregates"]
    D["dim_date"] --> A
```

---

## Build stages

| Stage | Scope | Status |
|---|---|---|
| 1. Foundation | Account, roles, warehouse, database, schemas | ⬜ |
| 2. Ingestion | External stage, storage integration, file format, `COPY INTO` into VARIANT | ⬜ |
| 3. Automation | Snowflake Task (and task DAG) for scheduled loads | ⬜ |
| 4. Staging | dbt sources, freshness, `stg_btc_transactions` (flatten outputs with `LATERAL FLATTEN`) | ⬜ |
| 5. Marts | Incremental `fct_btc_transaction`, `dim_date`, aggregates | ⬜ |
| 6. Quality | dbt tests, row-count reconciliation, expected results | ⬜ |
| 7. Production | dbt job scheduling, CI, cost and performance log | ⬜ |

## Key design questions (answered in `docs/`)

- Raw `VARIANT` versus typed columns at load time, and why.
- Incremental strategy: merge on transaction hash versus partition overwrite by date.
- Late and reorganised blocks: how the model stays correct.
- Warehouse sizing and cost for the initial backfill versus daily increments.

---

## Layout

```text
01-btc-snowflake-project/
├── README.md
├── schema/     # numbered .sql scripts: database, warehouse, stage, tables, tasks, grants
├── dbt/        # dbt project (models/staging, intermediate, marts · seeds · macros · tests · snapshots)
├── scripts/    # helper scripts
└── docs/       # design, ADRs, diagrams, performance and cost log
```

## Running it

1. Run `schema/` scripts in numeric order in a Snowflake worksheet.
2. Configure your dbt profile (`profiles.yml` is git-ignored) and run `dbt build` inside `dbt/`.

Exact commands are added as each stage is completed.

## Data

Public Bitcoin transaction data read from an external stage. Source and licence notes are added once the stage is configured.

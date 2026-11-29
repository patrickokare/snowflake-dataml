# Snowflake Data Engineering Portfolio

**Production-style data platforms on Snowflake and dbt: external-stage ingestion, semi-structured data, incremental models, orchestration and data quality you can verify.**

Each project is built end to end in Snowflake, versioned here, and documented with the design decisions and trade-offs behind it.

> **Author:** Patrick Okare, Data Engineer (10+ years: enterprise SaaS, financial services, healthcare)
> **Contact:** [LinkedIn](https://www.linkedin.com/in/patrickokare) · patrickbabawale@gmail.com

---

## Reviewer's 2-minute tour

| If you want to see… | Go to |
|---|---|
| Ingestion from cloud storage (external stage, `COPY INTO`, VARIANT) | [Project 1](./01-btc-snowflake-project) `schema/` |
| dbt modelling (staging → marts, incremental, tests, freshness) | [Project 1](./01-btc-snowflake-project) `dbt/` |
| Orchestration (Snowflake Tasks, dbt jobs) | [Project 1](./01-btc-snowflake-project) `docs/` |
| Design judgement and trade-offs | `docs/` in each project (ADRs) |

---

## Projects

| # | Project | Business question | Headline pattern | Status |
|---|---|---|---|---|
| 1 | [Bitcoin Transactions on Snowflake + dbt](./01-btc-snowflake-project) | Fees, volume and activity across the Bitcoin chain, from raw files to analytics-ready marts | External stage → VARIANT → incremental dbt models, Tasks + dbt orchestration | 🚧 In progress |

---

## Engineering standards (all projects)

```mermaid
flowchart LR
    S["Cloud storage<br/>external stage<br/>files never edited"] -->|"COPY INTO<br/>new files only"| R["RAW<br/>VARIANT, append-only<br/>+ load metadata"]
    R -->|"flatten, type once,<br/>dedupe"| ST["STAGING<br/>dbt views"]
    ST -->|"incremental<br/>merge on key"| M["MARTS<br/>dbt incremental tables<br/>declared grain"]
    M --> BI["Analytics<br/>queries, dashboards"]
    T["Snowflake Tasks<br/>+ dbt jobs"] -.- R
    T -.- M
```

| Principle | How it is enforced |
|---|---|
| **Idempotent loads** | `COPY INTO` load history plus dbt merge on a natural key: a rerun produces zero net change. |
| **Type once, downstream** | RAW keeps the source as `VARIANT`; casting and flattening happen in staging. |
| **Tested, not assumed** | dbt tests (unique, not null, relationships, accepted values) and source freshness on every model layer. |
| **Cost aware** | Right-sized warehouses with auto-suspend; incremental models over full rebuilds. |
| **Governed** | Role-based access, one database per project, least-privilege grants, storage integration instead of keys. |
| **Reproducible** | Every object is created from scripts in `schema/`; dbt project is version controlled with CI. |

---

## 1. Bitcoin Transactions on Snowflake + dbt

**Source:** public Bitcoin transaction data as date-partitioned files in cloud storage, read through a Snowflake external stage.
**Model (planned):** staged transactions → incremental `fct_btc_transaction` · `dim_date` · daily and hourly fee and volume aggregates.
**Stack:** Snowflake (stages, `COPY INTO`, VARIANT, Tasks) · dbt (staging, incremental, tests, freshness) · GitHub Actions.

➡️ Details: [Project 1 README](./01-btc-snowflake-project/README.md)

---

## Tech stack

**Platform:** Snowflake, external stages, storage integrations, Tasks
**Transformation:** dbt (Core and Cloud), SQL, Jinja, incremental models
**Modelling:** Kimball dimensional modelling, medallion-style layering
**Engineering:** GitHub Actions, Git, role-based access control

---

## Repository structure

```text
snowflake-dataml/
├── README.md
├── .github/workflows/        # CI (dbt parse/compile on PR)
└── 01-btc-snowflake-project/
    ├── README.md             # project overview, status, results
    ├── schema/               # Snowflake DDL: database, schemas, stage, tables, tasks, grants
    ├── dbt/                  # dbt project: models, seeds, macros, tests, snapshots
    ├── scripts/              # helper scripts
    └── docs/                 # design, ADRs, diagrams, performance and cost log
```

## Running a project

Each project README has exact steps. The general flow is:

1. Run the scripts in `schema/` in order to create the database, schemas, warehouse, stage and RAW tables.
2. Load the raw files with `COPY INTO` (manually first, then via a Snowflake Task).
3. Run `dbt build` from the project's `dbt/` folder against the target profile.
4. Run the data quality checks and compare against the expected results in `docs/`.

---

## Data sources & attribution

- **Bitcoin:** public blockchain transaction data. Source details are listed in the project README.

Source datasets remain under their original terms.

# schema/

Numbered Snowflake scripts, run in order.

| Script | Purpose |
|---|---|
| `01_database_schemas.sql` | Database and schemas |
| `02_warehouse.sql` | Warehouses with auto-suspend |
| `03_stage_and_formats.sql` | Storage integration, file format, external stage |
| `04_raw_tables.sql` | RAW tables (VARIANT) and `COPY INTO` |
| `05_tasks.sql` | Scheduled load tasks |
| `06_grants.sql` | Roles and grants |

# Changelog

## 0.1.0

First version, based on databricks-dbt-factory 0.5.0 (commit `f0fc277`). Its earlier history is in
[that project's changelog](https://github.com/mwojtyczka/databricks-dbt-factory/blob/main/CHANGELOG.md).

- `--config` with per-task settings, source freshness gates, table update triggers, dashboard refreshes, runtime
  parameters for full refresh and backfill, saved dbt results, task descriptions and skipping of ephemeral models
- `--plan`, `--check` and `--graph`
- An example bundle, and integration tests that run its generated tasks with real dbt on DuckDB
- The command is `dbt-forge`

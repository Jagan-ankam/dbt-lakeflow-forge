# dbt-lakeflow-forge

Turns a dbt project into a Databricks Lakeflow Job with one task per model, test, seed and snapshot, then connects
that job to the rest of Databricks: it starts when source tables change, stops when they are stale, refreshes
dashboards when the data is ready, and keeps the results of every run.

It is built on [databricks-dbt-factory](https://github.com/mwojtyczka/databricks-dbt-factory) by Marcin Wojtyczka and
contributors (MIT), and keeps that project's task generation and command-line options. This is an independent project,
not affiliated with Databricks or dbt Labs.

```mermaid
flowchart LR
    trigger(["raw.orders updated"]) -.starts the job.-> fresh
    fresh["raw_orders_freshness"] --> stg["stg_orders_model"]
    stg --> fct["fct_daily_sales_model"] --> t1["fct_daily_sales_test"]
    stg --> country["sales_by_country_model"] --> t2["sales_by_country_test"]
    seed["country_codes_seed"] --> country
    t1 --> dash["sales_overview_dashboard"]
    t2 --> dash
```

## What it adds

| Feature | What happens | databricks-dbt-factory 0.5.0 |
| --- | --- | --- |
| Table update trigger | The job watches the source tables its own models read, taken from the dbt manifest | Written by hand in the template |
| Source freshness gates | A stale source fails its own task, and only the models that read it are held back | No |
| Dashboard refresh | A dbt exposure becomes a dashboard task that runs after its models and their tests | No |
| Settings per task | Retries, timeouts, compute, alerts and duration warnings by tag, type, path or name, or in the model's own `meta` | One compute for all tasks |
| Backfill and full refresh | Job parameters, so you can rebuild from the Run dialog without regenerating the job | No |
| Saved run results | Each task copies dbt's `run_results.json` to a Unity Catalog volume, including when dbt fails | Deleted when the task ends |
| Plan and check | `--plan` shows what would change, `--check` fails CI on a stale job file, `--graph` draws the tasks | Raw `--dry-run` output |
| Fewer tasks | Untested ephemeral models get no task, because dbt builds nothing for them | One task each |

Every feature is off until you turn it on in a config file.

## Quick start

It is not on PyPI, so install it from your copy of the repository, along with the dbt version your tasks run:

```shell
pip install "git+https://github.com/Jagan-ankam/dbt-lakeflow-forge" "dbt-databricks==1.13.1"
```

In your dbt project, create three files.

`resources/job_template.yml` holds the job without its tasks:

```yaml
resources:
  jobs:
    my_dbt_job:
      name: my_dbt_job
      environments:
        - environment_key: Default
          spec:
            environment_version: '5'
            dependencies: [dbt-databricks==1.13.1]
```

`forge.yml` turns features on:

```yaml
source_freshness: true
skip_ephemeral_models: true
tasks:
  - settings: {max_retries: 2, timeout_seconds: 3600}
  - match: {type: test}
    settings: {max_retries: 0, disable_auto_optimization: true}
trigger:
  table_update: {}
```

`profiles.yml` reads the host and token that the task runner provides:

```yaml
my_project:
  target: dev
  outputs:
    dev:
      type: databricks
      host: "{{ env_var('DBT_HOST') }}"
      token: "{{ env_var('DBT_ACCESS_TOKEN') }}"
      http_path: /sql/1.0/warehouses/<warehouse-id>
      catalog: main
      schema: dev
```

Then generate the job, include `resources/my_dbt_job.yml` in your `databricks.yml`, and deploy:

```shell
dbt parse --target dev
dbt-forge \
  --dbt-manifest-path target/manifest.json \
  --input-job-spec-path resources/job_template.yml \
  --target-job-spec-path resources/my_dbt_job.yml \
  --config forge.yml \
  --target dev \
  --project-directory ../ \
  --profiles-directory . \
  --bundle-tests
databricks bundle deploy --target dev
databricks bundle run my_dbt_job --target dev
```

`--bundle-tests` runs each model's tests as one task, which is faster. Leave it out to see every test as its own task.

[examples/retail_bundle](examples/retail_bundle) is a complete project that uses every feature, with its
[generated job](examples/retail_bundle/resources/retail_job.yml).

## Documentation

- [forge.yml](docs/forge-config.md): every feature in the config file
- [Reference](docs/reference.md): how tasks are generated, all command-line options, and limits
- [Run result views](examples/observability/views.sql): SQL to find slow models and unstable tests
- [Contributing](CONTRIBUTING.md)

## What has been tested

The integration tests run the generated example job with real dbt through the real task runner, using DuckDB in place
of a SQL warehouse. They cover success, a stale source, a failing test, a backfill and a full refresh. Generated
jobs are also checked against the bundle schema from the Databricks CLI.

No test deploys to a Databricks workspace, and the run result views have only been checked for syntax. Try a
development target first.

## Moving from databricks-dbt-factory

The command is `dbt-forge` instead of `databricks_dbt_factory`, and the Python package is `dbt_lakeflow_forge`. Options
are unchanged. Without `--config` the generated tasks are the same, except that they use this project's runner notebook.

## License

[MIT](LICENSE.txt). The original copyright notice is kept.

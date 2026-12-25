---
sidebar_position: 8
slug: /infra-monitoring/postgresql-query-insights
---

# PostgreSQL Query Insights

Query Insights shows which queries put load on a PostgreSQL instance, what they wait for, and which sessions block each other. Open it from **Infra** > **PostgreSQL** by selecting an instance.

The data comes from the `postgresql` receiver of the OpenTelemetry Collector, which sends two kinds of log events to CubeAPM:

| Event | Source in PostgreSQL | Used for |
|---|---|---|
| `db.server.query_sample` | `pg_stat_activity` and `pg_locks`, read at every collection | DB load, Locks, Active Queries, Samples |
| `db.server.top_query` | `pg_stat_statements`, change since the previous collection | Top Queries, query charts, execution plans |

## Prerequisites

- PostgreSQL 14 or later.
- The **contrib** variant of OpenTelemetry Collector, version `0.163.0` or later. See [Bare Metal / Virtual Machine](../2_baremetal.md) or [Kubernetes](../3_kubernetes.md) for installation.

## Setup

### 1. Configure PostgreSQL

Set the following in `postgresql.conf`, or in the parameter group / database flags of a managed service, and restart PostgreSQL:

```ini
# Append to the list if other libraries are already loaded.
shared_preload_libraries = 'pg_stat_statements'

# Optional: keeps the text of long queries. The default is 1024 bytes.
track_activity_query_size = 4096
```

:::info
`compute_query_id` must be `auto` (the default) or `on`. Without query IDs, samples cannot be matched to their queries.
:::

### 2. Create the monitoring user

Run the following as a superuser, or as the admin user of a managed service. Create the extension in the database that you will set as `connect_database` in the next step. One database per instance is enough.

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

CREATE USER cubeapm_monitor WITH PASSWORD '<password>';
GRANT pg_monitor TO cubeapm_monitor;

-- Optional: needed for execution plans.
GRANT pg_read_all_data TO cubeapm_monitor;
```

:::caution
`pg_read_all_data` allows the user to read every table. The Collector uses it to run `EXPLAIN` on `SELECT` queries; it does not read table data. To limit access, grant `SELECT` on selected tables instead, or skip this grant. Everything except execution plans works without it.
:::

### 3. Configure the OpenTelemetry Collector

Add the following to the Collector's `config.yaml`. On Kubernetes, add it to **otel-collector-deployment.yaml**.

```yaml
receivers:
  postgresql:
    endpoint: <postgres_endpoint>:5432
    transport: tcp
    username: "${env:POSTGRESQL_USERNAME}"
    password: "${env:POSTGRESQL_PASSWORD}"
    # Database that has the pg_stat_statements extension.
    connect_database: postgres
    # Internal databases of managed services, which reject logins.
    # exclude_databases:
    #   - rdsadmin # Amazon RDS / Aurora
    #   - cloudsqladmin # Google Cloud SQL
    collection_interval: 10s
    tls:
      insecure: true
    events:
      db.server.query_sample:
        enabled: true
      db.server.top_query:
        enabled: true
    top_query_collection:
      collection_interval: 10s

processors:
  batch:
  # Name of the instance in CubeAPM.
  resource/postgresql:
    attributes:
      - key: host.name
        value: <instance_name>
        action: upsert
      # - key: cube.environment
      #   value: <environment_name>
      #   action: upsert

exporters:
  otlphttp/metrics:
    metrics_endpoint: http://<cubeapm_endpoint>:3130/api/metrics/v1/save/otlp
    retry_on_failure:
      enabled: false
  otlphttp/postgresql-logs:
    logs_endpoint: http://<cubeapm_endpoint>:3130/api/logs/insert/opentelemetry/v1/logs
    headers:
      Cube-Stream-Fields: event_name
    retry_on_failure:
      enabled: false

service:
  pipelines:
    metrics/postgresql:
      receivers:
        - postgresql
      processors:
        - resource/postgresql
        - batch
      exporters:
        - otlphttp/metrics
    logs/postgresql:
      receivers:
        - postgresql
      processors:
        - resource/postgresql
        - batch
      exporters:
        - otlphttp/postgresql-logs
```

Keep in mind:

- **Both pipelines need the same `host.name`.** The instance list comes from the metrics, and Query Insights looks up the log events by the same name.
- **If you already monitor this instance**, remove `postgresql` from the existing `metrics` pipeline, so that its metrics are not sent twice.
- **Keep both `collection_interval` values at 15 seconds or less.** With a longer interval, the charts on a query's page show too high values for short time ranges.
- **To monitor several instances**, add one receiver, one `resource` processor and one pair of pipelines for each, e.g., `postgresql/orders` and `resource/orders`.
- **Use TLS outside a trusted network.** `insecure: true` turns TLS off. See the [receiver documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/postgresqlreceiver#readme) for the TLS settings.

Restart the Collector. Data shows up in CubeAPM within a minute or two.

:::note
The first collection after a Collector start reports the totals that `pg_stat_statements` has gathered since its last reset. **Top Queries** and the query charts can show too high values for time ranges that include a Collector start.
:::

### 4. Name your applications (recommended)

Set `application_name` on the database connections of each service. Query Insights uses it to show which service runs a query. Most drivers accept it in the connection string:

```text
postgresql://<user>:<password>@<postgres_endpoint>:5432/<database>?application_name=order-service
```

For the PostgreSQL JDBC driver, the parameter is `ApplicationName`.

## Using Query Insights

An instance has five tabs. **Metrics** shows connections, row operations, database size and other metrics. The other four make up Query Insights.

### Top Queries

The **DB load** chart shows the average number of sessions that were running a query. Use the selector in its title to split the load by wait type, wait event, query, database, user, client address or application. `CPU` means that the session was active and not waiting for anything.

The table below it lists the queries with the highest load:

| Column | Meaning |
|---|---|
| **% of load** | Share of the total execution time of the listed queries |
| **Total time** | Execution time of all calls together |
| **Calls** | Number of times the query ran |
| **Avg latency** | Total time divided by calls |

Above the table, choose which queries to include. The choice applies to the DB load chart too.

- **Application queries** (default) leaves out the queries of the Collector and of the internal databases of Amazon RDS and Google Cloud SQL.
- **System queries** shows only those.
- **All queries** shows both.

Click on a query to open it in **Query Detail**.

### Query Detail

Shows one query. If you open the tab directly, it shows the application query with the highest load.

- **Statistics and charts**: load, calls per minute, average latency, rows per call and shared blocks per call.
- **Execution plan (estimated)**: the plan from `EXPLAIN`, as a tree or JSON. The query is not run for this, so rows and cost are estimates of the PostgreSQL planner.
- **Blocking**: queries that made this query wait for a lock, and queries that waited for this one.
- **Samples**: sessions that were running the query when the Collector took a sample. Click on a row for all its details.
- **Slow executions**: the 10 longest runs among the samples.
- **Called by**: the applications that ran the query, by `application_name`, with their estimated number of executions and share of the sampled load.

### Locks

Shows which sessions were blocked and by whom, as a tree with the blocking session at the top. Select a snapshot to see the locks at that time. The snapshot with the most blocked sessions is shown first.

### Active Queries

Shows the sessions that were not idle in the latest snapshot of the selected time range, longest running first (up to 50).

## Understanding the numbers

- **Samples are snapshots.** Queries that start and finish between two samples are not in DB load, Samples or Slow executions. Top Queries counts them, since `pg_stat_statements` records every call.
- **% of load and DB load can differ.** Top Queries counts execution time only. The time a query waits for a table lock before it starts is in DB load, but not in Top Queries.
- **Averages only.** `pg_stat_statements` has no percentiles, so P90 or P99 latency is not available.

## Troubleshooting

| Problem | What to check |
|---|---|
| The instance is not in the list | The `metrics/postgresql` pipeline and its `host.name`. |
| "No query samples for this host in the selected time range" | `db.server.query_sample` is enabled, and the `logs/postgresql` pipeline sets the same `host.name` as the metrics pipeline. |
| DB load has data, but Top Queries is empty | `pg_stat_statements` is in `shared_preload_libraries`, PostgreSQL was restarted, and the extension exists in `connect_database`. |
| Query text shows `<insufficient privilege>`, or other users' queries are missing | The monitoring user has `pg_monitor`. |
| Locks is always empty | The Collector version. Versions before `0.156.0` do not send blocking information. |
| "No plan captured" | The monitoring user can read the tables of the query. Plans of `INSERT`, `UPDATE` and `DELETE` need write privileges, which we do not recommend granting. |
| Collector logs show `permission denied for table` or `failed to explain query` | Harmless. The Collector could not get the execution plan of that query. All other data is still sent. |
| **Called by** shows `—` | The application does not set `application_name`. |

If the data is still missing, check the logs of the OpenTelemetry Collector.

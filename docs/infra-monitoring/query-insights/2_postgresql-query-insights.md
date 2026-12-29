---
sidebar_position: 2
slug: /infra-monitoring/postgresql-query-insights
---

# PostgreSQL Query Insights

Query Insights shows which queries put load on a PostgreSQL instance, what they wait for, and which sessions block each other. Open it from **Infra** > **PostgreSQL** by selecting an instance.

The data comes from the `postgresql` receiver of the OpenTelemetry Collector, which sends two kinds of log events to CubeAPM:

| Event | Used for |
|---|---|
| `db.server.query_sample` | DB load, Locks, Active Queries, Samples |
| `db.server.top_query` | Top Queries, query charts, execution plans |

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
      Cube-Extra-Fields: event.domain=db
      Cube-Stream-Fields: event.domain,event_name,host.name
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
- **Keep the two `Cube-*` headers of the logs exporter as they are.** Query Insights finds the log events by these fields, and shows no data without them.
- **If you already monitor this instance**, remove `postgresql` from the existing `metrics` pipeline, so that its metrics are not sent twice. If you set a different `host.name` than before, the instance shows up under the new name, and its earlier data stays under the old one. To keep the current name, use the one shown in **Infra** > **PostgreSQL**.
- **Keep `collection_interval` at 10 seconds.** Query samples are taken at this interval. With a longer one, more short queries are missed, and DB load, Locks and Active Queries are less detailed. Top queries are collected every 60 seconds by default, regardless of this setting.
- **To monitor several instances**, add one receiver, one `resource` processor and one pair of pipelines for each, e.g., `postgresql/orders` and `resource/orders`.
- **Use TLS outside a trusted network.** `insecure: true` turns TLS off. See the [receiver documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/postgresqlreceiver#readme) for the TLS settings.

Restart the Collector. Data shows up in CubeAPM within a minute or two.

:::note
With Collector versions up to `0.167.0`, the first collection after a Collector start reports the totals that `pg_stat_statements` has gathered since its last reset, instead of the change since the previous collection. **Top Queries** and the query charts can show too high values for time ranges that include a Collector start. This is [fixed](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53244) in later versions.
:::

### 4. Name your applications (optional)

Set `application_name` on the database connections of each service. Query Insights uses it to show which service runs a query. Most drivers accept it in the connection string:

```text
postgresql://<user>:<password>@<postgres_endpoint>:5432/<database>?application_name=order-service
```

For the PostgreSQL JDBC driver, the parameter is `ApplicationName`.

## Troubleshooting

| Problem | What to check |
|---|---|
| The instance is not in the list | The `metrics/postgresql` pipeline and its `host.name`. |
| "No query samples for this host in the selected time range" | `db.server.query_sample` is enabled, and the `logs/postgresql` pipeline sets the same `host.name` as the metrics pipeline. The logs exporter sends both `Cube-Extra-Fields` and `Cube-Stream-Fields` headers exactly as in [step 3](#3-configure-the-opentelemetry-collector). |
| DB load has data, but Top Queries is empty | `pg_stat_statements` is in `shared_preload_libraries`, PostgreSQL was restarted, and the extension exists in `connect_database`. |
| Query text shows `<insufficient privilege>`, or other users' queries are missing | The monitoring user has `pg_monitor`. |
| Locks is always empty | The Collector version. Versions before `0.156.0` do not send blocking information. |
| "No plan captured" | The monitoring user can read the tables of the query. Plans of `INSERT`, `UPDATE` and `DELETE` need write privileges, which we do not recommend granting. |
| Collector logs show `permission denied for table` or `failed to explain query` | Harmless. The Collector could not get the execution plan of that query. All other data is still sent. |
| **Called by** shows `—` | The application does not set `application_name`. |

If the data is still missing, check the logs of the OpenTelemetry Collector.

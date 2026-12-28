---
sidebar_position: 8
slug: /infra-monitoring/mysql-query-insights
---

# MySQL Query Insights

Query Insights shows which queries put load on a MySQL instance, what they wait for, and which sessions block each other. Open it from **Infra** > **MySQL** by selecting an instance.

The data comes from the `mysql` receiver of the OpenTelemetry Collector, which sends two kinds of log events to CubeAPM:

| Event | Source in MySQL | Used for |
|---|---|---|
| `db.server.query_sample` | Current statements and waits in `performance_schema`, read at every collection | DB load, Locks, Active Queries, Samples |
| `db.server.top_query` | `performance_schema.events_statements_summary_by_digest`, change since the previous collection | Top Queries, query charts, execution plans |

## Prerequisites

- MySQL 8.0 or later.
- The **contrib** variant of OpenTelemetry Collector, version `0.166.0` or later. See [Bare Metal / Virtual Machine](../2_baremetal.md) or [Kubernetes](../3_kubernetes.md) for installation.

## Setup

### 1. Configure MySQL

Set the following in `my.cnf`, or in the parameter group / database flags of a managed service, and restart MySQL:

```ini
[mysqld]
performance_schema = ON

# Keep the text of long queries. Queries that are cut off get no execution plan.
max_digest_length = 4096
performance_schema_max_digest_length = 4096
performance_schema_max_sql_text_length = 4096

# Record what queries are waiting for.
performance-schema-consumer-events-waits-current = ON
```

:::info
Amazon RDS does not have the last setting in its parameter groups. The Collector turns it on by itself if the monitoring user has the `UPDATE` grant from the next step.
:::

### 2. Create the monitoring user

Run the following as an admin user:

```sql
CREATE USER 'cubeapm_monitor'@'%' IDENTIFIED BY '<password>';
GRANT PROCESS, REPLICATION CLIENT ON *.* TO 'cubeapm_monitor'@'%';
GRANT SELECT ON performance_schema.* TO 'cubeapm_monitor'@'%';
GRANT UPDATE ON performance_schema.setup_consumers TO 'cubeapm_monitor'@'%';

-- Optional: needed for execution plans. Repeat for each database.
GRANT SELECT ON <database>.* TO 'cubeapm_monitor'@'%';
```

:::caution
The last grant allows the user to read all tables of that database. The Collector uses it to run `EXPLAIN` on `SELECT` queries; it does not read table data. Skip this grant if you do not need execution plans.
:::

### 3. Configure the OpenTelemetry Collector

Add the following to the Collector's `config.yaml`. On Kubernetes, add it to **otel-collector-deployment.yaml**.

```yaml
receivers:
  mysql:
    endpoint: <mysql_endpoint>:3306
    username: "${env:MYSQL_USERNAME}"
    password: "${env:MYSQL_PASSWORD}"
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
    metrics:
      mysql.commands:
        enabled: true
      mysql.connection.count:
        enabled: true
      mysql.connection.errors:
        enabled: true
      mysql.query.count:
        enabled: true
      mysql.query.slow.count:
        enabled: true
      mysql.joins:
        enabled: true
      mysql.replica.sql_delay:
        enabled: true
      mysql.replica.time_behind_source:
        enabled: true
      mysql.index.io.wait.time:
        enabled: false
      mysql.index.io.wait.count:
        enabled: false
      mysql.table.io.wait.time:
        enabled: false
      mysql.table.io.wait.count:
        enabled: false
      # mysql.table.size: ## to enable database size metrics
      #   enabled: true

processors:
  batch:
  # Name of the instance in CubeAPM.
  resource/mysql:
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
  otlphttp/mysql-logs:
    logs_endpoint: http://<cubeapm_endpoint>:3130/api/logs/insert/opentelemetry/v1/logs
    headers:
      Cube-Stream-Fields: event_name
    retry_on_failure:
      enabled: false

service:
  pipelines:
    metrics/mysql:
      receivers:
        - mysql
      processors:
        - resource/mysql
        - batch
      exporters:
        - otlphttp/metrics
    logs/mysql:
      receivers:
        - mysql
      processors:
        - resource/mysql
        - batch
      exporters:
        - otlphttp/mysql-logs
```

Keep in mind:

- **Both pipelines need the same `host.name`.** The instance list comes from the metrics, and Query Insights looks up the log events by the same name.
- **If you already monitor this instance**, remove `mysql` from the existing `metrics` pipeline, so that its metrics are not sent twice.
- **Keep both `collection_interval` values at 15 seconds or less.** With a longer interval, the charts on a query's page show too high values for short time ranges.
- **To monitor several instances**, add one receiver, one `resource` processor and one pair of pipelines for each, e.g., `mysql/orders` and `resource/orders`.
- **Use TLS outside a trusted network.** `insecure: true` turns TLS off. See the [receiver documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/mysqlreceiver#readme) for the TLS settings.

Restart the Collector. Data shows up in CubeAPM within a minute or two.

### 4. Use a separate MySQL user for each service (optional)

The Collector does not report an application name for MySQL. Query Insights shows the MySQL user that runs a query instead, so give each service its own user, e.g., `order-service` and `payment-service`, to tell them apart.

### 5. Link queries to traces (optional)

The Collector adds a trace ID to a query sample if the database session has the user variable `@traceparent` set to a [W3C traceparent](https://www.w3.org/TR/trace-context/#traceparent-header) value. Set it in your application on the same connection, before the query:

```sql
SET @traceparent = '00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01';
```

:::caution
With a connection pool, run `SET @traceparent = NULL` before the connection goes back to the pool. Otherwise, the next request's queries get linked to the wrong trace.
:::

## Using Query Insights

An instance has five tabs. **Metrics** shows connections, operations, slow queries, replication lag and other metrics. The other four make up Query Insights.

### Top Queries

The **DB load** chart shows the average number of sessions that were running a query. Use the selector in its title to split the load by wait type, wait event, query, database, user, client address or client driver. `CPU` means that the session was running and not waiting for anything. `lock` means that it was waiting for an InnoDB row lock.

The table below it lists the queries with the highest load:

| Column | Meaning |
|---|---|
| **% of load** | Share of the total execution time of the listed queries |
| **Total time** | Execution time of all calls together, including the time spent waiting for locks |
| **Calls** | Number of times the query ran |
| **Avg latency** | Total time divided by calls |

Above the table, choose which queries to include. The choice applies to the DB load chart too.

- **Application queries** (default) leaves out the queries of the Collector, those on MySQL's own databases such as `performance_schema`, and those of the internal users of Amazon RDS and Google Cloud SQL.
- **System queries** shows only those.
- **All queries** shows both.

Click on a query to open it in **Query Detail**.

### Query Detail

Shows one query. If you open the tab directly, it shows the application query with the highest load.

- **Statistics and charts**: load, calls per minute, average latency, and rows returned and examined per call. Many more rows examined than returned usually means that an index is missing.
- **Execution plan (estimated)**: the plan from `EXPLAIN`, as a tree or JSON. The query is not run for this, so rows and cost are estimates of the MySQL optimizer.
- **Blocking**: queries that made this query wait for a row lock, and queries that waited for this one.
- **Samples**: sessions that were running the query when the Collector took a sample. Click on a row for all its details.
- **Slow executions**: the 10 longest runs among the samples.
- **Called by**: the MySQL users that ran the query and the client driver they connected with, with their estimated number of executions and share of the sampled load.

### Locks

Shows which sessions were blocked and by whom, as a tree with the blocking session at the top. Select a snapshot to see the locks at that time. The snapshot with the most blocked sessions is shown first.

A blocking session shows as **not sampled** if it was not running a query at that time. This happens when an application leaves a transaction open: the session is idle, but still holds its locks.

### Active Queries

Shows the sessions that were running a query in the latest snapshot of the selected time range, longest running first (up to 50).

## Understanding the numbers

- **Samples are snapshots.** Queries that start and finish between two samples are not in DB load, Samples or Slow executions, and can be missing from Called by. Top Queries counts them, since `performance_schema` records every call.
- **% of load and DB load can differ.** Top Queries counts a query when it ends. A query that is still running is in DB load, but not in Top Queries.
- **The first record of a query can have 0 calls.** The Collector needs two collections to calculate the change, so the number of calls can be a little low after a Collector start.
- **Locks shows InnoDB row locks only.** Waits for table and metadata locks, e.g., an `ALTER TABLE` that waits for an open transaction, are not in it.
- **"Other queries" in Top Queries** are queries that MySQL counted together, without their text. This happens when MySQL has reached the number of queries it keeps statistics for (`performance_schema_digests_size`).
- **Averages only.** The Collector does not send percentiles, so P90 or P99 latency is not available.

## Troubleshooting

| Problem | What to check |
|---|---|
| The instance is not in the list | The `metrics/mysql` pipeline and its `host.name`. |
| "No query samples for this instance in the selected time range" | `db.server.query_sample` is enabled, and the `logs/mysql` pipeline sets the same `host.name` as the metrics pipeline. Queries were running at the time of a sample: short queries are often missed. |
| Top Queries is empty | `db.server.top_query` is enabled, and `SHOW VARIABLES LIKE 'performance_schema'` returns `ON`. |
| "No plan captured" | The monitoring user has `SELECT` on the database, and the query text is not cut off (see [step 1](#1-configure-mysql)). Plans of `INSERT`, `UPDATE` and `DELETE` need write privileges, which we do not recommend granting. |
| Collector logs show `command denied to user` | Harmless if it is about a query of your application. The Collector could not get the execution plan of that query. All other data is still sent. |
| Locks is always empty | The Collector version. Versions before `0.166.0` do not send blocking information. |
| **Called by** is empty | The query is too short to be caught by a sample. |

If the data is still missing, check the logs of the OpenTelemetry Collector.

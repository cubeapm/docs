---
sidebar_position: 9
slug: /infra-monitoring/mysql-query-insights
---

# MySQL Query Insights

CubeAPM can collect the queries that run on a MySQL instance: which ones take the most time, what they wait for, which sessions block them, and their execution plans.

The data comes from the `mysql` receiver of the OpenTelemetry Collector, which sends two kinds of log events to CubeAPM:

| Event | Source in MySQL | Contains |
|---|---|---|
| `db.server.query_sample` | Current statements and waits in `performance_schema`, read at every collection | Running queries, their wait and the sessions that block them |
| `db.server.top_query` | `performance_schema.events_statements_summary_by_digest`, change since the previous collection | Execution time, calls, rows and execution plan of each query |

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

- **Use the same `host.name` in both pipelines**, so that the metrics and the query data of an instance have the same name.
- **If you already monitor this instance**, remove `mysql` from the existing `metrics` pipeline, so that its metrics are not sent twice.
- **To monitor several instances**, add one receiver, one `resource` processor and one pair of pipelines for each, e.g., `mysql/orders` and `resource/orders`.
- **Use TLS outside a trusted network.** `insecure: true` turns TLS off. See the [receiver documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/mysqlreceiver#readme) for the TLS settings.

Restart the Collector. Data shows up in CubeAPM within a minute or two.

## Viewing the data

The metrics are in **Infra** > **MySQL**. The query data is in **Logs**, where you can use the searches below. Replace `<instance_name>` with the `host.name` from your configuration. See [Querying](../../logs/querying.md) for the query language.

**Queries that took the most time**, with their total execution time in seconds and number of calls:

```text
event_name:="db.server.top_query" host.name:="<instance_name>" | stats by (db.query.text) sum(mysql.events_statements_summary_by_digest.sum_timer_wait) as total_seconds, sum(mysql.events_statements_summary_by_digest.count_star) as calls | sort by (total_seconds desc) | limit 10
```

**Queries that were running when the Collector took a sample:**

```text
event_name:="db.server.query_sample" host.name:="<instance_name>" mysql.session.status:in("running", "waiting")
```

**Queries that were blocked by another session:**

```text
event_name:="db.server.query_sample" host.name:="<instance_name>" mysql.blocking.blocker.count:>0
```

Useful fields:

| Field | Meaning |
|---|---|
| `db.query.text` | The query, with its values replaced by `?` |
| `db.namespace` | Database |
| `mysql.query_plan` | Estimated execution plan, in JSON format |
| `mysql.query_plan.hash` | ID of the query. It is the same in both events. |
| `mysql.events_statements_current.timer_wait` | How long the query had been running, in seconds |
| `mysql.wait_event.type`, `mysql.wait_event.name` | What the query was waiting for |
| `mysql.blocking.blocker.details` | The sessions that block this one |
| `user.name`, `client.address` | Who ran the query, and from where |

## Linking queries to traces (optional)

The Collector adds a trace ID to a query sample if the database session has the user variable `@traceparent` set to a [W3C traceparent](https://www.w3.org/TR/trace-context/#traceparent-header) value. Set it in your application on the same connection, before the query:

```sql
SET @traceparent = '00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01';
```

:::caution
With a connection pool, run `SET @traceparent = NULL` before the connection goes back to the pool. Otherwise, the next request's queries get linked to the wrong trace.
:::

## Understanding the numbers

- **Samples are snapshots.** Queries that start and finish between two samples are not in `db.server.query_sample`. `db.server.top_query` counts them.
- **The first record of a query can have 0 calls.** The Collector needs two collections to calculate the change, so the number of calls can be a little low after a Collector start.
- **Find row-lock waits with `mysql.blocking.blocker.count`, not the wait type.** MySQL can report a query that waits for a row lock with the wait type `io`.
- **Only InnoDB row locks are reported as blocking.** Table and metadata locks are not in `mysql.blocking.blocker.count`.

## Troubleshooting

| Problem | What to check |
|---|---|
| No query data at all | Both events are enabled, and the `logs/mysql` pipeline is present. `SHOW VARIABLES LIKE 'performance_schema'` returns `ON`. |
| No query samples | Queries were running at the time of a sample. Short queries are often missed. |
| No execution plan | The monitoring user has `SELECT` on the database, and the query text is not cut off (see [step 1](#1-configure-mysql)). Plans of `INSERT`, `UPDATE` and `DELETE` need write privileges, which we do not recommend granting. |
| Collector logs show `command denied to user` | Harmless if it is about a query of your application. The Collector could not get the execution plan of that query. All other data is still sent. |
| No `mysql.blocking.*` fields | The Collector version. Versions before `0.166.0` do not send them. |

If the data is still missing, check the logs of the OpenTelemetry Collector.

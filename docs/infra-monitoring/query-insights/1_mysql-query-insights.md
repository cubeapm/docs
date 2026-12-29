---
sidebar_position: 1
slug: /infra-monitoring/mysql-query-insights
---

# MySQL Query Insights

Query Insights shows which queries put load on a MySQL instance, what they wait for, and which sessions block each other. Open it from **Infra** > **MySQL** by selecting an instance.

The data comes from the `mysql` receiver of the OpenTelemetry Collector, which sends two kinds of log events to CubeAPM:

| Event | Used for |
|---|---|
| `db.server.query_sample` | DB load, Locks, Active Queries, Samples |
| `db.server.top_query` | Top Queries, query charts, execution plans |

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
  # Name of the instance in CubeAPM. It must be unique for each instance.
  resource/mysql:
    attributes:
      - key: mysql.instance.endpoint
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
      Cube-Extra-Fields: event.domain=db
      Cube-Stream-Fields: event.domain,event_name,mysql.instance.endpoint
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

- **Both pipelines need the same `mysql.instance.endpoint`.** The instance list comes from the metrics, and Query Insights looks up the log events by the same name.
- **Keep the two `Cube-*` headers of the logs exporter as they are.** Query Insights finds the log events by these fields, and shows no data without them.
- **If you already monitor this instance**, remove `mysql` from the existing `metrics` pipeline, so that its metrics are not sent twice. If you set a different `mysql.instance.endpoint` than before, the instance shows up under the new name, and its earlier data stays under the old one. To keep the current name, use the one shown in **Infra** > **MySQL**.
- **Keep `collection_interval` at 10 seconds.** Query samples are taken at this interval. With a longer one, more short queries are missed, and DB load, Locks and Active Queries are less detailed. Top queries are collected every 60 seconds by default, regardless of this setting.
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

## Troubleshooting

| Problem | What to check |
|---|---|
| The instance is not in the list | The `metrics/mysql` pipeline and its `mysql.instance.endpoint`. |
| "No query samples for this instance in the selected time range" | `db.server.query_sample` is enabled, and the `logs/mysql` pipeline sets the same `mysql.instance.endpoint` as the metrics pipeline. The logs exporter sends both `Cube-Extra-Fields` and `Cube-Stream-Fields` headers exactly as in [step 3](#3-configure-the-opentelemetry-collector). Queries were running at the time of a sample: short queries are often missed. |
| Top Queries is empty | `db.server.top_query` is enabled, and `SHOW VARIABLES LIKE 'performance_schema'` returns `ON`. |
| "No plan captured" | The monitoring user has `SELECT` on the database, and the query text is not cut off (see [step 1](#1-configure-mysql)). Plans of `INSERT`, `UPDATE` and `DELETE` need write privileges, which we do not recommend granting. |
| Collector logs show `command denied to user` | Harmless if it is about a query of your application. The Collector could not get the execution plan of that query. All other data is still sent. |
| Locks is always empty | The Collector version. Versions before `0.166.0` do not send blocking information. |
| **Called by** is empty | The query is too short to be caught by a sample. |

If the data is still missing, check the logs of the OpenTelemetry Collector.

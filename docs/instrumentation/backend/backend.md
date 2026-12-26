---
slug: /instrumentation/backend
sidebar_position: 1
---

# Backend

To monitor your backend applications and services with CubeAPM, you need to instrument them — that is, add code or agents that collect telemetry data and send it to CubeAPM. CubeAPM supports multiple instrumentation agents to make this process easier.

:::info
All the instrumentation agents supported by CubeAPM are open-sourced under permissive licenses, e.g., Apache 2.0. Their source code and the accompanying licenses are also available on GitHub. There is no commercial obligation attached to the use of these agents.
:::

## Datadog

CubeAPM can receive data directly from applications already instrumented with Datadog agents. This is ideal if you're migrating from Datadog or want to reuse existing instrumentation with minimal changes. For web pages, see [Datadog Browser SDK](../browser/datadog.md).

## Elastic

CubeAPM can receive data directly from applications already instrumented with Elastic agents. This is ideal if you're migrating from Elastic or want to reuse existing instrumentation with minimal changes.

## New Relic

CubeAPM can receive data directly from applications already instrumented with New Relic agents. This is ideal if you're migrating from New Relic or want to reuse existing instrumentation with minimal changes. For web pages, see [New Relic browser agent](../browser/newrelic.md).

## OpenTelemetry

CubeAPM natively supports the OpenTelemetry Protocol (OTLP), the industry standard for observability data.

## Sending data to a specific account

To send data to a specific [account](/configure/accounts), use a license key registered for it. See [Routing telemetry](/configure/accounts/routing).

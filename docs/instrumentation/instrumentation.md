---
slug: /instrumentation
sidebar_position: 4
---

# Instrumentation

To monitor your applications and services with CubeAPM, you need to instrument them — that is, add code or agents that collect telemetry data and send it to CubeAPM. CubeAPM supports multiple instrumentation agents to make this process easier.

:::info
All the instrumentation agents supported by CubeAPM are open-sourced under permissive licenses, e.g., Apache 2.0. Their source code and the accompanying licenses are also available on GitHub. There is no commercial obligation attached to the use of these agents.
:::

## Backend

Backend applications and services can send traces, metrics and logs to CubeAPM with Datadog, Elastic, New Relic or OpenTelemetry agents. See [Backend](./backend/backend.md).

## Mobile

Android and iOS apps, including React Native apps, can send data to CubeAPM with New Relic mobile agents. See [Mobile](./mobile/mobile.md).

## Browser

Web pages can send page views, AJAX calls, web vitals, errors and session replays to CubeAPM with the Datadog Browser SDK or the New Relic browser agent. See [Browser](./browser/browser.md).

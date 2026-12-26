---
slug: /instrumentation/browser
sidebar_position: 2
---

# Browser

To monitor your web pages in your users' browsers with CubeAPM, you need to instrument them — that is, add code or agents that collect telemetry data and send it to CubeAPM. CubeAPM supports multiple instrumentation agents to make this process easier.

:::info
All the instrumentation agents supported by CubeAPM are open-sourced under permissive licenses, e.g., Apache 2.0. Their source code and the accompanying licenses are also available on GitHub. There is no commercial obligation attached to the use of these agents.
:::

## Datadog

CubeAPM can receive data directly from web pages instrumented with the Datadog Browser SDK. See [Datadog](./datadog.md).

## New Relic

CubeAPM can receive data directly from web pages instrumented with the New Relic browser agent. See [New Relic](./newrelic.md).

## Agent configuration

You can set what the agents collect in CubeAPM, for each environment and service, without a new release of your site. In CubeAPM, open the **Browser** page, select the environment and service, and open **Settings → Agent Configuration**. Change the settings as you desire, and click **Save**.

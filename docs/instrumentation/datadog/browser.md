---
id: javascript-browser
title: "JavaScript (browser)"
slug: /instrumentation/datadog/javascript-browser
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

CubeAPM accepts data from the Datadog Browser SDK (`@datadog/browser-rum` and `@datadog/browser-logs`). You keep the SDK you already have and point it to CubeAPM with its `proxy` option. The data shows up on the **Browser** page of CubeAPM.

## Prerequisites

- Datadog Browser SDK v5, v6 or v7. See [tested versions](#tested-versions).
- The CubeAPM ingest port (`3130` by default) must be reachable from your users' browsers, over HTTPS if your site uses HTTPS. In most setups this means a public hostname on your load balancer that forwards to port `3130`.

## Installation

1.  Install the SDK. Skip this step if your site already uses it.

    ```shell
    npm install @datadog/browser-rum @datadog/browser-logs
    ```

1.  Add the `proxy` option to the SDK's `init` call.

    <Tabs>
    <TabItem value="rum" label="RUM">
        ```javascript
        import { datadogRum } from "@datadog/browser-rum";

        datadogRum.init({
          applicationId: "<application_id>",
          clientToken: "<client_token>",
          site: "datadoghq.com",
          service: "<app_name>",
          env: "myenv",
          version: "1.2.3",
          sessionSampleRate: 100,

          // Send data to CubeAPM
          proxy: "https://<cubeapm_ingest_host>/datadog/browser",
        });
        ```
    </TabItem>
    <TabItem value="logs" label="Logs">
        ```javascript
        import { datadogLogs } from "@datadog/browser-logs";

        datadogLogs.init({
          clientToken: "<client_token>",
          site: "datadoghq.com",
          service: "<app_name>",
          env: "myenv",
          forwardErrorsToLogs: true,
          sessionSampleRate: 100,

          // Send data to CubeAPM
          proxy: "https://<cubeapm_ingest_host>/datadog/browser",
        });
        ```
    </TabItem>
    </Tabs>

    If you load the SDK from Datadog's CDN instead of npm, add the same `proxy` option to your existing `init` call.

1.  Open your site, click around, and check the **Browser** page in CubeAPM. Data appears within a minute. Web vitals of a page appear after the user leaves it, which can take up to 6 minutes when the tab is closed.

:::info
For [multiple accounts](/configure/accounts), set `clientToken` to a key registered at
**Admin → Accounts → License keys**. See [Routing telemetry](/configure/accounts/routing).
With a single account, `clientToken` and `applicationId` can be any non-empty value.
:::

## SDK options

| Option                                                    | Effect in CubeAPM                                                                                                    |
| :-------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------- |
| `proxy`                                                   | Required. Must be a string ending in `/datadog/browser`. The function form of `proxy` is not supported.               |
| `service`, `env`                                          | Service and environment of the data. Both show as `UNSET` if not set.                                                |
| `clientToken`                                             | Selects the account. See the note above.                                                                             |
| `sessionSampleRate`                                       | Share of sessions that send data. Sampling is done by the SDK in the browser.                                        |
| `trackResources`                                          | Needed for AJAX data (`xhr` and `fetch` calls).                                                                      |
| `trackUserInteractions`                                   | Needed for frustration signals (rage, dead and error clicks).                                                        |
| `allowedTracingUrls`                                      | Links AJAX calls to backend traces. See [Connect to backend traces](#connect-to-backend-traces).                     |
| `compressIntakeRequests`                                  | Supported.                                                                                                           |
| `sessionReplaySampleRate`, `startSessionReplayRecording`  | Not supported. Session replay data is rejected.                                                                      |

## What is collected

| Datadog event                                       | In CubeAPM                                                                              |
| :-------------------------------------------------- | :-------------------------------------------------------------------------------------- |
| View                                                | Page views, page load time, and web vitals (LCP, INP, CLS)                              |
| Resource of type `xhr` or `fetch`                   | AJAX calls with count, duration and status. Failed and traced calls are kept as traces. |
| Error from the page (`source` or `custom`)          | JavaScript errors with message and stack trace                                          |
| Error from `console.error` or a browser report      | Browser logs with level `error`                                                         |
| Custom action (`addAction`) and frustrated clicks   | Browser actions                                                                         |
| Logs from `@datadog/browser-logs`                   | Browser logs. The log status becomes the level.                                         |

Other resources (images, scripts, style sheets, fonts), long tasks, ordinary clicks and session replay are not stored.

## Connect to backend traces

If your backend services send traces to CubeAPM with a Datadog tracer, set `allowedTracingUrls` so that the SDK adds trace headers to your API calls:

```javascript
datadogRum.init({
  // ...
  allowedTracingUrls: ["https://api.example.com"],
});
```

The AJAX call then appears in the same trace as the backend request.

## CubeAPM configuration

The browser sends data from your site's origin, so CubeAPM must allow that origin. By default all origins are allowed. To restrict it, set the following in the CubeAPM configuration:

```shell
# Comma separated list of origins allowed to send Datadog browser SDK data.
# Examples: "https://www.example.com", "*"
collector.browser.cors.origins=https://www.example.com,https://app.example.com
```

Each origin must match exactly, including the scheme and the port if any.

## Tested versions

The following versions of `@datadog/browser-rum` and `@datadog/browser-logs` are tested against CubeAPM. Versions in between are expected to work the same way.

| Major | Tested versions                           |
| :---- | :---------------------------------------- |
| v7    | 7.0.0, 7.6.1, 7.13.0, 7.19.0, 7.20.0      |
| v6    | 6.25.4, 6.29.0, 6.33.0                    |
| v5    | 5.35.1                                    |

Partial view updates (`betaEnableViewUpdates`, SDK v7) are off by default when `proxy` is set. Leave them off.

## Troubleshooting

Open your browser's developer tools and look at the requests to `/datadog/browser` in the Network tab.

| What you see                           | Cause                                                                                                        |
| :------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| Status `202`                           | CubeAPM accepted the data.                                                                                   |
| CORS error, or status `0`              | The site's origin is not in `collector.browser.cors.origins`, or the request did not reach the ingest port.  |
| Status `404`                           | It is session replay data, which is not supported.                                                           |
| Status `400`                           | The `proxy` option is a function or has an extra path after `/datadog/browser`, or the body could not be read. |
| Status `200` with an HTML page         | The request went to the CubeAPM UI port instead of the ingest port. The SDK treats it as sent, so no data arrives. |
| Status `403` with an HTML body         | Your load balancer or firewall blocked the request before it reached CubeAPM.                                |

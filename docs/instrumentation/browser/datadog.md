---
id: datadog
title: "Datadog"
slug: /instrumentation/browser/datadog
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Prerequisites

- Datadog Browser SDK v5, v6 or v7. Session replay needs v7.
- The CubeAPM ingest port (`3130` by default) must be reachable from your users' browsers over HTTPS on port 443. In most setups this means a public domain on your load balancer that forwards to port `3130` of CubeAPM. The examples below call it `<domain_of_cubeapm_server>`.
- If the load balancer filters by path, allow `/datadog/browser` and `/datadog/browser/config`.

## Installation

Following are the steps to install the Datadog Browser SDK and connect it with CubeAPM. If the SDK is already installed on your site, you can jump to step 2.

1.  Install the Datadog Browser SDK.

    <Tabs>
    <TabItem value="cdn-async" label="HTML head script (async)">
        Add this to the `<head>` of every page. The SDK loads in the background and does not delay the page. Errors and calls that happen before it has loaded can be missed.

        ```html
        <script>
          (function (h, o, u, n, d) {
            h = h[d] = h[d] || { q: [], onReady: function (c) { h.q.push(c); } };
            d = o.createElement(u); d.async = 1; d.src = n; d.crossOrigin = "";
            n = o.getElementsByTagName(u)[0]; n.parentNode.insertBefore(d, n);
          })(window, document, "script", "https://www.datadoghq-browser-agent.com/us1/v7/datadog-rum.js", "DD_RUM");

          window.DD_RUM.onReady(function () {
            window.DD_RUM.init({
              applicationId: "<application_id>",
              clientToken: "<client_token>",
              site: "datadoghq.com",
              service: "<app_name>",
              env: "<env>",
              version: "<app_version>",
              sessionSampleRate: 100,
              sessionReplaySampleRate: 0,
              defaultPrivacyLevel: "mask-user-input",

              // Send data to CubeAPM
              proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
              remoteConfiguration: { id: "<app_name>" },
              remoteConfigurationProxy: "https://<domain_of_cubeapm_server>/datadog/browser/config?service=<app_name>&env=<env>&dd-api-key=<client_token>",
            });
          });
        </script>
        ```
    </TabItem>
    <TabItem value="cdn-sync" label="HTML head script (sync)">
        Add this to the `<head>` of every page, before any other script. The SDK loads first, so nothing is missed, but the page waits for it.

        ```html
        <script
          src="https://www.datadoghq-browser-agent.com/us1/v7/datadog-rum.js"
          type="text/javascript"
          crossorigin
        ></script>
        <script>
          window.DD_RUM &&
            window.DD_RUM.init({
              applicationId: "<application_id>",
              clientToken: "<client_token>",
              site: "datadoghq.com",
              service: "<app_name>",
              env: "<env>",
              version: "<app_version>",
              sessionSampleRate: 100,
              sessionReplaySampleRate: 0,
              defaultPrivacyLevel: "mask-user-input",

              // Send data to CubeAPM
              proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
              remoteConfiguration: { id: "<app_name>" },
              remoteConfigurationProxy: "https://<domain_of_cubeapm_server>/datadog/browser/config?service=<app_name>&env=<env>&dd-api-key=<client_token>",
            });
        </script>
        ```
    </TabItem>
    <TabItem value="npm" label="npm">
        Install the package.

        ```shell
        npm install @datadog/browser-rum
        ```

        Initialize it as early as possible in your application's entry file.

        ```javascript
        import { datadogRum } from "@datadog/browser-rum";

        datadogRum.init({
          applicationId: "<application_id>",
          clientToken: "<client_token>",
          site: "datadoghq.com",
          service: "<app_name>",
          env: "<env>",
          version: "<app_version>",
          sessionSampleRate: 100,
          sessionReplaySampleRate: 0,
          defaultPrivacyLevel: "mask-user-input",

          // Send data to CubeAPM
          proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
          remoteConfiguration: { id: "<app_name>" },
          remoteConfigurationProxy: "https://<domain_of_cubeapm_server>/datadog/browser/config?service=<app_name>&env=<env>&dd-api-key=<client_token>",
        });
        ```
    </TabItem>
    </Tabs>

    Ref: https://docs.datadoghq.com/real_user_monitoring/setup/install/?platform=browser

1.  Configure the SDK in its `init` call.

    ```javascript
    applicationId: "<application_id>",
    clientToken: "<client_token>",
    service: "<app_name>",
    // optional settings
    env: "<env>",
    version: "<app_version>",
    ```

    With a single CubeAPM account, `applicationId` and `clientToken` can be any non-empty value. `site` has no effect when `proxy` is set.

1.  Configure the SDK to send data to CubeAPM. Add the `proxy` and `remoteConfiguration` options to the `init` call.

    ```javascript
    window.DD_RUM.init({
      // ...
      // highlight-start
      // Send data to CubeAPM
      proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
      remoteConfiguration: { id: "<app_name>" },
      remoteConfigurationProxy: "https://<domain_of_cubeapm_server>/datadog/browser/config?service=<app_name>&env=<env>&dd-api-key=<client_token>",
      // highlight-end
    });
    ```

    The SDK takes various configuration options from CubeAPM if you add `remoteConfiguration` and `remoteConfigurationProxy` options to your `DD_RUM.init` or `datadogRum.init` call. This needs SDK 7.2.0 or later. Without them, the configuration in `init` applies.

    The SDK starts at once and gets the rates in the background, for use from the next page load:

    - The first page load of a new visitor uses the rates in `init`. Later page loads use the rates from CubeAPM. So set the rates in `init` to what a first page load should use, for example `sessionReplaySampleRate: 0`.
    - A change in CubeAPM applies from the second page load after it. The first one still uses the old rates and gets the new ones.
    - If CubeAPM cannot be reached, the SDK uses the last rates it got, or the ones in `init`.

1.  (Optional) Send browser logs.

    Datadog has two separate packages for the browser. `@datadog/browser-rum` (`datadog-rum.js`) sends page views, AJAX calls, errors and session replay. `@datadog/browser-logs` (`datadog-logs.js`) sends logs only, and does not include the first one. If you also want logs, add it as well, next to the SDK from step 1 and not in place of it. See https://docs.datadoghq.com/logs/log_collection/javascript/.

    <Tabs>
    <TabItem value="cdn-async" label="HTML head script (async)">
        ```html
        <script>
          (function (h, o, u, n, d) {
            h = h[d] = h[d] || { q: [], onReady: function (c) { h.q.push(c); } };
            d = o.createElement(u); d.async = 1; d.src = n; d.crossOrigin = "";
            n = o.getElementsByTagName(u)[0]; n.parentNode.insertBefore(d, n);
          })(window, document, "script", "https://www.datadoghq-browser-agent.com/us1/v7/datadog-logs.js", "DD_LOGS");

          window.DD_LOGS.onReady(function () {
            window.DD_LOGS.init({
              clientToken: "<client_token>",
              site: "datadoghq.com",
              service: "<app_name>",
              env: "<env>",
              forwardErrorsToLogs: true,
              sessionSampleRate: 100,

              // Send data to CubeAPM
              proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
            });
          });
        </script>
        ```
    </TabItem>
    <TabItem value="cdn-sync" label="HTML head script (sync)">
        ```html
        <script
          src="https://www.datadoghq-browser-agent.com/us1/v7/datadog-logs.js"
          type="text/javascript"
          crossorigin
        ></script>
        <script>
          window.DD_LOGS &&
            window.DD_LOGS.init({
              clientToken: "<client_token>",
              site: "datadoghq.com",
              service: "<app_name>",
              env: "<env>",
              forwardErrorsToLogs: true,
              sessionSampleRate: 100,

              // Send data to CubeAPM
              proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
            });
        </script>
        ```
    </TabItem>
    <TabItem value="npm" label="npm">
        ```shell
        npm install @datadog/browser-logs
        ```

        ```javascript
        import { datadogLogs } from "@datadog/browser-logs";

        datadogLogs.init({
          clientToken: "<client_token>",
          site: "datadoghq.com",
          service: "<app_name>",
          env: "<env>",
          forwardErrorsToLogs: true,
          sessionSampleRate: 100,

          // Send data to CubeAPM
          proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
        });
        ```
    </TabItem>
    </Tabs>

1.  Open your site, click around, and check the **Browser** page in CubeAPM. Data appears within a minute or two. Web vitals of a page appear after the user leaves it, which can take more than 6 minutes when the tab is closed.

:::info
Datadog's CDN serves major versions only (`/v7/`), so the script updates itself within v7. To stay on one exact version, use npm.
:::

## Service, environment and account

| In CubeAPM  | Set with                                                                                                                                                                       |
| :---------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Service     | `service`. Shows as `UNSET` if the SDK sends none.                                                                                                                             |
| Environment | `env`. Shows as `UNSET` if not set.                                                                                                                                            |
| Account     | `clientToken`. For [multiple accounts](/configure/accounts), set it to a key registered at **Admin → Accounts → License keys**. See [Routing telemetry](/configure/accounts/routing). |
| User        | `setUser({ id: "<user_id>" })`. The id is shown in the session list and can be searched as `enduser.id`.                                                                       |

## SDK options

| Option                                                   | Effect in CubeAPM                                                                                                                    |
| :------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| `proxy`                                                  | Required. Must be a string ending in `/datadog/browser`. The function form of `proxy` is not supported.                               |
| `sessionSampleRate`                                      | Share of sessions that send data, in percent. Sampling is done by the SDK in the browser. Can be [set from CubeAPM](./browser.md#agent-configuration). |
| `sessionReplaySampleRate`, `startSessionReplayRecording` | Turn on session replay. See [Session replay](#session-replay).                                                                       |
| `trackResources`                                         | Needed for AJAX data (`xhr` and `fetch` calls).                                                                                      |
| `trackUserInteractions`                                  | Needed for frustration signals (rage, dead and error clicks).                                                                        |
| `allowedTracingUrls`                                     | Links AJAX calls to backend traces. See [Connect to backend traces](#connect-to-backend-traces).                                     |
| `remoteConfiguration`, `remoteConfigurationProxy`        | Take the sample rates from CubeAPM. See [Agent configuration](./browser.md#agent-configuration).                                     |
| `beforeSend`                                             | Runs in the browser before data is sent. Use it to change or drop events.                                                            |
| `compressIntakeRequests`                                 | Supported.                                                                                                                           |
| `betaEnableViewUpdates`                                  | Not supported. It is off by default when `proxy` is set. Leave it off.                                                               |

## Session replay

Session replay needs SDK v7. We recommend 7.22 or later.

Set `sessionReplaySampleRate` to the percentage of sessions to record. It applies to the sessions already picked by `sessionSampleRate`. For example, `sessionSampleRate: 50` with `sessionReplaySampleRate: 20` records 10% of all sessions. The default is `0`, which records nothing. You can also set both rates from CubeAPM, without a new release of your site. See [Agent configuration](./browser.md#agent-configuration).

To start recording only at some point, such as after the user logs in, keep the sample rate above `0`, set `startSessionReplayRecordingManually: true` and call:

```javascript
// Records if the session was sampled for replay
window.DD_RUM.startSessionReplayRecording();

// Records even if the session was not sampled for replay
window.DD_RUM.startSessionReplayRecording({ force: true });
```

### Privacy

Masking is done by the SDK in the browser, before any data is sent to CubeAPM.

| `defaultPrivacyLevel` | Effect                                                                  |
| :-------------------- | :---------------------------------------------------------------------- |
| `mask`                | Masks all text, form fields, images and links.                          |
| `mask-user-input`     | Masks form fields. Other text is recorded.                              |
| `allow`               | Records everything except inputs such as passwords, emails and phone numbers. |

Set the level explicitly instead of relying on the SDK's default. To change it for a part of the page, add an attribute or a class to the element:

| Attribute                           | Class                        | Effect                                    |
| :---------------------------------- | :--------------------------- | :---------------------------------------- |
| `data-dd-privacy="mask"`            | `dd-privacy-mask`            | Masks the element.                        |
| `data-dd-privacy="mask-user-input"` | `dd-privacy-mask-user-input` | Masks form fields in the element.         |
| `data-dd-privacy="hidden"`          | `dd-privacy-hidden`          | Replaces the element with an empty box.   |
| `data-dd-privacy="allow"`           | `dd-privacy-allow`           | Records the element.                      |

## Connect to backend traces

If your backend services send traces to CubeAPM, set `allowedTracingUrls` so that the SDK adds trace headers to your API calls:

```javascript
datadogRum.init({
  // ...
  allowedTracingUrls: [
    { match: "https://api.yourdomain.com", propagatorTypes: ["tracecontext"] },
  ],
  propagateTraceBaggage: false,
});
```

The AJAX call then appears in the same trace as the backend request.

- `tracecontext` sends the `traceparent` and `tracestate` headers, which OpenTelemetry and recent Datadog tracers read. Use `datadog` for tracers that read only `x-datadog-*` headers.
- If the API is on another origin than your site, its CORS configuration must allow these headers. Otherwise the browser blocks the API calls. Check this before turning tracing on in production.
- `propagateTraceBaggage: false` stops SDK v7 from also sending a `baggage` header, which the API would have to allow too.

## Content Security Policy

If your site sends a `Content-Security-Policy` header, allow the following:

| Directive     | Value                                                                              |
| :------------ | :--------------------------------------------------------------------------------- |
| `connect-src` | `https://<domain_of_cubeapm_server>`                                                    |
| `script-src`  | `https://www.datadoghq-browser-agent.com`, if you load the SDK from Datadog's CDN  |
| `worker-src`  | `blob:`, for session replay and `compressIntakeRequests`                           |

## Host the SDK on your own site

With your own copy of the SDK, the version is pinned, ad blockers that block Datadog's CDN do not stop the download, and the CSP needs no other host than CubeAPM.

1.  Get one exact version of the two packages:

    ```shell
    npm pack @datadog/browser-rum@7.22.0 @datadog/browser-worker@7.22.0
    ```

1.  Unpack them. From the `bundle` folder of `browser-rum`, copy `datadog-rum.js` and the `chunks` folder next to each other to your site. From the `bundle` folder of `browser-worker`, copy `worker.js`.

1.  In the tag, replace the CDN URL with the URL of your `datadog-rum.js`, for example `/datadog/datadog-rum.js`, and add the worker to `init`:

    ```javascript
    workerUrl: "/datadog/worker.js",
    ```

    The worker must be on the same origin as your pages. With `workerUrl`, the CSP needs `worker-src 'self'` instead of `blob:`.

If your CSP uses a nonce with `'strict-dynamic'`, only the tag manager's own script needs the nonce. The scripts it adds are then trusted.

## Find the sessions of a user

Call `setUser` in your login code. Do it when the login succeeds, and on page load if the user is already logged in:

```javascript
if (window.DD_RUM) {
  window.DD_RUM.onReady(function () {
    window.DD_RUM.setUser({ id: "<user_id>" });
  });
}
```

On logout, call `clearUser()` in the same way, so that the next user of the browser is not mixed up with this one.

In **Browser → Session Replay**, search for `enduser.id:<user_id>`. What the user types in the login form stays masked in the recording. To also find failed logins, call `setUser` when the user submits the form, with the same id.

## Things to know

- SDK v7 needs Chrome 80, Firefox 78, Safari 14 or later. Older browsers need v6 or earlier, which has no session replay in CubeAPM. Check [Datadog's upgrade guide](https://docs.datadoghq.com/real_user_monitoring/guide/browser-sdk-upgrade/) for the version you use.
- The client token is visible to anyone who opens your site. Datadog client tokens are made for this. API keys and application keys are not, so never put one in the page. See [Datadog's page on keys and tokens](https://docs.datadoghq.com/account_management/api-app-keys/).
- With multiple accounts, use a license key for `clientToken` that is used for this site only. If someone misuses it, you can then revoke it without affecting your backend agents.
- `mask-user-input`, the level in the examples above, records all text on the page other than form fields. This can include names, addresses and order details. Use `mask`, or mask those elements, and watch a recording of your own before you turn on session replay for your users. Data that was recorded unmasked cannot be masked later.
- CubeAPM stores the full page URL, with its query string, and everything you pass to `setUser()`, such as a name or an email. Use an internal id for `id`, and leave out what you do not need. Do not put secrets in URLs.
- List only your own sites in `collector.dd.cors.origins`. It is not access control: browsers enforce it, and CubeAPM does not reject data because of its origin.

## Troubleshooting

Open your browser's developer tools and look at the requests to `/datadog/browser` in the Network tab.

| What you see                                           | Cause                                                                                                                                       |
| :----------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| No requests                                            | The SDK did not start, the session was not sampled, or an ad blocker stopped it. Check the console for errors.                              |
| CORS error, or status `0`                              | The site's origin is not in `collector.dd.cors.origins`, or the request did not reach the ingest port.                                      |
| Status `404`                                           | The SDK sent a data type that CubeAPM does not accept, such as profiles.                                                                    |
| Status `400`                                           | The `proxy` option is a function or has an extra path after `/datadog/browser`, the body could not be read, or a replay segment is over 1.4 MB compressed. |
| Status `200` with an HTML page                         | The request went to the CubeAPM UI port instead of the ingest port. The SDK treats it as sent, so no data arrives.                          |
| Status `403` with an HTML body                         | Your load balancer or firewall blocked the request before it reached CubeAPM.                                                               |
| Data arrives, but no session replay                    | `sessionReplaySampleRate` is `0` or not set, the **Replay sample rate** [saved in CubeAPM](./browser.md#agent-configuration) is `0`, the SDK is older than v7, or `crossorigin` is missing from the CDN script tag. |
| Console says `Recorder failed to start`                | The recorder file could not be loaded. Check `script-src` and the `crossorigin` attribute.                                                  |
| Rates set in CubeAPM are not used                      | The SDK is older than 7.2.0, `service` or `env` in `remoteConfigurationProxy` is different from the one in CubeAPM, or `dd-api-key` belongs to another account. Changes apply from the second page load. |
| Console says `Error fetching the remote configuration` | The request to `/datadog/browser/config` failed. Check the URL, and `collector.dd.cors.origins`.  |
| Replay plays, but images or fonts are missing          | They could not be loaded from your site.                                                 |

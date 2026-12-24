---
id: datadog
title: "Datadog"
slug: /instrumentation/browser/datadog
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

CubeAPM accepts data from the Datadog Browser SDK, including session replay. The SDK sends its data to CubeAPM through its `proxy` option. The data shows up on the **Browser** page of CubeAPM.

## Prerequisites

- Datadog Browser SDK v5, v6 or v7. Session replay needs v7. See [tested versions](#tested-versions).
- The CubeAPM ingest port (`3130` by default) must be reachable from your users' browsers, over HTTPS if your site uses HTTPS. In most setups this means a public domain on your load balancer that forwards to port `3130`. The examples below call it `<domain_of_cubeapm_server>`. The SDK sends everything to a single path, `/datadog/browser`.

## Installation

Following are the steps to install the Datadog Browser SDK and connect it with CubeAPM. If the SDK is already installed on your site, you can jump to step 3.

1.  Follow this link to install the Datadog Browser SDK: https://docs.datadoghq.com/real_user_monitoring/setup/install/?platform=browser.

    You can also use one of the following. They are complete, so they already include steps 2 and 3.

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
              env: "myenv",
              version: "1.2.3",
              sessionSampleRate: 100,
              sessionReplaySampleRate: 100,
              defaultPrivacyLevel: "mask-user-input",

              // Send data to CubeAPM
              proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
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
              env: "myenv",
              version: "1.2.3",
              sessionSampleRate: 100,
              sessionReplaySampleRate: 100,
              defaultPrivacyLevel: "mask-user-input",

              // Send data to CubeAPM
              proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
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
          env: "myenv",
          version: "1.2.3",
          sessionSampleRate: 100,
          sessionReplaySampleRate: 100,
          defaultPrivacyLevel: "mask-user-input",

          // Send data to CubeAPM
          proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
        });
        ```
    </TabItem>
    <TabItem value="production" label="Production (optimized recording)">
        This tag is for a production site with a strict `Content-Security-Policy`, API calls to its own backend, and a login. It records every session, but pauses the recording when nobody uses the page, so that less replay data is sent and stored. Paste it into a tag manager, such as a Custom HTML tag in Google Tag Manager that fires once on every page, as early as possible. It also works in the `<head>` of your pages. It is tested with SDK 7.22.0 in Chromium.

        ```html
        <script>
          (function (h, o, u, n, d) {
            h = h[d] = h[d] || { q: [], onReady: function (c) { h.q.push(c); } };
            d = o.createElement(u); d.async = 1; d.src = n;
            d.crossOrigin = "anonymous"; // session replay does not start without this
            n = o.getElementsByTagName(u)[0]; n.parentNode.insertBefore(d, n);
          })(window, document, "script", "https://www.datadoghq-browser-agent.com/us1/v7/datadog-rum.js", "DD_RUM");

          window.DD_RUM.onReady(function () {
            var IDLE_MS = 5 * 60 * 1000; // pause the recording after this long without input; 0 = never
            var HIDDEN_MS = 60 * 1000; // pause it this long after the tab goes to the background; 0 = never
            var START_DELAY_MS = 0; // record only visits longer than this; 0 = record from the start

            // The start delay counts once per tab, not on every page
            var visitStart = Date.now();
            try {
              visitStart = Number(sessionStorage.getItem("replay_visit_start")) || visitStart;
              sessionStorage.setItem("replay_visit_start", String(visitStart));
            } catch (e) {}
            var wait = Math.max(0, START_DELAY_MS - (Date.now() - visitStart));

            window.DD_RUM.init({
              applicationId: "<application_id>",
              clientToken: "<client_token>",
              proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
              service: "<app_name>",
              env: "myenv",

              sessionSampleRate: 100,
              sessionReplaySampleRate: 100,
              startSessionReplayRecordingManually: wait > 0,
              defaultPrivacyLevel: "mask-user-input",

              compressIntakeRequests: true,
              storeContextsAcrossPages: true,
              useSecureSessionCookie: true,
              silentMultipleInit: true,
              telemetrySampleRate: 0,

              // Only your own APIs. Their CORS must allow the traceparent and tracestate headers.
              allowedTracingUrls: [
                { match: "https://api.yourdomain.com/", propagatorTypes: ["tracecontext"] },
              ],
              propagateTraceBaggage: false,

              // Replace the values of these URL parameters before anything is sent
              beforeSend: function (event) {
                var secrets = /([?&](token|email|phone)=)[^&#]*/gi;
                if (event.view.url) event.view.url = event.view.url.replace(secrets, "$1x");
                if (event.view.referrer) event.view.referrer = event.view.referrer.replace(secrets, "$1x");
                if (event.resource && event.resource.url) event.resource.url = event.resource.url.replace(secrets, "$1x");
                return true;
              },
            });

            // Pause the recording when nobody uses the page, and resume it on the next input
            var paused = wait > 0, lastInput = 0, idleTimer, hiddenTimer;
            function pause() {
              if (paused) return;
              paused = true;
              window.DD_RUM.stopSessionReplayRecording();
            }
            function armIdle() {
              clearTimeout(idleTimer);
              if (IDLE_MS > 0) idleTimer = setTimeout(pause, IDLE_MS);
            }
            function active() {
              var now = Date.now();
              if (document.visibilityState !== "visible" || now - lastInput < 1000 || now - visitStart < START_DELAY_MS) return;
              lastInput = now;
              if (paused) {
                paused = false;
                window.DD_RUM.startSessionReplayRecording();
              }
              armIdle();
            }
            ["click", "keydown", "scroll", "touchstart", "mousemove"].forEach(function (name) {
              window.addEventListener(name, active, { capture: true, passive: true });
            });
            document.addEventListener("visibilitychange", function () {
              clearTimeout(hiddenTimer);
              if (document.visibilityState === "visible") active();
              else if (HIDDEN_MS > 0) hiddenTimer = setTimeout(pause, HIDDEN_MS);
            });
            if (wait > 0) setTimeout(active, wait);
            else armIdle();
          });
        </script>
        ```

        | Setting                    | Why                                                                                                                                                                                                 |
        | :------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
        | `IDLE_MS`                  | Without it, a page that stays open and visible can be recorded for up to 4 hours, even if nobody uses it. While paused, no replay data is sent. Trade-off: the replay has a gap if the user only watches or reads for more than 5 minutes. On the next input the SDK sends a full copy of the page again, so do not set this very low. |
        | `HIDDEN_MS`                | Without it, a tab in the background can be recorded for about 15 more minutes. The recording resumes when the user comes back to the tab.                                                                                                     |
        | `START_DELAY_MS`           | Off by default. For example, `10 * 1000` stores no replay for visits shorter than 10 seconds. Trade-off: the first 10 seconds of every other visit are missing too.                                  |
        | `crossOrigin`              | The SDK loads its recorder as a second file. Without `crossOrigin`, the browser cannot find that file when the SDK comes from another origin. Page views still arrive, but session replay never starts. |
        | `compressIntakeRequests`   | Compresses page views, AJAX calls and errors before they are sent. In our test they took about half the upload size. Session replay is always compressed.                                                                                                                        |
        | `storeContextsAcrossPages` | Keeps the user set with `setUser()` when the browser loads the next page.                                                                                                                           |
        | `useSecureSessionCookie`   | The session cookie is used over HTTPS only. Remove this line if a part of your site uses HTTP, because the SDK does not send data from there.                                                        |
        | `silentMultipleInit`       | No console error if the tag runs twice on a page.                                                                                                                                                   |
        | `telemetrySampleRate: 0`   | Turns off data about the SDK itself, which CubeAPM does not store.                                                                                                                                  |
        | `allowedTracingUrls`       | A string matches every URL that starts with it. Do not add hosts of other companies, such as analytics or payment services. If their CORS configuration does not allow the trace headers, the browser blocks the calls. |
        | Sample rates               | To change `sessionSampleRate` and `sessionReplaySampleRate` later without editing the tag, [set them from CubeAPM](./browser.md#agent-configuration).                                                       |
        | `beforeSend`               | Replace `token`, `email` and `phone` with the names of the parameters that your site uses.                                                                                                          |

        Page views, AJAX calls and errors are still sent while the recording is paused.

        If you do not need the pause, remove the three numbers, the start delay part, `startSessionReplayRecordingManually` and everything after `init`.
    </TabItem>
    </Tabs>

1.  Configure the SDK in its `init` call.

    ```javascript
    applicationId: "<application_id>",
    clientToken: "<client_token>",
    service: "<app_name>",
    // optional settings
    env: "myenv",
    version: "1.2.3",
    ```

    With a single CubeAPM account, `applicationId` and `clientToken` can be any non-empty value. `site` has no effect when `proxy` is set.

1.  Configure the SDK to send data to CubeAPM. Add the `proxy` option to the `init` call.

    ```javascript
    window.DD_RUM.init({
      // ...
      // highlight-start
      // Send data to CubeAPM
      proxy: "https://<domain_of_cubeapm_server>/datadog/browser",
      // highlight-end
    });
    ```

1.  (Optional) Send browser logs.

    Datadog has two separate packages for the browser. `@datadog/browser-rum` (`datadog-rum.js`) sends page views, AJAX calls, errors and session replay. `@datadog/browser-logs` (`datadog-logs.js`) sends logs only, and does not include the first one. If you also want logs, add it as well, next to the SDK from step 1 and not in place of it. See https://docs.datadoghq.com/logs/log_collection/javascript/.

    CubeAPM stores these logs only after you turn on **Logs** for the service. See [Agent configuration](./browser.md#agent-configuration).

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
              env: "myenv",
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
              env: "myenv",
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
          env: "myenv",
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

For where to find the recordings, how long they are kept and what does not replay, see [Session replay](./browser.md#session-replay).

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

## What is collected

| Datadog event                                     | In CubeAPM                                                                                                                                      |
| :------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| View                                              | **Browser → Page Views** and **Web Vitals** (LCP, INP, CLS)                                                                                     |
| Resource of type `xhr` or `fetch`                 | **Browser → Ajax Calls**, with count, duration and status. Failed and traced calls are also kept as traces. Failed calls show in **Errors → Ajax**. |
| Error from the page, or sent with `addError`      | **Browser → Errors → Script**, with message and stack trace                                                                                     |
| Session replay                                    | **Browser → Session Replay**                                                                                                                    |
| Error from `console.error` or a browser report    | **Logs**, with level `error`                                                                                                                    |
| Custom action (`addAction`) and frustrated clicks | **Logs**, with `event.domain` set to `browser.action`                                                                                           |
| Logs from `@datadog/browser-logs`                 | **Logs**, if [turned on](./browser.md#agent-configuration). The log status becomes the level.                                                   |

Other resources (images, scripts, style sheets, fonts), long tasks and ordinary clicks are not stored as events. Clicks are visible in session replay.

To group page URLs or see original source code in stack traces, open the settings button on the **Browser** page and use **Path Patterns** and **Source Maps**.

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

## CubeAPM configuration

All of these are optional.

```shell
# Comma separated list of origins allowed to send Datadog browser SDK data and read the sample rates.
# Default is "*", which allows all origins.
collector.dd.cors.origins=https://www.yourdomain.com,https://app.yourdomain.com

# Session replay retention period. Must be at least 24h.
replay.retention=168h
```

Each origin must match exactly, including the scheme and the port if any. Wildcards such as `https://*.yourdomain.com` do not work.

## Tested versions

The following versions are tested against CubeAPM. Versions in between are expected to work the same way.

| Major | Page views, AJAX, errors and logs              | Session replay         |
| :---- | :--------------------------------------------- | :--------------------- |
| v7    | 7.0.0, 7.6.1, 7.13.0, 7.19.0, 7.20.0, 7.22.0   | 7.19.0, 7.21.0, 7.22.0 |
| v6    | 6.25.4, 6.29.0, 6.33.0                         | Not supported          |
| v5    | 5.35.1                                         | Not supported          |

## Things to know

- SDK v7 needs Chrome 80, Firefox 78, Safari 14 or later. Older browsers need v6 or earlier, which has no session replay in CubeAPM. Check [Datadog's upgrade guide](https://docs.datadoghq.com/real_user_monitoring/guide/browser-sdk-upgrade/) for the version you use.
- The client token is visible to anyone who opens your site. Datadog client tokens are made for this. API keys and application keys are not, so never put one in the page. See [Datadog's page on keys and tokens](https://docs.datadoghq.com/account_management/api-app-keys/).
- With multiple accounts, use a license key for `clientToken` that is used for this site only. If someone misuses it, you can then revoke it without affecting your backend agents.
- `mask-user-input`, the level in the examples above, records all text on the page other than form fields. This can include names, addresses and order details. Use `mask`, or mask those elements, and watch a recording of your own before you turn on session replay for your users. Data that was recorded unmasked cannot be masked later.
- CubeAPM stores the full page URL, with its query string, and everything you pass to `setUser()`, such as a name or an email. Use an internal id for `id`, and leave out what you do not need. Do not put secrets in URLs. If you cannot avoid it, remove them with `beforeSend`, as in the **Production** tab of [Installation](#installation).
- List only your own sites in `collector.dd.cors.origins`. It is not access control: browsers enforce it, and CubeAPM does not reject data because of its origin.

## Troubleshooting

Open your browser's developer tools and look at the requests to `/datadog/browser` in the Network tab.

| What you see                                           | Cause                                                                                                                                       |
| :----------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| Status `202`                                           | CubeAPM accepted the data.                                                                                                                  |
| No requests                                            | The SDK did not start, the session was not sampled, or an ad blocker stopped it. Check the console for errors.                              |
| CORS error, or status `0`                              | The site's origin is not in `collector.dd.cors.origins`, or the request did not reach the ingest port.                                      |
| Status `404`                                           | The SDK sent a data type that CubeAPM does not accept, such as profiles.                                                                    |
| Status `400`                                           | The `proxy` option is a function or has an extra path after `/datadog/browser`, the body could not be read, or a replay segment is over 1.4 MB compressed. |
| Status `429`                                           | CubeAPM's disk is almost full, so it does not accept session replay.                                                                        |
| Status `503`                                           | CubeAPM is starting or overloaded. The SDK retries.                                                                                         |
| Status `200` with an HTML page                         | The request went to the CubeAPM UI port instead of the ingest port. The SDK treats it as sent, so no data arrives.                          |
| Status `403` with an HTML body                         | Your load balancer or firewall blocked the request before it reached CubeAPM.                                                               |
| Data arrives, but no session replay                    | `sessionReplaySampleRate` is `0` or not set, the **Replay sample rate** [saved in CubeAPM](./browser.md#agent-configuration) is `0`, the SDK is older than v7, or `crossorigin` is missing from the CDN script tag. |
| Console says `Recorder failed to start`                | The recorder file could not be loaded. Check `script-src` and the `crossorigin` attribute.                                                  |
| Rates set in CubeAPM are not used                      | The SDK is older than 7.2.0, `service` or `env` in `remoteConfigurationProxy` is different from the one in CubeAPM, or `dd-api-key` belongs to another account. Changes apply from the second page load. |
| Logs are sent with status `202`, but are not in **Logs** | **Logs** is off for the service in [Agent configuration](./browser.md#agent-configuration), which is the default.                         |
| Console says `Error fetching the remote configuration` | The request to `/datadog/browser/config` failed. Check the URL, and `collector.dd.cors.origins`. With `remoteConfigurationId`, RUM does not start on that page. |
| Replay plays, but images or fonts are missing          | They could not be loaded from your site. See [What does not replay](./browser.md#what-does-not-replay).                                                 |

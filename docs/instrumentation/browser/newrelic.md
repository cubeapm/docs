---
id: newrelic
title: "New Relic"
slug: /instrumentation/browser/newrelic
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Prerequisites

- New Relic browser agent of type **Pro + SPA**. The Lite and Pro types do not send everything the **Browser** page needs.
- The CubeAPM ingest port (`3130` by default) must be reachable from your users' browsers over HTTPS on port 443. In most setups this means a public domain on your load balancer that forwards to port `3130` of CubeAPM. The examples below call it `<domain_of_cubeapm_server>`.
- If the load balancer filters by path, allow `/1/*`, `/events/*`, `/jserrors/*`, `/ins/*` and `/browser/*`.

## Installation

Following are the steps to install the New Relic browser agent and connect it with CubeAPM. If the agent is already installed on your site, you can jump to step 2.

1.  Install the New Relic browser agent.

    <Tabs>
    <TabItem value="head" label="HTML head script">
        Add this to the `<head>` of every page, before any other script but after `<meta charset>`.

        ```html
        <script type="text/javascript">
          window.NREUM || (NREUM = {});
          NREUM.init = {
            feature_flags:['ajax_metrics_deny_list'],
            distributed_tracing: { enabled: true },
            privacy: { cookies_enabled: true },
            session_replay: {
              enabled: true,
              mask_all_inputs: true,
              mask_text_selector: "*",
            },
          };
          NREUM.loader_config = {
            accountID: "1",
            trustKey: "1",
            agentID: "1",
            licenseKey: "<license_key>",
            applicationID: "<app_name>%3B<environment_name>",
          };
          NREUM.info = {
            // Send data to CubeAPM. Hostname only, without https://
            beacon: "<domain_of_cubeapm_server>",
            errorBeacon: "<domain_of_cubeapm_server>",
            licenseKey: "<license_key>",
            applicationID: "<app_name>%3B<environment_name>",
            sa: 1,
          };
        </script>
        <script src="https://js-agent.newrelic.com/nr-loader-spa-1.325.0.min.js"></script>
        ```
    </TabItem>
    <TabItem value="npm" label="npm">
        Install the package.

        ```shell
        npm install @newrelic/browser-agent
        ```

        Create the agent on the first lines of your application's entry file, before other code runs.

        ```javascript
        import { BrowserAgent } from "@newrelic/browser-agent/loaders/browser-agent";

        const agent = new BrowserAgent({
          init: {
            feature_flags:['ajax_metrics_deny_list'],
            distributed_tracing: { enabled: true },
            privacy: { cookies_enabled: true },
            session_replay: {
              enabled: true,
              mask_all_inputs: true,
              mask_text_selector: "*",
            },
          },
          loader_config: {
            accountID: "1",
            trustKey: "1",
            agentID: "1",
            licenseKey: "<license_key>",
            applicationID: "<app_name>%3B<environment_name>",
          },
          info: {
            // Send data to CubeAPM. Hostname only, without https://
            beacon: "<domain_of_cubeapm_server>",
            errorBeacon: "<domain_of_cubeapm_server>",
            licenseKey: "<license_key>",
            applicationID: "<app_name>%3B<environment_name>",
            sa: 1,
          },
        });
        ```

        Use the returned `agent` object where New Relic's documentation uses the global `newrelic` object, for example `agent.setUserId("<user_id>")`.
    </TabItem>
    </Tabs>

1.  Configure the agent. Set the same values in `NREUM.loader_config` and `NREUM.info` (`loader_config` and `info` with npm).

    ```javascript
    licenseKey: "<license_key>",
    applicationID: "<app_name>%3B<environment_name>",
    ```

    With a single CubeAPM account, `licenseKey` can be any non-empty value without spaces or slashes, such as `NRJS-123456789abcdef0123`. See [Service, environment and account](#service-environment-and-account).

1.  Configure the agent to send data to CubeAPM.

    ```javascript
    NREUM.info = {
      // keep the other values as they are
      // highlight-start
      // Send data to CubeAPM. Hostname only, without https://
      beacon: "<domain_of_cubeapm_server>",
      errorBeacon: "<domain_of_cubeapm_server>",
      // highlight-end
    };
    ```

    If the snippet sets `NREUM.init.proxy.beacon`, change it as well. It takes priority over `errorBeacon`.

    Also set `applicationID` as in step 2.

1.  Open your site, click around, and check the **Browser** page in CubeAPM. The agent sends data every 30 seconds, so allow a minute or two.

## Service, environment and account

| In CubeAPM  | Set with                                                                                                                                                                                      |
| :---------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Service     | The part of `applicationID` before `%3B`                                                                                                                                                      |
| Environment | The part of `applicationID` after `%3B`. Shows as `UNSET` if left out.                                                                                                                        |
| Account     | `licenseKey`. For [multiple accounts](/configure/accounts), set it to a key registered at **Admin → Accounts → License keys**. See [Routing telemetry](/configure/accounts/routing).          |
| User        | `newrelic.setUserId("<user_id>")`. The id is shown in the session list and can be searched as `enduser.id`.                                                                                   |

`%3B` is a URL-encoded semicolon. For example, `applicationID: "web-shop%3Bproduction"` is the service `web-shop` in the environment `production`. Do not write a plain `;`. The service and environment are then lost and show as `UNSET`.

Set the same `applicationID` and `licenseKey` in `info` and `loader_config`.

## Session replay

Session replay needs two settings: `init.session_replay.enabled` set to `true` in the agent, and a replay sample rate above `0` in CubeAPM. See [Agent configuration](./browser.md#agent-configuration). It also needs `privacy.cookies_enabled` and `session_trace.enabled`, which are both on by default.

CubeAPM records no sessions until a replay sample rate is saved for the service. Page views, AJAX calls, errors and web vitals are still sent for all sessions. The agent's own `sampling_rate` and `error_sampling_rate` settings have no effect: current agents do not read them from the page.

### Privacy

Masking is done by the agent in the browser, before any data is sent to CubeAPM. By default the agent masks all text and all form fields.

| Setting in `session_replay` | Default | Effect                                                                                                       |
| :-------------------------- | :------ | :----------------------------------------------------------------------------------------------------------- |
| `mask_text_selector`        | `"*"`   | CSS selector of the elements whose text is masked. Set it to `""` to record text.                            |
| `mask_all_inputs`           | `true`  | Masks the values of all form fields. Password fields are masked even when this is `false`.                   |
| `mask_input_options`        |         | Masks only some types of form fields when `mask_all_inputs` is `false`, for example `{ email: true, tel: true }`. |
| `block_selector`            |         | CSS selector of the elements to leave out of the recording.                                                  |

You can also mark elements in your HTML:

| Class or attribute              | Effect                                                    |
| :------------------------------ | :-------------------------------------------------------- |
| `nr-mask`, `data-nr-mask`       | Masks the text of the element.                            |
| `nr-unmask`, `data-nr-unmask`   | Shows the text of the element when all text is masked.    |
| `nr-block`, `data-nr-block`     | Replaces the element with an empty box.                   |
| `nr-ignore`                     | Does not record what is typed in the form field.          |

Leave `inline_images` and `collect_fonts` off, which is the default. They make the recording larger, and the agent stops recording a session when one upload is over 1 MB compressed.

## Connect to backend traces

With `distributed_tracing.enabled`, the agent adds trace headers to API calls on the same origin as your site. The AJAX call then appears in the same trace as the backend request, if the backend service sends its traces to CubeAPM.

For APIs on another origin, list the origins:

```javascript
distributed_tracing: {
  enabled: true,
  allowed_origins: ["https://api.yourdomain.com"],
  cors_use_tracecontext_headers: true,
  cors_use_newrelic_header: false,
},
```

- The API's CORS configuration must allow the `traceparent` and `tracestate` headers. Otherwise the browser blocks the API calls. Check this before turning tracing on in production.
- The agent sends trace headers only if `accountID` and `agentID` are set in `loader_config`. Any non-empty values work.

## Content Security Policy

If your site sends a `Content-Security-Policy` header, allow the following:

| Directive     | Value                                                                     |
| :------------ | :------------------------------------------------------------------------ |
| `connect-src` | `https://<domain_of_cubeapm_server>`                                      |
| `script-src`  | `https://js-agent.newrelic.com`, if you load the agent from New Relic's CDN |

The configuration part of the head script is an inline script, so `script-src` must also allow it, for example with a nonce.

## Things to know

- The `licenseKey` in the snippet is visible to anyone who opens your site. New Relic's own [browser license key](https://docs.newrelic.com/docs/browser/browser-monitoring/configuration/browser-license-key-app-id/) is different from the account's main license key. Never put the license key of your backend agents or a New Relic user key in the page.
- With multiple accounts, register a license key in CubeAPM that is used for this site only. If someone misuses it, you can then revoke it without affecting other sites.
- The id you pass to `setUserId()` is stored with the user's data. Use an internal id, not an email or a phone number.

## Troubleshooting

Open your browser's developer tools and look at the requests to `<domain_of_cubeapm_server>` in the Network tab. The agent sends page data to `/1/`, `/events/1/` and `/jserrors/1/`, and session replay to `/browser/blobs`.

| What you see                                              | Cause                                                                                                                                                          |
| :-------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No requests                                               | `licenseKey` or `applicationID` is missing in `info`, or an ad blocker stopped the agent. Check the console for errors.                         |
| Requests go to `bam.nr-data.net`                         | `errorBeacon` is missing in `info`.                                                                                                                            |
| Requests go to `https://https//...`                       | `beacon` includes `https://`. Use the hostname only.                                                                                                           |
| CORS error, or status `0`                                 | The site's origin is not in `collector.nr.cors.origins`, or the request did not reach the ingest port.                                                         |
| Console warnings with code `59` or `60`                   | Expected. CubeAPM does not store session traces. Session replay is not affected.                                                                 |
| Status `403` with an HTML body                            | Your load balancer or firewall blocked the request before it reached CubeAPM.                                                                                  |
| Service or environment shows as `UNSET`                   | `applicationID` has a plain `;` instead of `%3B`, or has no environment part.                                                                                  |
| Service shows as a number                                 | `applicationID` is still New Relic's numeric ID                                                        |
| Data arrives, but no session replay                       | No [replay sample rate](./browser.md#agent-configuration) above `0` is saved in CubeAPM, `session_replay.enabled` is not `true`, `session_trace` or cookies are turned off, or the session was left out by the replay sample rate. |
| Session replay does not follow a change of the setting or the sample rate | The agent decides at the start of a session. Close the site's tabs and wait 30 minutes, or clear the site's local storage, to start a new session.             |
| Replay shows only asterisks                               | All text is masked, which is the default. See [Privacy](#privacy).                                                                                             |

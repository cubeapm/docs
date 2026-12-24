---
slug: /instrumentation/browser
sidebar_position: 3
---

# Browser

To monitor your web pages in your users' browsers with CubeAPM, you need to instrument them. That is, you add an agent to your pages that collects page views, AJAX calls, web vitals, errors and session replays, and sends them to CubeAPM. The data shows up on the **Browser** page of CubeAPM.

:::info
All the instrumentation agents supported by CubeAPM are open-sourced under permissive licenses, e.g., Apache 2.0. Their source code and the accompanying licenses are also available on GitHub. There is no commercial obligation attached to the use of these agents.
:::

## Datadog

CubeAPM can receive data directly from web pages instrumented with the Datadog Browser SDK. See [Datadog](./datadog.md).

## New Relic

CubeAPM can receive data directly from web pages instrumented with the New Relic browser agent. See [New Relic](./newrelic.md).

## OpenTelemetry

Web pages can send traces to CubeAPM with OpenTelemetry. See [OpenTelemetry](../backend/opentelemetry/browser.md).

## Session replay

Both the Datadog and the New Relic agent can record sessions. To turn recording on and to mask data, see the page of your agent: [Datadog](./datadog.md#session-replay) or [New Relic](./newrelic.md#session-replay).

Recordings are listed at **Browser → Session Replay**, with a search on user, URL, errors and other attributes. They are kept for 7 days by default. To change this, set `replay.retention` in the CubeAPM configuration:

```shell
# Session replay retention period. Must be at least 24h.
replay.retention=168h
```

### What does not replay

- The content of `<canvas>` elements, such as charts and maps.
- The content of `<iframe>` elements. Datadog leaves out all of them, and `<object>` and `<embed>` elements too. New Relic leaves out the ones from another origin.
- Images, fonts and style sheets that the person watching cannot load. They are not part of the recording. The replay loads them from your site, so they must still exist and be reachable from that person's browser. Fonts must also allow cross-origin requests (`Access-Control-Allow-Origin`), otherwise another font is shown.
- Datadog: sessions recorded with SDK v5 or v6. They are listed with their events, but the player stays empty.
- New Relic: hover styles.

## Agent configuration

You can set what the agents collect in CubeAPM, for each environment and service, without a new release of your site.

1.  In CubeAPM, open the **Browser** page, select the environment and service, and open **Settings → Agent Configuration**.

    ![The Agent Configuration tab with the sample rates and the Logs settings](/img/browser/agent-configuration.png)

1.  Change the settings, and click **Save**. Rates are whole percentages: `0` is off and `100` is every session. Saving needs the editor role.

| Setting | Default | Datadog | New Relic |
| :-- | :-- | :-- | :-- |
| Session sample rate | `100` | Percent of sessions that send data. | Not used. The agent sends data for all sessions. |
| Replay sample rate | `0` | Percent of the collected sessions that are recorded. | Percent of all sessions that are recorded. |
| Replay sample rate for sessions with errors | `0` | Not used. | Percent of the other sessions that are recorded from their first error on. The agent keeps the last 30 seconds, so the replay starts shortly before the error. |
| Logs | On | Stores the logs sent with `@datadog/browser-logs`. | The agent sends console logs, and logs written with `newrelic.log()` and `wrapLogger()`. |
| Logs level | `WARN` | Not used. The SDK sends logs of all levels. | The least severe level that is sent: `ERROR`, `WARN`, `INFO`, `DEBUG` or `TRACE`. |

These defaults are what the agents do with New Relic and Datadog when nothing is set there. They apply to every service, also before anything is saved for it. So no session is recorded until you set a replay sample rate.

Errors and custom actions that the agents collect are stored in **Logs** with or without the **Logs** switch.

### Datadog

The SDK takes the two sample rates from CubeAPM only if you add these two options to your `DD_RUM.init` or `datadogRum.init` call. This needs SDK 7.2.0 or later. Without them, the rates in `init` apply.

```javascript
window.DD_RUM.init({
  // ...
  // highlight-start
  remoteConfiguration: { id: "<app_name>" },
  remoteConfigurationProxy:
    "https://<domain_of_cubeapm_server>/datadog/browser/config?service=<app_name>&env=myenv&dd-api-key=<client_token>",
  // highlight-end
});
```

`service` and `env` in the URL must be the same as in `init`. `dd-api-key` selects the CubeAPM account, like `clientToken` does. Without it, the default account is used. Use a different `id` for each service, because the SDK caches the rates under this id.

The SDK starts at once and gets the rates in the background, for use from the next page load:

- The first page load of a new visitor uses the rates in `init`. Later page loads use the rates from CubeAPM. So set the rates in `init` to what a first page load should use, for example `sessionReplaySampleRate: 0`.
- A change in CubeAPM applies from the second page load after it. The first one still uses the old rates and gets the new ones.
- If CubeAPM cannot be reached, the SDK uses the last rates it got, or the ones in `init`.

The two rates apply to `@datadog/browser-rum` only. The **Logs** switch works without these options: with it off, CubeAPM drops the logs that `@datadog/browser-logs` sends.

This is tested with SDK 7.2.0 and 7.22.0. Datadog marks `remoteConfiguration` and `remoteConfigurationProxy` as internal options in the SDK's source code, so they can change between versions. After an SDK upgrade, check that the rates saved in CubeAPM are still used.

:::warning
Do not use the older option `remoteConfigurationId` unless you have to. With it, the SDK waits for the rates before it starts. If the request fails, for example because of a network error, a CORS error or a status other than `200`, RUM does not start on that page and nothing is collected. SDK 6.17.0 to 7.1.0 supports only this option.
:::

### New Relic

Nothing changes on your site. Session replay must be enabled in the agent with `init.session_replay.enabled`. CubeAPM then tells the agent at the start of a session whether to record it, and which logs to send. The session keeps that decision across page loads, so a change applies to new sessions only.

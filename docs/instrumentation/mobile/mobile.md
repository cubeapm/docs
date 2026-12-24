---
slug: /instrumentation/mobile
sidebar_position: 2
---

# Mobile

To monitor your mobile applications with CubeAPM, you need to instrument them — that is, add code or agents that collect telemetry data and send it to CubeAPM. CubeAPM supports New Relic mobile agents to make this process easier. Support for more agents will be added soon.

:::info
All the instrumentation agents supported by CubeAPM are open-sourced under permissive licenses, e.g., Apache 2.0. Their source code and the accompanying licenses are also available on GitHub. There is no commercial obligation attached to the use of these agents.
:::

## Logs

The mobile agents can also send the app's logs to CubeAPM. This is set for each app in CubeAPM, not in the app's code. A new app has logs on, as with New Relic. Apps registered before this setting was added have them off.

### Changing the logs settings

1.  In CubeAPM, go to **Mobile → Settings → Apps**, and edit the app. The settings can also be set when adding an app.
1.  Under **Agent configuration**, set the **Logs** switch, the level and the sampling rate.

    ![The form of an app, with the Logs settings under Agent configuration: a switch that is on, the level INFO, and 100% of sessions](/img/mobile/logs-settings.png)

| Setting | Default | Effect |
| --- | --- | --- |
| Logs | On | Whether the app's logs are sent and stored |
| Level | `WARN` | Logs of this level and more severe ones are sent. From most to least severe: `ERROR`, `WARN`, `INFO`, `VERBOSE`, `DEBUG` |
| % of sessions | `100` | Percentage of sessions that send logs, 1 to 100 |

:::info
A device gets these settings only when its agent connects to CubeAPM. The agent saves them and uses them again on later launches. So, a change reaches a device when the app is installed or updated, or when the device's OS is updated. Turning logs off is different: CubeAPM stops storing the app's logs at once, even if devices still send them.
:::

### Viewing logs

The logs show in the **Logs** section, not in **Mobile**. Filter by the app's name and environment:

```
{env="production", service="My App (Android)"} instrumentation.provider:="mobile"
```

`level` is a stream field, so it can be added inside the braces. `session.id` is the id of the session that wrote the log. Logs do not carry the app version, so their `service.version` is `UNSET`.

Logs are kept for `logs.retention`, 24 hours by default.

Check that the app does not log personal data, passwords or tokens. The agents send log messages as the app wrote them. In a busy app, start with a low percentage of sessions. Logs use the user's mobile data and CubeAPM's storage.

What is sent, the agent versions needed and troubleshooting depend on the agent. See [New Relic](./newrelic/newrelic.md#logs).

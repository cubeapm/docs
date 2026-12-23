---
id: logs
title: "Logs"
slug: /instrumentation/mobile/newrelic/logs
sidebar_position: 5
---

The New Relic mobile agents can also send the app's logs to CubeAPM. This is off by default, and is set for each app in CubeAPM, not in the app's code.

## Turning logs on

1.  In CubeAPM, go to **Mobile → Settings → Apps**, and edit the app. The settings can also be set when adding an app.
1.  Under **Agent configuration**, turn on the **Logs** switch, and set the level and the sampling rate.

    ![The Logs settings of an app: a switch that is on, the level INFO, and a sampling rate of 100% of sessions](/img/mobile/logs-settings.png)

| Setting | Effect |
| --- | --- |
| Level | Logs of this level and more severe ones are sent. From most to least severe: `ERROR`, `WARN`, `INFO`, `VERBOSE`, `DEBUG`. The default is `INFO` |
| % of sessions | Percentage of sessions that send logs, 1 to 100. The default is 100 |

:::info
A device gets these settings only when its agent connects to CubeAPM. The agent saves them and uses them again on later launches. So, a change reaches a device when the app is installed or updated, or when the device's OS is updated. Turning logs off is different: CubeAPM stops storing the app's logs at once, even if devices still send them.
:::

## What is sent

- **All agents**: logs written with the agent's API, e.g., `NewRelic.logInfo()`, `NewRelic.logError()` and `NewRelic.logAttributes()`.
- **Android**: also the app's `android.util.Log` calls. To leave them out, set `logInstrumentationEnabled = false` in the `newrelic` block of the app module's Gradle file.
- **iOS**: `print()` and `NSLog()` output is sent only if `NRFeatureFlag_AutoCollectLogs` is enabled before starting the agent, and not while the app runs attached to Xcode's debugger.
- **React Native**: also `console.log()`, `console.warn()`, `console.error()` and `console.debug()`. To leave them out, pass `consoleCaptureEnabled: false` to `startAgent()`.
- **Flutter**: also `print()` and `debugPrint()`. To leave out `print()`, set `printStatementAsEventsEnabled: false` in `Config`.

## Viewing logs

The logs show in the **Logs** section, not in **Mobile**. Filter by the app's name and environment:

```
{env="production", service="My App (Android)"} instrumentation.provider:="mobile"
```

`level` is a stream field, so it can be added inside the braces. `session.id` is the id of the session that wrote the log. Logs do not carry the app version, so their `service.version` is `UNSET`.

## Things to know

- Logs need Android agent 7.5.0 or iOS agent 7.5.0, or later. `NRFeatureFlag_AutoCollectLogs` needs iOS agent 7.5.3 or later.
- Before turning logs on, check that the app does not log personal data, passwords or tokens. The agents send log messages as the app wrote them.
- At the `DEBUG` level, the agents can also send their own internal logs. Use it for testing only.
- In a busy app, start with a low percentage of sessions, or with the level `WARN`. Logs use the user's mobile data and CubeAPM's storage.
- Logs are kept for `logs.retention`, 24 hours by default.
- While `mobile.nr.forwarder.enable` is on, these settings have no effect. The agent gets New Relic's own settings, and CubeAPM stores the logs it sends.

## Troubleshooting

If logs are turned on but none arrive, check that:

1.  The device has the new settings. Reinstall the app, or install a new version of it.
1.  The app writes logs of the chosen level or a more severe one.
1.  The session is sampled. Set 100% to test.
1.  `mobile.nr.forwarder.enable` is off. If it is on, turn on logs for the app in New Relic.

---
slug: /instrumentation/mobile/newrelic
sidebar_position: 1
---

# New Relic

## Using CubeAPM with New Relic agents

CubeAPM supports New Relic agents, i.e., CubeAPM can be used to monitor applications instrumented with New Relic agents. Here's how to use New Relic agents with CubeAPM:

By default, New Relic agents send data to New Relic servers. However, if the agent is started with a collector address and a crash collector address, it sends data to that domain instead. Thus, by starting the agent with `<domain_of_cubeapm_server>` as both addresses, the agent sends all data, including crash reports, to your CubeAPM servers instead of New Relic servers.

The agents send data using HTTPS on port 443, to `https://<domain_of_cubeapm_server>`. However, CubeAPM expects data on port 3130 over HTTP. So, a load balancer (or HTTP reverse proxy) is needed to accept data on HTTPS/443 and forward to CubeAPM on HTTP/3130, as for the [New Relic backend agents](../../backend/newrelic/newrelic.md).

:::info
Unlike backend agents, mobile agents run on your users' devices. So, `<domain_of_cubeapm_server>` must be reachable from the internet, with a TLS certificate that devices trust, i.e., one issued by a public certificate authority.
:::

![CubeAPM with New Relic](/img/new-relic.svg)

## Registering an app

Each app that sends data to CubeAPM is registered in CubeAPM, with a license key of its own. The agent sends this license key as its application token, and CubeAPM uses it to tell apps apart.

1.  Generate a license key at **Admin → Accounts → License keys**, in the account the app's data should go to. See [Routing telemetry](/configure/accounts/routing).
1.  In CubeAPM, go to **Mobile**, click **Settings**, and in **Apps**, click **Add App**.
1.  Enter:
    - **Name**: the app's data is shown under this name, e.g., `My App (Android)`.
    - **Environment**: e.g., `production`.
    - **License key**: the license key from step 1.
1.  Use the license key as the application token when starting the agent in the app.

Register the Android and iOS versions of an app as separate apps, each with a license key of its own, as New Relic recommends. This applies to React Native apps too.

The app's name and environment are set when registering the app, not in the app's code. To report builds of an app to different environments, e.g., production and staging, register an app for each and use its license key in that build.

:::info
The license key is built into the app, as New Relic application tokens are. Use a license key that is used for this app only.
:::

## Setting up the agent

Follow the instructions for your app's platform:

- [Android](./android.md)
- [iOS](./ios.md)
- [React Native](./react-native.md)
- [Flutter](./flutter.md)

## What is collected

The app's data shows in these tabs of the **Mobile** section:

| Tab | What it shows |
| --- | --- |
| Overview | Installs, users, crash-free users, interaction time, app launches, crash and ANR rates, HTTP error rate and response time, and the most frequent crashes and request errors |
| Geography, Active Users | Users and sessions by country, region and city, and daily, weekly and monthly active users. Location needs an IP database. See [Geolocation](./geography.md) |
| HTTP requests | Requests per minute, average response time and error rate of each domain the app calls |
| Errors | Crashes, JS errors (React Native), request errors (HTTP errors and network failures) and handled exceptions, grouped, with the number of users affected |
| ANRs | ANR (App Not Responding) rate and the ANRs, with thread dumps. Android 11 and later only |
| Session Replay | Recordings of sessions. Off by default. See [Session replay](./session-replay.md) |
| Versions | User adoption, crash-free users and other metrics of each app version |
| Devices | Launches, requests, response time, error rate and interaction time of each device model and OS version |

Use the **Version** filter to narrow every tab to one app version.

To see original names and line numbers in crashes of release builds, upload the build's symbol file. See [Crash de-obfuscation](./crash-deobfuscation.md).

To group request URLs that contain ids, e.g., `/users/123` and `/users/456`, add a pattern in **Mobile → Settings → Path Patterns**.

The agents can also send the app's logs. See [Logs](#logs).

HTTP requests from the app are also stored as spans. If your backend is instrumented and sends data to CubeAPM, a request from the app and the work it caused in the backend show in one trace.

The agents send data once a minute. Some data takes longer:

- Sessions and users: when a session ends, e.g., the app goes to the background.
- Crashes: right after the crash if possible, else the next time the app is launched.
- ANRs: the next time the app is launched.

## Logs

The agents can also send the app's logs. This is off by default. To turn it on for an app, and to view the logs, see [Logs](../mobile.md#logs).

What is sent:

- **All agents**: logs written with the agent's API, e.g., `NewRelic.logInfo()`, `NewRelic.logError()` and `NewRelic.logAttributes()`.
- **Android**: also the app's `android.util.Log` calls. To leave them out, set `logInstrumentationEnabled = false` in the `newrelic` block of the app module's Gradle file.
- **iOS**: `print()` and `NSLog()` output is sent only if `NRFeatureFlag_AutoCollectLogs` is enabled before starting the agent, and not while the app runs attached to Xcode's debugger.
- **React Native**: also `console.log()`, `console.warn()`, `console.error()` and `console.debug()`. To leave them out, pass `consoleCaptureEnabled: false` to `startAgent()`.
- **Flutter**: also `print()` and `debugPrint()`. `print()` lines are all sent as INFO, whatever their text says. To leave out `print()`, set `printStatementAsEventsEnabled: false` in `Config`.

Things to know:

- Logs need Android agent 7.5.0 or iOS agent 7.5.0, or later. `NRFeatureFlag_AutoCollectLogs` needs iOS agent 7.5.3 or later.
- At the `DEBUG` level, the agents can also send their own internal logs. Use it for testing only.
- While `mobile.nr.forwarder.enable` is on, these settings have no effect. The agent gets New Relic's own settings, and CubeAPM stores the logs it sends.

If logs are turned on but none arrive, check that:

1.  The device has the new settings. Reinstall the app, or install a new version of it.
1.  The app writes logs of the chosen level or a more severe one.
1.  The session is sampled. Set 100% to test.
1.  `mobile.nr.forwarder.enable` is off. If it is on, turn on logs for the app in New Relic.

## CubeAPM configuration

No configuration is needed to receive mobile data. These [parameters](/configure) affect it:

| Parameter | Default | Effect |
| --- | --- | --- |
| `mobile.nr.forwarder.enable` | `false` | Also forwards the mobile data to New Relic. See [Forwarding to New Relic](#forwarding-to-new-relic) |
| `logs.retention` | `24h` | How long sessions, crashes, ANRs and other mobile events are kept. Counts of weekly and monthly users need `720h` |
| `traces.retention` | `168h` | How long the app's HTTP request spans and request errors are kept |
| `metrics.retention` | `720h` | How long launches, response times and error rates are kept |
| `collector.sampling.disable` | `false` | Request spans are sampled by default, so the counts of request errors can be lower than the actual numbers. Set to `true` to keep all spans, which also adds a table of paths to **HTTP requests**. This applies to all traces, not only mobile |

## Forwarding to New Relic

To send mobile data to both CubeAPM and New Relic, e.g., while you migrate:

1.  Add the app's New Relic application token at **Admin → Accounts → License keys**, with **Add existing key**.
1.  Register the app in CubeAPM with that token as its license key, and use the token in the app.
1.  Set `mobile.nr.forwarder.enable=true` and restart CubeAPM.

Forwarding applies to all registered apps. New Relic rejects license keys generated by CubeAPM, and CubeAPM passes the rejection on when the app connects. So, an app that uses such a key cannot connect while forwarding is on.

While forwarding is on, the agent gets its settings from New Relic, e.g., whether to send logs.

## Supported agent versions

CubeAPM's mobile support is built against Android agent 7.8.6 and iOS agent 7.7.11. Use these versions or later 7.x versions. React Native agent 1.9.0 or later is needed for the **JS Errors** view; earlier versions report JavaScript errors as handled exceptions.

## Limitations

- React Native: JavaScript stack traces are shown as the agent sends them. Source maps are not applied.
- iOS: the agent does not report ANRs.
- Metrics recorded with `NewRelic.recordMetric()` are not stored.

## Troubleshooting

If the app does not show up in CubeAPM, check that:

1.  The app is registered in **Mobile → Settings → Apps** with the license key the agent is started with. CubeAPM rejects the agent's connection (HTTP status `401`) if the license key is not registered as an app, or if it belongs to a different account than the app.
1.  `https://<domain_of_cubeapm_server>` opens in the device's browser without a connection or certificate error.
1.  The agent is started with `<domain_of_cubeapm_server>` as its collector address, without `https://`.

If crashes are missing, check that the crash collector address is set too, and launch the app again after the crash.

The agent's logs show what it sends and the responses it gets:

- Android: `adb logcat -s newrelic`
- iOS: the Xcode console. For the simulator, also `xcrun simctl spawn booted log stream --predicate 'eventMessage BEGINSWITH "NewRelic"'`

By default, the agents log warnings and errors only. To see more, raise the agent's log level as described on each platform's page.

To check the load balancer and the license key without the app, run this from a network outside your infrastructure:

```shell
curl -i -X POST 'https://<domain_of_cubeapm_server>/mobile/v3/data' \
  -H 'X-App-License-Key: <license_key>'
```

- `200`: the license key belongs to an active app. The request has no data, so nothing is stored.
- `401` with `no app registered with this license key`: CubeAPM was reached, but it does not accept the license key.
- Anything else: the request did not reach CubeAPM on port 3130.

Other things to check:

| Symptom | Likely cause |
| --- | --- |
| Requests fail with `401`, but the app is registered | The app is paused with its switch in **Mobile → Settings → Apps**, or the license key was revoked |
| The app is not in the **App** list | Another environment or account is selected, or the time range has no data |
| App version shows as `UNSET` | The agent saves its connection details and reuses them until the app version, OS version or application token changes. If they were saved with New Relic, CubeAPM does not know the version. It is corrected with the next app version, or when the app is reinstalled |
| No `/mobile/v5/connect` request in the load balancer logs | Expected for an app that has connected before, for the same reason |
| The app stopped sending data after forwarding was turned on | New Relic does not accept the app's license key. See [Forwarding to New Relic](#forwarding-to-new-relic) |

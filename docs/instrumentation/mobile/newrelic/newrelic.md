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
1.  Optionally tweak other settings like logs collection, etc.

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

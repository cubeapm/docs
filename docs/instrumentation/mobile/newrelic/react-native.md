---
id: react-native
title: "React Native"
slug: /instrumentation/mobile/newrelic/react-native
sidebar_position: 3
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Installation

Following are the steps to install the New Relic React Native agent and connect it with CubeAPM. The agent wraps the New Relic Android and iOS agents, so it collects native data, e.g., network requests and crashes, as well as JavaScript errors. If the New Relic agent is already installed, you can jump to step 5.

1.  Register the app in CubeAPM twice: once for Android and once for iOS, each with a license key of its own, as described in [Registering an app](./newrelic.md#registering-an-app). Note both license keys.

1.  Install the agent:

    ```shell
    npm install newrelic-react-native-agent
    ```

1.  For iOS, install the native dependencies:

    ```shell
    cd ios && pod install
    ```

1.  For Android, add the New Relic Gradle plugin:

    ```groovy title="android/build.gradle"
    buildscript {
        dependencies {
            classpath("com.android.tools.build:gradle")
            // highlight-next-line
            classpath("com.newrelic.agent.android:agent-gradle-plugin:7.8.6")
        }
    }
    ```

    ```groovy title="android/app/build.gradle"
    apply plugin: "com.android.application"
    // highlight-next-line
    apply plugin: "newrelic"
    ```

    Use the same version as the Android agent that the React Native agent installs; see the agent's [release notes](https://github.com/newrelic/newrelic-react-native-agent/releases).

1.  Start the agent in `index.js`, with the license key for the platform the app runs on as the application token, and `<domain_of_cubeapm_server>` as both the collector and the crash collector address.

    ```js title="index.js"
    import { AppRegistry, Platform } from 'react-native';
    // highlight-next-line
    import NewRelic from 'newrelic-react-native-agent';
    import App from './App';
    import { name as appName, version } from './app.json';

    // highlight-start
    // Android and iOS report as separate apps, each with its own license key.
    const appToken = Platform.OS === 'ios' ? '<ios_license_key>' : '<android_license_key>';

    NewRelic.startAgent(appToken, {
      collectorAddress: '<domain_of_cubeapm_server>',
      crashCollectorAddress: '<domain_of_cubeapm_server>',
    });
    NewRelic.setJSAppVersion(version);
    // highlight-end

    AppRegistry.registerComponent(appName, () => App);
    ```

    `setJSAppVersion()` sets the version that JavaScript errors are reported with. Do not skip it: without it, the agent does not record JavaScript errors.

1.  Build and run the app on each platform. Its data shows up in the **Mobile** section of CubeAPM, under the apps registered in step 1, within a few minutes.

## Recording more data

The agent collects network requests made with `fetch` and `XMLHttpRequest`, uncaught JavaScript errors, native crashes and sessions automatically. Use its API to add more:

```js
// Identify the user, e.g., on sign-in.
NewRelic.setUserId(username);

// Record an error that the app handled.
NewRelic.recordError(error, false, { cartTotal });

// Record a custom event.
NewRelic.recordCustomEvent('Purchase', 'Purchase', new Map([['orderId', orderId], ['amount', amount]]));

// Record a breadcrumb, shown in the event trail of errors and crashes.
NewRelic.recordBreadcrumb('addToCart', new Map([['productId', productId]]));
```

## Things to know

- `recordCustomEvent()` and `recordBreadcrumb()` take attributes as a `Map`, while `recordError()` takes a plain object.
- On Android, JavaScript numbers are sent as floating-point numbers, so an attribute such as `status: 409` shows up as `409.0`.
- Do not put the license keys in source code that is shared publicly. They can be read from a `.env` file that is not committed, e.g., with [react-native-dotenv](https://github.com/goatandsheep/react-native-dotenv), as in the sample app.

## Troubleshooting

To see more of the agent's logs, set its log level when starting it:

```js
NewRelic.startAgent(appToken, {
  collectorAddress: '<domain_of_cubeapm_server>',
  crashCollectorAddress: '<domain_of_cubeapm_server>',
  // highlight-next-line
  logLevel: NewRelic.LogLevel.DEBUG,
});
```

Then watch `adb logcat -s newrelic` on Android, or Xcode's console on iOS. See also [Troubleshooting](./newrelic.md#troubleshooting).

## Sample Application

A working example is available at https://github.com/cubeapm/sample_app_react_native_cli/tree/newrelic

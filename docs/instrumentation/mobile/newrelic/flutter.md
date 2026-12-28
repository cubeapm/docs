---
id: flutter
title: "Flutter"
slug: /instrumentation/mobile/newrelic/flutter
sidebar_position: 4
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Installation

Following are the steps to install the New Relic Flutter agent and connect it with CubeAPM. The agent wraps the New Relic Android and iOS agents, so it collects native data, e.g., network requests and crashes, as well as Dart errors. If the New Relic agent is already installed, you can jump to step 5.

1.  Register the app in CubeAPM twice: once for Android and once for iOS, each with a license key of its own, as described in [Registering an app](./newrelic.md#registering-an-app). Note both license keys.

1.  Install the agent:

    ```shell
    flutter pub add newrelic_mobile
    ```

1.  For Android, add the New Relic Gradle plugin. Use the same version as the Android agent that the Flutter agent installs, e.g., 7.8.6 for version 1.3.6 of `newrelic_mobile`.

    <Tabs>
    <TabItem value="kts" label="Kotlin DSL">
        ```kotlin title="android/settings.gradle.kts"
        pluginManagement {
            // Keep what is already here, and add:
            // highlight-start
            resolutionStrategy {
                eachPlugin {
                    if (requested.id.id == "newrelic") {
                        useModule("com.newrelic.agent.android:agent-gradle-plugin:${requested.version}")
                    }
                }
            }
            // highlight-end
        }

        plugins {
            // Keep what is already here, and add:
            // highlight-next-line
            id("newrelic") version "7.8.6" apply false
        }
        ```

        ```kotlin title="android/app/build.gradle.kts"
        plugins {
            id("com.android.application")
            // ...
            // highlight-next-line
            id("newrelic")
        }
        ```
    </TabItem>
    <TabItem value="groovy" label="Groovy">
        ```groovy title="android/settings.gradle"
        pluginManagement {
            // Keep what is already here, and add:
            // highlight-start
            resolutionStrategy {
                eachPlugin {
                    if (requested.id.id == "newrelic") {
                        useModule("com.newrelic.agent.android:agent-gradle-plugin:${requested.version}")
                    }
                }
            }
            // highlight-end
        }

        plugins {
            // Keep what is already here, and add:
            // highlight-next-line
            id "newrelic" version "7.8.6" apply false
        }
        ```

        ```groovy title="android/app/build.gradle"
        plugins {
            id "com.android.application"
            // ...
            // highlight-next-line
            id "newrelic"
        }
        ```
    </TabItem>
    </Tabs>

1.  Make sure the app has the `INTERNET` and `ACCESS_NETWORK_STATE` permissions in `android/app/src/main/AndroidManifest.xml`. Flutter adds `INTERNET` only to the debug and profile builds of a new app.

    ```xml title="AndroidManifest.xml"
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    ```

1.  Start the agent in `main.dart`, with the license key for the platform the app runs on as the access token, and `<domain_of_cubeapm_server>` as both the collector and the crash collector address.

    ```dart title="lib/main.dart"
    import 'dart:io';
    import 'package:flutter/material.dart';
    // highlight-start
    import 'package:newrelic_mobile/config.dart';
    import 'package:newrelic_mobile/newrelic_mobile.dart';
    // highlight-end

    void main() {
      // highlight-start
      // Android and iOS report as separate apps, each with its own license key.
      final config = Config(
        accessToken: Platform.isIOS ? '<ios_license_key>' : '<android_license_key>',
        collectorAddress: '<domain_of_cubeapm_server>',
        crashCollectorAddress: '<domain_of_cubeapm_server>',
      );

      NewrelicMobile.instance.start(config, () {
        runApp(const MyApp());
      });
      // highlight-end
    }
    ```

    `start()` also records Dart errors that the app does not catch.

1.  Build and run the app on each platform. Its data shows up in the **Mobile** section of CubeAPM, under the apps registered in step 1, within a few minutes.

## Recording more data

The agent collects network requests, uncaught Dart errors, native crashes and sessions automatically. Use its API to add more:

```dart
// Identify the user, e.g., on sign-in.
NewrelicMobile.instance.setUserId(username);

// Record an error that the app handled.
NewrelicMobile.instance.recordError(error, stackTrace, attributes: {'cartTotal': cartTotal});

// Record a custom event.
NewrelicMobile.instance.recordCustomEvent('Purchase', eventAttributes: {'orderId': orderId, 'amount': amount});

// Record a breadcrumb, shown in the event trail of errors and crashes.
NewrelicMobile.instance.recordBreadcrumb('addToCart', eventAttributes: {'productId': productId});
```

## Things to know

- Dart errors show up under **Errors → Handled Exceptions**, including the ones the app did not catch.
- In Android release builds, Dart errors show a shortened class name such as `h8`. To keep the full name, add `-keep class com.newrelic.newrelic_mobile.** { *; }` to `android/app/proguard-rules.pro`. The Dart error type is in the message.
- Requests that time out or cannot reach the host show up under **Handled Exceptions**, not as HTTP requests.
- Version 7.8.6 of the New Relic Gradle plugin supports Android Gradle Plugin (AGP) versions up to 9.4.0. Check [New Relic's compatibility requirements](https://docs.newrelic.com/docs/mobile-monitoring/new-relic-mobile-android/get-started/new-relic-android-compatibility-requirements/) for the version you use.
- Version 1.2.0 and later of `newrelic_mobile` need Android API level 24 and iOS 15, or later.
- For iOS, New Relic recommends turning on Flutter's Swift Package Manager support, because new versions of its iOS agent may not be published to CocoaPods. See the agent's [README](https://github.com/newrelic/newrelic-flutter-agent#readme).
- Do not put the license keys in source code that is shared publicly. They can be passed at build time, e.g., with `--dart-define`.

## Troubleshooting

To see more of the agent's logs, set its log level when starting it:

```dart
import 'package:newrelic_mobile/loglevel.dart';

final config = Config(
  accessToken: Platform.isIOS ? '<ios_license_key>' : '<android_license_key>',
  collectorAddress: '<domain_of_cubeapm_server>',
  crashCollectorAddress: '<domain_of_cubeapm_server>',
  // highlight-next-line
  logLevel: LogLevel.DEBUG,
);
```

Then watch `adb logcat -s newrelic` on Android, or Xcode's console on iOS. See also [Troubleshooting](./newrelic.md#troubleshooting).

## Sample Application

A working example is available at https://github.com/cubeapm/sample_app_flutter/tree/newrelic

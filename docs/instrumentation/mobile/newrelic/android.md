---
id: android
title: "Android"
slug: /instrumentation/mobile/newrelic/android
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Installation

Following are the steps to install the New Relic Android agent and connect it with CubeAPM. If the New Relic agent is already installed, you can jump to step 4.

1.  Register the app in CubeAPM and note its license key, as described in [Registering an app](./newrelic.md#registering-an-app).

1.  Add the New Relic Gradle plugin to the project.

    <Tabs>
    <TabItem value="kts" label="Kotlin DSL">
        The plugin is not published with a Gradle plugin marker, so map its id to its module in `settings.gradle.kts`:

        ```kotlin title="settings.gradle.kts"
        pluginManagement {
            repositories {
                google()
                mavenCentral()
                gradlePluginPortal()
            }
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
        ```

        ```kotlin title="build.gradle.kts"
        plugins {
            id("com.android.application") version "<agp_version>" apply false
            // highlight-next-line
            id("newrelic") version "7.8.6" apply false
        }
        ```
    </TabItem>
    <TabItem value="groovy" label="Groovy">
        ```groovy title="build.gradle"
        buildscript {
            repositories {
                google()
                mavenCentral()
            }
            dependencies {
                classpath("com.android.tools.build:gradle:<agp_version>")
                // highlight-next-line
                classpath("com.newrelic.agent.android:agent-gradle-plugin:7.8.6")
            }
        }
        ```
    </TabItem>
    </Tabs>

1.  Apply the plugin and add the agent to the app module.

    <Tabs>
    <TabItem value="kts" label="Kotlin DSL">
        ```kotlin title="app/build.gradle.kts"
        plugins {
            id("com.android.application")
            // highlight-next-line
            id("newrelic")
        }

        dependencies {
            // highlight-next-line
            implementation("com.newrelic.agent.android:android-agent:7.8.6")
        }
        ```
    </TabItem>
    <TabItem value="groovy" label="Groovy">
        ```groovy title="app/build.gradle"
        apply plugin: "com.android.application"
        // highlight-next-line
        apply plugin: "newrelic"

        dependencies {
            // highlight-next-line
            implementation("com.newrelic.agent.android:android-agent:7.8.6")
        }
        ```
    </TabItem>
    </Tabs>

1.  Start the agent in the `onCreate()` method of your app's `Application` class, with the license key from step 1 as the application token, and `<domain_of_cubeapm_server>` as both the collector and the crash collector address.

    <Tabs>
    <TabItem value="kotlin" label="Kotlin">
        ```kotlin title="MyApplication.kt"
        import android.app.Application
        // highlight-next-line
        import com.newrelic.agent.android.NewRelic

        class MyApplication : Application() {
            override fun onCreate() {
                super.onCreate()
                // highlight-start
                NewRelic.withApplicationToken("<license_key>")
                    .usingCollectorAddress("<domain_of_cubeapm_server>")
                    .usingCrashCollectorAddress("<domain_of_cubeapm_server>")
                    .start(this)
                // highlight-end
            }
        }
        ```
    </TabItem>
    <TabItem value="java" label="Java">
        ```java title="MyApplication.java"
        import android.app.Application;
        // highlight-next-line
        import com.newrelic.agent.android.NewRelic;

        public class MyApplication extends Application {
            @Override
            public void onCreate() {
                super.onCreate();
                // highlight-start
                NewRelic.withApplicationToken("<license_key>")
                        .usingCollectorAddress("<domain_of_cubeapm_server>")
                        .usingCrashCollectorAddress("<domain_of_cubeapm_server>")
                        .start(this);
                // highlight-end
            }
        }
        ```
    </TabItem>
    </Tabs>

    If the app has no `Application` class yet, create one and register it in `AndroidManifest.xml` with `<application android:name=".MyApplication" ...>`.

1.  Make sure the app has the `INTERNET` and `ACCESS_NETWORK_STATE` permissions in `AndroidManifest.xml`:

    ```xml title="AndroidManifest.xml"
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    ```

1.  Build and run the app. Its data shows up in the **Mobile** section of CubeAPM within a few minutes.

The Gradle plugin instruments the app's code at build time, e.g., OkHttp and `HttpURLConnection` requests, so that the agent can collect them. The agent version and the Gradle plugin version should be the same.

## Recording more data

The agent collects network requests, crashes, ANRs and sessions automatically. Use its API to add more:

```kotlin
// Identify the user, e.g., on sign-in. Pass null on sign-out.
NewRelic.setUserId(username)

// Record an exception that the app handled.
NewRelic.recordHandledException(exception, mapOf("cartTotal" to cartTotal))

// Record a custom event.
NewRelic.recordCustomEvent("Purchase", mapOf("orderId" to orderId, "amount" to amount))

// Record a breadcrumb, shown in the event trail of errors and crashes.
NewRelic.recordBreadcrumb("addToCart", mapOf("productId" to productId))
```

## Things to know

- Version 7.8.6 of the New Relic Gradle plugin supports Android Gradle Plugin (AGP) versions up to 9.4.0. Check [New Relic's compatibility requirements](https://docs.newrelic.com/docs/mobile-monitoring/new-relic-mobile-android/get-started/new-relic-android-compatibility-requirements/) for the version you use.
- Do not put the license key in source code that is shared publicly. It can be read from `local.properties` or a CI secret into a `BuildConfig` field, as in the sample app.

## Troubleshooting

To see more of the agent's logs, set its log level before starting it, and run `adb logcat -s newrelic`:

```kotlin
// highlight-next-line
import com.newrelic.agent.android.logging.AgentLog

NewRelic.withApplicationToken("<license_key>")
    // highlight-next-line
    .withLogLevel(AgentLog.DEBUG)
    .usingCollectorAddress("<domain_of_cubeapm_server>")
    .usingCrashCollectorAddress("<domain_of_cubeapm_server>")
    .start(this)
```

See also [Troubleshooting](./newrelic.md#troubleshooting).

## Sample Application

A working example is available at https://github.com/cubeapm/sample_app_android_kotlin/tree/newrelic

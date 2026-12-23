---
id: ios
title: "iOS"
slug: /instrumentation/mobile/newrelic/ios
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Installation

Following are the steps to install the New Relic iOS agent and connect it with CubeAPM. If the New Relic agent is already installed, you can jump to step 3.

1.  Register the app in CubeAPM and note its license key, as described in [Registering an app](./newrelic.md#registering-an-app).

1.  Add the New Relic agent to the project.

    <Tabs>
    <TabItem value="spm" label="Swift Package Manager">
        In Xcode, go to **File → Add Package Dependencies**, enter `https://github.com/newrelic/newrelic-ios-agent-spm`, and add the `NewRelic` library to your app's target.
    </TabItem>
    <TabItem value="cocoapods" label="CocoaPods">
        ```ruby title="Podfile"
        target 'MyApp' do
          # highlight-next-line
          pod 'NewRelicAgent'
        end
        ```

        Then run `pod install`.
    </TabItem>
    </Tabs>

1.  Start the agent as early as possible when the app launches, with the license key from step 1 as the application token, and `<domain_of_cubeapm_server>` as both the collector and the crash collector address.

    <Tabs>
    <TabItem value="swiftui" label="SwiftUI">
        ```swift title="MyApp.swift"
        // highlight-next-line
        import NewRelic
        import SwiftUI

        @main
        struct MyApp: App {
            init() {
                // highlight-start
                NewRelic.start(withApplicationToken: "<license_key>",
                               andCollectorAddress: "<domain_of_cubeapm_server>",
                               andCrashCollectorAddress: "<domain_of_cubeapm_server>")
                // highlight-end
            }

            var body: some Scene {
                WindowGroup {
                    ContentView()
                }
            }
        }
        ```
    </TabItem>
    <TabItem value="uikit" label="UIKit">
        ```swift title="AppDelegate.swift"
        // highlight-next-line
        import NewRelic
        import UIKit

        @main
        class AppDelegate: UIResponder, UIApplicationDelegate {
            func application(_ application: UIApplication,
                             didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
                // highlight-start
                NewRelic.start(withApplicationToken: "<license_key>",
                               andCollectorAddress: "<domain_of_cubeapm_server>",
                               andCrashCollectorAddress: "<domain_of_cubeapm_server>")
                // highlight-end
                return true
            }
        }
        ```
    </TabItem>
    </Tabs>

1.  If the app makes requests with `async`/`await` `URLSession` methods, e.g., `try await URLSession.shared.data(from: url)`, enable their support before starting the agent. Without it, the agent does not collect these requests.

    ```swift
    // highlight-next-line
    NewRelic.enableFeatures(.NRFeatureFlag_SwiftAsyncURLSessionSupport)
    NewRelic.start(withApplicationToken: "<license_key>",
                   andCollectorAddress: "<domain_of_cubeapm_server>",
                   andCrashCollectorAddress: "<domain_of_cubeapm_server>")
    ```

1.  Build and run the app. Its data shows up in the **Mobile** section of CubeAPM within a few minutes.

## Recording more data

The agent collects network requests, crashes and sessions automatically. Use its API to add more:

```swift
// Identify the user, e.g., on sign-in. Pass nil on sign-out.
NewRelic.setUserId(username)

// Record an error that the app handled.
NewRelic.recordError(error, attributes: ["cartTotal": cartTotal])

// Record a custom event.
NewRelic.recordCustomEvent("Purchase", attributes: ["orderId": orderId, "amount": amount])

// Record a breadcrumb, shown in the event trail of errors and crashes.
NewRelic.recordBreadcrumb("addToCart", attributes: ["productId": productId])
```

## Things to know

- The agent turns off crash reporting when the app runs attached to Xcode's debugger. To test a crash, stop the app in Xcode and launch it from the home screen.
- Do not put the license key in source code that is shared publicly. It can be set in an `.xcconfig` file that is not committed and read from `Info.plist`, as in the sample app.

## Troubleshooting

To see more of the agent's logs, set its log level before starting it, and watch Xcode's console:

```swift
// highlight-next-line
NRLogger.setLogLevels(NRLogLevelALL.rawValue)
NewRelic.start(withApplicationToken: "<license_key>",
               andCollectorAddress: "<domain_of_cubeapm_server>",
               andCrashCollectorAddress: "<domain_of_cubeapm_server>")
```

See also [Troubleshooting](./newrelic.md#troubleshooting).

## Sample Application

A working example is available at https://github.com/cubeapm/sample_app_ios_swiftui/tree/newrelic

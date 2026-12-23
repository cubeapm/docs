---
id: session-replay
title: "Session replay"
slug: /instrumentation/mobile/newrelic/session-replay
sidebar_position: 6
---

The New Relic mobile agents can record what the user sees, so that you can play a session back. This is off by default, and is set for each app in CubeAPM. The app's code does not need a change.

## Turning session replay on

1.  In CubeAPM, go to **Mobile → Settings → Apps**, and edit the app. The settings can also be set when adding an app.
1.  Under **Agent configuration**, set the **Session replay** sampling rates. 0 is off, and 100 is always on. Both are 0 by default.

    ![The Session replay settings of an app: % of sessions, % of sessions with errors, and the option to record text and images unmasked](/img/mobile/session-replay-settings.png)

| Setting | Effect |
| --- | --- |
| % of sessions | Percentage of sessions that are recorded from the start |
| % of sessions with errors | Percentage of sessions that are recorded only if an error happens, e.g., a crash or a handled exception. The replay starts about 15 seconds before the error |
| Record text and images unmasked | Records the app's text and images as they are. Off by default: text is replaced with asterisks, and images with grey boxes |

On Android, the second rate includes the first, so it has an effect only if it is higher. For example, with 10 and 50, 10% of sessions are recorded from the start, and another 40% are recorded if an error happens.

:::info
A device gets these settings only when its agent connects to CubeAPM: when the app is installed or updated, or when the device's OS is updated. This includes masking: after you turn masking on again, a device records unmasked until it next connects. Setting both rates to 0 is different: CubeAPM stops storing recordings at once.
:::

## Viewing recordings

Recordings show in **Mobile → Session Replay**. Click one to play it.

![The Session Replay tab: a list of recorded sessions with the user, start time, length, errors, app version, device and OS of each](/img/mobile/session-replay-list.png)

A crash, ANR or handled exception whose session was recorded links to it from its **Event trail**. An ANR has no link if `setUserId()` changed the user after the app started, because the Android agent then reports the ANR under the earlier session.

The agents upload a recording about once a minute. The last part of a crashed session is uploaded the next time the app is launched.

## Minimum agent versions

| Agent | Session replay | Sessions with errors | Recommended |
| --- | --- | --- | --- |
| Android | 7.6.8 | 7.7.0 | 7.7.3 |
| iOS | 7.6.0 | 7.6.1 | 7.7.1 |
| React Native | 1.5.12 | 1.7.0 | 1.8.2 |

The recommended versions are the first ones that New Relic released session replay in for general use. Check [New Relic's requirements](https://docs.newrelic.com/docs/mobile-monitoring/mobile-monitoring-ui/mobile-session-replay/set-up-session-replay/) for the version you use. Jetpack Compose screens need Android agent 7.6.12 or later. SwiftUI screens need iOS 16 or later.

Flutter apps are not recorded, because New Relic's agents do not support session replay for Flutter yet.

## Masking

Text typed by users is always masked. To treat a part of a screen differently from the **Record text and images unmasked** setting, mark it in the app:

| Platform | Mask | Unmask |
| --- | --- | --- |
| Android views | `view.tag = "nr-mask"` | `view.tag = "nr-unmask"` |
| Jetpack Compose | `Modifier.newRelicMask()` | `Modifier.newRelicUnmask()` |
| iOS UIKit | `accessibilityIdentifier = "nr-mask"` | `accessibilityIdentifier = "nr-unmask"` |
| iOS SwiftUI | `NRConditionalMaskView(maskApplicationText: true) { ... }` | `NRConditionalMaskView(maskApplicationText: false) { ... }` |

To leave a view out of the recording, use `nr-block` in place of `nr-mask`. In Compose, use `Modifier.newRelicBlock()`, and in SwiftUI, `NRConditionalMaskView(blockView: true) { ... }`. This needs Android agent 7.7.2 or iOS agent 7.7.0, or later.

## Things to know

- Unmasked recordings can contain personal data, e.g., names, addresses and photos. Before turning on **Record text and images unmasked**, go through the app's screens and mask or block the views that show such data.
- Taps are recorded in both cases, and show in the replay. Block views where the place of a tap gives something away, e.g., a PIN pad that the app draws itself.
- Recording uses the user's mobile data, more so with unmasked images, and can slow down older devices. Start with a low percentage of sessions.
- Recordings are kept for `replay.retention`, 7 days by default.
- While `mobile.nr.forwarder.enable` is on, these settings have no effect. The agent gets New Relic's own settings, including masking, and CubeAPM stores the recordings it sends.

## What does not replay

- Recordings are rebuilt from the app's views, not from video. So, fonts, shadows, gradients and animations can differ from the device.
- The content of web views, maps, video players, the camera and other custom-drawn views. They show as empty boxes.
- The system's own screens, e.g., the keyboard and permission dialogs.
- On Android, the screen behind an open popup menu. The menu shows on an empty screen.
- Time when the app is in the background.

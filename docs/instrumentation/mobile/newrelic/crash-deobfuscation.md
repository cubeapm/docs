---
id: crash-deobfuscation
title: "Crash de-obfuscation"
slug: /instrumentation/mobile/newrelic/crash-deobfuscation
sidebar_position: 8
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Release builds do not carry the names that make a stack trace readable. Android crashes show the names that R8 or ProGuard made up, and iOS crashes show addresses. Upload the build's symbol file to CubeAPM, and the crash's details show the original functions, files and line numbers. This also applies to crashes already received.

| Platform | Symbol file | Build id |
| --- | --- | --- |
| Android | `app/build/outputs/mapping/<variant>/mapping.txt` | Made by the New Relic Gradle plugin for each build |
| iOS | The app's dSYM, zipped | UUID of the app's binary |

**Build id** in a crash's details shows which build the crash came from.

## Uploading in CubeAPM

1.  Go to **Mobile → Settings → Symbol Files**.

    ![The Symbol Files tab of the Mobile settings: fields for the platform, build id and file, and the list of uploaded files](/img/mobile/symbol-files.png)

1.  Select the platform, enter the build id, choose the file, and click **Upload**.

Uploading another file for the same build replaces the first one.

## Uploading from CI

Upload the file in the same CI job that makes the release build. The API works only on CubeAPM's private port (`http-port-private`, 3140), so the CI job must be able to reach that port.

:::caution
The private port has no login. Do not expose it to the internet. Uploading with a token over the public address is not supported yet; if your CI cannot reach the private port, upload the file in CubeAPM.
:::

<Tabs>
<TabItem value="android" label="Android">

Run this in the project's root after `./gradlew assembleRelease` or `bundleRelease`. For another variant, change `Release` and `release` in the paths. In a Flutter project, the paths start with `build/app` instead of `app/build`.

```shell
BUILD_ID=$(cat app/build/generated/java/newrelicConfigRelease/.metadata)

curl --fail-with-body 'http://<ip_address_of_cubeapm_server>:3140/api/frontend/api/v1/mobile-symbols' \
  -F platform=android \
  -F build_id="$BUILD_ID" \
  -F file=@app/build/outputs/mapping/release/mapping.txt
```

</TabItem>
<TabItem value="ios" label="iOS">

Run this in the `dSYMs` folder of the archive (`MyApp.xcarchive/dSYMs`). The target's **Debug Information Format** must be **DWARF with dSYM File**, the default for release builds.

```shell
BUILD_ID=$(dwarfdump --uuid MyApp.app.dSYM | awk '{print $2}')
zip -qr MyApp.dSYM.zip MyApp.app.dSYM

curl --fail-with-body 'http://<ip_address_of_cubeapm_server>:3140/api/frontend/api/v1/mobile-symbols' \
  -F platform=ios \
  -F build_id="$BUILD_ID" \
  -F file=@MyApp.dSYM.zip
```

</TabItem>
</Tabs>

If you use [multiple accounts](/configure/accounts), add `-H 'x-cube-account-id: <account_id>'` with the account the app is registered in. The default is account 1.

To list and delete files:

```shell
curl 'http://<ip_address_of_cubeapm_server>:3140/api/frontend/api/v1/mobile-symbols'
curl -X DELETE 'http://<ip_address_of_cubeapm_server>:3140/api/frontend/api/v1/mobile-symbols?id=1'
```

## Things to know

- A symbol file works only for the build it was made with. On Android, a clean rebuild of the same code gets a new build id, so upload the file of the exact build you release.
- Keep the symbol file and the build id of every release with your CI artifacts. CubeAPM deletes files one year after the upload.
- `mapping.txt` and dSYM files show the original names in your code. Do not put them in a public place or inside the app.
- Files can be up to 256 MB, and a dSYM also up to 1 GB unzipped.
- Android builds that do not use R8 or ProGuard have no `mapping.txt`, and do not need one.
- With several CubeAPM nodes, a file is stored on the node that received it. If that node is down, its files cannot be used until it is back.

## What is not resolved

These stay as the app sent them:

- The names in the list of crashes, and crash grouping.
- Stack traces of handled exceptions, on both platforms.
- Android native (NDK) code.
- iOS system frameworks, and frameworks embedded in the app as separate binaries.

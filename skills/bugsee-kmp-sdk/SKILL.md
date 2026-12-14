---
name: bugsee-kmp-sdk
description: Full Bugsee SDK setup for Kotlin Multiplatform. Use when asked to add Bugsee to KMP, install bugsee-kotlin-multiplatform, or set up bug reporting, crash reporting, and video recording for KMP applications.
license: MIT
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, LS
metadata:
  category: sdk-setup
  parent: bugsee-sdk-setup
---

> [All Skills](../../README.md) > [SDK Setup](../bugsee-sdk-setup/SKILL.md) > KMP SDK

# Bugsee KMP SDK

Opinionated wizard that scans your Kotlin Multiplatform project and guides you through complete Bugsee setup — bug reporting with video, crash reporting, network monitoring, and console logs on iOS and Android.

## Invoke This Skill When

- User asks to "add Bugsee to KMP" or "set up Bugsee" in a Kotlin Multiplatform app
- User wants bug reporting, crash reporting, video recording, or network monitoring in KMP
- User mentions `bugsee-kotlin-multiplatform`, Bugsee for Kotlin Multiplatform, or Bugsee KMP

> **Note:** Always verify against [docs.bugsee.com/sdk/kmp/installation/](https://docs.bugsee.com/sdk/kmp/installation/) before implementing. This skill covers **0.2.0**, which wraps the native SDKs 7.x (Android 7.7.0, iOS 7.2.0). Upgrading an app from 0.1.x? Follow [docs.bugsee.com/sdk/kmp/migration/](https://docs.bugsee.com/sdk/kmp/migration/): almost every launch option is renamed, and the iOS SDK moves from CocoaPods to Swift Package Manager.

---

## Phase 1: Detect

```bash
# Confirm KMP project and find the Kotlin version (0.2.0 needs Kotlin 2.4+)
grep -rn "kotlin.*multiplatform\|kotlinMultiplatform" --include="*.kts" --include="*.toml" . 2>/dev/null | head
grep -n "^kotlin\s*=" gradle/libs.versions.toml 2>/dev/null

# Check for an existing Bugsee dependency
grep -rn "bugsee" --include="*.kts" --include="*.toml" . 2>/dev/null

# Shared module (the one with commonMain), Android and iOS source sets
find . -path "*/src/commonMain" -maxdepth 3 2>/dev/null
find . -path "*/src/androidMain" -maxdepth 3 2>/dev/null
find . -path "*/src/iosMain" -maxdepth 3 2>/dev/null

# Android application module (applies com.android.application; since AGP 9 often a separate androidApp module)
grep -rln "com.android.application\|androidApplication" --include="build.gradle.kts" . 2>/dev/null
grep -rn "compileSdk" --include="build.gradle.kts" --include="*.toml" . 2>/dev/null

# Android Application class, and an app token declared in the manifest
grep -rl "Application()" --include="*.kt" . 2>/dev/null
grep -rn "com.bugsee.app-token\|com.bugsee.auto-init" --include="AndroidManifest.xml" . 2>/dev/null

# iOS entry point and integration: direct (embedAndSign) or the Kotlin CocoaPods plugin
grep -rl "ComposeUIViewController" --include="*.kt" . 2>/dev/null
grep -rn "embedAndSignAppleFrameworkForXcode" --include="project.pbxproj" . 2>/dev/null
grep -rn "native.cocoapods\|kotlinCocoapods\|cocoapods {" --include="*.kts" --include="*.toml" . 2>/dev/null
```

| Question | Impact |
|----------|--------|
| Kotlin 2.4 or later? | 0.2.0's iOS klibs cannot be read by older compilers: upgrade Kotlin first |
| Already has `bugsee-kotlin-multiplatform`? | 0.1.x → follow the [migration guide](https://docs.bugsee.com/sdk/kmp/migration/); 0.2.0 → skip install |
| Shared module with `commonMain`? | Target for the dependency |
| Android application module? | Where the Bugsee Gradle plugin and Android extension modules go: a separate module (`androidApp`, required since AGP 9) or the shared module itself in older single-module templates |
| `compileSdk` 35 or later in the app? | Required: the library's AARs declare `minCompileSdk` 35 |
| `Application` class, and in which module? | Android launch location. In a separate app module it cannot see the library added to `commonMain` (see Phase 3) |
| `com.bugsee.app-token` in a manifest? | The Android SDK would launch itself and ignore `Bugsee.launch`: remove it, or set `com.bugsee.auto-init` to `false` |
| iOS deployment target 15.0 or later? | Required: the linkage package declares iOS 15.0 |
| `ComposeUIViewController` entry point? | iOS launch location |
| Kotlin CocoaPods plugin used? | **Not supported** in 0.2.0: move the shared module to direct integration first (see Phase 2) |

---

## Phase 2: Install

### Dependency

Add the SDK to `commonMain` of the shared module. All artifacts are on Maven Central under `com.bugsee`; use the same version for all of them.

```kotlin
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("com.bugsee:bugsee-kotlin-multiplatform:0.2.0")
        }
    }
}
```

Current Maven latest (verified 2026-12-12): **0.2.0**. Pin it; do not use a floating range.

Optional artifacts (same version):

| Artifact | Adds |
|----------|------|
| `bugsee-kotlin-multiplatform-protect` | `BugseeProtect` composable: hides Compose content from video and screenshots (Compose Multiplatform 1.9.3+) |
| `bugsee-kotlin-multiplatform-compose` | `Modifier.bugseeTag`, and on iOS the Compose view hierarchy (Compose Multiplatform 1.9.3+) |
| `bugsee-kotlin-multiplatform-feedback` | In-app feedback chat (`com.bugsee.kmp.feedback.BugseeFeedback`) |

### Android

Apply the Bugsee Gradle plugin **4.1.1** to the Android **application** module: the module that applies `com.android.application` (a separate `androidApp` in AGP 9 projects; the shared module in older single-module templates). Android SDK 7 requires it, and only the 4.x line works with SDK 7 ([requirements](https://docs.bugsee.com/sdk/android/gradle-plugin/requirements/)); never use 4.0.6.

```kotlin
// gradle/libs.versions.toml
// [versions]
// bugseeGradle = "4.1.1"
// [plugins]
// bugsee-gradle-plugin = { id = "com.bugsee.android.gradle", version.ref = "bugseeGradle" }

// androidApp/build.gradle.kts
plugins {
    alias(libs.plugins.androidApplication)
    alias(libs.plugins.bugsee.gradle.plugin)
}

android {
    compileSdk = 35 // or later
}

bugsee {
    appToken("<your_app_token>")
}
```

The plugin adds Bugsee's Android extension modules for libraries it finds in the app module's dependencies, but it does **not** see dependencies declared in Kotlin Multiplatform source sets. Add what the shared module needs to the app yourself:

- OkHttp (including Ktor's `OkHttp` engine): `com.bugsee:bugsee-android-okhttp:7.7.0`.
- Ktor with an engine Bugsee does not capture (such as `CIO`): `com.bugsee:bugsee-android-ktor-3:7.7.0` in the shared module's `androidMain`, with `install(BugseeKtor3Plugin.Plugin)` (`com.bugsee.library.ktor3`) on the Android client. Ktor's `Android` engine is captured through `HttpURLConnection` with no setup; do not install the Ktor plugin on an `Android` or `OkHttp` client, or each request is reported twice.
- `bugsee-kotlin-multiplatform-protect` and `-compose` already bring `com.bugsee:bugsee-android-compose`.

Give extension modules the version of the Android SDK the library uses (7.7.0): the plugin does not add a version to modules you declare yourself.

### iOS

The app's iOS deployment target must be 15.0 or later. iOS SDK 7 is published only as the Swift package `https://github.com/bugsee/spm`, not to CocoaPods. The library declares it as a Swift package dependency (Kotlin SwiftPM import) and publishes it with the library, so do **not** add Bugsee to the Podfile or to Xcode yourself.

1. The shared module must be built into the app by **direct integration**: an Xcode build phase that runs `./gradlew :<shared>:embedAndSignAppleFrameworkForXcode`.
   - If the project uses the Kotlin CocoaPods plugin (`kotlin("native.cocoapods")`), stop and migrate it first ([Kotlin guide](https://kotl.in/cocoapods-to-swiftpm-migration)). With the CocoaPods plugin, the Xcode build fails with "You are using CocoaPods integration with SwiftPM dependencies".
2. Build the app in Xcode. The first build **fails on purpose** with the command that adds the Kotlin linkage package to the Xcode project:
   ```bash
   XCODEPROJ_PATH='<path>/iosApp.xcodeproj' ./gradlew -p '<project root>' ':<shared>:integrateLinkagePackage'
   ```
   Run the command it prints, then build again. Xcode resolves `Bugsee` (and `BugseeFeedback` with the feedback artifact) from `github.com/bugsee/spm` / `feedback-spm` at exactly 7.2.0.
3. Keep `iosApp/KotlinMultiplatformLinkedPackage`, the Xcode project changes and the `Package.resolved` Xcode writes under version control: tell the user to commit them (do not commit on your own).

The linkage package names its subpackage after the library version. After a library update, the first Xcode build regenerates it and fails with "Synthetic project regenerated": resolve packages in Xcode (**File > Packages > Resolve Package Versions**), build again, and delete the previous version's folder under `KotlinMultiplatformLinkedPackage/subpackages`. Adding the feedback artifact later also fails the first Xcode build once with "Synthetic project regenerated".

---

## Phase 3: Initialize

Launch Bugsee as early as possible. It is common to use different app tokens for the Android and iOS apps.

### Shared launch function

Put the launch in a function of the shared module and call it from each platform's entry point. A separate Android app module cannot call `Bugsee` itself: the library is an `implementation` dependency of the shared module's `commonMain`, which the app module does not see. (Alternatively, add the same `com.bugsee:bugsee-kotlin-multiplatform:0.2.0` dependency to the app module too.)

```kotlin
// shared module, commonMain: BugseeSetup.kt
import com.bugsee.kmp.Bugsee
import com.bugsee.kmp.BugseeLaunchOptions

fun launchBugsee(appToken: String) {
    // Set listeners, filters and providers here, before launch()
    val options = BugseeLaunchOptions()
    options.reportingTriggerByShake = true   // report triggers are off by default in 0.2.0
    Bugsee.launch(appToken, options)
}
```

### Android

Call it from `Application.onCreate()` (the `Application` class lives in the app module, or in the shared module's `androidMain` in a single-module project):

```kotlin
import android.app.Application

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        launchBugsee("<your_android_app_token>")
    }
}
```

In KMP projects the `AndroidManifest.xml` often has no `android:name` on `<application>`. Add it so the `Application` subclass is used:

```xml
<application
    android:name=".MyApplication"
    ...>
```

- Do not also declare `com.bugsee.app-token` in the manifest: the Android SDK then launches itself at process start and ignores `Bugsee.launch`, its options and its callback.
- `launch` starts Bugsee in every process that calls it. If the app runs other processes, check the process name first to keep Bugsee to the main process.

### iOS

Call it from the Kotlin entry point, **on the main thread**, before the Compose content is created:

```kotlin
import androidx.compose.ui.window.ComposeUIViewController
import platform.UIKit.UIViewController

fun MainViewController(): UIViewController {
    launchBugsee("<your_ios_app_token>")

    return ComposeUIViewController {
        App()
    }
}
```

- Call `launch` on the main thread on iOS. Called on another thread, the SDK runs the rest of the launch on the main thread and blocks the calling thread until that part is done, so a main thread that waits for the calling thread (for example `runBlocking { withContext(Dispatchers.Default) { Bugsee.launch(token) } }`) hangs the app.
- To launch from Swift (`AppDelegate` or the SwiftUI `App`'s `init()`), call the shared function through the framework (for example `BugseeSetupKt.launchBugsee(appToken:)`, named after its Kotlin file). Swift sees `Bugsee` itself only if the framework exports the library.

> Replace the tokens with the ones from your Bugsee dashboard.

### Knowing when the launch is done

`launch` is asynchronous: `Bugsee.isLaunched()` is still `false` right after it returns. In `launchBugsee`, use the callback overload, or the `Launched` lifecycle event:

```kotlin
Bugsee.launch(appToken, options) { launched ->
    // true: accepted. false: did not happen (empty token, Bugsee stopping, ...)
}
```

---

## Phase 4: Configure (Optional)

`BugseeLaunchOptions` follows the native SDK 7 names; defaults are the native defaults of each platform, and options of the other platform are set but not sent. `BugseeLaunchOptionsAndroid` / `BugseeLaunchOptionsIos` no longer exist.

| Option | Default | Description |
|--------|---------|-------------|
| `captureVideo` | `true` | Record the screen |
| `captureScreenshot` | `true` | Attach a screenshot (independent of `captureVideo`) |
| `captureNetwork` | `true` | Capture network traffic |
| `captureLogs` | `true` | Capture console output |
| `captureViewHierarchy` | `true` | Capture the view hierarchy |
| `detectAndReportCrash` | `true` | Report crashes, uncaught Kotlin exceptions included |
| `duration` | `60` | Seconds of recording kept for a report |
| `reportingTriggerByShake` | `false` | Shake opens the report dialog |
| `reportingTriggerByScreenshot` | `false` | A screenshot opens the report dialog |
| `wifiOnlyUpload` | `false` | Upload only on Wi-Fi |

Each option also has a key in `BugseeOptions` (the property name with a capital first letter, e.g. `BugseeOptions.CaptureVideo`) for `setCustomOption` or the `Map` overload of `launch`. Keys from 0.1.x (`VideoEnabled`, `MaxRecordingTime`, ...) are ignored with an error in the log.

Full list (106 options, with platforms and defaults): [docs.bugsee.com/sdk/kmp/configuration/](https://docs.bugsee.com/sdk/kmp/configuration/)

### Compose apps (optional)

- **Privacy:** wrap sensitive Compose content in `BugseeProtect { ... }` (`com.bugsee.kmp.protect`, from the protect artifact). On iOS the SDK does not see inside Compose content, so password fields need it too. See [Privacy and video](https://docs.bugsee.com/sdk/kmp/privacy/video/).
- **View hierarchy on iOS:** with the compose artifact, tag the root of each screen and each Dialog's content with `Modifier.bugseeTag("Name")` (`com.bugsee.kmp.compose`); a composition without a tag is not in the iOS hierarchy. See [View hierarchy](https://docs.bugsee.com/sdk/kmp/view-hierarchy/).

---

## Phase 5: Debug symbols (Production builds)

For readable stack traces from release builds, upload platform debug symbols with the native workflows. Both run on the [Bugsee CLI](../bugsee-cli/SKILL.md) underneath, so a CI job without Gradle or Xcode can invoke it directly.

### Android

The Bugsee Gradle plugin from Phase 2 uploads the ProGuard/R8 `mapping.txt` at build time, by default for release variants (`buildInfo { allBuildTypes.set(true) }` adds the others). If the app ships native `.so` libraries, enable NDK symbols in the existing `bugsee { }` block from Phase 2 (do not add a second block). The `ndk` block adds `bugsee-android-ndk` as a version range, so pin it to the SDK's version:

```kotlin
// Android application module, build.gradle.kts
bugsee {
    appToken("<your_app_token>")   // already there from Phase 2
    ndk {                          // add this
        enabled.set(true)
    }
}

dependencies {
    implementation("com.bugsee:bugsee-android-ndk:7.7.0")
}
```

See [`bugsee-android-sdk`](../bugsee-android-sdk/SKILL.md) for the plugin's other options.

### iOS

Add a **Run Script** to the **Archive → Post-actions** of the iOS app's scheme (the `iosApp` Xcode project that embeds the Kotlin framework, not the Gradle layer), and set its **"Provide build settings from"** to the app target: without it the script gets no `BUILD_DIR` and cannot find `BugseeAgent`. Archive is the default because release archives are what ships, and the iOS SDK registers builds only from Archive by default (see [`bugsee-upload-symbols`](../bugsee-upload-symbols/SKILL.md)). Add the same script to **Build → Post-actions** too, as the KMP docs show, only if the user also wants dSYMs of builds run from Xcode. The library brings the iOS SDK as a Swift package, so `BugseeAgent` lives in the package checkout:

```sh
SCRIPT_SRC="${BUILD_DIR%/Build/*}/SourcePackages/checkouts/spm/Tools/BugseeAgent"
if [ ! -f "${SCRIPT_SRC}" ]; then
    echo "Error: BugseeAgent script not found at ${SCRIPT_SRC}"
    exit 1
fi
python3 "${SCRIPT_SRC}" <your_app_token> >> /tmp/BugseeAgent.txt
```

Set `DEBUG_INFORMATION_FORMAT` to `dwarf-with-dsym` for the configurations you want to symbolicate. Full instructions: [docs.bugsee.com/sdk/kmp/debug-symbols/](https://docs.bugsee.com/sdk/kmp/debug-symbols/).

If editing `.xcscheme` XML is awkward — a generated `iosApp` project, or a CI-only setup — `bugsee-cli xcode upload-dsyms` (CLI 0.7.7+) does the dSYM upload from an ordinary **Run Script build phase** instead, with no build registration. See [`bugsee-upload-symbols`](../bugsee-upload-symbols/SKILL.md) for both shapes and their failure policies.

---

## Verification

Build and run the app on both an Android device/emulator and an iOS device/simulator, then work through the steps below.

### 1. Confirm the SDK started

```kotlin
import com.bugsee.kmp.Bugsee
import com.bugsee.kmp.BugseeLifecycleEvent

// In launchBugsee(), before Bugsee.launch()
Bugsee.setLifecycleEventsListener { event ->
    println("Bugsee event: $event")   // expect Launched shortly after launch()
}
```

`Bugsee.isLaunched()` turns `true` only once the asynchronous launch completes, so check it after the `Launched` event, not right after `launch()`.

### 2. File a test report

The report triggers are off by default in 0.2.0. Turn one on (`reportingTriggerByShake`, `reportingTriggerByScreenshot`), or open the dialog from shared code:

```kotlin
import com.bugsee.kmp.Bugsee
import com.bugsee.kmp.BugseeSeverity

Bugsee.showReportDialog()

// Or pre-filled
Bugsee.showReportDialog("Smoke test", "Verifying Bugsee KMP setup", BugseeSeverity.Medium)
```

Valid `BugseeSeverity` values are `VeryLow`, `Medium`, `High`, `Critical`, and `Blocker`. The lifecycle events `BeforeReportUploaded` / `AfterReportUploaded` confirm the upload.

### 3. Verify exception and crash capture

A handled exception is the safest check. On the iOS **simulator** the iOS SDK files no report for `logException`; check it on Android or an iOS device.

```kotlin
try {
    (null as String?)!!.length
} catch (ex: Exception) {
    Bugsee.logException(ex)
}
```

For an uncaught crash, be aware of a Compose Multiplatform gotcha: on Android a throwable raised synchronously inside a `Modifier.clickable` lambda is absorbed by the pointer-input coroutine and never reaches `Thread.UncaughtExceptionHandler`, so Bugsee cannot capture it. Throw from a background thread instead:

```kotlin
// commonMain
expect fun runOnBackgroundThread(block: () -> Unit)

// Call from a test button, then remove after verifying:
// runOnBackgroundThread { throw RuntimeException("Bugsee KMP smoke test") }
```

```kotlin
// androidMain — the throwable reaches AndroidRuntime and Bugsee
actual fun runOnBackgroundThread(block: () -> Unit) {
    Thread { block() }.start()
}
```

```kotlin
// iosMain — the throwable goes through Kotlin/Native's unhandled-exception hook,
// which Bugsee installs with the launch while detectAndReportCrash is on
import kotlinx.cinterop.ExperimentalForeignApi
import platform.darwin.DISPATCH_QUEUE_PRIORITY_DEFAULT
import platform.darwin.dispatch_async
import platform.darwin.dispatch_get_global_queue

@OptIn(ExperimentalForeignApi::class)
actual fun runOnBackgroundThread(block: () -> Unit) {
    dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT.toLong(), 0u)) {
        block()
    }
}
```

On iOS the SDK sets up no crash handler on the simulator or while a debugger is attached: test crashes on a device, started without the debugger. Relaunch the app afterwards — crash reports are uploaded on the next start.

### 4. If nothing arrives

**Android** — check logcat:

```bash
adb logcat | grep -E "Bugsee|ReportUploadExecutor"
```

- The KMP layer logs under tags that start with `Bugsee` (`BugseeInternal`, `BugseeLaunchOptions` for ignored 0.1.x option keys, `BugseeFilter`, `BugseeExtendedReport`, `BugseeAppearance`, ...); the native SDK under `Bugsee` and other `Bugsee*` tags.
- `launch: Bugsee was not launched. The KMP context provider has not run in this process ...` is logged when the launch failed in a process where the KMP context provider did not run; the `Bugsee` tag says why it failed.
- `ReportUploadExecutor: Failed to create issue: ...` means the server did not accept the report; the text after the colon is its answer.
- If a manifest declares `com.bugsee.app-token`, the SDK launches from the manifest and ignores `Bugsee.launch` with a warning (see Phase 3).

**iOS** — the KMP layer logs through `NSLog` as `DEBUG:` / `INFO:` / `WARNING:` / `ERROR:` followed by `[<tag>]`, for example `ERROR: [BugseeInternal] …`; most tags start with `Bugsee` (plus `Utils`). Filter the Xcode console for `[Bugsee`.

Finally, check the Bugsee dashboard for the incoming reports.

---

## Documentation Links

- [Installation](https://docs.bugsee.com/sdk/kmp/installation/)
- [Configuration](https://docs.bugsee.com/sdk/kmp/configuration/)
- [Manual invocation](https://docs.bugsee.com/sdk/kmp/manual/)
- [Custom data](https://docs.bugsee.com/sdk/kmp/custom/)
- [Console logs](https://docs.bugsee.com/sdk/kmp/logs/)
- [Privacy](https://docs.bugsee.com/sdk/kmp/privacy/overview/)
- [Network capture](https://docs.bugsee.com/sdk/kmp/network/)
- [Feedback](https://docs.bugsee.com/sdk/kmp/feedback/)
- [Appearance](https://docs.bugsee.com/sdk/kmp/appearance/)
- [Lifecycle events](https://docs.bugsee.com/sdk/kmp/lifecycle/)
- [View hierarchy](https://docs.bugsee.com/sdk/kmp/view-hierarchy/)
- [Debug symbols](https://docs.bugsee.com/sdk/kmp/debug-symbols/)
- [Release notes](https://docs.bugsee.com/sdk/kmp/release-notes/)
- [Migration from 0.1.x](https://docs.bugsee.com/sdk/kmp/migration/)

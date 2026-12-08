---
name: bugsee-android-sdk
description: Full Bugsee SDK setup for Android (7.x — the current SDK). Use when asked to add Bugsee to Android, install bugsee-android, or set up bug reporting, crash reporting, video recording, APM, or network monitoring for Android apps. For legacy 6.x apps, use bugsee-android-sdk-6x.
license: MIT
category: sdk-setup
parent: bugsee-sdk-setup
disable-model-invocation: true
allowed-tools: Read, Edit, Write, WebFetch, Glob, Grep
---

> [All Skills](../../SKILL_TREE.md) > [SDK Setup](../bugsee-sdk-setup/SKILL.md) > Android SDK

# Bugsee Android SDK

Opinionated wizard that scans the Android project and wires up Bugsee 7.x — core SDK, Gradle plugin, extension modules for network clients / Compose / feedback / NDK, APM, and manifest-based auto-launch.

> **7.x is the current Android SDK** (`com.bugsee:bugsee-android:7.7.0`, Gradle plugin `com.bugsee.android.gradle` / `com.bugsee:bugsee-android-gradle-plugin:4.1.1`, SDK re-verified 2026-12-08 on Maven Central, lastUpdated 2026-12-07) and the default for new and existing apps. Keep the two pins paired — the plugin's Compose launch crash fix (4.0.6+) requires SDK 7.1.4+; **7.7.0** satisfies that. **Never pin plugin 4.0.6** — it silently disables every SDK extension (see Phase 2). Plugin **4.1.1** works with 7.7.0 (its auto-added SDK floor is 7.5.0 from 4.1.0 on, so 7.7.0 satisfies it). Apps already on 4.0.8 keep working with 7.7.0, but move them to 4.1.1. 7.7.0 is the current Maven Central SDK release; the [release notes](https://docs.bugsee.com/sdk/android/release-notes/) document through 7.7.0 (7.6.0 turns shake and notification-bar triggers off by default; 7.6.1 is a PixelCopy screen-capture crash fix; 7.7.0 adds per-report video exclusion, attachment caps, stable detector exception names, and undeprecates `logException(Throwable, Map)`) — upgrade apps on 7.0.0-beta1 through 7.6.1. **Do not invent APIs.** It is plugin-based with a new API. If you are maintaining an app still pinned to the 6.x line, use the legacy [6.x skill](../bugsee-android-sdk-6x/SKILL.md) instead; when upgrading from 6.x, follow the [migration guide](https://docs.bugsee.com/sdk/android/migration/).

## Invoke This Skill When

- User asks to "add Bugsee to Android" or "set up Bugsee" / bug reporting / crash reporting / video recording in an Android app (Kotlin or Java).
- User mentions `bugsee-android`, `com.bugsee:bugsee-android`, or the **Bugsee Gradle plugin** (`com.bugsee.android.gradle`).
- User mentions **APM**, transactions, or spans (`Bugsee.startTransaction`, `startSpan`).
- User mentions **extension modules** (`bugsee-android-okhttp`, `bugsee-android-ktor-2`, `bugsee-android-ktor-3`, `bugsee-android-cronet`, `bugsee-android-compose`, `bugsee-android-feedback`, `bugsee-android-ndk`, `bugsee-android-leak`).
- User asks for **manifest auto-launch** / no Application subclass.
- User asks about **Compose secure modifier**, `Modifier.bugseeSecure()`, Ktor / Cronet / `HttpEngine` integration, **WebSocket** capture, **`FLAG_SECURE`**, or `Bugsee.getStatus()`.
- User mentions detection providers: `DetectAndReportMainThreadMisuse`, `DetectAndReportExit*`, `DetectAndReportEarlyCrash`, `DetectAndReportHangSampling`, `DetectAndReportAnrSampling`.
- User mentions **`Bugsee.notify()`**, notification relay, or sending a message to Slack/Teams without creating an issue.
- User mentions **pending-report caps** (`MaxDataSize`, `MaxPendingReports`, `MaxPendingReportAge`), **`Bugsee.getDefaultNetworkSanitizer()`**, **`Bugsee.getHostLaunchOptions()`**, or a **`ReportHandler`** that touches UI.
- User mentions **`NetworkEvent.isOverride()`** / **`setOverride`**, **`DetectAndReportCrash`** also disabling NDK, **`Bugsee.deleteCollectedDataOnDevice()`** (including the 7.4.0 bundles overload), **`Bugsee.logException(Throwable, String, int)`**, **`logException(Throwable, Map)`** / **`ReportOptions.VideoIncluded`** / **`Report.setVideoIncluded`** (7.7.0), **`DetectAndReportExitMemoryLimit`**, **`Bugsee.startBlackout()`** before `launch()`, **`capture.logs`** vs **`Bugsee.log()`**, **`Bugsee.getSdkVersion()`** / **`getSdkBuild()`**, **`NdkOptions.CrashSignals`** (7.5.0), the feedback-listener lifetime (`Feedback.setOnNewFeedbackListener`), span-attribute normalisation (7.5.1), **shake / notification-bar triggers defaulting to off** (7.6.0), **`relaunch()`** always calling back, **`stop()`** cancelling a pending relaunch, or **secure-field masking while views move** (7.4.2).

For an app explicitly pinned to the **6.x** line (or when the user asks for "6.x" / the "legacy" SDK), switch to the [6.x skill](../bugsee-android-sdk-6x/SKILL.md).

> **Always verify against** [docs.bugsee.com/sdk/android/installation/](https://docs.bugsee.com/sdk/android/installation/) before implementing. Prefer Maven/Plugin Portal versions over the installation page's placeholders when they disagree.

---

## Phase 1: Detect

```bash
# Build system + language
ls build.gradle build.gradle.kts settings.gradle settings.gradle.kts 2>/dev/null
ls app/build.gradle app/build.gradle.kts 2>/dev/null
find app/src/main -name "*.kt" 2>/dev/null | head -3
find app/src/main -name "*.java" 2>/dev/null | head -3

# SDK versions — 7.x requires minSdk >= 21, AGP >= 8.6, Gradle >= 8.7
grep -E 'minSdk|targetSdk|compileSdk' app/build.gradle app/build.gradle.kts 2>/dev/null | head -6
grep -E 'com\.android\.tools\.build:gradle|agp|AGP' build.gradle build.gradle.kts settings.gradle settings.gradle.kts gradle/libs.versions.toml 2>/dev/null | head -5
cat gradle/wrapper/gradle-wrapper.properties 2>/dev/null | grep distributionUrl

# Existing Bugsee install
grep -ri "bugsee" app/build.gradle app/build.gradle.kts build.gradle build.gradle.kts settings.gradle* 2>/dev/null | head -10

# HTTP clients in use (decides which extension modules to add)
grep -rE 'com\.squareup\.okhttp3|io\.ktor:ktor-client|org\.chromium\.net|okhttp3\.OkHttpClient|HttpClient\(' app/build.gradle* app/src 2>/dev/null | head -10

# Compose?
grep -rE 'androidx\.compose|@Composable' app/build.gradle* app/src 2>/dev/null | head -5

# Native / NDK?
ls app/src/main/cpp app/src/main/jni 2>/dev/null
grep -rE 'ndk|externalNativeBuild|cmake' app/build.gradle* 2>/dev/null | head -5

# Application subclass + manifest (for programmatic-vs-auto-launch decision)
grep -r "extends Application\|: Application()" app/src/main --include="*.java" --include="*.kt" 2>/dev/null | head -3
grep -E 'android:name=|<application' app/src/main/AndroidManifest.xml 2>/dev/null | head -5
```

Decision table:

| Signal | Action |
|---|---|
| AGP < 8.6 or Gradle < 8.7 | **Stop** — tell user to upgrade before applying the Bugsee Gradle plugin. |
| `minSdk` < 21 | **Stop** — 7.x requires `minSdk = 21`. |
| `build.gradle.kts` present | Use Kotlin DSL snippets below. |
| `build.gradle` (Groovy) | Use Groovy snippets. |
| OkHttp 3/4 detected | Plugin auto-installs `bugsee-android-okhttp`; no manual wiring. WebSocket via `OkHttpClient.newWebSocket(...)` is captured automatically (plugin **4.0.3+**). |
| OkHttp 2 only | Not supported in 7.x — user must migrate to OkHttp 3/4 or use the [6.x skill](../bugsee-android-sdk-6x/SKILL.md). |
| Ktor 2.x / 3.x detected | Plugin auto-installs extension, but user must `install(BugseeKtor2Plugin)` / `install(BugseeKtor3Plugin.Plugin)` on every `HttpClient`. WebSocket on the OkHttp engine is automatic; on CIO, route calls through the `bugseeWebSocket` helper (plugin 4.0.3+). |
| Cronet detected | Plugin auto-installs extension, but user must wrap every engine with `BugseeCronet.instrument(engine)`. |
| Compose detected | Plugin auto-installs `bugsee-android-compose` + Kotlin compiler plugin (secure modifier + input capture). |
| Native / NDK code | Enable `ndk { enabled.set(true) }` — pulls `bugsee-android-ndk`. |
| Feedback UI wanted | `feedback.set(true)` — **not** auto-installed from other dependencies. |
| No Application subclass | Prefer manifest auto-launch (Phase 3 Option A). |

---

## Phase 2: Install

### Step 1 — Apply the Bugsee Gradle plugin (mandatory)

7.x requires the plugin. Without it, APM, main-thread misuse detection, log capture rewrites, OkHttp injection, and Compose secure redaction do not work. Pin plugin **4.1.1** with SDK **7.7.0** (current Maven Central release as of 2026-12-08; keep the two pins paired). Do not stay on 4.0.7: it pins bugsee-cli 0.6.0, which silently uploads nothing for NDK `SYMBOL_TABLE` symbols when the CLI's auto-update is off or its download host is unreachable; 4.0.8 pins bugsee-cli 0.8.1, and 4.1.0 raised the default to 0.9.0. Plugin 4.1.x needs **AGP 8.6+ and Gradle 8.7+** (Gradle 9 is supported). Plugin 4.x pairs with SDK 7.x; do not mix with plugin 3.x / SDK 6.x. There is no separate Gradle-plugin skill — apply the notes below from the [plugin release notes](https://docs.bugsee.com/sdk/android/gradle-plugin/releases/).

**Kotlin DSL (`app/build.gradle.kts`):**

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.bugsee.android.gradle") version "4.1.1"
}

bugsee {
    appToken("<your-app-token>")
    // In-app feedback messenger UI (default: off) — plugin pulls bugsee-android-feedback
    // feedback.set(true)
    // Native crash capture + NDK symbol upload (default: off) — plugin pulls bugsee-android-ndk
    // ndk {
    //     enabled.set(true)
    //     // forceDebugSymbolsUpload.set(true)    // re-upload even when the build UUID hasn't changed
    // }
    // Memory & thread leak detection (default: off) — plugin pulls bugsee-android-leak
    // leak { enabled.set(true) }
    // instrumentation {
    //     mainThreadMisuse.set(false)   // disable any individual hook if needed
    //     ktor.set(false)                // suppress auto-install of an extension
    // }
    // Do not disable mainThreadMisuse / log / thread / operationDispatch just to unbreak JVM unit tests — SDK 7.1.4+ keeps those tests passing with instrumentation on.
}
```

**Groovy (`app/build.gradle`):**

```groovy
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
    id 'com.bugsee.android.gradle' version '4.1.1'
}

bugsee {
    appToken '<your-app-token>'
    // ndk { enabled.set true }
}
```

Ensure plugin resolution in `settings.gradle[.kts]`:

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
        google()
    }
}
```

With the plugin applied, the core `com.bugsee:bugsee-android` artifact is auto-pulled (bounded to the same MAJOR.MINOR series as the plugin's `sdk-min-version`). Dependency-driven extensions (OkHttp, Ktor 2/3, Cronet, Compose) are auto-installed when the matching library is in the graph. Feedback, NDK, and leak are **not** dependency-driven — enable them with the DSL toggles above.

From plugin **4.0.6** (carried into 4.0.7, 4.0.8 and 4.1.x): variants that do **not** include Bugsee (e.g. `debugImplementation` only) are no longer instrumented or wired. Flavors are handled the same way. Plain `implementation` is unchanged — do not invent extra plugin flags for that case. The Compose launch crash fix requires SDK **7.1.4+**; **7.7.0** satisfies that — do not pair plugin 4.0.6+ with an older 7.1.x SDK. No DSL changes. Plugin 4.1.1 is the version this skill pins; its auto-added SDK floor is 7.5.0 (7.2.0 on 4.0.x).

> **Plugin 4.0.6 is broken — upgrade it on sight.** In apps built against the published SDK, 4.0.6 stripped the extension providers from the manifest without registering the extensions in their place: **NDK crash reporting, feedback, Compose, OkHttp, Ktor, Cronet and leak detection never ran**, with a green build and a normally working app. Because the Compose extension never installed, content marked `bugseeSecure` was **not masked** in report screenshots. 4.0.7 fixes it. If an app is on 4.0.6 and cannot move yet, stay on 4.0.5 or set `optimizeExtensionsLoading.set(false)` in `bugsee {}`. Also in 4.0.7 ([release notes](https://docs.bugsee.com/sdk/android/gradle-plugin/releases/)):
> - Only Bugsee's own extension providers are consolidated — a `Bugsee<Something>InitProvider` in the app or a wrapper SDK is no longer silently removed (4.0.0-beta10 → 4.0.6 removed them).
> - If the plugin would strip extension providers it cannot register (e.g. an SDK older than 7.0.0-beta11 declared with a non-literal version such as `7.+`), the build now **fails** naming the providers and pointing at `optimizeExtensionsLoading` — that error means "pin a literal SDK version", not "disable the plugin".
> - The built-in fallback uploader treats the server's "already uploaded" reply as success, so an unchanged mapping is no longer re-uploaded on every build.
> - The auto-added SDK floor was 7.2.0 on plugin 4.0.x and is **7.5.0 on 4.1.0+** (`[7.5.0,)` within the current major). Auto-pull can resolve 7.7.0, but pin **7.7.0** explicitly so the latest 7.x release is locked (7.4.0 reliability/API-clarity, 7.4.1 touch-capture, 7.4.2 lifecycle/privacy, 7.5.0 NDK crash signals, 7.5.1 version getters, 7.6.0 trigger defaults, 7.6.1 PixelCopy, 7.7.0 Maven Central latest).

> **Plugin 4.1.0 / 4.1.1 — what changed** ([release notes](https://docs.bugsee.com/sdk/android/gradle-plugin/releases/)). No DSL changes in 4.1.1; 4.1.0 added opt-in settings only. Pin **4.1.1**, not 4.1.0: 4.1.0 could silently drop native crash capture when the SDK is declared in another module (for example a Unity `unityLibrary`).
> - **Requirements:** AGP 8.6.0+ and Gradle 8.7+ (Gradle 9 supported); older versions fail early with a clear error. From 4.1.1 the AGP check runs regardless of plugin order.
> - **Plugin order no longer matters.** Before 4.1.0, listing Bugsee before the Android plugin silently did nothing.
> - **Library / KMP-library / fused-library / dynamic-feature / test modules** log one warning instead of failing. Dynamic-feature and test modules no longer get the SDK auto-added unless they use Compose — declare it `compileOnly` there if the module calls the SDK. Do not tell users these modules now fail the build.
> - **Native symbol upload** is registered only for non-debuggable variants, and unchanged uploads are skipped. Stored symbol tables upgrade automatically, so `forceDebugSymbolsUpload` is not needed. Because the native upload cache is now scoped to the endpoint, each app re-uploads native symbols once on its first build with 4.1.1.
> - **Extension registration (4.1.1):** the plugin decides what to remove and register from the Bugsee extension modules on the variant's runtime classpath. If a provider is removed with `tools:node="remove"` but its module stays, the plugin still registers that extension and warns; `optimizeExtensionsLoading = false` makes the manifest alone decide.
> - **bugsee-cli:** 4.1.0 raised the default to 0.9.0 (the notes state no change for 4.1.1). If the pinned CLI cannot be downloaded, 4.1.1 falls back to the newest cached CLI of the same major and at least the pinned version; the built-in Kotlin uploader remains the last resort.
> - **Java-only apps** on AGP 8.x with no Kotlin in the build need the Kotlin Gradle plugin on the build classpath (`apply false` in the root `plugins {}` block); the plugin README has the snippet.
> - **Opt-in settings, off unless the user asks** (see the release notes for names and syntax — do not invent DSL): `failOnUploadError` (fail the build when an upload does not complete; by default it only warns; do not recommend it by default), `ndk.useMergedNativeLibs`, `ndk.allBuildTypes`, per-variant `variant("<name>") { }` blocks, `composeInTests`, `assetsDependsOn(...)`, `warnLibraryModule`, `warnDebugOnlySdk`.

### Step 2 — Pin the core SDK (recommended)

An explicit `com.bugsee:bugsee-android` declaration wins over auto-pull and locks the runtime. Pin **7.7.0**. Avoid `+`.

**Kotlin DSL:**

```kotlin
dependencies {
    implementation("com.bugsee:bugsee-android:7.7.0")
    // Only if you did not use feedback.set(true) / ndk { enabled.set(true) } and need a manual pin:
    // implementation("com.bugsee:bugsee-android-feedback:7.7.0")
    // implementation("com.bugsee:bugsee-android-ndk:7.7.0")
}
```

**Groovy:**

```groovy
dependencies {
    implementation 'com.bugsee:bugsee-android:7.7.0'
}
```

To suppress auto-install of a dependency-driven extension, set the corresponding flag in `bugsee { instrumentation { ... } }` (e.g. `cronet.set(false)`). To opt out of core auto-pull entirely, `sdkAutoLoad.set(false)`.

> **Current stable releases (SDK re-verified 2026-12-08 against Maven Central; SDK lastUpdated 2026-12-07):** SDK `com.bugsee:bugsee-android:7.7.0` (and matching `bugsee-android-compose`, `bugsee-android-ndk`, `bugsee-android-feedback`, `bugsee-android-okhttp`, `bugsee-android-ktor-2`, `bugsee-android-ktor-3`, `bugsee-android-cronet`, `bugsee-android-leak` at **7.7.0**) and Gradle plugin `4.1.1` (`com.bugsee:bugsee-android-gradle-plugin` / Plugin Portal `com.bugsee.android.gradle`). The plugin tracks its own 4.x line, separate from the SDK — pin both together. 7.7.0 satisfies plugin 4.1.x's 7.5.0 SDK floor. Plugin 4.1.1 is the latest on Maven Central (4.1.0 / 4.1.1 appeared 2026-11-06 / 2026-11-07); see the [plugin release notes](https://docs.bugsee.com/sdk/android/gradle-plugin/releases/).
>
> **SDK 7.7.0 / plugin 4.1.1 — cite, do not invent APIs.** 7.7.0 pin and compatibility are under **SDK 7.7.0 — agent notes** below. 7.7.0 undeprecates `logException(Throwable, Map)` (it is the way to pass `ReportOptions`, including `VideoIncluded`), adds `Report.setVideoIncluded` / `isVideoIncluded`, a `Bugsee.upload(..., options)` overload, attachment caps (5 × 3 MB), `DetectAndReportExitMemoryLimit`, and stable `Bugsee<Kind>Exception` names for detector-made reports. 7.6.x added **no new public API or `Options` keys**; 7.6.0 turns shake and notification-bar triggers off by default; 7.6.1 is a PixelCopy screen-capture crash fix. 7.5.1 adds only `Bugsee.getSdkVersion()` / `getSdkBuild()` (no new `Options`); 7.5.0 added `NdkOptions.CrashSignals`; 7.4.2 is lifecycle/privacy (no new public API or `Options`). 7.4.0 public API is **additive**: `Bugsee.deleteCollectedDataOnDevice(includingIntermediate, includingBundles, callback)` and `Bugsee.logException(Throwable, String domain, int skipFrames)`; on 7.4.0–7.6.1 `logException(Throwable, Map)` was deprecated. [Gradle plugin 4.1.x](https://docs.bugsee.com/sdk/android/gradle-plugin/releases/)'s default `bugsee-cli` is **0.9.0** (per the plugin release notes for 4.1.0; 4.0.8 was 0.8.1). Agents should **not** advise workarounds 7.1.4 / 4.0.6 made unnecessary:
> - **Leave video out of one report (7.7.0).** `Report.setVideoIncluded(false)` / `Report.isVideoIncluded()`, `ReportOptions.VideoIncluded` on `Bugsee.logException(Throwable, Map)`, and `Bugsee.upload(summary, description, severity, labels, options)`. See [bug reporting](https://docs.bugsee.com/sdk/android/manual/bug-reporting/#leaving-the-video-out-of-a-report).
> - **Triggers (7.6.0).** Shake (`ReportingTriggerByShake`) and notification-bar (`ReportingTriggerByNotification`) triggers default to `false` (they were `true` before 7.6.0). Enable explicitly if the app relies on them. See [configuration](https://docs.bugsee.com/sdk/android/configuration/).
> - **`relaunch()` callback (7.4.2).** A relaunch that cannot run (SDK not launched, launching, or stopping) now calls back with `false` (the callback was previously skipped). A second `relaunch()` while one is in progress joins it and receives its outcome.
> - **`stop()` cancels a pending relaunch (7.4.2).** Calling `stop()` while a relaunch is stopping the SDK, or in the gap before it launches again, now leaves the SDK stopped. Before, the relaunch launched it again afterwards.
> - **Secure fields while they move (7.4.2).** A password field that scrolls, is flung in a list, is removed, or sits in a screen that transitions or pans for the keyboard is masked along its whole path (short margin and a brief trail). Rectangles follow what is on screen (a field partly scrolled under a bottom bar no longer swallows taps on the bar; a field re-attached without a new layout pass is masked again). Overlapping secure-mask rectangles are merged before paint — masked pixels do not change.
> - **Touches (7.4.1).** Touches are captured again for views with small numeric ids (especially React Native, and native apps whose view id collided with an internal one since 7.0.0). Reports had video but no touch data. No app code change.
> - **`deleteCollectedDataOnDevice` bundles (7.4.0).** The new overload `deleteCollectedDataOnDevice(includingIntermediate, includingBundles, callback)` can remove finished report bundles (logout / privacy). The two-argument method is unchanged and keeps bundles. A bundle mid-upload is kept; the result is `false`. Stop the SDK first ([data cleanup](https://docs.bugsee.com/sdk/android/privacy/cleanup/)).
> - **`logException` domain / skipFrames (7.4.0).** New `Bugsee.logException(Throwable, String domain, int skipFrames)`. On **7.4.0–7.6.1** `logException(Throwable, Map)` was deprecated — only `domain` / `skipFrames` ever worked, and omitting video on a single report was not supported. **7.7.0 undeprecates** the Map overload: it is the way to pass `ReportOptions` (`Domain`, `SkipFrames`, `VideoIncluded`). Add labels with `Report.addLabels` in a handler. See [crash & error reporting](https://docs.bugsee.com/sdk/android/manual/crash-error-reporting/) and [release notes](https://docs.bugsee.com/sdk/android/release-notes/).
> - **`capture.logs = false` (7.4.0).** Turns off automatic log capture only (`CaptureLogs` / `com.bugsee.option.capture.logs`). `Bugsee.log()` lines are always recorded, including when a log filter changes the line's source.
> - **Blackout before launch (7.4.0).** `Bugsee.startBlackout()` before `launch()` is honored until `endBlackout()`. A blackout ends on stop — call `startBlackout()` again before the next launch. A launch that starts blacked out reports `BlackoutStarted` after `Launched`; a stop with an active blackout reports `BlackoutEnded` before `Stopped`.
> - **`Bugsee.stop(callback)` (7.4.0).** A stop called during an in-progress stop waits for that stop (the callback used to run immediately). A callback that throws is logged and does not affect others. Stopping always completes — the SDK no longer stays in Stopping and blocks a later launch.
> - **Crash registration (7.4.0).** Crash reports from `logUnhandledException` / wrapper hooks are registered earlier. Uncaught Java crashes carry the real crash time (it was `0`).
> - **OkHttp POST body on early failure (7.4.0).** OkHttp can record a POST body on failures before write when OkHttp can safely read the body; otherwise unreadable. React Native `fetch` is in the unreadable group.
> - **Crashed video encoder (7.4.0).** Reports no longer wait for a crashed system video encoder — they send without video, with no 5s delay.
> - **Feedback greeting (7.4.0).** A cached-chat load failure no longer blocks the feedback greeting.
> - **Network bodies (7.3.1).** Capture no longer holds large bodies in memory. A body within `CaptureNetworkBodySizeLimit` is captured whole; a larger one is skipped whole and the event reports `SizeTooLarge` (the request itself is still reported). Ktor 2/3 streamed responses reach app code as they are read; OkHttp request bodies are captured while sent (never read ahead). Cronet, HttpEngine, and WebSocket text: oversized bodies are skipped whole, not truncated.
> - **Request lifecycle (7.3.1).** OkHttp, Ktor 2/3, Cronet, and HttpEngine report a request from the moment it is sent until the transfer really ends. A request body that becomes known later follows as an additional start event for the same request (same id and time) with `NetworkEvent.isOverride()` `true`. Redact each event by what it carries and key per-request state by event id. Cronet and HttpEngine request bodies are now captured.
> - **Unhandled exception = one crash (7.3.1).** `Bugsee.onUncaughtException`, `Bugsee.logUnhandledException`, and the Flutter / React Native / Cordova / Capacitor unhandled-error hooks file one crash, not a crash plus an error. Handlers and lifecycle events fire once.
> - **`DetectAndReportCrash=false` also disables NDK (7.3.1).** With `bugsee-android-ndk` present, native crashes were reported regardless of `DetectAndReportCrash`; 7.3.1 honors the flag. A native crash left on device from an earlier run with detection on is still reported once.
> - **SDK breadcrumbs restored (7.3.1).** The `ui.*` and `app.lifecycle` breadcrumbs the SDK records itself reach reports again.
> - **7.3.0 R8 background export.** In 7.3.0 the background job that exports reports could not be created in R8/ProGuard-shrunk apps. 7.3.1 fixes it — do not stay on 7.3.0 for that reason.
> - **`Bugsee.deleteCollectedDataOnDevice()` (7.3.1).** Actually clears captured data (it previously reported success while leaving capture data on the device). 7.4.0 adds the bundles overload above.
> - **Video last-frame hold (7.3.1).** A report that ends on a still screen holds the last shown frame until the end of the video instead of ending in black. Mid-video pauses and backgrounding remain black.
> - **OTel-shaped performance spans (7.3.1).** Report performance data follows the OpenTelemetry trace format: transactions as spans, HTTP request spans named by method not URL, each span carrying device/app/network context, span ids 16 hex characters. No new `Options`.
> - **Upgrade from 7.2.0 (and any 7.0.0-beta1+).** The SDK internal log attached to reports no longer records app HTTP URLs (including embedded credentials and query strings), `setUserIdentifier` / `setAttribute` values, performance-transaction URLs, or filter/listener text. Data written by an earlier 7.x is deleted on the first 7.3.0+ launch and never attached. Recommend the upgrade; do not invent a third-party leak — it stayed in the app's own Bugsee project.
> - **Ktor.** 7.2.0 `bugsee-android-ktor-2` / `bugsee-android-ktor-3` did not compile `install(BugseeKtor2Plugin)`, `install(BugseeKtor3Plugin.Plugin)`, or `bugseeWebSocket` in Kotlin apps. Pin **7.7.0**.
> - **Pending-report caps (defaults on).** `MaxDataSize` (150 MB), `MaxPendingReports` (30), `MaxPendingReportAge` (30 days). Past a limit, oldest unsent reports are deleted (errors before bugs before crashes). A device offline more than 30 days now drops the oldest instead of keeping them all.
> - **ReportHandler.** Handlers no longer run on the main thread (they now also run for hang/ANR). If a handler touches views, post to the main thread. With `ReportHandlerCallbackTimeout` `0`, a handler that never completes no longer holds the report indefinitely.
> - **`Bugsee.logException(null)`.** Now reports a simulated exception from the call site (groups by call site, not one empty issue).
> - **Network sanitizer.** Use `Bugsee.getDefaultNetworkSanitizer().sanitize(event)` inside a custom network filter to keep built-in redaction. Static `com.bugsee.library.shared.security.privacy.NetworkDataSanitizer` is deprecated; if both that package and `com.bugsee.library.contracts.exchange.*` are wildcard-imported, import one by name.
> - **JVM unit tests.** 7.1.4+ stops Bugsee from failing ordinary JVM unit tests. If someone disabled `mainThreadMisuse` / `log` / `thread` / `operationDispatch` instrumentation only to get a green test run, they can turn those back on.
> - **Host logging.** Logging statements in the host app are unaffected by failures inside Bugsee capture.
> - **Report UI / notifications.** Crash when the report screen is restored after process death; crash on light/dark theme change while a notification-opened report is on screen; Huawei Android 6 notification small-icon fallback; screenshot loss on some storage configs.
> - **Variant / flavor wiring (4.0.6+).** Variants (and flavors) that do not include Bugsee are left uninstrumented. Plain `implementation` is unchanged.
> - **Compose.** The Compose launch crash fix **requires SDK 7.1.4+**. **7.7.0** satisfies that. Keep the two pins paired.
> - **Instrumentation / APM.** Thread-instrumentation crash fix; failed DB/file operations are now timed (host exception handling unchanged). Manifest optimization is applied only when the SDK version supports it; already-minified third-party libraries are left as-is.

---

## Phase 3: Initialize

Pick one path.

### Option A — Manifest auto-launch (recommended)

No Application subclass needed, no `Bugsee.launch(...)` call. Add the token as `<meta-data>` under `<application>`:

```xml
<application ...>
    <meta-data
        android:name="com.bugsee.app-token"
        android:value="@string/bugsee_app_token" />
</application>
```

The SDK launches automatically at process start via `BugseeInitProvider`. Any option can be set via manifest metadata using the `com.bugsee.option.<group>.<name>` key; enums take the value name as a string (e.g. `"High"` for `FrameRate.High`).

```xml
<meta-data android:name="com.bugsee.option.capture.breadcrumbs" android:value="true" />
<meta-data android:name="com.bugsee.option.config.duration"     android:value="120" />
<meta-data android:name="com.bugsee.option.capture.video.adaptive" android:value="true" />
```

### Option B — Programmatic launch

Use when the token is fetched at runtime or options need dynamic values. Context is auto-discovered. If the token is also in the manifest, disable auto-init with `com.bugsee.auto-init` = `false`.

**Kotlin:**

```kotlin
import com.bugsee.library.Bugsee
import com.bugsee.library.contracts.options.Options

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        val options = hashMapOf<String, java.io.Serializable>(
            Options.Duration to 60,
            Options.CaptureVideoAdaptive to true
        )
        Bugsee.launch(this, "<your-app-token>", options)
    }
}
```

Shortest form (context resolved automatically): `Bugsee.launch("<your-app-token>")`.

**Java:**

```java
import com.bugsee.library.Bugsee;
import com.bugsee.library.contracts.options.Options;

public class MyApplication extends Application {
    @Override public void onCreate() {
        super.onCreate();
        HashMap<String, Serializable> options = new HashMap<>();
        options.put(Options.Duration, 60);
        options.put(Options.CaptureVideoAdaptive, true);
        Bugsee.launch(this, "<your-app-token>", options);
    }
}
```

A `Map` passed to `launch(...)` is a **full override**, not a merge with manifest metadata: any key left out of the map falls back to its registered default, not to the manifest value. If the token is in the manifest and auto-init is on, the SDK has already launched from the manifest and this call is ignored (a warning is logged). The 6.x `LaunchOptions` builder is removed.

---

## Phase 4: Configure (Optional)

All configuration flows through either (a) manifest `<meta-data>` entries, or (b) the `Map<String, Serializable>` passed to `Bugsee.launch(...)`. Keys live on `com.bugsee.library.contracts.options.Options`. Canonical table: [configuration](https://docs.bugsee.com/sdk/android/configuration/).

Common toggles (including 7.1.x / 7.2.0 / 7.3.0 setup-relevant options):

| `Options` constant | Manifest key | Default | Description |
|---|---|---|---|
| `Duration` | `com.bugsee.option.config.duration` | `60` | Video ring buffer duration (seconds). |
| `WifiOnlyUpload` | `com.bugsee.option.config.wifi-only-upload` | `false` | Restrict uploads to Wi-Fi. |
| `NotifyFlushDelay` | `com.bugsee.option.config.notify-flush-delay` | `0` | **7.2.0.** Coalescing window (ms) before the non-urgent `Bugsee.notify()` queue drains. `0` starts the drain as soon as a notification is persisted. Does not affect an urgent skip-ahead POST. |
| `MaxDataSize` | `com.bugsee.option.config.max-data-size` | `150` | **7.3.0.** Cap on unsent report data on device (MB, minimum `10`). Past a limit, oldest reports are deleted. |
| `MaxPendingReports` | `com.bugsee.option.config.max-pending-reports` | `30` | **7.3.0.** Max unsent reports (minimum `1`). |
| `MaxPendingReportAge` | `com.bugsee.option.config.max-pending-report-age` | `30` | **7.3.0.** Max age of unsent reports in days. `0` or less turns aging off. |
| `DetectAndReportHang` | `com.bugsee.option.detect.hang` | `false` | Main-thread hang detection. |
| `DetectAndReportHangSampling` | `com.bugsee.option.detect.hang.sampling` | `true` | **7.2.0.** Sample the main thread during a hang and attribute the report to the culprit stack. Takes effect only when `DetectAndReportHang` is enabled. |
| `DetectAndReportMainThreadMisuse` | `com.bugsee.option.detect.main_thread_misuse` | `false` | Flag I/O / network / DB / `SharedPreferences` on main thread. Requires plugin `mainThreadMisuse` instrumentation. |
| `DetectAndReportExit` | `com.bugsee.option.detect.exit` | `true` | Master switch for `ApplicationExitInfo`-based exit reports (7.1 default). |
| `DetectAndReportAnrSampling` | `com.bugsee.option.detect.anr.sampling` | `true` | **7.2.0.** Sample the main thread during an ANR and attribute the report to the culprit stack. Takes effect only when `DetectAndReportExitNotResponding` is enabled. |
| `DetectAndReportExitLowMemoryBackgroundAsError` | `com.bugsee.option.detect.exit.bg_low_memory_as_error` | `false` | **7.3.0.** Report a background low-memory kill as a non-fatal error instead of a crash. Foreground kills stay crashes. |
| `DetectAndReportExitMemoryLimit` | `com.bugsee.option.detect.exit.memory_limit` | `true` | **7.7.0.** Report Android 17 Memory Limiter kills as `AppExit::MemoryLimit`. Requires `DetectAndReportExit`. |
| `CaptureVideoFrameRate` | `com.bugsee.option.capture.video.frame-rate` | `High` | `Low` / `Medium` / `High`. |
| `CaptureVideoAdaptive` | `com.bugsee.option.capture.video.adaptive` | `false` | **7.1.0.** Skip capturing new frames while nothing on screen has been redrawn (at least one frame per second). Lowers CPU/battery on idle screens. |
| `CaptureNetworkOnLaunch` | `com.bugsee.option.capture.network.on-launch` | `false` | **7.1.0.** Subscribe the network provider during `launch()` instead of when capture starts, so startup requests are not missed. |
| `CaptureRespectFlagSecure` | `com.bugsee.option.capture.respect-flag-secure` | `true` | **7.1.0.** Honor `WindowManager.LayoutParams.FLAG_SECURE`: those windows are blanked in video and screenshots, excluded from the view hierarchy, and their input is dropped. An app that sets `FLAG_SECURE` broadly will see empty recordings after upgrading — set to `false` to restore pre-7.1.0 behavior. |
| `ReportingTriggerByShake` | `com.bugsee.option.reporting.triggers.shake` | `false` | Shake-to-report gesture. **Off since 7.6.0** (was `true`). Enable explicitly if wanted. |
| `ReportingTriggerByScreenshot` | `com.bugsee.option.reporting.triggers.screenshot` | `false` | Screenshot-to-report trigger. |
| `ReportingTriggerByNotification` | `com.bugsee.option.reporting.triggers.notification-bar` | `false` | Notification-bar report trigger. **Off since 7.6.0** (was `true`). Enable explicitly if wanted. |
| `PerformanceMonitoring` | `com.bugsee.option.performance.enabled` | `true` | APM master switch. |
| `PerformanceSampleRate` | `com.bugsee.option.performance.sample-rate` | `0.01` | Standalone-upload probability per transaction (capture is unaffected). |

> **Shake and notification triggers are off by default on Android 7.6.0+.** `ReportingTriggerByShake` (`com.bugsee.option.reporting.triggers.shake`) and `ReportingTriggerByNotification` (`com.bugsee.option.reporting.triggers.notification-bar`) default to `false`, so all four built-in triggers are off unless you turn them on. Apps that set either option explicitly are unaffected. A configuration saved by an older SDK can restore the old `true` values until the app has launched once on 7.6.0+. Enable them explicitly if wanted. See [configuration](https://docs.bugsee.com/sdk/android/configuration/) and [release notes](https://docs.bugsee.com/sdk/android/release-notes/).

### NDK native crashes (`bugsee-android-ndk`)

Native crash detection is **not** in the core artifact. Enable it with the plugin DSL (`ndk { enabled.set(true) }`) or `implementation("com.bugsee:bugsee-android-ndk:7.7.0")`. The programmatic constants are `NdkOptions.DetectAndReport` and, from **7.5.0**, `NdkOptions.CrashSignals` (`com.bugsee.option.capture.crash-signals`: a bit set of `CrashSignals` `ABRT`, `SEGV`, `BUS`, `ILL`, `FPE`, `TRAP`, or `ALL`; the default `CrashSignals.DEFAULT` means every signal, read once when the handler is first armed — never OR it with other bits, `DEFAULT | SEGV` resolves to `SEGV` only; to exclude signals start from `ALL`, e.g. `ALL & ~(SEGV | BUS)`; a signal left out keeps its previous handler, which matters for a Mono runtime — Unity's Mono backend, Xamarin; also `FPE` on x86/x86_64 — while IL2CPP Unity apps must keep `SEGV` reports). Both are in `com.bugsee.library.contracts.options.NdkOptions` (the `com.bugsee.library.ndk.contracts.options.NdkOptions` alias is `@Deprecated`), **not** the removed `Options.DetectAndReportCrashNdk`. Manifest key `com.bugsee.option.detect.crash-ndk` is unchanged; default is `true` once the module is on the classpath. From **7.3.1**, `DetectAndReportCrash` set to `false` also turns off native crash reporting (with the NDK extension present, earlier 7.x reported native crashes whatever `DetectAndReportCrash` said). A native crash an earlier run with detection on left on the device is still reported once. See [native crashes](https://docs.bugsee.com/sdk/android/issue-detection/native-crashes/).

### WebSocket

OkHttp `newWebSocket(...)` traffic (connection lifecycle, frames, close/error) is captured automatically when the OkHttp extension is installed (Gradle plugin **4.0.3+**; use 4.1.1 — 4.0.6 never registered the OkHttp extension). Ktor on the OkHttp engine is automatic; on CIO, route calls through the `bugseeWebSocket` helper. `NetworkEventStage.WebSocket` is the stage value for custom events.

### `FLAG_SECURE`

Windows that set `FLAG_SECURE` (including payment/DRM surfaces that set it for you) are protected by default since 7.1.0 via `CaptureRespectFlagSecure`. See [privacy / video](https://docs.bugsee.com/sdk/android/privacy/video/).

### `Bugsee.notify()` (7.2.0)

Sends a title (required; empty title is a no-op), optional body, optional `IssueSeverity`, and optional `Map<String, String>` extra rows to the app's configured Slack/Teams/webhook integrations **without** creating an issue or running the report pipeline. No-op if the SDK has not launched (not buffered). Queued to disk and delivered in batches while offline; payloads larger than 256 KiB are rejected. The five-argument overload's `urgent` flag attempts an immediate skip-ahead POST when the call is in the main process, a session is active, and the network is reachable (honoring `WifiOnlyUpload`); otherwise it queues like a non-urgent call. Tune batching with `NotifyFlushDelay` (default `0`). Full contract: [notification relay](https://docs.bugsee.com/sdk/android/notification-relay/).

```kotlin
import com.bugsee.library.Bugsee
import com.bugsee.library.contracts.options.IssueSeverity

Bugsee.notify("Payment webhook failed")
Bugsee.notify("Payment webhook failed", "returned 500 for order 42", IssueSeverity.High)

val fields = linkedMapOf("order_id" to "42", "status_code" to "500")
Bugsee.notify("Payment webhook failed", "returned 500 for order 42", IssueSeverity.Critical, fields, true)
```

### Hang / ANR culprit-stack sampling (7.2.0)

When hang or ANR detection is on, the SDK samples the main thread for the duration of the freeze and uses the derived culprit stack as the report signature (the original stack still travels in the thread list). Controlled by `DetectAndReportHangSampling` and `DetectAndReportAnrSampling` — both **on by default**, and each takes effect only when its parent is enabled (`DetectAndReportHang` / `DetectAndReportExitNotResponding`). Existing hang and ANR issues regroup once after upgrade. Background ANRs on API 30+ keep the old single-snapshot stack for now.

### View hierarchy v3 (7.2.0)

The captured view-hierarchy document is version 3: every window on the display (dialogs, popups, toasts, …), a root `display` object (size, rotation, insets, cutouts), `window_kind`, Z-order, and richer per-node fields (layout id, `clip_children`, background color). Other exported streams stay at version 2. No new `Options` toggle — `CaptureViewHierarchy` is unchanged.

### `Bugsee.deleteCollectedDataOnDevice()` (7.4.0 bundles overload)

The SDK must be stopped first ([data cleanup](https://docs.bugsee.com/sdk/android/privacy/cleanup/)). The two-argument `deleteCollectedDataOnDevice(includingIntermediate, callback)` still keeps finished report bundles. The 7.4.0 overload `deleteCollectedDataOnDevice(includingIntermediate, includingBundles, callback)` also removes unsent finished bundles (logout / privacy). A bundle that is being uploaded is kept and the result is `false`. Session attributes are separate — `clearAttribute` / `clearAllAttributes`. Cite [release notes 7.4.0](https://docs.bugsee.com/sdk/android/release-notes/).

### `Bugsee.logException` domain / skipFrames (7.4.0) and Map options (7.7.0)

`Bugsee.logException(Throwable, String domain, int skipFrames)` sets the domain and the number of stack frames to skip. On **7.4.0–7.6.1** `logException(Throwable, Map)` was deprecated — only `domain` and `skipFrames` ever had an effect, and omitting video on a single report was not supported. **7.7.0 undeprecates** the Map overload: it is the way to pass `ReportOptions` (`Domain`, `SkipFrames`, and `VideoIncluded`). Add labels with `Report.addLabels` in a report handler. Cite [release notes](https://docs.bugsee.com/sdk/android/release-notes/) and [crash & error reporting](https://docs.bugsee.com/sdk/android/manual/crash-error-reporting/).

### Leave the video out of a single report (7.7.0)

`Report.setVideoIncluded(false)` / `Report.isVideoIncluded()`, the `ReportOptions.VideoIncluded` key on `Bugsee.logException(Throwable, Map)`, and `Bugsee.upload(summary, description, severity, labels, options)`. The report manifest then carries an absent `video` entry with reason `excluded_by_app` (or `low_disk_memory` if export failed). `logUnhandledException` and crash reports ignore the key. See [bug reporting](https://docs.bugsee.com/sdk/android/manual/bug-reporting/#leaving-the-video-out-of-a-report).

### Blackout before launch (7.4.0)

`Bugsee.startBlackout()` / `endBlackout()` blank video and drop touches ([lifecycle](https://docs.bugsee.com/sdk/android/lifecycle/)). From 7.4.0, `startBlackout()` before `launch()` is honored until `endBlackout()`. A blackout ends when the SDK stops — call `startBlackout()` again before the next `launch()`. A launch that starts blacked out reports `BlackoutStarted` after `Launched`; a stop with an active blackout reports `BlackoutEnded` before `Stopped`.

### SDK 7.7.0 — agent notes

- **Pin.** Maven Central latest (`lastUpdated` 2026-12-07; re-verified 2026-12-08) with matching compose/ndk/feedback/okhttp/ktor-2/ktor-3/cronet/leak artifacts. Plugin 4.1.1 works with SDK 7.7.0 (its auto-added SDK floor is 7.5.0); see the plugin release notes. [React Native 7.0.0-beta1 through 7.0.0-beta3](https://docs.bugsee.com/sdk/react_native/release-notes/) wrap an older Android SDK — that is the RN package pin, not this skill's Android pin.
- **Detector exception names.** Reports the SDK builds itself (ANR, hang, exit, anomaly and similar) are named `Bugsee<Kind>Exception`, derived from their domain. Issues regroup once after the upgrade.
- **Attachments.** Limited to 5 per report and 3 MB each (was 1000 count, no size limit). An attachment over either limit is skipped with a warning. See [report handler — attachments](https://docs.bugsee.com/sdk/android/report-handler/#attachments).
- **`createReport(...)` / `upload(Report)`.** Refused unless the SDK is launched: the `createReport` listener receives `null` and `upload(Report)` is a no-op, instead of building a report with no capture behind it.
- **Android 17 Memory Limiter.** Reported by default as `AppExit::MemoryLimit`. Turn off with `DetectAndReportExitMemoryLimit` (`com.bugsee.option.detect.exit.memory_limit`, default `true`; requires `DetectAndReportExit`). See [abnormal exits](https://docs.bugsee.com/sdk/android/issue-detection/exits/).
- **`app.permissions`.** Reports now carry the permissions the app requests. Keys are full permission names, with `.` replaced by `:` on the wire (`android:permission:CAMERA`).
- **Leave video out of one report.** `Report.setVideoIncluded(false)` / `Report.isVideoIncluded()`, `ReportOptions.VideoIncluded` for `Bugsee.logException(Throwable, Map)`, and `Bugsee.upload(summary, description, severity, labels, options)`. See [bug reporting](https://docs.bugsee.com/sdk/android/manual/bug-reporting/#leaving-the-video-out-of-a-report).
- **`logException(Throwable, Map)` is no longer deprecated.** It is the way to pass `ReportOptions`. The 7.4.0 deprecation and "omitting video on a single report is not supported" statements apply only through 7.6.1.
- **`CaptureLogsUseAllSources` is deprecated** and has no effect. The SDK always captures the default logcat sources; the key is still accepted.

### SDK 7.6.1 — agent notes

- **Patch.** PixelCopy screen-capture crash fix on top of 7.6.0 (`lastUpdated` 2026-11-26). Plugin 4.1.1 works with SDK 7.6.1 (its auto-added SDK floor is 7.5.0). Superseded by 7.7.0.
- **Screen capture.** A native `SIGSEGV` during screenshot/video capture is fixed (Android 7.0 / API 24+): an Activity or `SurfaceView` torn down mid-`PixelCopy` no longer crashes the app. The SDK copies the surface privately and skips the frame if the copy cannot be made.
- **Compatibility.** No new public API or `Options`. Includes everything in 7.6.0.

### SDK 7.6.0 — agent notes

- **Triggers off by default.** `ReportingTriggerByShake` and `ReportingTriggerByNotification` default to `false` (they were `true` in 7.5.1 and earlier). All four built-in triggers are off unless the app turns them on. Enable explicitly if wanted. Apps that already set either option keep working. A saved configuration from an older SDK can restore the old `true` values until the first 7.6.0+ launch. See [configuration](https://docs.bugsee.com/sdk/android/configuration/) and [release notes 7.6.0](https://docs.bugsee.com/sdk/android/release-notes/).
- **No new options.** The option-key set is the same as 7.5.1; only those two defaults changed. Do not invent APIs.
- **Other 7.6.0 behavior** (cite the [release notes](https://docs.bugsee.com/sdk/android/release-notes/); do not invent APIs): `HttpURLConnection` keeps the URL as written (no percent-decode); response-body capture no longer blocks the caller; recovered-report uploads honour `WifiOnlyUpload`; WebView clients receive `onRenderProcessGone` / `onSafeBrowsingHit`; HTTP breadcrumb URLs are redacted; auto-launch after process restart starts components with restored options.

### SDK 7.5.1 — agent notes

- **Version getters.** `Bugsee.getSdkVersion()` (e.g. `"7.5.1"`) and `Bugsee.getSdkBuild()` (the short commit hash) are static, read-only, work before `launch()` and are kept through R8. Compare them with the environment (`sdk.version` / `sdk.build`) of **live** reports only; a recovered report keeps the identity of the session that produced it.
- **Host-set objects are held strongly.** The report handler (`setReportHandler`), the network/log/breadcrumb filters (`setNetworkEventFilter`, `setLogEventFilter` / `setLogFilter`, `setBreadcrumbFilter`), the lifecycle listener (`setLifecycleEventsListener`), a wrapper (`setWrapper`) and the feedback listener (`Feedback.setOnNewFeedbackListener`) stay referenced by SDK-wide state until replaced or set to `null`. Never capture an Activity, Fragment or View in them (hold UI objects through a `WeakReference`, not the listener itself). The feedback listener also survives `stop()` / `launch()` / `relaunch()`: set it once, and pass `null` when its owner goes away (`null` applies asynchronously, so one more callback may arrive on a worker thread).
- **Span attributes are normalized when set.** `Bugsee.startTransaction(..., attributes)` and `Span.setAttribute` copy the value at the call (`Span.getAttributes()` returns copies): strings, booleans and the standard boxed number types are kept; other `Number`s become `Long`, `CharSequence` becomes `String`, collections and maps are copied, and other objects become their `toString()`. The copy and `toString()` run on the calling thread (often main), so keep values cheap. That text can reach `performance.json` in reports and uploaded transactions (it used to be dropped from reports), so do not put sensitive objects in span attributes.
- **Startup transaction.** If the first Activity is destroyed before its first draw (not a configuration change), the startup transaction ends `CANCELLED` instead of staying open until `stop()`.
- **Compatibility.** The only new public API is the two getters; no new `Options`. The rest is memory-leak, out-of-memory and lifecycle fixes (WebView, privacy masking, Compose, screen capture, report dialog, leak and feedback extensions) that need no app change.

### SDK 7.5.0 — agent notes

- **NDK crash signals.** `NdkOptions.CrashSignals` was added; see **NDK native crashes** under Phase 4.
- **Native libraries and attachments.** A missing or unlinked `libbugsee-native` no longer crashes the app (video capture is skipped). Attachments cannot change after the report is submitted: a late `addAttachment` is refused and a still-open `openStream()` stream drops later writes, so flush or close any buffered wrapper before submit.

### SDK 7.4.2 — agent notes

- **Lifecycle.** `relaunch()` always calls back: a relaunch that cannot run (SDK not launched, launching, or stopping) calls back with `false`; a second `relaunch()` while one is in progress joins it and receives its outcome. `stop()` during a pending relaunch (while the SDK is stopping, or in the gap before it launches again) leaves the SDK stopped.
- **Secure fields.** Masks follow a field while it scrolls, is flung, is removed, or sits in a transitioning/panning screen (short margin and a brief trail). Rectangles follow what is on screen. Overlapping masks are merged before paint; masked pixels do not change.
- **Compatibility.** **No new public API or `Options`.**

### SDK 7.4.1 — agent notes

- **Touches.** Touches are captured again for views with small numeric ids (especially React Native, and any native app whose view id collided with an internal one). This regressed in 7.0.0: reports had video but no touch data. No app code change.

### SDK 7.4.0 — agent notes

- **`deleteCollectedDataOnDevice` bundles.** New overload `deleteCollectedDataOnDevice(includingIntermediate, includingBundles, callback)` removes finished report bundles (logout / privacy). The two-argument method is unchanged and keeps bundles. A bundle mid-upload is kept; result `false`.
- **`logException(Throwable, String domain, int skipFrames)`.** New way to set domain and frames to skip. On **7.4.0–7.6.1** `logException(Throwable, Map)` was deprecated — only `domain` / `skipFrames` ever worked, and omitting video on a single report was not supported. **7.7.0 undeprecates** the Map overload (it is the way to pass `ReportOptions`, including `VideoIncluded`); labels via `Report.addLabels` in a handler. See [crash & error reporting](https://docs.bugsee.com/sdk/android/manual/crash-error-reporting/).
- **`capture.logs = false`.** Turns off automatic log capture only. `Bugsee.log()` lines are always recorded, including when a log filter changes the line's source.
- **Blackout before launch.** `Bugsee.startBlackout()` before `launch()` is honored until `endBlackout()`. Blackout ends on stop — call `startBlackout()` again before the next launch. Launch that starts blacked out reports `BlackoutStarted` after `Launched`; stop with an active blackout reports `BlackoutEnded` before `Stopped`.
- **`Bugsee.stop(callback)`.** During an in-progress stop, waits for that stop (the callback used to run immediately). A callback that throws is logged and does not affect others. Stopping always completes — no stuck Stopping that blocks a later launch.
- **Crash reports.** Registered earlier (`logUnhandledException` / wrapper hooks). Uncaught Java crashes carry the real crash time (it was `0`).
- **OkHttp.** Can record a POST body on failures before write when OkHttp can safely read the body; otherwise unreadable. React Native `fetch` is in the unreadable group.
- **Video encoder.** Reports no longer wait for a crashed system video encoder (send without video, no 5s delay).
- **Feedback.** A cached-chat load failure no longer blocks the feedback greeting.
- **Compatibility.** New public API as above. **No new `Options`.**

### SDK 7.3.1 — agent notes

- **Network capture.** Large bodies are no longer held in memory. A body within `CaptureNetworkBodySizeLimit` is captured whole; a larger one is skipped whole (`SizeTooLarge`) and the request is still reported. Requests are reported from send until the transfer really ends (OkHttp, Ktor 2/3, Cronet, HttpEngine). Cronet and HttpEngine request bodies are captured.
- **`NetworkEvent.isOverride()` / `setOverride(boolean)`.** New public API with default implementations — custom `NetworkEvent` implementations keep compiling. A filter can receive more than one event for the same request: the start, then an additional start that carries the request body with `isOverride()` `true`. Redact each event by what it carries; key per-request state by event id.
- **Unhandled exception = one crash, not crash+error.** `Bugsee.onUncaughtException`, `Bugsee.logUnhandledException`, and wrapper unhandled-error hooks file one crash. Handlers and lifecycle events fire once.
- **`DetectAndReportCrash=false` also disables NDK.** See the NDK section above.
- **SDK breadcrumbs restored.** `ui.*` and `app.lifecycle` breadcrumbs the SDK records itself reach reports again.
- **7.3.0 R8 background export.** Apps shrunk with R8 or ProGuard could not create the background export job on 7.3.0; 7.3.1 fixes it.
- **`Bugsee.deleteCollectedDataOnDevice()`** actually clears captured data.
- **Video last-frame hold.** A still screen at the end of a report holds the last shown frame instead of ending in black. Mid-video pauses and backgrounding remain black.
- **OTel-shaped performance spans.** Transactions are recorded as spans; HTTP request spans are named by method, not URL; span ids are 16 hex characters. **No new `Options`.**

### SDK 7.3.0 — agent notes

- **Pending-report caps are on by default.** Raise or disable them only if the app must retain a long offline queue; otherwise leave the defaults. Deletion order is errors, then bug reports, then crashes; the newest crash and in-flight uploads are kept.
- **Report handlers and UI.** `ReportHandler` runs off the main thread. Post view work with `Handler(Looper.getMainLooper())`. Crash handling can still occasionally invoke the handler on the main thread — keep it short. `Report.addAttachment(File, name, mimeType, move)` (and the `byte[]` overload) add files without loading them into memory; both return `null` if the report is already submitted. `Report.setScreenshot(displayId, bitmap, annotated)` / `isScreenshotAnnotated(displayId)` mark user-drawn screenshots; only annotated ones show as annotations on the issue.
- **Launch map enums.** Pass enum options by name in the launch `Map` (e.g. `"High"` for `VideoQuality`), matched case-insensitively like the manifest. Before 7.3.0 a string value was accepted but ignored.
- **`Bugsee.getHostLaunchOptions()`** returns options the app supplied (launch map or manifest) without SDK defaults. `Bugsee.getLaunchOptions()` still returns the options in effect.
- **Custom network events.** If you build events with `Bugsee.getExchangeFactory()`, stamp them with `BugseeExchangeFactory.currentTimestamp()` — clock changes no longer drop events.

### `Bugsee.getStatus()`

```kotlin
import com.bugsee.library.contracts.lifecycle.BugseeStatus

when (Bugsee.getStatus()) {
    BugseeStatus.Launched -> { /* running */ }
    BugseeStatus.Launching, BugseeStatus.Stopping -> { /* in transition */ }
    BugseeStatus.Stopped -> { /* not running */ }
}
```

`Bugsee.getLaunched()` remains the boolean shortcut (`true` between a successful launch/auto-init and the next `stop()`). From **7.4.0**, `Bugsee.stop(callback)` during an in-progress stop waits for that stop, and stopping always completes (the SDK no longer stays in `Stopping` and refuses a later `launch()`). From **7.4.2**, a `relaunch()` that cannot run calls back with `false` (the callback was previously skipped), a second `relaunch()` while one is in progress joins it, and `stop()` during a pending relaunch leaves the SDK stopped. See [lifecycle](https://docs.bugsee.com/sdk/android/lifecycle/) and [release notes 7.4.2](https://docs.bugsee.com/sdk/android/release-notes/).

Network client wiring (required for non-OkHttp clients):

- **OkHttp 3/4** — transparent; plugin injects `BugseeOkHttpInterceptor` into every `OkHttpClient.Builder.build()`. No code changes.
- **Ktor 2** — `install(BugseeKtor2Plugin)` on every `HttpClient { ... }`.
- **Ktor 3** — `install(BugseeKtor3Plugin.Plugin)` on every `HttpClient { ... }`.
- **Cronet** — `val engine = BugseeCronet.instrument(CronetEngine.Builder(ctx).build())` for every engine.

Delete all 6.x manual wiring (`Bugsee.addNetworkLoggingToOkHttpBuilder(...)`, `addNetworkLoggingToKtorHttpClient(...)`, etc.) — those methods no longer exist and the code will not compile.

Full reference: [configuration](https://docs.bugsee.com/sdk/android/configuration/) · [network](https://docs.bugsee.com/sdk/android/network/) · [gradle-plugin](https://docs.bugsee.com/sdk/android/gradle-plugin/).

---

## Verification

Build and run. On launch, the Bugsee floating report button appears. Confirm end-to-end delivery:

```kotlin
// Programmatic trigger
Bugsee.showReportDialog()

// Or test crash capture (remove after verifying)
throw RuntimeException("Bugsee 7.x smoke test")

// Or logged exception
Bugsee.logException(IllegalStateException("test"))
```

Check the Bugsee dashboard for the incoming report. If APM is enabled, hit a few screens and HTTP endpoints, then inspect the Performance tab for `ui.load`, `ui.display`, `http.client`, `db.*`, and `file.*` spans.

---

## Debug Symbols

The Bugsee Gradle plugin applied in Phase 2 already uploads the R8/ProGuard `mapping.txt` on each release build, and NDK symbols when `ndk { enabled.set(true) }` is set. **For a Gradle project that is the whole answer** — nothing else to wire.

Outside Gradle — a prebuilt APK, or a CI job that only has the artifacts — upload with the [Bugsee CLI](../bugsee-cli/SKILL.md):

```bash
bugsee-cli debug-files upload ./app/build/outputs/mapping/release \
    --version 1.4.0 --build 1400
```

`--version` / `--build` must match the shipped build, or the symbol is accepted and never resolves a crash.

Full workflow: [`bugsee-upload-symbols`](../bugsee-upload-symbols/SKILL.md) · [Gradle plugin](https://docs.bugsee.com/sdk/android/gradle-plugin/).

---

## Documentation Links

- [Installation](https://docs.bugsee.com/sdk/android/installation/)
- [Configuration](https://docs.bugsee.com/sdk/android/configuration/)
- [NDK options](https://docs.bugsee.com/sdk/android/configuration/ndk/)
- [Gradle plugin](https://docs.bugsee.com/sdk/android/gradle-plugin/)
- [SDK release notes](https://docs.bugsee.com/sdk/android/release-notes/)
- [Gradle plugin releases](https://docs.bugsee.com/sdk/android/gradle-plugin/releases/)
- [Network events](https://docs.bugsee.com/sdk/android/network/)
- [Issue detection](https://docs.bugsee.com/sdk/android/issue-detection/)
- [Native crashes](https://docs.bugsee.com/sdk/android/issue-detection/native-crashes/)
- [Privacy / video (`FLAG_SECURE`)](https://docs.bugsee.com/sdk/android/privacy/video/)
- [Privacy / network (`getDefaultNetworkSanitizer`)](https://docs.bugsee.com/sdk/android/privacy/network/)
- [Data cleanup / `deleteCollectedDataOnDevice`](https://docs.bugsee.com/sdk/android/privacy/cleanup/)
- [Crash & error reporting / `logException`](https://docs.bugsee.com/sdk/android/manual/crash-error-reporting/)
- [Bug reporting / leaving the video out](https://docs.bugsee.com/sdk/android/manual/bug-reporting/#leaving-the-video-out-of-a-report)
- [Report handler / attachments](https://docs.bugsee.com/sdk/android/report-handler/#attachments)
- [Notification relay / `Bugsee.notify()`](https://docs.bugsee.com/sdk/android/notification-relay/)
- [Lifecycle / `getStatus`](https://docs.bugsee.com/sdk/android/lifecycle/)
- [Performance / APM](https://docs.bugsee.com/sdk/android/performance/)
- [Migration from 6.x](https://docs.bugsee.com/sdk/android/migration/)

---
name: bugsee-ios-sdk
description: Full Bugsee SDK setup for iOS, tvOS and visionOS (7.x — the current SDK). Use when asked to add Bugsee to iOS, install Bugsee via SPM, migrate a Bugsee 6.x integration to 7.x, or set up bug reporting, crash reporting, video recording, APM, or build size analysis for iOS applications. For legacy 6.x apps, use bugsee-ios-sdk-6x.
license: MIT
category: sdk-setup
parent: bugsee-sdk-setup
disable-model-invocation: true
allowed-tools: Read, Edit, Write, WebFetch, Glob, Grep
---

> [All Skills](../../SKILL_TREE.md) > [SDK Setup](../bugsee-sdk-setup/SKILL.md) > iOS SDK

# Bugsee iOS SDK

Opinionated wizard that scans an iOS project and either wires up Bugsee 7.x from scratch or migrates an existing 6.x integration — core SDK via Swift Package Manager, the separate Feedback package, breadcrumbs, blackout, and the new option-key family.

> **7.x is the current iOS SDK** (GA since 7.0.0). Latest release: `7.2.0` on `https://github.com/bugsee/spm` and `https://github.com/bugsee/feedback-spm` (tagged 2026-12-07; verified 2026-12-07 against the SPM tags). 7.2.0 runs report handler callbacks off the main thread, caps a report at 5 attachments, and lets an app leave the video out of a single report — pin, upgrade checks, and "do not invent APIs" are under **SDK 7.2.0 — agent notes**. Use `from: "7.2.0"` (Xcode: **Up to Next Major Version**). If you are maintaining an app that stays on the 6.x line, use the legacy [6.x skill](../bugsee-ios-sdk-6x/SKILL.md) instead; when upgrading from 6.x, follow the [migration guide](https://docs.bugsee.com/sdk/ios/migration/).

## Invoke This Skill When

- User asks to add Bugsee to an iOS, tvOS or visionOS app, or to set up bug reporting / crash reporting with Bugsee on iOS.
- User asks to upgrade or migrate an existing Bugsee 6.x integration to 7.x.
- User mentions **breadcrumbs** (`Bugsee.addBreadcrumb`, `setBreadcrumbFilter`, `getExchangeFactory`).
- User mentions **blackout** (`startBlackout`, `endBlackout`, `isBlackout`).
- User mentions **notification relay** (`Bugsee.notify`).
- User mentions **shake-to-report** (`shakeToReport` / `BugseeOptionReportingTriggerByShake`) being off by default in 7.1.0.
- User mentions the **report handler** (`Bugsee.setReportHandler`, `BugseeReportHandler`), the **Crash Report Extension** (`BugseeCrashExtension`), or the separate **`BugseeFeedback`** package.
- User wants to **leave the video out of a report** (`videoIncluded`, `BugseeReportOptionVideoIncluded`, the `…options:` variants of `upload`, `logError` and `logException`), or report **attachments** are missing (`addAttachment`, `bugseeAttachmentsForReport:`).
- User mentions the `BugseeOption*` key family, `setUserIdentifier`, `showReportDialog`, `addSecureView`, or `addSecureRectangle`.
- User needs **tvOS** or **visionOS** support (7.x only).

Switch to the [6.x skill](../bugsee-ios-sdk-6x/SKILL.md) only when the user wants to stay on 6.x (for example, an app that must keep supporting iOS 12–14 or keep CocoaPods).

> **Always verify against** [docs.bugsee.com/sdk/ios/installation/](https://docs.bugsee.com/sdk/ios/installation/) before implementing. 7.x docs live under `/sdk/ios/`; the 6.x docs moved to `/sdk/ios/v6/`.

---

## Phase 1: Detect

```bash
# Xcode project / workspace
ls *.xcodeproj *.xcworkspace 2>/dev/null

# Swift vs Objective-C
find . -name "*.swift" -not -path "*/Pods/*" -not -path "*/.build/*" 2>/dev/null | head -5
find . -name "*.m" -not -path "*/Pods/*" 2>/dev/null | head -5

# Dependency manager — 7.x ships via SPM
ls Podfile Package.swift Cartfile 2>/dev/null

# Existing Bugsee install (and which major version) — also Xcode-managed SPM packages
grep -rin bugsee Podfile Podfile.lock Package.swift Package.resolved Cartfile \
  *.xcodeproj/project.pbxproj *.xcworkspace/xcshareddata/swiftpm/Package.resolved \
  *.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved 2>/dev/null | head -10

# Deployment target — 7.x requires iOS 15+
grep -r "IPHONEOS_DEPLOYMENT_TARGET" *.xcodeproj/project.pbxproj 2>/dev/null | sort -u | head -5

# Entry point
find . -name "AppDelegate.swift" -o -name "AppDelegate.m" 2>/dev/null | head -3
grep -r "@main" --include="*.swift" 2>/dev/null | head -3

# 6.x call sites that will not compile against 7.x
# (A logException …options: call with a dictionary is valid 7.2.0 code; a 6.x one is caught by BugseeExceptionLoggingOptions.)
grep -rnE "showReportController|showFeedbackController|setDefaultFeedbackGreeting|didReceiveNewFeedback|setView:.*asHidden|setView\(.*asHidden|addSecureRect\b|removeSecureRect\b|removeAllSecureRects|getAllSecureRects|isViewHidden|registerEvent|traceKey|registerNetworkEvent|removeNetworkEventFilter|setEmail|getEmail|clearEmail|getDeviceId|logAssert|hideKeyboard|testExceptionCrash|testSignalCrash|BugseeExceptionLoggingOptions|BugseeMergingRulesSkipFramesKey|includeVideo|logError:[^;]*labels:|logError\(error:.*labels:|setDefaultCrashPriority|setDefaultErrorPriority|setDefaultBugPriority|Bugsee\.pause|Bugsee\.resume|\[Bugsee pause\]|\[Bugsee resume\]|clearAllAttribute\b" \
  --include="*.swift" --include="*.m" --include="*.mm" . 2>/dev/null | grep -v "/Pods/" | head -40

# Removed option keys and properties (build errors), and their raw strings (ignored; the Mach-exceptions one logs a warning)
grep -rnE "BugseeKillDetectionKey|BugseeEnableMachExceptionsKey|BugseeCaptureVideoAdaptiveKey|\.killDetection|\.enableMachExceptions|\.captureVideoAdaptive|\"BugseeEnableMachExceptions\"" \
  --include="*.swift" --include="*.m" --include="*.mm" . 2>/dev/null | grep -v "/Pods/" | head -20

# Raw 6.x option strings — still translated in 7.x, but worth moving to the BugseeOption* constants
grep -rnE '"(BugseeAppLaunchCrashDetectionKey|BugseeDefaultBugPriority|BugseeDefaultCrashPriority|BugseeDefaultErrorPriority|BugseeEnableOnDeviceSymbolication|BugseeReportPrioritySelector|BugseeStyle|BuildTarget|BuildType|CaptureAVPlayer|CaptureDeviceAndNetworkNames|CaptureLogs|CaptureOSLogs|CaptureVideoAdaptive|CrashReport|DetectAppExit|FrameRate|MaxDataSize|MaxFrameRate|MaxRecordingTime|MinFrameRate|MonitorBluetoothStatus|MonitorDiskSpace|MonitorNetwork|MonitorWebSocket|PerformanceAdaptiveSampling|PerformanceMonitoring|PerformanceSampleRate|ReportDescriptionRequired|ReportEmailRequired|ReportLabelsEnabled|ReportLabelsRequired|ReportSummaryRequired|SanitizeNetworkData|ScreenshotEnabled|ScreenshotToReport|ShakeToReport|StatusBarInfo|VideoEnabled|VideoScale|ViewHierarchyEnabled|WifiOnlyUpload|bodySizeLimit)"' \
  --include="*.swift" --include="*.m" --include="*.mm" . 2>/dev/null | grep -v "/Pods/" | head -20
```

| Question | Impact |
|----------|--------|
| Deployment target below iOS 15? | **Stop and ask the user.** 7.x needs iOS 15, and raising the minimum drops every user on older iOS versions — a product decision, not yours. Raise it only with their approval. If the app must keep iOS 12–14, switch to [`bugsee-ios-sdk-6x`](../bugsee-ios-sdk-6x/SKILL.md) |
| `Podfile` / `Cartfile` only? | **Stop and ask the user.** CocoaPods and Carthage are not supported in 7.x: with their approval, add an SPM dependency (or the direct-download XCFramework) and remove the pod / Carthage entry. If they must stay on CocoaPods or Carthage, switch to [`bugsee-ios-sdk-6x`](../bugsee-ios-sdk-6x/SKILL.md) |
| Existing Bugsee 6.x found? | This is a migration, not a fresh install — go to Phase 2b after Phase 2 |
| Removed option keys found? | Replace them (see the "Removed" table in Phase 2b); their raw strings are ignored silently |
| Raw 6.x option strings found? | They keep working (7.x translates them); swap them for `BugseeOption*` constants when convenient |
| Options never set explicitly? | Check the changed defaults in Phase 2b — screenshot trigger, exit and early-crash detection, adaptive video, crash handler type, max data size |
| Feedback call sites found? | Feedback needs the separate `BugseeFeedback` package |
| Swift files found? | Show Swift init code |
| Objective-C files found? | Show Objective-C init code |
| SwiftUI `@main` lifecycle? | See [SwiftUI docs](https://docs.bugsee.com/sdk/ios/swiftui/) |

> **Swift-only rename to watch for.** 6.x misspelled one Swift label: `Bugsee.logUnhandledException(exception:comlletion:)`. In 7.x it is `logUnhandledException(exception:completion:)`. Objective-C callers are unaffected, and the grep above will not catch it — check Swift call sites of `logUnhandledException` by hand.

---

## Phase 2: Install

7.x is distributed through Swift Package Manager, from the same repository 6.x used:

```
https://github.com/bugsee/spm
```

Which file you edit depends on how the project is laid out.

**`Package.swift` exists** — edit it directly. Add the dependency and wire the product into the target:

```swift
dependencies: [
    .package(url: "https://github.com/bugsee/spm", from: "7.2.0"),
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            // Package identity is "spm" — the last path component of the URL, not "bugsee".
            .product(name: "Bugsee", package: "spm"),
        ]
    ),
]
```

Use `from:` (Xcode: **Up to Next Major Version**). Only a pre-release version (`-betaN`) needs `exact:`, because SwiftPM excludes pre-releases from version ranges — and an app that also adds `BugseeFeedback` pins both exactly (see *Optional: in-app feedback*). The package must also declare `platforms: [.iOS(.v15)]` or resolution fails.

Products: `Bugsee` (app target), `BugseeSwiftUI` (app target, instead of `Bugsee`, for `bugseeProtect()`), `BugseeCrashExtension` (a Crash Reporter Extension target only, iOS 27+).

**`.xcodeproj` with no package manifest** — the reference lives in `<project>.xcodeproj/project.pbxproj` as an `XCRemoteSwiftPackageReference` plus an `XCSwiftPackageProductDependency` wired into the target's `packageProductDependencies`. Hand-editing that file corrupts projects. Do not attempt it: ask the user to add the package once through Xcode (**File → Add Package Dependencies…**, the URL above, dependency rule **Up to Next Major Version** from 7.2.0), then continue from Phase 3. Confirm it landed before moving on:

```bash
grep -c "XCRemoteSwiftPackageReference" *.xcodeproj/project.pbxproj
grep -rn "bugsee/spm" *.xcodeproj/project.pbxproj *.xcworkspace/xcshareddata/swiftpm/Package.resolved 2>/dev/null | head
```

> **Do not guess a pre-release.** Pin the latest 7.x release unless the user asks for a specific version. If an existing `Package.swift` or `Package.resolved` already references `bugsee/spm`, change the rule in place rather than adding a second dependency on the same repository.

Requirements: iOS 15+, tvOS 15+, visionOS 1+.

For builds that cannot use SwiftPM (Unity, hand-embedded frameworks): download `https://download.bugsee.com/sdk/ios/spm/Bugsee-<version>.zip`, embed `Bugsee.xcframework` (Embed & Sign), and keep its `Tools/` folder (`BugseeAgent`, `BugseeClean`) inside the folder that contains the `.xcodeproj`.

### Optional: in-app feedback

Feedback is no longer in the core framework. It ships as a separate Swift package, `BugseeFeedback`, published with every core release at `https://github.com/bugsee/feedback-spm`. Add it only if the app uses in-app feedback / chat, with the **Exact Version** rule at the same version as the core package — each `BugseeFeedback` release requires that core version exactly. Its package identity is `feedback-spm`: `.product(name: "BugseeFeedback", package: "feedback-spm")`. With Feedback, pin both packages exactly and change both when upgrading:

```swift
.package(url: "https://github.com/bugsee/spm", exact: "7.2.0"),
.package(url: "https://github.com/bugsee/feedback-spm", exact: "7.2.0"),
```

---

## Phase 2b: Migrate 6.x call sites

Skip this phase for a fresh install. Run it whenever Phase 1 found existing Bugsee 6.x code.

Work in this order — it is not arbitrary:

1. **Check the defaults that changed.** These are silent. Unless the app sets them, 7.x
   turns off screenshot-to-report (`BugseeOptionReportingTriggerByScreenshot`), turns on exit and
   early-crash detection (`BugseeOptionDetectAndReportExit`,
   `BugseeOptionDetectAndReportEarlyCrash`) and adaptive video
   (`BugseeOptionCaptureVideoAdaptive`), uses the `MachAndBSD` crash handler
   (`BugseeOptionCaptureCrashHandlerType`) and raises `BugseeOptionConfigMaxDataSize` from 50
   to 150 MB. Shake-to-report (`BugseeOptionReportingTriggerByShake`) is off in 7.1.0, as in
   6.x — it was on in 7.0.x; 7.1.0 turned it back off ([release notes 7.1.0](https://docs.bugsee.com/sdk/ios/release-notes/)).
   With the 7.1.0 defaults no gesture opens the report dialog. A 6.x app that never set shake
   keeps that off default; a 7.0.x app that relied on shake must set it to `YES`. Ask the user
   which 6.x behaviors to keep and whether their users need a report gesture, and pin those
   ([§3](https://docs.bugsee.com/sdk/ios/migration/#3-defaults-that-changed)).
2. **Build.** The removed keys and APIs surface as compiler errors, so let the build drive
   the rest. Two things do not: the `BugseeDelegate` methods' new Swift names (a Swift
   implementation with the 6.x name compiles and is never called — rename by hand,
   [§4.6](https://docs.bugsee.com/sdk/ios/migration/#46-bugseedelegate-methods-have-new-swift-names)),
   and lifecycle event raw values if the app forwards them as numbers.
3. **Apply the renames** in the table below.
4. **Rewire feedback** if the app uses it — see *Optional: in-app feedback* above.
5. **Move option keys to the `BugseeOption*` constants.** The 6.x `Bugsee*Key` constants and
   raw strings still work in 7.x, so this is not urgent, but options new in 7.x exist only
   under the new names ([option tables](https://docs.bugsee.com/sdk/ios/migration/#2-option-keys)).
6. **Re-check `pause` / `resume` by hand.** `startBlackout` / `endBlackout` is the closest
   match but is narrower: it suppresses only what describes the screen, while logs, network
   events and traces keep being recorded. If the app used `pause` to stop *all* capture,
   `[Bugsee stop:]` is the honest replacement.

An iOS 15 deployment target is a prerequisite for all of the above. If the app is below it, ask the user before raising it (see Phase 1); if they must keep the older target, stay on 6.x with [`bugsee-ios-sdk-6x`](../bugsee-ios-sdk-6x/SKILL.md).


**Renamed.** A plain search and replace does most of these.

| 6.x | 7.x |
| --- | --- |
| `Bugsee.appearance()` | `Bugsee.getAppearance()` |
| `Bugsee.activeSpan()` | `Bugsee.getActiveSpan()` |
| `registerEvent:` | `event:` |
| `registerEvent:withParams:` | `event:params:` (params now optional) |
| `traceKey:withValue:` | `trace:value:` |
| `registerNetworkEvent:` | `addNetworkEvent:` |
| `registerNetworkEvent:needsToBeFiltered:` | `addNetworkEvent:requiresFiltering:` |
| `removeNetworkEventFilter` | `setNetworkEventFilter:nil` |
| `showReportController*` | `showReportDialog*` |
| `setView:asHidden:` | `addSecureView:` / `removeSecureView:` |
| `addSecureRect:` | `addSecureRectangle:` |
| `removeSecureRect:` | `removeSecureRectangle:` |
| `removeAllSecureRects` | `removeAllSecureRectangles` |
| `getAllSecureRects` | `getAllSecureRectangles` |
| `setEmail:` / `getEmail` / `clearEmail` | `setUserIdentifier:` / `getUserIdentifier` / `clearUserIdentifier` |
| `clearAllAttribute` | `clearAllAttributes` |
| `testExceptionCrash` / `testSignalCrash` | `testCrash` |
| `uploadWithSummary:…:includeVideo:` | `uploadWithSummary:description:severity:labels:`; for `includeVideo:NO`, `uploadWithSummary:description:severity:labels:options:` with `BugseeReportOptionVideoIncluded: @NO` |
| `logError:labels:includeVideo:` / `logError:labels:` | `logError:` (for `includeVideo:NO`, `logError:options:` with `BugseeReportOptionVideoIncluded: @NO`); labels via `addLabels:` on the report in `bugseeAttachmentsForReport:` |
| `logException:options:completion:` | Same selector, but `options:` is now an `NSDictionary` (`BugseeReportOptionDomain`, `BugseeReportOptionSkipFrames`, `BugseeReportOptionVideoIncluded`), not `BugseeExceptionLoggingOptions`; or `logException:completion:` / `logException:domain:skipFrames:completion:` |
| `logException:reason:options:completion:` | Same selector with an `NSDictionary`, as above; or `logException:reason:completion:` / `logException:reason:domain:skipFrames:completion:` |
| `BugseeExceptionLoggingOptions` (`exceptionDomain`, `mergingRules[BugseeMergingRulesSkipFramesKey]`, `labels`, `includeVideo`; `includeVideo` defaulted to `NO`, so a 6.x call that passed options sent no video — add `BugseeReportOptionVideoIncluded: @NO` to keep that) | `BugseeReportOptionDomain` / `BugseeReportOptionSkipFrames` / `BugseeReportOptionVideoIncluded` in the `options:` dictionary (or the `domain:` / `skipFrames:` parameters of `logException`); labels via `addLabels:` on the report in `bugseeAttachmentsForReport:` (applies to every error report, not one call) |
| Swift `Bugsee.launch(token:options:)` _(dictionary)_ | Swift `Bugsee.launch(token:dictionaryOptions:)` |
| Swift `Bugsee.relaunch(options:)` _(dictionary)_ | Swift `Bugsee.relaunch(dictionaryOptions:)` |
| Swift `Bugsee.uploadReport(_:)` | Swift `Bugsee.upload(_:)` |
| Swift `Bugsee.deleteCollectedData(completion:)` | Swift `Bugsee.deleteCollectedDataOnDevice(completion:)`. The Objective-C selector `deleteCollectedDataOnDevice:` is unchanged and still deletes everything. Do not switch to the `includingIntermediate:` forms: they keep pending crashes (and, without `includingBundles:`, the reports waiting for upload) |
| Swift `logUnhandledException(exception:comlletion:)` | Swift `logUnhandledException(exception:completion:)` |
| CocoaPods / Carthage | Swift Package Manager or the direct-download XCFramework |
| `showFeedbackController` | `[BugseeFeedback.shared showFeedbackUI]` |
| `setDefaultFeedbackGreeting:` | `[BugseeFeedback.shared setGreeting:]` |
| `bugsee:didReceiveNewFeedback:` | `BugseeFeedbackListener` |

**Removed with no direct replacement.**

| 6.x | Notes |
| --- | --- |
| `pause` / `resume` | Closest is `startBlackout` / `endBlackout`, which is narrower — see [§4.2](https://docs.bugsee.com/sdk/ios/migration/#42-pause-and-resume-are-gone) |
| `getDeviceId` | — |
| `accessToken` | — |
| `isViewHidden:` | — |
| `hideKeyboard:` | — |
| `setInternalSecureRectangles:` | — |
| `logAssert:withLocation:` | Use `logException:reason:completion:` |
| `log:level:timestamp:` | `log:level:requiresFiltering:` takes the slot but does something different — it opts the message into the log filter |
| `setDefaultCrashPriority:` | `BugseeOptionReportingDefaultCrashPriority` at launch |
| `setDefaultErrorPriority:` | `BugseeOptionReportingDefaultErrorPriority` at launch |
| `setDefaultBugPriority:` | `BugseeOptionReportingDefaultBugPriority` at launch |
| `BugseeAttachmentOverrideLabels` | — |
| `BugseeOptions.captureVideoAdaptive` / `BugseeCaptureVideoAdaptiveKey` | `BugseeOptionCaptureVideoAdaptive` key |
| `BugseeLifecycleEventStarted` / `Resumed` / `Paused` | — (raw values of the remaining events changed) |
| `BugseeEnableMachExceptionsKey` / `BugseeOptions.enableMachExceptions` | `BugseeOptionCaptureCrashHandlerType` / `crashHandlerType`: 6.x NO → `BugseeCrashHandlerTypeBSD`, YES → `BugseeCrashHandlerTypeMach`; the 7.x default is `BugseeCrashHandlerTypeMachAndBSD`. The old key, also as a plain string, is ignored with a console warning. New in 7.x: `BugseeOptionCaptureCrashSignals` / `crashSignals` chooses which fatal signals are intercepted; leave it unset, since the default intercepts every signal (the Xamarin and .NET SDKs leave out `SIGSEGV` and `SIGBUS`), and an explicit value is used as given |
| `BugseeKillDetectionKey` / `BugseeOptions.killDetection` | Out-of-memory kills are reported through `BugseeOptionDetectAndReportExit`, on by default |


Full detail, with before/after code for each: [migration guide](https://docs.bugsee.com/sdk/ios/migration/).

---

## Phase 3: Initialize

**Swift:**

```swift
import Bugsee

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    // ...other initialization code

    Bugsee.launch(token: "<your_app_token>")

    return true
}
```

**Objective-C:**

```objectivec
@import Bugsee;

- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // ...other initialization code

    [Bugsee launchWithToken:@"<your_app_token>"];

    return YES;
}
```

> Replace `<your_app_token>` with the token from the Bugsee dashboard.

> Simulator slices are built without the native crash reporter. Run on a real device to exercise crash capture.

Capture is brought up off the main thread, and a launch from `didFinishLaunching` waits for the app to become active, so `launch` returns before the SDK is recording. The `started:` block only says the launch was accepted; to know recording is live, observe `Bugsee.sharedInstance()?.status` against `BugseeStatusLaunched` or implement `bugsee(didChangeStatus:)`.

### Feedback wiring (only if `BugseeFeedback` was added)

**Swift:**

```swift
import BugseeFeedback

BugseeFeedback.register()          // optional (the package also registers itself on load); must come before launch
Bugsee.launch(token: "<your_app_token>")

// Present the chat
BugseeFeedback.shared.showFeedbackUI()
```

**Objective-C:**

```objectivec
@import BugseeFeedback;

[BugseeFeedback register];         // optional (the package also registers itself on load); must come before launch
[Bugsee launchWithToken:@"<your_app_token>"];

[BugseeFeedback.shared showFeedbackUI];
```

---

## Phase 4: Configure (Optional)

Options are passed as a `BugseeOptions` object, as a dictionary keyed by the `BugseeOption*` constants, or both.

**Swift:**

```swift
let options = BugseeOptions.default()
options.shakeToReport = true   // off by default since 7.1.0; set YES/true to keep shake-to-report
options.maxRecordingTime = 60

// Options with no BugseeOptions property are set by key:
options.updateLaunch([
    BugseeOptionCaptureBreadcrumbs: true,
    BugseeOptionDetectAndReportHang: true,
])

Bugsee.launch(token: "<your_app_token>", options: options)
```

**Objective-C:**

```objectivec
BugseeOptions *options = [BugseeOptions defaultOptions];
options.shakeToReport = YES;   // off by default since 7.1.0; set YES to keep shake-to-report
options.maxRecordingTime = 60;

[options updateLaunchOptions:@{
    BugseeOptionCaptureBreadcrumbs  : @YES,
    BugseeOptionDetectAndReportHang : @YES,
}];

[Bugsee launchWithToken:@"<your_app_token>" options:options];
```

> **Use the `BugseeOption*` constants.** 7.x still translates the 6.x constants and raw strings (`@"ShakeToReport"`), but options new in 7.x exist only under the new names, and an unknown key is ignored without a warning.

Commonly used option keys:

| Key | Default | Description |
|-----|---------|-------------|
| `BugseeOptionCaptureVideo` | `YES` | Video recording. |
| `BugseeOptionCaptureLogs` | `YES` | Console log capture. |
| `BugseeOptionCaptureNetwork` | `YES` | Network traffic capture. |
| `BugseeOptionCaptureBreadcrumbs` | `NO` | Automatic breadcrumb collection (new in 7.x). |
| `BugseeOptionDetectAndReportCrash` | `YES` | Crash capture. |
| `BugseeOptionReportingTriggerByShake` | `NO` | Shake-to-report gesture. **Off since 7.1.0** (was `YES` in 7.0.x, `NO` in 6.x). Enable explicitly if wanted. |
| `BugseeOptionReportingTriggerByScreenshot` | `NO` | Screenshot-to-report trigger. Was `YES` in 6.x. |
| `BugseeOptionConfigDuration` | `60` | Max recording duration, seconds. |
| `BugseeOptionConfigWifiOnlyUpload` | `NO` | Restrict uploads to Wi-Fi. |
| `BugseeOptionPerformanceMonitoring` | `YES` | APM master switch. |

> **Shake-to-report is off by default on iOS 7.1.0.** `BugseeOptionReportingTriggerByShake` (`shakeToReport`) defaults to `NO`. It was `YES` in 7.0.x (6.x→7.0 aligned it with Android) and 7.1.0 turned it back off, matching 6.x. iOS has no notification-bar trigger (that is Android-only); screenshot-to-report is also off. Enable a trigger explicitly if the app relies on it. See [configuration](https://docs.bugsee.com/sdk/ios/configuration/) and [release notes 7.1.0](https://docs.bugsee.com/sdk/ios/release-notes/).

Full list: [configuration](https://docs.bugsee.com/sdk/ios/configuration/) · [6.x → 7.x key map](https://docs.bugsee.com/sdk/ios/migration/#2-option-keys).

### New 7.x APIs worth wiring

```swift
// Suppress everything that describes the screen during a sensitive flow.
// Logs, network events and traces keep being captured.
Bugsee.startBlackout()
Bugsee.endBlackout()

// Identify the user (replaces 6.x setEmail).
Bugsee.setUserIdentifier("user@example.com")

// Custom breadcrumb.
let crumb = Bugsee.getExchangeFactory().createBreadcrumb()
crumb.category = "checkout"
crumb.message  = "Coupon applied"
crumb.type     = "user"
Bugsee.addBreadcrumb(crumb)

// Lightweight notification straight to the messaging integrations —
// no video, logs or events attached.
Bugsee.notify(title: "Checkout failed", body: "Provider returned 502")
```

> A network filter does **not** reach breadcrumbs. If `setNetworkEventFilter` drops or rewrites a URL, repeat the rule in `setBreadcrumbFilter` or it will still appear in the breadcrumb trail.

### Report handler, attachments, and leaving the video out

A `BugseeReportHandler` sees every report before it is sent. The `BugseeReport` it receives is live: what you set on it is what gets uploaded. Set the handler before `launch` so it also sees the crash reports recovered at launch; Bugsee keeps a strong reference to it.

```swift
final class ReportHandler: NSObject, BugseeReportHandler {
    // Never called on the main thread. `nonisolated`: a new Xcode project defaults to MainActor
    // isolation, which would make this method main-actor code that traps when Bugsee calls it.
    nonisolated func onBeforeReportCreated(_ report: BugseeReport, isTerminating: Bool,
                                           completion: @escaping BugseeEmptyBlock) {
        if !report.labels.contains("ios") {          // work that needs no main thread: before returning
            report.labels = report.labels + ["ios"]
        }
        // Live reports only: a recovered crash report does not wait for this hop.
        DispatchQueue.main.async {                   // main-thread state: hop asynchronously, never main.sync
            report.setAttribute("screen", value: AppState.shared.currentScreen)   // AppState: your own
            completion()                             // exactly once, from any thread
        }
    }
}

Bugsee.setReportHandler(ReportHandler())
Bugsee.launch(token: "<your_app_token>")

// Per call: leave the video out of the one report this call creates.
Bugsee.logError(error: error, options: [BugseeReportOptionVideoIncluded: false])
Bugsee.upload(summary: "Payment failed", description: "Card declined",
              severity: BugseeSeverityHigh,   // a global constant, not .high
              labels: ["payments"], options: [BugseeReportOptionVideoIncluded: false])
```

```objectivec
[Bugsee logException:exception
             options:@{ BugseeReportOptionDomain        : @"payments",
                        BugseeReportOptionSkipFrames    : @1,
                        BugseeReportOptionVideoIncluded : @NO }
          completion:nil];
```

- **Threading.** The callbacks are never called on the main thread. For a report raised by the running app (the report dialog, `logError`, `logException`, `upload…`, a hang report), they run on a background queue of Bugsee's, one callback at a time, and Bugsee waits up to 30 seconds per callback for `completion`; past that the report goes on without later changes. For UI work, hop to the main queue asynchronously (`DispatchQueue.main.async`, `dispatch_async`) and call `completion` from there. Never wait for the main thread synchronously (`DispatchQueue.main.sync`, `dispatch_sync`): during a hang that waits out the 30 seconds and holds every other report's callbacks behind it. Do slow work on a queue of your own. In Swift, mark both callbacks `nonisolated`: new Xcode projects set Default Actor Isolation to MainActor, which silently makes the handler's methods main-actor code; it compiles without a warning, and Swift 6 traps when Bugsee calls it off the main thread. Do not isolate the handler type to `@MainActor` either. A change made in an asynchronous hop arrives after the method returns, so it misses a recovered crash report and, past the 30 seconds, a hang report: decide privacy with blackout or secure views, not from a hop to the main thread.
- **Recovered crash reports.** A crash or abnormal exit recovered on the next launch calls the handler off the main thread and waits only about 3 seconds for the method to return, not for `completion`. A change that must reach crash reports is made before the method returns, without the main thread. A Swift `async` implementation (allowed for either callback, without `completion`) does its work after returning, so it cannot guarantee that.
- **Not exactly once.** If the app is killed while callbacks run, a live report is sent without their changes, and a recovered crash can be recovered again with the callbacks called again. Make a second run harmless: assign `labels` rather than calling `addLabel:`, and look in `attachments` before adding one.
- **Attachments.** A report holds at most 5 attachments of at most 3 MB (3 × 1024 × 1024 bytes) each, counting every source together: `BugseeExtendedReport`, `addAttachment:` (from a handler or the delegate) and what `bugseeAttachmentsForReport:` returns, which adds at most 3. An attachment over 3 MB or past the fifth is dropped, and Bugsee logs a console message naming it; an attachment with no data is dropped too. `clearAttachments` frees the slots.
- **Leaving the video out.** `videoIncluded` (default `YES`) on `BugseeReport` and `BugseeExtendedReport`. `NO` leaves the video out of that one report and keeps everything else, the screenshot, logs, network events and attachments included; the report lists the video as absent with the reason `excluded_by_app` (or `not_enabled` / `low_disk_memory` when that is why there is no video). Set it before the report is submitted: in the report handler, on a `BugseeExtendedReport` before `Bugsee.upload(_:)`, or per call with `BugseeReportOptionVideoIncluded`. In `bugseeAttachmentsForReport:` it is best effort: it takes effect only when Bugsee actually calls that method for the report. It does not redact frames already captured: a later report whose window overlaps them still includes them. To keep content out of every report, use blackout or secure views ([video privacy](https://docs.bugsee.com/sdk/ios/privacy/video/#leave-the-video-out-of-a-report)).
- **Per-call options.** `uploadWithSummary:description:severity:labels:options:`, `logError:options:`, `logException:options:completion:` and `logException:reason:options:completion:` (Swift `upload(summary:description:severity:labels:options:)`, `logError(error:options:)`, `logException(exception:options:completion:)`, `logException(name:reason:options:completion:)`). `BugseeReportOptionVideoIncluded` is read by all four and counts only as a boolean (`@NO`, Swift `false`): `@0` and `@1` are numbers and are ignored. `BugseeReportOptionDomain` (a string) and `BugseeReportOptionSkipFrames` (an integer) are read by `logException` only and mean what its `domain:` / `skipFrames:` parameters mean. A value of the wrong type is ignored and logged; a missing one takes its default. A report handler still sees the resulting `videoIncluded` and can change it.

Details: [report handler](https://docs.bugsee.com/sdk/ios/report-handler/#completion-and-time-limits).

### BugseeAgent build info and size analysis

The same `BugseeAgent` post-action that uploads dSYMs also registers a build record (version, configuration, VCS context, timings, Mach-O `LC_UUID`). Size analysis is opt-in.

1. Add a Run Script **Archive** post-action (Product → Scheme → Edit Scheme → Archive → Post-actions). Set **Provide build settings from** to the app target.
2. Script body for the direct-download XCFramework (locates `BugseeAgent` in the archive's `Tools/` folder, kept inside the project folder):

   ```bash
   SCRIPT_SRC=$(find "$PROJECT_DIR" -name 'BugseeAgent' | head -1)
   if [ ! -f "$SCRIPT_SRC" ]; then
       echo "Error: BugseeAgent not found"
       exit 1
   fi
   python3 "$SCRIPT_SRC" <APP_TOKEN> >> /tmp/BugseeAgent.txt
   ```

   For **SPM**, replace the `find` line with:

   ```bash
   SCRIPT_SRC="${BUILD_DIR%/Build/*}/SourcePackages/checkouts/spm/Tools/BugseeAgent"
   ```

3. `BUGSEE_BUILD_INFO_ENABLED` is **ON by default** — do not set it. To also upload the IPA for download/install size, per-category breakdown, and per-file diffs, add scheme Environment Variables:

   ```text
   BUGSEE_SIZE_ANALYSIS_ENABLED=1
   # optional:
   # BUGSEE_CHUNKED_UPLOAD=1
   # BUGSEE_SIZE_CHECK_ENABLED=1
   # BUGSEE_SIZE_CHECK_WARNING_PCT=5.0
   # BUGSEE_SIZE_CHECK_FAIL_PCT=10.0
   ```

Full env-var reference: [build size analysis](https://docs.bugsee.com/sdk/ios/build-size-analysis/) · [symbolication](https://docs.bugsee.com/sdk/ios/symbolication/)

---

## Verification

Build and run on a real device. Trigger a report end to end:

```swift
// Programmatic trigger
Bugsee.showReportDialog()

// Or test crash capture (remove after verifying)
Bugsee.testCrash()

// Or a logged error
Bugsee.logError(error: NSError(domain: "smoke", code: 1))
```

Check the Bugsee dashboard for the incoming report. If breadcrumbs are enabled, navigate a few screens first and confirm the trail appears on the report.

## Debug Symbols

A Release build strips symbols, so crashes arrive as raw addresses until dSYMs are uploaded. Confirm `DEBUG_INFORMATION_FORMAT = dwarf-with-dsym` for the Release configuration first — without it there are no dSYMs to upload at all.

Two shapes, both driven by the [Bugsee CLI](../bugsee-cli/SKILL.md):

- **Scheme post-action** — the SDK's `BugseeAgent` script runs `bugsee-cli xcode post-action` from Archive → Post-actions. Uploads dSYMs *and* registers the build (build info, dependencies, timings, optional size analysis). Gated to Release + Archive by default.
- **Run Script build phase** — `bugsee-cli xcode upload-dsyms` (CLI 0.7.7+) uploads dSYMs alone, with no build registration, so it is safe on every build. A genuine failure fails the build on purpose; `--no-fail --no-background` is the usual CI combination.

> **Xcode 15+:** `ENABLE_USER_SCRIPT_SANDBOXING` defaults to `YES` and blocks a build phase from reading the dSYM folder. Set it to `NO` on the target, or declare the folder in the phase's input file lists.

Full workflow, including manual upload of App Store Connect dSYMs: [`bugsee-upload-symbols`](../bugsee-upload-symbols/SKILL.md).

---

## SDK 7.2.0 — agent notes

- **Pin.** SPM latest: `7.2.0` on `bugsee/spm` and `bugsee/feedback-spm` (tagged 2026-12-07; verified 2026-12-07). Products (`Bugsee`, `BugseeSwiftUI`, `BugseeCrashExtension`) and platforms (iOS 15, tvOS 15, visionOS 1) are unchanged. Use `from: "7.2.0"` (Xcode: **Up to Next Major Version** from 7.2.0): the APIs and behaviour below need 7.2.0, and a lower bound of `7.0.0` lets an existing `Package.resolved` stay on an older 7.x. `BugseeFeedback` 7.2.0 requires core 7.2.0 exactly and has no API or behaviour changes. The 7.2.0 public headers (`Bugsee.h`, `BugseeReport.h`, `BugseeExtendedReport.h`) are authoritative: if a docs.bugsee.com page or the [release notes](https://docs.bugsee.com/sdk/ios/release-notes/) disagree with this section or do not list 7.2.0 yet, they predate it. Do not invent APIs.
- **Report handler: since 7.2.0 never on the main thread.** A handler written for an earlier 7.x may rely on the main thread. When upgrading, check every `BugseeReportHandler` callback: move UI access into `DispatchQueue.main.async` / `dispatch_async` with `completion` called from there, and remove `DispatchQueue.main.sync`, `dispatch_sync`, `MainActor.assumeIsolated` and main-thread assertions. In Swift, mark the callbacks `nonisolated` (a project with Default Actor Isolation set to MainActor, the new-project default, otherwise makes them main-actor code that traps off the main thread). Hang reports also get the handler's changes now. Rules: *Report handler, attachments, and leaving the video out* in Phase 4.
- **Attachments: since 7.2.0, 5 per report in all.** The 5-attachment, 3 MB-each limit counts every source together, and `bugseeAttachmentsForReport:` adds at most 3 of what it returns. An app that adds attachments from several places can hit it; when a user reports a missing attachment, look for Bugsee's console message naming the dropped one.
- **Leaving the video out: since 7.2.0.** `videoIncluded` and the four `…options:` selectors with `BugseeReportOptionVideoIncluded`, `BugseeReportOptionDomain` and `BugseeReportOptionSkipFrames` exist only from 7.2.0. They are also the 7.x replacement for 6.x `includeVideo:` and `BugseeExceptionLoggingOptions` (Phase 2b). A cross-platform wrapper or plugin that may run against an older iOS SDK checks `respondsToSelector:` before calling an `…options:` selector, and falls back to the plain one. Probe `logError:options:` (`[Bugsee respondsToSelector:@selector(logError:options:)]`) for all four: the 6.x SDK also answers to `logException:options:completion:` and `logException:reason:options:completion:`, but there `options:` is a `BugseeExceptionLoggingOptions`, not a dictionary. Code compiled against a pre-7.2.0 SDK cannot name these selectors at all: build against the 7.2.0 headers, or make the call dynamically after the probe.
- **Severity in Swift.** `BugseeSeverityLevel` is not a Swift enum: use the global constants `BugseeSeverityLow`, `BugseeSeverityMedium`, `BugseeSeverityHigh`, `BugseeSeverityCritical`, `BugseeSeverityBlocker`, not `.high`.
- **Upgrading from 7.0.x.** Since 7.1.0 shake-to-report (`shakeToReport` / `BugseeOptionReportingTriggerByShake`) is off by default; a 7.0.x app that relied on shake must set it to `YES`. 7.0.x also armed the screenshot trigger whatever the options said; since 7.1.0 both triggers follow the launch options (`BugseeOptionReportingTriggerByScreenshot` defaults to `NO`). URLs recorded in performance spans are redacted whatever `sanitizeNetworkData` says.
- **Fixes with no API.** After a launch that ended before the app became active (such as a startup crash), the next launch holds the main thread for at most about half a second while it starts sending the waiting reports; after two such launches in a row it waits until they are sent, up to 8 seconds. The hang detector reports neither wait. An unhandled exception a cross-platform wrapper passes before the app becomes active is reported at the next launch (none while crash reporting is off).

---

## Documentation Links

- [Installation](https://docs.bugsee.com/sdk/ios/installation/)
- [Migration from 6.x](https://docs.bugsee.com/sdk/ios/migration/)
- [Configuration](https://docs.bugsee.com/sdk/ios/configuration/)
- [SwiftUI](https://docs.bugsee.com/sdk/ios/swiftui/)
- [Report handler](https://docs.bugsee.com/sdk/ios/report-handler/)
- [Privacy](https://docs.bugsee.com/sdk/ios/privacy/overview/)
- [Crash symbolication](https://docs.bugsee.com/sdk/ios/symbolication/)
- [Bug reporting](https://docs.bugsee.com/sdk/ios/manual/bug-reporting/)
- [Crash Report Extension](https://docs.bugsee.com/sdk/ios/issue-detection/crash-report-extension/)
- [Build size analysis](https://docs.bugsee.com/sdk/ios/build-size-analysis/)
- [Release notes](https://docs.bugsee.com/sdk/ios/release-notes/)
- [6.x docs](https://docs.bugsee.com/sdk/ios/v6/installation/) · [6.x skill](../bugsee-ios-sdk-6x/SKILL.md)

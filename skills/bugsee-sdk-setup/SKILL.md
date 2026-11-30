---
name: bugsee-sdk-setup
description: Set up Bugsee in any mobile, cross-platform, web, Node.js, Electron or other JavaScript project. Detects the user's platform and loads the right SDK skill. Use when asked to add Bugsee, install a Bugsee SDK, or set up bug reporting, crash reporting, or video recording in an app.
license: MIT
role: router
allowed-tools: Read, Edit, Write, WebFetch, Glob, Grep
---

> [All Skills](../../SKILL_TREE.md)

# Bugsee SDK Setup

Set up Bugsee bug reporting, crash reporting, video recording, and network monitoring in any supported platform. This page helps you find the right SDK skill for the project.

## How to Use These Skills

Each SDK skill is a complete, opinionated setup wizard. Read the whole skill before acting — these files are detailed and fetch tools often summarize them, losing steps that matter.

- **Installed as a plugin (Claude Code / Cursor):** the SDK skills are bundled locally. Open the skill linked in the **Skill** column below and follow it.
- **Standalone / other agents:** download the full skill with `curl` from this repository, then read and follow it:

      curl -sL https://raw.githubusercontent.com/bugsee/bugsee-for-ai/main/skills/bugsee-ios-sdk/SKILL.md

  Use the matching `skills/bugsee-*-sdk/SKILL.md` path from the **Standalone path** column. Do not fetch from `https://docs.bugsee.com/ai/agent-skills/` — those published copies currently lag this plugin and must not be used for version pins or the iOS SPM URL.

## Start Here — Read This Before Doing Anything

**Do not skip this section.** Do not assume which SDK the project needs and do not start installing packages or editing files until you have confirmed the platform.

1. **Detect the platform** from project files (`Podfile`/`*.xcodeproj`, `build.gradle`(`.kts`), `pubspec.yaml`, `package.json`, `config.xml`, `*.csproj`, `*.unity`/`ProjectSettings`, `*.sln`, etc.).
2. **Tell the user what you found** and which SDK you recommend.
3. **Wait for confirmation**, then open the matching skill and follow it step by step.

Each SDK skill contains its own detection logic, prerequisites, and step-by-step configuration. Trust the skill — do not improvise or take shortcuts.

---

## SDK Skills

| Platform | Skill | Standalone path |
|---|---|---|
| iOS / iPadOS, tvOS, visionOS (Swift, Objective-C) | [`bugsee-ios-sdk`](../bugsee-ios-sdk/SKILL.md) | `skills/bugsee-ios-sdk/SKILL.md` |
| iOS 6.x (Legacy) | [`bugsee-ios-sdk-6x`](../bugsee-ios-sdk-6x/SKILL.md) | `skills/bugsee-ios-sdk-6x/SKILL.md` |
| Android (Kotlin, Java) | [`bugsee-android-sdk`](../bugsee-android-sdk/SKILL.md) | `skills/bugsee-android-sdk/SKILL.md` |
| Android 6.x (Legacy) | [`bugsee-android-sdk-6x`](../bugsee-android-sdk-6x/SKILL.md) | `skills/bugsee-android-sdk-6x/SKILL.md` |
| Flutter / Dart | [`bugsee-flutter-sdk`](../bugsee-flutter-sdk/SKILL.md) | `skills/bugsee-flutter-sdk/SKILL.md` |
| React Native | [`bugsee-react-native-sdk`](../bugsee-react-native-sdk/SKILL.md) | `skills/bugsee-react-native-sdk/SKILL.md` |
| Unity | [`bugsee-unity-sdk`](../bugsee-unity-sdk/SKILL.md) | `skills/bugsee-unity-sdk/SKILL.md` |
| .NET / MAUI | [`bugsee-dotnet-sdk`](../bugsee-dotnet-sdk/SKILL.md) | `skills/bugsee-dotnet-sdk/SKILL.md` |
| Xamarin | [`bugsee-xamarin-sdk`](../bugsee-xamarin-sdk/SKILL.md) | `skills/bugsee-xamarin-sdk/SKILL.md` |
| Cordova | [`bugsee-cordova-sdk`](../bugsee-cordova-sdk/SKILL.md) | `skills/bugsee-cordova-sdk/SKILL.md` |
| Kotlin Multiplatform (KMP) | [`bugsee-kmp-sdk`](../bugsee-kmp-sdk/SKILL.md) | `skills/bugsee-kmp-sdk/SKILL.md` |
| JavaScript / TypeScript — browser, Node.js, Bun, Electron, edge (public beta) | [`bugsee-javascript-sdk`](../bugsee-javascript-sdk/SKILL.md) | `skills/bugsee-javascript-sdk/SKILL.md` |

Standalone paths are relative to `https://raw.githubusercontent.com/bugsee/bugsee-for-ai/main/`. Do not use `https://docs.bugsee.com/ai/agent-skills/` until those copies are synced.

### Platform Detection Priority

When more than one SDK could match, prefer the more specific one:

- **Flutter** (`pubspec.yaml` with a `flutter:` section or `bugsee_flutter`) → `bugsee-flutter-sdk`
- **React Native** (`package.json` with `react-native` or `react-native-bugsee`) → `bugsee-react-native-sdk` over a bare iOS/Android setup
- **Cordova** (`config.xml` + `www/`) → `bugsee-cordova-sdk`
- **Unity** (`ProjectSettings/`, `*.unity` scenes) → `bugsee-unity-sdk`
- **.NET MAUI** (`*.csproj` with `net*-ios`/`net*-android` target frameworks) → `bugsee-dotnet-sdk`
- **Xamarin** (`*.csproj` referencing `Xamarin.*`, `Xamarin.Forms`) → `bugsee-xamarin-sdk`
- **Kotlin Multiplatform** (`*.gradle.kts` with `kotlin("multiplatform")`, `bugsee-kotlin-multiplatform`) → `bugsee-kmp-sdk`
- **Capacitor / Ionic-on-Capacitor** (`@capacitor/core`, `capacitor.config.*`, with native `android/` and `ios/` projects) → **no dedicated skill**: do not route to the bare Android/iOS skills or the JavaScript wizard; tell the user and point to the [Bugsee Docs](https://docs.bugsee.com/).
- **Android only** (`build.gradle`/`build.gradle.kts` with the Android plugin, no cross-platform framework) → `bugsee-android-sdk` (7.x, the current SDK). Use `bugsee-android-sdk-6x` **only** when the app is pinned to the 6.x line or the user explicitly asks for the 6.x / legacy SDK.
- **iOS only** (`Podfile`, `*.xcodeproj`/`*.xcworkspace`, no cross-platform framework) → `bugsee-ios-sdk` (7.x, the current SDK). Use `bugsee-ios-sdk-6x` **only** when the app is pinned to the 6.x line (iOS 12–14 support, CocoaPods or Carthage) or the user explicitly asks for the 6.x / legacy SDK.
- **JavaScript runtimes** (`package.json` for a plain web, Node or Bun project, `@bugsee/bugsee` or a `@bugsee/<adapter>` package (not `@bugsee/cli`, which React Native, Cordova and Capacitor projects also use), `electron`, `next`, `express`, `vite`, …) → `bugsee-javascript-sdk` (public beta). Check the markers above first; React Native and Cordova win for the project that contains them. Detection is **per package/workspace**: a mobile app plus a separate web or Node backend in one repo is two targets, and the backend/web package gets `bugsee-javascript-sdk`. **Capacitor / Ionic-on-Capacitor** (`@capacitor/core`, `capacitor.config.*`) is **not** a JavaScript-SDK project (its web layer runs in a native WebView): do not use the JS wizard; tell the user there is no dedicated skill and point them to the [Bugsee Docs](https://docs.bugsee.com/). Deno is not supported.
- **No match** → point the user to the [Bugsee Docs](https://docs.bugsee.com/).

## Quick Lookup

Match the project to a skill by keywords. When several rows match (many mobile/hybrid projects are also JavaScript), the Platform Detection Priority above wins; the JavaScript row is the last resort.

| Keywords | Skill |
|---|---|
| ios, ipados, tvos, visionos, swift, objective-c, spm, swiftui, uikit, xcode | `bugsee-ios-sdk` |
| ios 6, ios 6.x, legacy ios, cocoapods, carthage, old bugsee ios | `bugsee-ios-sdk-6x` |
| android, kotlin, java, gradle, jetpack compose, okhttp, ktor, apm, auto-init, extension modules | `bugsee-android-sdk` |
| android 6, android 6.x, legacy android, old bugsee-android | `bugsee-android-sdk-6x` |
| flutter, dart, pubspec | `bugsee-flutter-sdk` |
| react native, expo, react-native-bugsee, metro | `bugsee-react-native-sdk` |
| unity, c#, game, il2cpp, mono | `bugsee-unity-sdk` |
| .net, maui, dotnet, blazor hybrid | `bugsee-dotnet-sdk` |
| xamarin, xamarin.forms, xamarin.ios, xamarin.android | `bugsee-xamarin-sdk` |
| cordova, phonegap, ionic (Cordova only; Ionic-on-Capacitor has no skill here), config.xml | `bugsee-cordova-sdk` |
| kmp, kotlin multiplatform, compose multiplatform, shared module | `bugsee-kmp-sdk` |
| javascript, typescript, browser, node, nodejs, bun, electron, next.js, nuxt, remix, sveltekit, astro, reactjs (web), vue, angular, svelte, solid, preact, vite, webpack, express, fastify, nestjs, hono, koa, hapi, elysia, web worker, service worker, cloudflare workers, vercel edge, @bugsee/bugsee | `bugsee-javascript-sdk` |

---

## Finding Your App Token

Every Bugsee SDK is initialized with an **app token** that identifies the application. If the user doesn't have theirs:

1. Sign in at [`https://app.bugsee.com`](https://app.bugsee.com).
2. Open the application (or create a new one with **New App**).
3. Copy the **app token** shown in the app's settings.

You can help the user open the dashboard directly:

```bash
open https://app.bugsee.com         # macOS
xdg-open https://app.bugsee.com     # Linux
start https://app.bugsee.com        # Windows
```

> **Note:** Apps that ship on both iOS and Android are registered as **two separate Bugsee apps** and each gets its own token. Pass the correct per-platform token at launch. The app token is not a server secret, but treat it like other build configuration — keep it out of public repos where practical and inject it per build/environment.

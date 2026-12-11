# Bugsee Skills

Structured skills that teach AI coding assistants to set up Bugsee SDKs, debug
crashes and bug reports via the Bugsee MCP server, and keep stack traces readable.

This file is generated from the skills' frontmatter by scripts/build-skill-tree.md.
Do not edit it by hand.

## How to Use These Skills

When installed as a Claude Code or Cursor plugin, the SDK and workflow skills are
bundled locally and loaded on demand by the router skills below. Used standalone,
read the skill files straight from this repository (for example the
[iOS SDK skill](https://github.com/bugsee/bugsee-for-ai/blob/main/skills/bugsee-ios-sdk/SKILL.md);
every SDK skill lives under the matching `skills/` folder). The copies published on
docs.bugsee.com currently lag this plugin and must not be used for version pins or
the iOS SPM URL.

## Entry Points

- [bugsee-sdk-setup](skills/bugsee-sdk-setup/SKILL.md): Set up Bugsee in any mobile, cross-platform, web, Node.js, Electron or other JavaScript project.
- [bugsee-workflow](skills/bugsee-workflow/SKILL.md): Debug Bugsee issues, inspect builds, and keep stack traces readable.

## SDK Setup

Install and configure Bugsee for a platform. The `bugsee-sdk-setup` router detects
the platform and loads the right skill.

- [bugsee-android-sdk](skills/bugsee-android-sdk/SKILL.md): Full Bugsee SDK setup for Android (7.x — the current SDK).
- [bugsee-android-sdk-6x](skills/bugsee-android-sdk-6x/SKILL.md): Bugsee SDK setup for legacy Android 6.x apps.
- [bugsee-cordova-sdk](skills/bugsee-cordova-sdk/SKILL.md): Full Bugsee SDK setup for Cordova.
- [bugsee-dotnet-sdk](skills/bugsee-dotnet-sdk/SKILL.md): Full Bugsee SDK setup for .NET MAUI.
- [bugsee-flutter-sdk](skills/bugsee-flutter-sdk/SKILL.md): Full Bugsee SDK setup for Flutter.
- [bugsee-ios-sdk](skills/bugsee-ios-sdk/SKILL.md): Full Bugsee SDK setup for iOS, tvOS and visionOS (7.x — the current SDK).
- [bugsee-ios-sdk-6x](skills/bugsee-ios-sdk-6x/SKILL.md): Bugsee SDK setup for legacy iOS 6.x apps.
- [bugsee-javascript-sdk](skills/bugsee-javascript-sdk/SKILL.md): Full Bugsee SDK setup for JavaScript runtimes (public beta).
- [bugsee-kmp-sdk](skills/bugsee-kmp-sdk/SKILL.md): Full Bugsee SDK setup for Kotlin Multiplatform.
- [bugsee-react-native-sdk](skills/bugsee-react-native-sdk/SKILL.md): Full Bugsee SDK setup for React Native.
- [bugsee-unity-sdk](skills/bugsee-unity-sdk/SKILL.md): Full Bugsee SDK setup for Unity.
- [bugsee-xamarin-sdk](skills/bugsee-xamarin-sdk/SKILL.md): Full Bugsee SDK setup for Xamarin.

## Workflows

Debug Bugsee issues and keep crash reports readable.

- [bugsee-build-insights](skills/bugsee-build-insights/SKILL.md): Inspect builds and catch regressions with the Bugsee MCP server — app/install size, dependency changes, build timings, and dependency vulnerabilities (SCA).
- [bugsee-cli](skills/bugsee-cli/SKILL.md): Reference for the Bugsee CLI (`bugsee-cli`) — the single binary that uploads debug symbols, source maps, and build artefacts, and resolves build metadata in CI.
- [bugsee-fix-issues](skills/bugsee-fix-issues/SKILL.md): Triage and fix Bugsee crashes, errors, memory/thread leaks, and bug reports using the Bugsee MCP server.
- [bugsee-upload-symbols](skills/bugsee-upload-symbols/SKILL.md): Make Bugsee stack traces readable by uploading debug symbols, source maps, and mapping files.

## Internal

Contributor tooling for authoring and maintaining skills.

- [bugsee-skill-creator](skills/bugsee-skill-creator/SKILL.md): Author or update a Bugsee SDK setup skill for this plugin.

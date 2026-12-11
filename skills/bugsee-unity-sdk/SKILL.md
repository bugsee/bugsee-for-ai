---
name: bugsee-unity-sdk
description: Full Bugsee SDK setup for Unity. Use when asked to add Bugsee to Unity, install Bugsee Unity package, or set up bug reporting, crash reporting, and video recording for Unity games.
license: MIT
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, LS
metadata:
  category: sdk-setup
  parent: bugsee-sdk-setup
---

> [All Skills](../../SKILL_TREE.md) > [SDK Setup](../bugsee-sdk-setup/SKILL.md) > Unity SDK

# Bugsee Unity SDK

Opinionated wizard that guides you through complete Bugsee setup in Unity — bug reporting with video, crash reporting, and console logs for iOS and Android games.

## Invoke This Skill When

- User asks to "add Bugsee to Unity" or "set up Bugsee" in a Unity project
- User wants bug reporting, crash reporting, or video recording in a Unity game
- User mentions Bugsee Unity, BugseeLauncher, or Bugsee for C# Unity

> **Note:** Always verify against [docs.bugsee.com/sdk/unity/installation/](https://docs.bugsee.com/sdk/unity/installation/) before implementing.

---

## Phase 1: Detect

```bash
# Confirm Unity project
ls Assets ProjectSettings 2>/dev/null

# Check for existing Bugsee
find Assets -name "Bugsee*" -o -name "bugsee*" 2>/dev/null | head -5

# Check existing plugins
ls Assets/Plugins/Bugsee 2>/dev/null

# Check platform settings
grep -r "AndroidManifest" Assets/Plugins 2>/dev/null | head -3
```

| Question | Impact |
|----------|--------|
| Unity project structure found? | Confirm Unity project |
| `Assets/Plugins/Bugsee` exists? | Old version installed, remove first |
| Building for Android? | May need foreground service permissions |

---

## Phase 2: Install

1. Download the latest [Bugsee.unitypackage](https://download.bugsee.com/sdk/unity/BugseeUnity-stable.unitypackage) (or see [all versions](https://docs.bugsee.com/sdk/unity/versions/)). Source repo: [github.com/bugsee/bugsee-unity](https://github.com/bugsee/bugsee-unity).

2. Import the package in Unity: Assets > Import Package > Custom Package

3. If upgrading, remove the `Assets/Plugins/Bugsee` folder first

---

## Phase 3: Initialize

### Option A: Scene-based setup (recommended)

1. Create an empty GameObject in your scene
2. Add the `BugseeLauncher` script component to it
3. Enter your Android and/or iOS app tokens in the inspector fields

### Option B: Code-based setup

If launching from code (e.g., on a user action), create a dedicated GameObject first:

```csharp
using BugseePlugin;

// Create or reference a persistent GameObject
GameObject bugseeObject = new GameObject("bgs_gameObject");
bugseeObject.AddComponent<Bugsee>();

// Launch Bugsee
Bugsee.Launch("<your_app_token>");
```

> The `bgs_gameObject` is required for communication between managed code and the native SDK. Do not remove or rename it.

### Android permissions

For Android 9+ with `VideoMode.V2`, add to `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION" />
```

---

## Phase 4: Configure (Optional)

Create a partial class for custom options:

```csharp
namespace BugseePlugin
{
    public partial class BugseeLauncher
    {
        static BugseeLauncher()
        {
            AndroidOptionsHandler = GetAndroidOptions;
            IosOptionsHandler = GetIosOptions;
        }

        private static AndroidLaunchOptions GetAndroidOptions()
        {
            return new AndroidLaunchOptions()
            {
                VideoEnabled = true,
                MonitorNetwork = true
            };
        }

        private static IOSLaunchOptions GetIosOptions()
        {
            return new IOSLaunchOptions()
            {
                VideoEnabled = true,
                MonitorNetwork = true
            };
        }
    }
}
```

Full options: [docs.bugsee.com/sdk/unity/configuration/](https://docs.bugsee.com/sdk/unity/configuration/)

---

## Verification

Build and run on a device. The Bugsee floating button should appear. Tap it to file a test bug report, then check the Bugsee dashboard.

---

## Debug Symbols

An IL2CPP build needs the line-number mapping **in addition to** the platform's native symbols (iOS dSYMs, Android ELF). Upload it with the [Bugsee CLI](../bugsee-cli/SKILL.md):

```bash
bugsee-cli debug-files upload path/to/Symbols/LineNumberMappings.json \
    --type il2cpp-linemap \
    --version 1.2.3 --build 45 \
    --uuid <arm64-build-id>,<armeabi-build-id>
```

The mapping is keyed by the IL2CPP module UUID(s) (`libil2cpp` / `UnityFramework`) — comma-separate them, or repeat `--uuid`, for a multi-ABI Android build. Sibling `MethodMap.tsv` / `il2cppFileRoot.txt` are picked up automatically when they sit next to the JSON. CLI **0.8.0+** validates the JSON before packing; a truncated or corrupt file exits **11** and uploads nothing.

A **Mono** Release build ships no pdb. CLI **0.9.0+** (`--type portable-pdb`) converts each compiler assembly + portable pdb to a BMF mapping keyed by the shipped MVID. Add `--shipped-dir` when managed stripping is Low or higher. A pdb/assembly mismatch exits **11** and uploads nothing. `--uuid` is rejected.

```bash
bugsee-cli debug-files upload Library/Bee/artifacts/1300b0aP.dag --type portable-pdb \
    --version 1.2.3 --build 45 \
    --shipped-dir Library/Bee/artifacts/Android/ManagedStripped
```

Full workflow: [`bugsee-upload-symbols`](../bugsee-upload-symbols/SKILL.md) · [Unity crashes](https://docs.bugsee.com/sdk/unity/crashes/). `--type portable-pdb` is documented on the [debug-files](https://docs.bugsee.com/cli/debug-files/) page (CLI 0.9.0+). Confirm flags with the installed binary (`bugsee-cli debug-files upload --help`).

---

## Documentation Links

- [Installation](https://docs.bugsee.com/sdk/unity/installation/)
- [Configuration](https://docs.bugsee.com/sdk/unity/configuration/)
- [Custom data](https://docs.bugsee.com/sdk/unity/custom/)
- [Console logs](https://docs.bugsee.com/sdk/unity/logs/)
- [Privacy](https://docs.bugsee.com/sdk/unity/privacy/overview/)
- [Crash reports](https://docs.bugsee.com/sdk/unity/crashes/)
- [Manual invocation](https://docs.bugsee.com/sdk/unity/manual/)
- [Release notes](https://docs.bugsee.com/sdk/unity/release-notes/)

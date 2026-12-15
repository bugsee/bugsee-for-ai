---
name: bugsee-upload-symbols
description: Make Bugsee stack traces readable by uploading debug symbols, source maps, and mapping files. Use when crash traces are unsymbolicated, minified, or obfuscated, or when asked to upload dSYMs, source maps, Android mapping/ProGuard/R8 files, IL2CPP symbols, or Unity Mono portable PDBs.
license: MIT
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, LS
metadata:
  category: workflow
  parent: bugsee-workflow
---

> [All Skills](../../README.md) > [Workflows](../bugsee-workflow/SKILL.md) > Upload Symbols

# Upload Symbols to Bugsee

Release builds strip or minify symbols, so crash stack traces arrive as raw addresses or mangled names. Upload the matching symbol artifacts so Bugsee can symbolicate traces back to your source.

Two ways to get symbols to Bugsee, and the choice is the same on every platform:

1. **The build plugin for your build system** — the Android Gradle plugin, the iOS SDK's post-action script, the Unity post-build hook, the .NET MSBuild target (its own `UploadSymbols` task, not the CLI). Wire it once and every release build uploads automatically. **Prefer this** when the project uses that build system.
2. **[`bugsee-cli`](../bugsee-cli/SKILL.md) directly** — one binary, every format, works from any script or CI job. Use it when there is no plugin for the build system, when uploading from CI without Xcode or Gradle, or for a one-off upload of symbols that already exist.

The plugins shell out to `bugsee-cli` underneath (the .NET MSBuild target excepted), so those paths upload the same thing as the CLI. See [`bugsee-cli`](../bugsee-cli/SKILL.md) for install, flags, exit codes, and version floors.

**Whichever path you take, the artifact's version and build number must match the build that shipped.** A mismatch uploads a symbol that is accepted and then never resolves a crash — the most common reason traces stay raw after a "successful" upload. (JavaScript source maps are the exception: they are matched by debug ID, with version/build only as fallback join keys.)

## Invoke This Skill When

- Stack traces in Bugsee show hex addresses, minified names, or `<unknown>` frames
- The user asks to upload dSYMs, source maps, mapping files, ProGuard/R8 output, IL2CPP symbols, or Unity Mono portable PDBs
- A release was shipped and crashes are coming in unsymbolicated

---

## iOS / iPadOS — dSYMs

Three shapes, in order of preference.

### 1. Scheme post-action — the full flow

The iOS SDK's `BugseeAgent` script runs from the scheme's **Archive → Post-actions** stage and delegates to `bugsee-cli xcode post-action`. It uploads dSYMs *and* registers the build (build info, dependency graph, build timings, optional size analysis and an in-build size gate). It is gated to Release + Archive by default and never fails an already-signed build.

- Docs: [iOS symbolication](https://docs.bugsee.com/sdk/ios/symbolication/) · [CLI reference](https://docs.bugsee.com/cli/xcode/)
- Options are set as scheme build settings (`BUGSEE_*` non-secret toggles) or as CLI flags; `bugsee-cli xcode post-action --help` lists both. The app token is supplied by the user, never looked up on the machine.

### 2. Run Script build phase — dSYMs only

`bugsee-cli xcode upload-dsyms` uploads dSYMs from a **build phase**, with none of the build-info gating — it neither registers a build nor uploads build-info, so it is safe on every build. This is the shape a React Native or Flutter config plugin can generate (it edits `project.pbxproj`), as opposed to the post-action, which means editing `.xcscheme` XML.

```bash
# Run Script build phase, after "Embed Frameworks"
"$SRCROOT/path/to/bugsee-cli" xcode upload-dsyms --app-token "YOUR_APP_TOKEN"
```

It reads `DWARF_DSYM_FOLDER_PATH` (which Xcode sets in every Run Script phase) and falls back to `<ARCHIVE_PATH>/dSYMs`. Requires CLI **0.7.7+**.

**A genuine failure fails the build, on purpose** — a build phase that swallows errors means symbolication silently stops working and nobody notices until a crash report is unreadable. "Nothing to upload" (no dSYM folder, or a folder with no `.dSYM` bundles) is a success, not a failure.

Failing the build and detaching the upload are independent:

| Invocation | Fails the build | Waits for the upload |
|---|---|---|
| *(default)* | yes | yes |
| `--no-fail` | no | no — detaches |
| `--no-fail --no-background` | no | **yes** |
| `--fail --background` | *refused* — exit `2` (flags) or `20` (env) | — |

`--no-fail --no-background` is usually what CI wants: never break the build, but still wait, so a runner tearing down its process tree the moment `xcodebuild` returns cannot kill the upload mid-flight. `--fail --background` is refused rather than honoured, because a detached process's exit code reaches nobody. Each pair also has an environment variable (`BUGSEE_DSYM_UPLOAD_NO_FAIL`, `BUGSEE_DSYM_UPLOAD_BACKGROUND`); a flag overrides its variable.

> **Xcode 15+:** `ENABLE_USER_SCRIPT_SANDBOXING` defaults to `YES`, which stops a build phase from reading the dSYM folder. Set it to `NO` on the target, or declare the folder in the phase's input file lists. The scheme post-action is unaffected.

A detached run logs to `$PROJECT_TEMP_DIR/bugsee-cli.log` rather than the Xcode build log, so `--no-background` is also how you keep warnings visible.

### 3. Manual upload of existing dSYMs

For an archive you already have, or dSYMs downloaded from App Store Connect (Bitcode / symbol stripping):

```bash
bugsee-cli debug-files upload "$ARCHIVE/dSYMs" --type dsym \
    --version 1.4.0 --build 1400
```

It discovers every bundle recursively and skips ones the server already has. The dashboard's "Manual upload" button also accepts a `.zip` of dSYMs.

- Tip: confirm `DEBUG_INFORMATION_FORMAT = dwarf-with-dsym` for the Release configuration — without it there are no dSYMs to upload at all.

---

## Android — mapping files (R8 / ProGuard) and native symbols

The **Bugsee Android Gradle plugin** is the right answer for a Gradle project: applied to the app module, it uploads the R8/ProGuard mapping on each release build using the app token, and NDK symbols when enabled.

- Docs: [Gradle plugin](https://docs.bugsee.com/sdk/android/gradle-plugin/)
- Apply `id("com.bugsee.android.gradle")` and set the token in the `bugsee { }` DSL via `appToken("<your-app-token>")`. **Match the plugin line to the SDK line** — plugin **4.x** for SDK 7.x (pin **4.1.1**; 4.0.6 silently disables every SDK extension), plugin **3.x** (latest 3.6) for SDK 6.x, which KMP 0.1.x wraps (KMP 0.2.0 wraps Android SDK 7.7.0, so it takes 4.x) ([compatibility](https://docs.bugsee.com/sdk/android/gradle-plugin/requirements/)).
- Enable native symbols with `ndk { enabled.set(true) }` on 4.x, or the boolean `ndk(true)` on 3.x — the wrong form fails to compile.

Without Gradle — a prebuilt APK, or a CI job that only has the artifacts:

```bash
# R8 / ProGuard mapping (proguard is the default --type)
bugsee-cli debug-files upload ./app/build/outputs/mapping/release \
    --version 1.4.0 --build 1400

# Native ELF (CLI 0.8.0+) — a directory of .so/.so.dbg/.so.sym, or an AGP native-debug-symbols.zip
bugsee-cli debug-files upload ./app/build/intermediates/merged_native_libs --type elf \
    --uuid <build-uuid> --version 1.4.0 --build 1400
```

`--type elf` still requires `--uuid` (exit 20 without it on 0.8.0 — the Gradle plugin's `BUILD_UUID` in the SDK asset channel). Each library is then keyed by its **GNU build-id**, so an unchanged `.so` is skipped before transfer. From 0.8.0 pass a directory (walked recursively for `.so` / `.so.dbg` / `.so.sym`) or a `native-debug-symbols.zip`, and mix them in one command. `--extension` (0.7.12+) adds extra suffixes. A library without a build-id is skipped with a warning. Switching `SYMBOL_TABLE` (`.so.sym`) to `FULL` of the same build-id needs no `--force` from 0.8.1: the richer file replaces the stored one (the bytes transfer once; the run logs `upgraded SYMBOL_TABLE -> FULL`), and an unchanged or poorer file transfers nothing. Before 0.8.1, or against a server without the matching update, it needs `--force` (0.7.12+). An empty directory or a missing path is exit 10; a corrupt zip is exit 11 before anything uploads. Do not invent a UUID — take it from the plugin.

---

## JavaScript source maps — React Native, web, Cordova, Capacitor

Two steps: stamp a debug ID into the bundles, then upload the maps.

For the Bugsee JavaScript SDK (browser, Node, Bun, Next.js, Angular), per-bundler plugin recipes and the source-map troubleshooting table live in [`bugsee-javascript-sdk`](../bugsee-javascript-sdk/SKILL.md).

```bash
# 1. Inject debug IDs into bundles and their .map files (idempotent)
bugsee-cli sourcemaps inject ./dist

# 2. Upload the injected maps
bugsee-cli debug-files upload ./dist --type sourcemaps \
    --version 1.4.0 --build 1400
```

`inject` must run **after** the bundler and **before** the upload, on the same output — it writes a `//# debugId=` comment plus a runtime registration into each bundle and the matching ID into each `.map`. A bundle that already carries another tool's debug ID (Rollup 4's `output.sourcemapDebugIds`) keeps that ID and gains only the registration.

> **`inject` only rewrites `.js`, `.cjs`, and `.mjs` files.** Any other extension — notably React Native's default `main.jsbundle` — is skipped **silently**: the run reports `js_injected=0` and exits 0, and the upload then fails because the map has no debug ID. Check the `js_injected` count in the log, or emit the bundle with a `.js` name.

> **Web builds with Subresource Integrity:** from CLI 0.7.11 `inject` refuses (exit 20) when an emitted HTML page pins a hash on a bundle it would rewrite — injecting would make the browser refuse the script. Run `inject` before the hashes are computed, or `--exclude` the pinned files; `--allow-sri` only if the build recomputes hashes afterwards. Use `--exclude '**/node_modules/**'` to keep `inject` out of vendored code inside a build output.

Three behaviours to know before wiring this into a build:

- **A path that does not exist is an error** (exit 10), even when other paths hold maps — so a typo or a build that never ran cannot half-upload a release's symbols.
- **Nothing to upload is an error too**, unless `--allow-empty` says otherwise (CLI 0.7.10+). Use it for a monorepo package that legitimately builds without maps.
- **A map without a debug ID fails the run** before anything uploads — it means `inject` never stamped that bundle. Stylesheet and type-declaration maps (`.css.map`, `.d.ts.map`) are skipped rather than failed.

Maps upload several at a time on CLI 0.7.10+; `--concurrency N` sets a ceiling and `--concurrency 1` restores sequential uploads. Re-running after a rebuild uploads only the chunks that changed. To keep original source off Bugsee's servers, add `--strip-sources-content` (0.7.11+) — traces still resolve to file/line/column, without the source snippet.

**For React Native, the `bugsee-sourcemaps` helper remains the documented path** (the docs label it legacy in general, but the React Native crashes page still uses it; `make` / `generate` / `upload`, with `-t/--app-token`, `-p/--platform`, `-c/--configuration`, `-v/--app-version`) — see [React Native crashes](https://docs.bugsee.com/sdk/react_native/crashes/) and [docs.bugsee.com/tools/sourcemaps](https://docs.bugsee.com/tools/sourcemaps/). It handles the `.jsbundle` naming that `inject` skips. It ships as a `react-native-bugsee` devDependency — **do not `npm install -g bugsee-sourcemaps` unpinned.**

Use `bugsee-cli` for React Native only when the bundle is emitted with a `.js` name. For web and other JS builds it is the better choice, since one binary covers JS maps *and* the native symbols the same app needs.

Pin the CLI rather than floating on latest — current release **0.9.0** (`@bugsee/cli`; the legacy `@bugsee/bugsee-cli` name is frozen at 0.8.2 and will not install 0.9.0):

```bash
npm i -D --save-exact @bugsee/cli@0.9.0     # then: npx bugsee-cli sourcemaps inject ...
# one-shot without a project install: npx @bugsee/cli@0.9.0  (bare npx bugsee-cli E404s)
```

iOS and Android **native** frames in a React Native app still need dSYMs and mapping files — see the sections above.

---

## Flutter

Flutter release builds obfuscate Dart symbols; upload the split debug info so Dart frames resolve, plus native dSYMs / mapping files for the platform layers.

- Docs: [Flutter symbolication](https://docs.bugsee.com/sdk/flutter/symbolication/)
- The Flutter integration downloads and invokes `bugsee-cli` for the upload.

---

## Unity — IL2CPP line maps and Mono portable PDBs

An IL2CPP build needs the line-number mapping in addition to the platform's native symbols (iOS dSYMs, Android ELF):

```bash
bugsee-cli debug-files upload path/to/Symbols/LineNumberMappings.json \
    --type il2cpp-linemap \
    --version 1.2.3 --build 45 \
    --uuid <arm64-build-id>,<armeabi-build-id>
```

The mapping is keyed by the IL2CPP module UUID(s) (`libil2cpp` / `UnityFramework`) — comma-separate them, or repeat `--uuid`, for a multi-ABI Android build. Sibling `MethodMap.tsv` / `il2cppFileRoot.txt` are picked up automatically when they sit next to the JSON. CLI **0.8.0+** validates the JSON before packing (`cpp_path` → `cs_path` → `{ cpp_line: cs_line }`); a truncated, empty, or wrong file exits **11** and uploads nothing.

A **Mono** Release build ships no pdb. CLI **0.9.0+** converts each compiler assembly + portable pdb to a BMF mapping (`--type portable-pdb`). Use `--shipped-dir` when managed stripping is Low or higher (the linker rewrites the dlls and the MVID changes). A pdb that does not belong to its assembly exits **11** and uploads nothing. `--uuid` is rejected.

```bash
bugsee-cli debug-files upload Library/Bee/artifacts/1300b0aP.dag --type portable-pdb \
    --version 1.2.3 --build 45 \
    --shipped-dir Library/Bee/artifacts/Android/ManagedStripped
```

Local-only conversion (writes `.bmf`, sends nothing): `bugsee-cli debug-files convert <input>... --to bmf --output <dir>` (same `--shipped-dir`; `--to bsf` exits 20). See [`bugsee-cli`](../bugsee-cli/SKILL.md).

- Docs: [Unity crashes](https://docs.bugsee.com/sdk/unity/crashes/) · [debug-files](https://docs.bugsee.com/cli/debug-files/) (`portable-pdb`, CLI 0.9.0+). Confirm flags with `bugsee-cli debug-files upload --help`.

---

## .NET / MAUI and Xamarin

Upload the symbol files for the release build so managed and native frames resolve. The `Bugsee` NuGet package ships an MSBuild target (`UploadSymbols`, after `Build`/`Publish`) that uploads managed and native symbols itself — it does not invoke `bugsee-cli`; set the app token with `[assembly: BugseePlugin.BugseeAppToken("<your_app_token>")]`.

- Docs: [.NET symbolication](https://docs.bugsee.com/sdk/dotnet/symbolication/) · [Xamarin symbolication](https://docs.bugsee.com/sdk/xamarin/symbolication/)

---

## Kotlin Multiplatform (KMP)

There is no KMP-specific upload tool. Follow the **native** workflows on each target: iOS dSYMs and Android mapping files, both above. KMP 0.2.0 wraps Android SDK 7.7.0 (Gradle plugin 4.x) and iOS SDK 7.2.0, which it brings as a Swift package, so the scheme post-action finds `BugseeAgent` in the SPM checkout; [`bugsee-kmp-sdk`](../bugsee-kmp-sdk/SKILL.md) Phase 5 has both steps.

- Docs: [KMP debug symbols](https://docs.bugsee.com/sdk/kmp/debug-symbols/)

---

## Rust

A Rust project has no single symbol format — it is a `.dSYM` for Apple targets, a `.pdb` for `*-pc-windows-msvc`, and the ELF binary itself for Linux/Android. `--type rust` discovers whichever the build produced:

```bash
bugsee-cli debug-files upload --type rust target/release --version 1.4.0 --build 250
```

A stock `cargo build --release` emits nothing uploadable. Set `debug = 1` and `split-debuginfo = "packed"` under `[profile.release]`, and on Linux add `-C link-arg=-Wl,--build-id` to `rustflags`. The command reports whichever setting is missing and exits 10 when it finds no symbols at all; `--dry-run` shows the diagnosis without uploading.

---

## Verify

Use **`list_symbols`** to inventory what is uploaded for an application, and **`get_symbol_by_uuid`** to diagnose a specific module UUID. Confirm symbolication from a **new** crash on the matching build — a lookup that finds a `ready` file is not by itself proof that existing issues will resolve.

1. **Inventory with `list_symbols`.** Call `list_symbols` with `application_id_or_key` to browse or filter uploaded debug files (optional `query`, `status`, `sort`, `cursor`; page size 50, newest first). Shared system symbols are not included. `query` matches symbol name by case-insensitive substring, and image UUID by **full** id only — a partial UUID matches nothing, which does not mean it is missing. For a UUID lookup use `get_symbol_by_uuid`.

2. **Diagnose with `get_symbol_by_uuid`.** When a crash frame or upload has a module/debug UUID, call `get_symbol_by_uuid` with that `uuid` (optional `application_id_or_key` to narrow). Matches return in any status (`uploading`, `processing`, `ready`, `broken`, `deleted`), which distinguishes never-uploaded from still-processing or broken — the usual reason a crash sits in `missing_sym`. An empty `symbols` array is **not** proof the upload is missing (matches may exist only on applications the caller cannot read). Multiple entries can be expected (co-resident formats sharing a UUID, e.g. `elf` plus `il2cpp-linemap`). See [MCP usage](https://docs.bugsee.com/mcp/usage/).

3. **Match version/build.** The artifact you uploaded must belong to the binary that shipped. Bugsee matches an iOS crash to the dSYM of that build ([symbolication](https://docs.bugsee.com/sdk/ios/symbolication/)). CLI uploads (`bugsee-cli`, e.g. from `@bugsee/cli`) record `--version` and `--build` on the symbol document — including `--type sourcemaps`. If the Android Gradle plugin embedded a build UUID, the mapping upload must use that same `--uuid` or the crash never resolves ([debug files](https://docs.bugsee.com/cli/debug-files/)).

4. **Trigger a fresh crash** on that build (or wait for the next real one). Existing issues keep the dump they were created with.

5. **Dashboard.** Open the new issue at <https://app.bugsee.com> and confirm application frames show file, symbol, and line — not hex addresses, minified names, or `<unknown>`.

6. **Issue tools.** With the MCP server connected, call `list_issues` (pass `version` when you know it). Issues still waiting on symbols have `symbolication_status` of `"missing_sym"` and often an empty `key` — pass the `id` to `get_issue` as `issue_id`. After a new crash on the matching build, call **`get_issue`** (by key, or `issue_id` if the key is empty). Read the Exception section (add `include_all_threads: true` when you need the rest of the dump). Readable traces map to source; still-raw frames mean the version/build (or UUID) did not match — re-upload with the correct `--version` / `--build` (and `--uuid` when required) and repeat from step 4. For JavaScript source maps check the debug ID instead (`bugsee-cli sourcemaps inject` before the upload; see `bugsee-javascript-sdk`).

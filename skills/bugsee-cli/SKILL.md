---
name: bugsee-cli
description: Reference for the Bugsee CLI (`bugsee-cli`) — the single binary that uploads debug symbols, source maps, and build artefacts, and resolves build metadata in CI. Use when installing or invoking bugsee-cli, wiring it into a build script or CI job, choosing a command or flag, pinning a minimum CLI version, or interpreting a bugsee-cli exit code or error.
license: MIT
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, LS
metadata:
  category: workflow
  parent: bugsee-workflow
---

> [All Skills](../../README.md) > [Workflows](../bugsee-workflow/SKILL.md) > Bugsee CLI

# Bugsee CLI

`bugsee-cli` is one cross-platform binary that owns everything Bugsee needs at build time: it uploads **debug information files** (dSYM, ELF, PDB, R8/ProGuard mappings, JS source maps, Unity IL2CPP line maps, Unity Mono portable PDBs), injects **debug IDs** into JS bundles, uploads **build artefacts and metadata** for size analysis, and resolves **build-environment metadata** (VCS, CI provider, iOS dependency graph, Xcode version, Mach-O UUIDs).

Bugsee's build integrations — the Android Gradle plugin, the iOS SDK's build script, the fastlane plugin, the Unity post-build hook, the Flutter Dart plugin — shell out to this binary rather than reimplementing HTTP, compression, retry, and the presigned-upload handshake. So the CLI is usually already there, installed by the plugin.

**Reach for the CLI directly when** there is no plugin for the build system, the project is in CI without Xcode or Gradle, symbols need to be uploaded from a script, or a one-off upload has to be done by hand.

For the platform-by-platform symbol-upload story, use [`bugsee-upload-symbols`](../bugsee-upload-symbols/SKILL.md) — this skill is the command and contract reference behind it.

---

## Install

Check for an existing install first — a build plugin may have already placed one:

```bash
bugsee-cli --version    # -> "bugsee-cli 0.9.0"
```

| Channel | Command | Use for |
|---|---|---|
| Docs install page | Shell and PowerShell installer scripts are documented at <https://docs.bugsee.com/cli/>; follow the instructions there (this skill does not embed them) | macOS / Linux / Windows, generic CI |
| npm | `npm i -D --save-exact @bugsee/cli@0.9.0` then `npx bugsee-cli`; one-shot: `npx @bugsee/cli@0.9.0` | JS toolchains — React Native, Cordova, Capacitor, web |
| Homebrew | Bugsee tap | macOS developer machines |

Maven Central (`com.bugsee:bugsee-cli`), NuGet (`Bugsee.CLI`) and UPM (`com.bugsee.cli`) packages are planned, not published yet — do not tell a user to install the CLI from them.

Download the installer to a temporary file (not the project directory), show the user the script if they want to review it, run it, then delete it — rather than piping it into a shell. Both installers download and **SHA-256-verify** the binary for the host from `download.bugsee.com` — no GitHub dependency. Override with `BUGSEE_CLI_VERSION` (pin an exact `X.Y.Z`), `BUGSEE_CLI_INSTALL_DIR`, or `BUGSEE_CLI_BASE_URL` (internal mirror).

**Prefer `@bugsee/cli` over `@bugsee/bugsee-cli` in JS projects.** `@bugsee/cli` ships the binary in per-platform packages declared as `optionalDependencies`, so npm resolves exactly one and **nothing runs at install time** — it works under `--ignore-scripts`, under a lockfile-pinned CI install, and offline from a warm cache. `@bugsee/bugsee-cli` is the older single package whose `postinstall` downloads the binary on every fresh install. GitHub [v0.8.2](https://github.com/bugsee/bugsee-cli/releases/tag/v0.8.2) retired it; the [v0.9.0 README](https://github.com/bugsee/bugsee-cli/blob/v0.9.0/README.md) lists it as **deprecated, frozen at 0.8.2**. npm `latest` on `@bugsee/bugsee-cli` is still **0.8.2** (no 0.9.0) — installing that name does **not** get 0.9.0. The legacy package needs network at install time and does nothing under `--ignore-scripts`. Use `@bugsee/cli`.

**`npx @bugsee/cli@0.9.0` vs `npx bugsee-cli`.** A one-shot run without adding it to a project is `npx @bugsee/cli@0.9.0` (the scoped package, pinned). After `npm i -D --save-exact @bugsee/cli@0.9.0`, `npx bugsee-cli` works because the package provides that binary. A bare `npx bugsee-cli` *outside* a project that installed it looks up an unscoped `bugsee-cli` package and fails with `E404` (CLI 0.7.13+ guidance; confirmed in the `@bugsee/cli` README).

Published platforms: macOS arm64 + x86_64, Linux x86_64 + aarch64, Windows x86_64 + arm64.

Keep an installed binary current with `bugsee-cli update` (same-major only — never a breaking major bump). In a build script use `bugsee-cli update --max-age 12h`, which checks at most once per interval and is best-effort: any failure is logged and exits 0, so it can run on every build without ever breaking one. From **0.9.0**, `update` on Windows also removes leftover previous-binary copies that `self-replace` left in `%TEMP%` (crate-owned names only; errors ignored). Nothing changes on macOS or Linux.

---

## Version floors

Integrations activate a new capability by pinning a **minimum CLI version**. Before writing a command into a build script, check the binary is new enough — an older one fails with a clap usage error (exit 2), which reads like a broken script rather than an old tool.

| Capability | Needs |
|---|---|
| `xcode upload-dsyms` (dSYM upload from a build phase) | **0.7.7** |
| Re-uploading a symbol the server already has is a skip, not a failure | **0.7.8** |
| `sourcemaps inject` registers a debug ID another tool (Rollup 4) wrote | **0.7.9** |
| `debug-files upload --type sourcemaps --concurrency N` / `--allow-empty` | **0.7.10** |
| `sourcemaps inject --exclude <glob>` / `--allow-sri`; `debug-files upload --strip-sources-content`; a sourcemaps `--dry-run` that tolerates un-keyed maps | **0.7.11** |
| `upload build` without `--artifact`; `debug-files upload --extension <suffix>` | **0.7.12** |
| `npx @bugsee/cli` one-shot guidance; `build-env machine-label` hostname on macOS/Windows | **0.7.13** |
| `--type elf` directories / `native-debug-symbols.zip`; IL2CPP `LineNumberMappings.json` validation (exit 11); collect-all-before-upload; nil-UUID dSYM slices skipped | **0.8.0** |
| `--type elf` upgrades a stored `SYMBOL_TABLE` (`.so.sym`) to full debug info on its own — no `--force`; the run logs `upgraded SYMBOL_TABLE -> FULL` (needs the matching server update, see below) | **0.8.1** |
| `--type portable-pdb` / `debug-files convert --to bmf` (Unity Mono Release builds; `--shipped-dir` for stripped assemblies) | **0.9.0** |

Current release: **0.9.0** (npm `latest` on `@bugsee/cli`, tag `v0.9.0`; published 2026-11-04). GitHub [v0.9.0](https://github.com/bugsee/bugsee-cli/releases/tag/v0.9.0) is a capability floor for Unity Mono portable-PDB upload/convert — an integrator must require **>= 0.9.0** before using those commands. 0.8.2 remains a security/logging bump with **no new commands or flags** (ANSI colour only when stderr is a TTY) — do not gate scripts on `>= 0.8.2` for that. `@bugsee/bugsee-cli` last `latest` is still **0.8.2** (no 0.9.0 on that package); prefer `@bugsee/cli`. When a script needs a floor, gate on it:

```bash
bugsee-cli --version   # parse the X.Y.Z and compare, or just require a known-good install
```

---

## Auth

Two global values. Each has a flag; the token and endpoint can also be supplied by a pipeline setting of the same purpose (`BUGSEE_APP_TOKEN`, `BUGSEE_ENDPOINT`), and the flag wins.

| | Flag | Default |
|---|---|---|
| App token | `--app-token` | — (required by upload commands) |
| API endpoint | `--endpoint` | `https://api.bugsee.com` |

In CI, the user maps the pipeline's secret to `BUGSEE_APP_TOKEN`; the CLI picks it up, so the token never appears on a command line, in a log or in shell history. Ask the user for the token; never search the machine for one. Only the upload commands (`debug-files upload`, `upload build`, `upload build-info`, `xcode post-action`, `xcode upload-dsyms`) consume them; the metadata resolvers, `pack`, and `debug-files convert` do no network I/O and ignore them.

**Never write a real app token into a file you commit.** The user supplies it through the CI secret store.

---

## Commands

| Command | What it does |
|---|---|
| `debug-files upload <paths>...` | Discover, package, and upload debug files. `--type dsym\|elf\|pdb\|portable-pdb\|proguard\|sourcemaps\|il2cpp-linemap\|rust` (default `proguard`) |
| `debug-files convert <input>...` | Convert .NET assemblies + portable PDBs to BMF locally (0.9.0+). `--to bmf --output <dir>`; `--shipped-dir` as on upload. `--to bsf` is not implemented (exit 20). Sends nothing |
| `sourcemaps inject <paths>...` | Embed a deterministic debug ID into JS bundles and their `.map` files. Run before the upload |
| `xcode post-action` | The whole iOS build-publish flow from an Xcode scheme post-action — build registration, build-info, dSYMs, size analysis, size gate |
| `xcode upload-dsyms` | dSYMs only, from an Xcode Run Script **build phase**, with no build registration |
| `upload build` / `upload build-info` | Build artefact (size analysis) and the per-build metadata bundle. From **0.7.12**, `upload build` may omit `--artifact` to register without shipping bytes; `--mapping` / `--chunked` / `--out` then exit 20 |
| `pack` | Pack an artefact + mapping into the upload ZIP locally, without uploading |
| `vcs-metadata` | Resolve provider / commit SHA / branch / PR from CI env vars or `git`. JSON to stdout |
| `ios-deps collect` | Parse `Podfile.lock` / `Package.resolved` / `Cartfile.resolved` / vendored frameworks. JSON to stdout |
| `build-env xcode-version\|machine-label\|read-plist` | Build-environment resolvers |
| `dsym uuid <path>` / `dsym slices <path>` | Mach-O UUIDs from a `.dSYM` bundle or binary. JSON to stdout |
| `update` | Self-update in place, same-major only |

`bugsee-cli <command> --help` prints the full, authoritative flag list for the installed version — **read it before writing a flag into a script**, especially for `xcode post-action`, whose extra options are documented at the bottom of its help.

### Uploading debug files

```bash
# Android R8 / ProGuard mapping (the default --type)
bugsee-cli debug-files upload ./app/build/outputs/mapping/release \
    --version 1.4.0 --build 1400

# Apple dSYMs from an archive
bugsee-cli debug-files upload "$ARCHIVE/dSYMs" --type dsym \
    --version 1.4.0 --build 1400

# JS source maps, after injecting debug IDs
bugsee-cli sourcemaps inject ./dist
bugsee-cli debug-files upload ./dist --type sourcemaps \
    --version 1.4.0 --build 1400
```

`--version` and `--build` are required and must match the **shipped build** — a mismatch uploads a symbol that never resolves a crash (JavaScript `--type sourcemaps` maps resolve by debug ID, so there the usual cause is a shipped bundle that is not the one that was stamped, e.g. a rebuild or minify after `inject`; version/build are fallback join keys). A symbol the server already has is skipped and the batch continues, so rebuilding uploads only what changed; `--force` re-uploads anyway (honoured for `--type elf` from **0.7.12**). For `--type elf` it is **no longer needed to replace `SYMBOL_TABLE` `.so.sym` with `FULL`** of the same GNU build-id: from **0.8.1** each library declares whether it carries debug info or only a symbol table (read from the file, not its name) and the server replaces the poorer stored copy — the bytes transfer once, the run logs `upgraded SYMBOL_TABLE -> FULL`, and an unchanged or poorer file transfers nothing (never a downgrade). Reach for `--force` only to re-send everything, or against a server without that behaviour — there a skipped `FULL` library is reported with a `re-run with --force` hint. `--dry-run` discovers and packs without uploading.

`--extension <suffix>` (0.7.12+, repeatable or comma-separated; leading `.` optional) also picks up files whose name ends in a spelling the `--type` does not yet know. It only widens the name match; each type's content check still applies.

### Native ELF

`--type elf` uploads each library as its own symbol, keyed by its GNU build-id. From **0.8.0** pass a directory (walked recursively for `.so` / `.so.dbg` / `.so.sym`, plus any `--extension`) — typically AGP `build/intermediates/merged_native_libs/<variant>` — or an AGP `native-debug-symbols.zip`, and mix them in one command. Libraries are read in place (memory-mapped; the directory must be finished build output). When several files share a build-id, only the richest is uploaded (DWARF, then a symbol table, then the larger file). A symbol table already stored for a build-id is upgraded by a later DWARF upload from 0.8.1 with no `--force` (above); `--type rust` does not take part yet, and a library with only dynamic symbols counts as a symbol table.

**`--uuid` is still required** (exit 20 without it): `--help` on 0.8.0 and the binary both demand the Gradle plugin's `BUILD_UUID` from the SDK asset channel, even though each `.so` is then keyed by GNU build-id. Do not invent one — take it from the plugin. A library with no build-id (or a non-ELF file) is skipped with a warning.

```bash
bugsee-cli debug-files upload ./app/build/intermediates/merged_native_libs --type elf \
    --uuid <build-uuid> --version 1.4.0 --build 1400
```

Directory with no matching libraries, or a path that does not exist: exit **10**. A corrupt zip or an I/O error while scanning: exit **11**, and 0.8.0 collects every input **before** uploading anything. An empty zip only warns. Directory symlinks are not followed.

### IL2CPP line maps and dSYMs

`--type il2cpp-linemap` (0.8.0+) validates `LineNumberMappings.json` before packing (`cpp_path` → `cs_path` → `{ cpp_line: cs_line }`, non-negative integers; optional `__debug-id__` ignored). A truncated, empty, or wrong file exits **11** — including in a dry run — and uploads nothing.

A Mach-O slice with no `LC_UUID` is skipped rather than registered as the all-zero UUID; a bundle with no usable slice is rejected and fails an `xcode upload-dsyms` build phase.

### Unity Mono portable PDB (0.9.0+)

`--type portable-pdb` is for Unity **Mono** Release builds (IL2CPP stays `--type il2cpp-linemap`). Those builds ship no pdb, so the runtime prints `at Ns.Type.Method (args) [0x0000b] in:0` — a method, an IL offset, and a module id (MVID), no file or line. The CLI pairs each compiler assembly with its portable pdb, converts them to a BMF mapping keyed by signature and IL offset, and uploads it under the MVID the app actually ships. Needs CLI **0.9.0+**. `--uuid` is rejected (identity comes from the assembly). `--extension` is an error (an assembly is `X.dll` beside `X.pdb`).

```bash
# stripping Disabled: the shipped dll is the compiler's — one directory is enough
bugsee-cli debug-files upload Library/Bee/artifacts/1300b0aP.dag --type portable-pdb \
    --version 1.2.3 --build 45

# stripping Low or higher: the linker rewrote the dlls (a new MVID)
bugsee-cli debug-files upload Library/Bee/artifacts/1300b0aP.dag --type portable-pdb \
    --version 1.2.3 --build 45 \
    --shipped-dir Library/Bee/artifacts/Android/ManagedStripped
```

`--shipped-dir` is the app's own copies of those assemblies (`Library/Bee/artifacts/Android/ManagedStripped`, or `assets/bin/Data/Managed` of an unpacked APK). Methods the linker removed, or whose IL size changed, are left out and counted in the log. Point PATHS at **one** build's compiler output: with `--shipped-dir`, two different compiler copies of one assembly name mapping to the same shipped dll exit **11**. A pdb that does not belong to its assembly (CodeView GUID + stamp mismatch) also exits **11** and uploads nothing. A failed run leaves no partial set.

Local-only counterpart (same conversion, writes `.bmf` files, sends nothing):

```bash
bugsee-cli debug-files convert Library/Bee/artifacts/1300b0aP.dag --to bmf --output ./bmf \
    --shipped-dir Library/Bee/artifacts/Android/ManagedStripped
```

`--to bsf` is not implemented (exit 20). GitHub [v0.9.0](https://github.com/bugsee/bugsee-cli/releases/tag/v0.9.0) notes the worker side was deployed to staging with this release. The [debug-files](https://docs.bugsee.com/cli/debug-files/) page documents `--type portable-pdb` as a supported type (Unity Mono / .NET portable PDBs, converted to a BMF mapping, CLI 0.9.0+). Confirm flags against the installed binary (`bugsee-cli debug-files upload --help`).

### Source maps, specifically

`sourcemaps inject` stamps a content-derived debug ID into each bundle (`//# debugId=` plus a `globalThis._bugseeDebugIds` runtime registration) and into its `.map`. It is idempotent, and a bundle already carrying another tool's debug ID keeps that ID and gains only the registration. The upload then keys each map by that ID.

> **It only rewrites `.js`, `.cjs`, and `.mjs` files.** Any other extension — React Native's `main.jsbundle`, for instance — is skipped **silently**: `js_injected=0` and exit 0, with the failure surfacing later as a map with no debug ID. Check the `js_injected` count in the log.

Two `inject` guards (0.7.11+):

- **`--exclude <glob>`** (repeatable) leaves part of the output alone — `--exclude '**/node_modules/**'` keeps it out of vendored code inside a build output (Nuxt `.output/server`, Next.js). Matched against the absolute path, the path relative to the cwd, and the path relative to each walked root; `*` crosses `/`. An empty or unparseable pattern is exit 20, never a silent match-nothing. Excluded files are counted as `js_excluded`. A bundle with **no** map is still stamped by design — its crash then shows `missing_sym`, which prompts the upload.
- **Subresource Integrity is refused (exit 20).** If an `.html`/`.htm`/`.xhtml` under (or directly beside) the given paths pins a bundle this run would rewrite (`<script integrity src=…>`, `<link rel=modulepreload|preload integrity href=…>`), injecting would break the pinned hash and the browser would run nothing. Stamp before the hashes are computed, `--exclude` the pinned files, or pass `--allow-sri` only when the build recomputes the hashes **after** `inject`. `--dry-run` refuses too. It cannot see SRI that never reaches the emitted HTML (server templates, request-time rendering such as Next.js `experimental.sri`).

Maps upload **several at a time** (0.7.10+). `--concurrency N` (1–32) is a ceiling, not a fixed width; left unset it scales with the batch. `--concurrency 1` restores strictly sequential uploads. An explicit `--uuid` forces sequential uploads regardless, because it keys every map under one ID.

Three behaviours worth knowing before wiring this into a build:

- **A path that does not exist is an error** (exit 10), even when other paths hold maps — a typo or a build that never ran cannot half-upload a release's symbols.
- **Nothing to upload is an error too**, unless `--allow-empty` says otherwise. Use it for a monorepo package that legitimately builds without maps.
- **A map without a debug ID fails the run** before anything uploads — it means `inject` never stamped that bundle. Stylesheet and type-declaration maps (`.css.map`, `.d.ts.map`, …) are skipped, not failed. On 0.7.11+ a `--dry-run` reports and counts such maps (`unkeyed`) instead of exiting 11, so `inject --dry-run` → `upload --dry-run` works as a preview on a fresh build; a real run still exits 11.

**`--strip-sources-content`** (0.7.11+) uploads each map without its embedded `sourcesContent` — file/line/column still resolve, the source snippet is dropped, for teams who do not want source leaving the build machine. The map on disk is untouched; indexed maps' `sections[].map` are stripped too. From 0.8.0 a map that cannot be processed is uploaded unstripped with a warning rather than silently skipped.

From 0.8.0 `inject` edits in place (permissions/symlinks kept) and refuses an unusable map **before** touching the bundle, so a failed run never leaves a bundle stamped with an ID its map did not get.

`--concurrency`, `--allow-empty` and `--strip-sources-content` are rejected (exit 20) for any other `--type`, rather than accepted and ignored.

---

## Exit codes

The exit code is a stable contract — branch on it rather than on the message text.

| Code | Meaning | What an agent should do |
|---|---|---|
| `0` | Success — uploaded, or the server already had it, or a resolver returned empty output | Continue |
| `1` | Unexpected error | Report; a fallback path is reasonable |
| `2` | Usage / argv error | **Usually an outdated binary** — check `--version` against the floor above |
| `10`–`19` | Input / discovery problem (path missing, unparseable file) | Fix the path or the build settings; do not retry blindly |
| `20`–`29` | Configuration problem (missing or rejected token, invalid flags) | Fix the token or the flags |
| `30`–`39` | Upload problem (network, server 4xx/5xx) | Retry is reasonable; the CLI already retried with backoff |
| `40` | A deliberate build gate failed (size check) | Report the gate — this is the intended outcome, not a bug |
| `50` | InternalAfterSend — a panic after a request may have been sent; server state unknown (0.9.0+) | Do **not** retry or fall back (would duplicate a build registration). Report |

From **0.9.0** a Rust panic is caught in `main` and mapped by phase: before any network request (a read-only GET counts) it exits **1** (`Unexpected`, fallback is reasonable); after a request may have been sent it exits **50**. It never exits **101**. No other exit codes changed.

## Output contract

**stdout carries only the command's machine-readable result** — JSON for the metadata resolvers (`vcs-metadata`, `ios-deps`, `build-env`, `dsym`), a one-line report for `xcode post-action`. All logging, progress, and diagnostics go to **stderr**.

When shelling out and parsing, read stdout alone:

```bash
commit=$(bugsee-cli vcs-metadata | jq -r .commit_sha)
```

The metadata resolvers exit 0 with empty output (`[]`, `{}`, `null`, empty string) when they cannot resolve something, so check the output shape rather than the exit code for those.

---

## Documentation

- [CLI overview](https://docs.bugsee.com/cli/) · [Release notes](https://docs.bugsee.com/cli/release-notes/) · [Installation](https://docs.bugsee.com/cli/installation/) · [Configuration](https://docs.bugsee.com/cli/configuration/)
- [Debug information files](https://docs.bugsee.com/cli/debug-files/) · [Source maps](https://docs.bugsee.com/cli/sourcemaps/) · [Builds](https://docs.bugsee.com/cli/builds/)
- [iOS build publishing](https://docs.bugsee.com/cli/xcode/) · [Metadata resolvers](https://docs.bugsee.com/cli/metadata/) · [Exit codes](https://docs.bugsee.com/cli/exit-codes/) · [Self-update](https://docs.bugsee.com/cli/update/)

The [CLI release notes](https://docs.bugsee.com/cli/release-notes/) document through **0.9.0** (November 4 2026): `--type portable-pdb`, `convert --to bmf`, exit **50**, and Windows `update` leftover cleanup, plus the earlier 0.7.11–0.8.2 surface (`--exclude` / `--allow-sri` / `--strip-sources-content`, `--extension`, ELF directories/zips, `upload build` without `--artifact`, IL2CPP validation, exit codes). The [debug-files](https://docs.bugsee.com/cli/debug-files/) page lists `portable-pdb` as a supported type (Unity Mono / .NET portable PDBs, converted to a BMF mapping, CLI 0.9.0+). **`bugsee-cli <command> --help` is authoritative for the installed version**; check it before telling a user a flag does not exist. On 0.8.0 that help still requires `--uuid` for `--type elf` even where a docs example omits it — follow the binary.

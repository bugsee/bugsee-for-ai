---
name: bugsee-javascript-sdk
description: Full Bugsee SDK setup for JavaScript runtimes (public beta). Use when asked to add Bugsee to a web app, Node.js server, Bun, Electron, Next.js, React, Vue, Angular, Svelte, Express, Cloudflare Workers or Vercel Edge project, install @bugsee/bugsee, or troubleshoot JavaScript error capture.
license: MIT
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, LS
metadata:
  category: sdk-setup
  parent: bugsee-sdk-setup
---

> [All Skills](../../README.md) > [SDK Setup](../bugsee-sdk-setup/SKILL.md) > JavaScript SDK

# Bugsee JavaScript SDK

Opinionated wizard for the **Bugsee JavaScript SDK**: one SDK family for browsers, Node.js, Bun, Electron, web/service workers and Cloudflare/Vercel edge, with adapters for the common frontend, meta-framework and backend frameworks. It captures crashes, handled errors, console logs, network traffic, breadcrumbs, system traces/events and (in the browser) session replay, and uploads them as Bugsee reports.

## Status — read first

- **Public beta.** Packages are published to npm under the `@bugsee` scope as `0.1.0-beta.N` (re-verified 2026-11-30: `@bugsee/bugsee` dist-tags `latest` and `beta` both point to `0.1.0-beta.9`). APIs can change between betas. **Version policy (one place):** all `@bugsee/*` SDK, adapter and plugin packages are released in lockstep (every package checked on 2026-11-30, including the plugins and `@bugsee/angular`, was at `0.1.0-beta.9`), so install every `@bugsee/*` package at the **same** exact version (`npm install --save-exact`, because npm otherwise writes a `^` range that floats to later betas). Resolve it once, `BUGSEE_JS_VERSION=$(npm view @bugsee/bugsee version)` (the `latest` tag; while the SDK is only in beta `latest` and `beta` coincide, and after a stable release `latest` is the stable version: pass `@beta` explicitly only if the user wants the prerelease line), and substitute it for `<version>` in every install command below (including the source-map plugins, `ng add` and the extra `@bugsee/bugsee` on Bun). Never mix pinned and floating `@bugsee/*` packages. The one exception is `@bugsee/cli`: it is versioned separately (0.9.0 on 2026-11-30) and pinned on its own, see Source Maps.
- **Features marked [next beta]** exist on `main` of the SDK repo but are **not in `0.1.0-beta.9`** (checked against the published tarballs and the `v0.1.0-beta.9` tag, 2026-11-30): `ignoreErrors` / `ReportHandler.ignore`, the opaque cross-origin `Script error.` attribution, the new browser environment keys (UA-CH versions, `hardware.screen`, `browser.user_agent`, …) and the `capturePermissions` / `captureGpu` options, and the handled-report stackless failed-import frame. On beta.9 unknown launch options are **silently ignored** (no `onError`) and `setReportHandler({ ignore })` does nothing. The `[next beta]` markers may be removed only when a newer release exists and contains the feature: check `gh api repos/bugsee/bugsee-javascript/tags` for a `v*` tag newer than `v0.1.0-beta.9` that includes the change (or `npm view @bugsee/bugsee@beta version` past `0.1.0-beta.9`); otherwise keep them: unreleased `main`-only features are not drift (the drift agent should report `no_drift` unless something else changed). Release tags in the SDK repo match the published npm versions (`v0.1.0-beta.9`). The weekly drift check reads SDK `main`, which already has these features. Before recommending one, check the installed version, not a string match: `npm ls @bugsee/core` must show a version **newer than** `0.1.0-beta.9` (do not grep `dist` for the option name — comments in the source maps contain `ignoreErrors` even on beta.9). If it is not newer, say the feature needs the next beta. On beta.9 a TypeScript project using `ignoreErrors`, `ReportHandler.ignore`, `capturePermissions` or `captureGpu` also fails to **compile** (unknown property), while plain JavaScript silently ignores them.
- This skill was written from the SDK monorepo (`github.com/bugsee/bugsee-javascript`, `main`): package READMEs, `docs/PROGRESS.md`, `docs/source-maps-usage.md`, the launch option definitions in `packages/browser/src/launch.ts` and `packages/node/src/launch.ts`, and the changesets. The official docs have a JavaScript SDK section (Beta) at the Bugsee docs site (fetched 2026-11-30: overview, installation, quick-start, configuration, report-handler, symbolication, packages, FAQ, release notes); the recipes were cross-checked against its installation, quick-start, Bun, report-handler and symbolication pages. Its install commands are unpinned (`latest` is the current beta) and it does not document the [next beta] features. It was also checked against the platform spec `sdk/reporting/platforms/javascript.md` on `bugsee/specs` `main` (status "Proposed"; its browser environment-key section is marked pending and not verified as deployed server-side).
- Not verified here: that the production backend accepts every report kind from every runtime. Always finish with the Verification section and confirm a report really arrives.
- **Deno is not supported** (dropped). Do not set Deno projects up with this SDK.
- Do not mention or compare other monitoring vendors; do not offer migration aliases.

## Invoke This Skill When

- User asks to add Bugsee to a web app, Node/Bun server, Electron app, Next.js/Nuxt/Remix/SvelteKit/Astro app, or an Express/Fastify/NestJS/Hono/Koa/hapi/Elysia service
- User mentions `@bugsee/bugsee`, `@bugsee/react`, `@bugsee/nextjs`, etc., or `launch(appToken, options)` in JavaScript/TypeScript
- User wants source maps uploaded for a JavaScript-SDK app, or a JavaScript report shows `Script error.`, minified frames, or no stack
- User asks how to drop noisy errors (`ignoreErrors`, [next beta]) or tune JavaScript privacy/capture options

> **Capacitor / Ionic-on-Capacitor** (`@capacitor/core`, `capacitor.config.*`): the web layer runs inside a native WebView; this skill does **not** cover it and there is no dedicated Capacitor skill in this plugin. Do not run the browser recipes; tell the user and point them to the Bugsee docs (whether the Cordova plugin or the native SDKs apply to Capacitor is not verified here). Source maps for such an app are still covered by [`bugsee-upload-symbols`](../bugsee-upload-symbols/SKILL.md).
>
> React Native and Cordova apps have their own skills ([`bugsee-react-native-sdk`](../bugsee-react-native-sdk/SKILL.md), [`bugsee-cordova-sdk`](../bugsee-cordova-sdk/SKILL.md)). A page running inside a native app's WebView is instrumented by the **native** Bugsee SDK, which injects `@bugsee/webview` for you — do not install that package yourself.

---

## Phase 1: Detect

```bash
cat package.json
find . -maxdepth 1 \( -name 'bun.lock*' -o -name 'pnpm-lock.yaml' -o -name 'yarn.lock' -o -name 'package-lock.json' -o -name 'next.config.*' -o -name 'nuxt.config.*' -o -name 'astro.config.*' -o -name 'react-router.config.*' -o -name 'capacitor.config.*' -o -name 'config.xml' -o -name 'www' -o -name 'pnpm-workspace.yaml' -o -name 'deno.json*' -o -name 'svelte.config.*' -o -name 'vite.config.*' -o -name 'webpack.config.*' -o -name 'angular.json' -o -name 'wrangler.*' -o -name 'vercel.json' \)
grep -i bugsee package.json
grep -E '"(next|react-router|@angular/core|react-native|electron|solid-js|@sveltejs/kit|vite)"' package.json
grep -rEl "runtime *[:=] *['\"]edge['\"]" --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' --include='*.mjs' --include='*.mts' --include='*.cjs' . --exclude-dir=node_modules --exclude-dir=.next --exclude-dir=.svelte-kit --exclude-dir=.vercel --exclude-dir=.output --exclude-dir=dist --exclude-dir=build 2>/dev/null | head
find . -maxdepth 4 -name package.json -not -path '*/node_modules/*'
```

What the commands are for: run them in every package directory of a workspace (the last `find` lists the packages); `find` is used instead of `ls` globs so it behaves the same in bash and zsh; the version `grep` shows the **declared ranges** of the markers whose version matters (confirm the installed versions with `npm ls next react-router vite @sveltejs/kit solid-js` or the lockfile before applying a version-gated recipe); the gated recipes are Next.js 15.3+ for the client file, React Router 7.11+ for `HydratedRouter onError`, Solid 1.x, SvelteKit/Vite for the notes below. The `runtime` grep detects Vercel Edge functions in source files only. The block has no shell comments on purpose, so pasting it into interactive zsh does not trip on `(`, `;` or `#`.

**Precedence.** (1) A framework that ships its own edge support uses **its own recipe**, not the generic edge one, even with a `wrangler.*` config (`.toml`/`.json`/`.jsonc`) present: Next.js (`@bugsee/nextjs` dispatches to the edge build), SvelteKit (`registerServerEdge`/`createEdgeHandle` from `@bugsee/sveltekit/edge`), Nuxt (edge Nitro preset) and Astro (`runtime: 'edge'`) — their READMEs document this, **but see the Cloudflare warning below**; Remix documents no edge path (unverified): for Remix/React Router on Workers, tell the user the edge setup is undocumented and confirm with them before using the generic Edge recipe. **Bun** means the code runs under the Bun runtime (a start script that runs a file with Bun — `bun <file>`, `bun run <file.ts|js>`, `bun --hot`/`--bun`; `Bun.serve`, `bun:` imports, `@types/bun`; note `bun run <script>` that wraps a Node-shebang CLI such as vite or next still runs on Node); a `bun.lock*` file alone only means Bun is the package manager. For an adapter on Bun use the Bun section's `launch` import. (2) A **Node/Bun-only** backend adapter (Express, Fastify, NestJS, Hono, Koa, hapi, Elysia) in a project with a `wrangler.*` config, `@cloudflare/workers-types` or a Vercel Edge runtime must use the generic **Edge** recipe (`@bugsee/cloudflare` / `@bugsee/vercel-edge`); the `@bugsee/hono` README sends edge runtimes to the edge packages. Then pick the target from dependencies, most specific first. A repo with both a client and a server package (or a mobile app plus a Node backend) has **several targets**: give each its own recipe and token exposure. Capacitor, Deno, React Native (`react-native` in a `package.json`) or Cordova (`config.xml` + `www/`) markers found by the commands above mean this skill does not apply to that package (see the notes above and the router).

| Found in the project | Package to install | Recipe |
|---|---|---|
| `electron` | `@bugsee/electron` | Electron |
| `next` | `@bugsee/nextjs` | Next.js |
| `nuxt` | `@bugsee/nuxt` (not on Cloudflare, see its warning) | Nuxt |
| `@remix-run/*`, or `@react-router/dev` / `react-router.config.*` (React Router framework mode; a plain `react-router` SPA is just React) | `@bugsee/remix` | Remix |
| `@sveltejs/kit` | `@bugsee/sveltekit` (a client-only / static SPA with no server hooks: `@bugsee/svelte`, see the Svelte bullet) | SvelteKit (edge deployments: see its recipe; Cloudflare: see its warning) |
| `astro` | `@bugsee/astro` (Cloudflare adapter: see its warning) | Astro |
| `@angular/core` | `@bugsee/angular` | Angular |
| `react` | `@bugsee/react` | React |
| `preact` (no `react`) | none usable on beta.9: `@bugsee/react` fails on `preact/compat`; tell the user, report it to Bugsee, and consider the plain Browser recipe with `@bugsee/bugsee` (not tested with Preact) | see the React recipe note |
| `vue` | `@bugsee/vue` | Vue |
| `svelte` | `@bugsee/svelte` | Svelte |
| `solid-js` | `@bugsee/solid` | Solid |
| `@nestjs/core` (before `express`/`fastify`, which Nest projects also list) | `@bugsee/nestjs` (not `@bugsee/nest`, not `@bugsee/core`) | Node server / Bun |
| `express` | `@bugsee/express` | Node server / Bun |
| `fastify` | `@bugsee/fastify` | Node server / Bun |
| `hono` (Node/Bun only) | `@bugsee/hono` | Node server / Bun |
| `koa` | `@bugsee/koa` | Node server / Bun |
| `@hapi/hapi` | `@bugsee/hapi` | Node server / Bun |
| `elysia` | `@bugsee/elysia` | Node server / Bun |
| `wrangler.toml` / `wrangler.json(c)` / `@cloudflare/workers-types` with no framework above, or with a Node-only adapter such as `hono` | `@bugsee/cloudflare` | Edge |
| Vercel Edge function (non-Next): a file with `runtime: 'edge'` (found by the grep; `vercel.json` alone only means Vercel hosting, not Edge) | `@bugsee/vercel-edge` | Edge |
| Web Worker / Service Worker script | `@bugsee/webworker` | called from inside the worker |
| Plain browser bundle (Vite/webpack/esbuild) | `@bugsee/bugsee` | Browser |
| Plain Node.js or Bun script/server | Node: `@bugsee/bugsee` (import `@bugsee/bugsee/node`); Bun: `@bugsee/bun` | Node server / Bun |

Rules that apply to every row:

- **TypeScript module resolution.** The server, Bun, Electron and meta-framework recipes (`@bugsee/nextjs/client|middleware|config`, `@bugsee/sveltekit/server|client|edge`, `@bugsee/remix/server|client`, `@bugsee/electron/*`) import from package subpaths, and the backend adapters re-export `@bugsee/bugsee/node`. These type-check only under `moduleResolution` `bundler`, `node16` or `nodenext`; under legacy `node`/`node10` (the default with `module: commonjs`) the adapter `launch` imports and every subpath entry fail with TS2305/TS2307 although the runtime works (verified against beta.9; no `typesVersions` is shipped). Conversely, **browser code** under `node16`/`nodenext` resolves the Node types (`launch` is not a Promise there, no `showReportDialog`), so it needs `bundler` resolution or `customConditions: ["browser"]`. Also, `@bugsee/bugsee` pulls in `@types/css-font-loading-module` (via `rrweb`), which collides with `lib.dom` on TypeScript 5.9 (TS2717/TS2403; a `ts-loader` webpack build fails outright) in projects with `skipLibCheck: false`: set `skipLibCheck: true` or an explicit `types` list (verified). Read `tsconfig.json` first and switch resolution (or tell the user) before editing.

- A framework adapter **depends on and re-exports `@bugsee/bugsee`** (Electron has its own packages and does not need it). Install the adapter alone and import `launch` from it; do not add `@bugsee/bugsee` as well (exception: on Bun with a backend adapter, see Bun, where the docs and the adapter READMEs differ).
- `@bugsee/browser`, `@bugsee/node`, `@bugsee/webview`, `@bugsee/replay`, `@bugsee/replay-canvas` and `@bugsee/performance` are internal building blocks; do not install them directly.
- **App token — one token, one naming convention.** Each Bugsee application has one token (dashboard → app settings; register the app as type `javascript`; use a separate application/token per environment if you have staging and production). It is the same value for the runtime SDK, the source-map upload and `bugsee-cli`; it is not a server secret (browser bundles ship it), but never hard-code it. **Agent rule: never look a token up on the machine (shell, dotfiles, key stores, CI settings). Ask the user for it, and have the user store it in the project's secret store or CI settings.** The names below are this skill's own convention (the SDK READMEs use `BUGSEE_TOKEN`-style names in places; the names are user-chosen, only the build plugins and `bugsee-cli` require exactly `BUGSEE_APP_TOKEN`). Use these names everywhere in this skill. Code samples below show the placeholder `'YOUR_APP_TOKEN'`: the user supplies the real value through the matching setting below, wired the way your framework exposes build settings; never paste a real token into a file:
  - **`BUGSEE_APP_TOKEN`** — the canonical variable for server runtimes, build/CI steps (Vite/webpack plugins, `withBugsee`, `bugsee-cli`; all of them read exactly this name) and the Cloudflare Worker secret/binding.
  - Nuxt's runtime-only overrides are the exception to "these names everywhere": `NUXT_PUBLIC_BUGSEE_APP_TOKEN` (client) and `NUXT_BUGSEE_APP_TOKEN` (server), see the Nuxt bullet.
  - **A browser-exposed copy with the same value**, because bundlers only expose prefixed variables to client code: `VITE_BUGSEE_APP_TOKEN` (Vite, via its env object), `NEXT_PUBLIC_BUGSEE_APP_TOKEN` (Next.js), `PUBLIC_BUGSEE_APP_TOKEN` (SvelteKit, build-time static public env; module differs on Kit 3, see its bullet). Set both names from the same CI/dashboard value. Code running in a browser, an Electron renderer or a worker has no Node environment object; the token must be injected at build time.
  - **No silent skips — one policy.** Never wrap `launch` in `if (token)`. Pass the token straight through (`?? ''` only to satisfy TypeScript): a missing, empty or non-string token makes `launch` (and `launchMain`/`launchRenderer`/`registerClient`/`withBugsee`-callback paths) report one clear error through your `onError`, or `console.warn` when you gave none ("Bugsee: the app token is missing ... the SDK is disabled"), and return a disabled client that is safe to use. A guard that skips the call would hide exactly that diagnostic. Verified in `packages/core/src/app-token.ts` and its callers in the browser, node, edge, worker and Electron launches; the framework adapters (Next, Nuxt, Astro, Remix, SvelteKit, Cloudflare) pass the token through to these (inferred from their code paths, not run).
  - **Build-time check:** an empty `BUGSEE_APP_TOKEN` makes the source-map plugins silently do nothing, even with `failOnError: true`. Release jobs must assert it is set (see Source Maps and Verification).
- Server code needs **Node.js 18+**. Bun: tested on 1.3.
- `launch()` as early as possible, at the top of the entry module. It returns a **Promise** of the client in the browser and the client **directly** on server runtimes (Node, Bun, edge, workers).

Confirm the detected target with the user before editing files.

---

## Phase 2-3: Install and Initialize (per target)

Use the project's package manager. Examples use npm; pnpm/yarn/bun equivalents are the same package names.

### Browser (plain page / any bundler)

```bash
npm install --save-exact @bugsee/bugsee@<version>
```

```ts
// entry module, before anything else runs (Vite shown: its env object; other bundlers: inject the token with `define`/DefinePlugin)
import { launch } from '@bugsee/bugsee';

const bugseePromise = launch('YOUR_APP_TOKEN', {   // placeholder: use your BUGSEE_APP_TOKEN value, never a literal
  appVersion: '2.4.1',
  appBuild: '381',
});
```

`launch()` returns a Promise of the client in the browser; do not use top-level `await` (it fails on older bundler targets). If the promise is otherwise unused, `noUnusedLocals` (the Vite template default) fails `tsc` with TS6133: use `void launch(...)` or export the promise. If you need the client, use `const bugsee = await bugseePromise;` inside an async function. A bare `launch(...)` call without keeping the promise works, but an error thrown in the very first tick after it (before launch settles) was measured as silently lost on beta.9 (plain bundle, React first render, hydration errors): when early errors matter, start the app in `launch(...).then(...)` as in the React recipe (every recipe puts `.catch(() => undefined)` before the `.then`, so the app still starts if launch ever rejects; a missing token resolves with a disabled client). (Exception: SvelteKit's `hooks.client.ts`, where the docs `await` `registerClient`/`launch` so early load errors are reported.) Replay (DOM recording) and performance monitoring (web vitals, navigation transactions) are **on by default** with the umbrella; see Configuration to turn them off.

### React

```bash
npm install --save-exact @bugsee/react@<version>
```

```tsx
// main.tsx
import { createRoot } from 'react-dom/client';
import { launch, BugseeErrorBoundary } from '@bugsee/react';
import App from './App';

// Render after launch() resolves: an error in the first tick after a bare launch() (e.g. a first-render error caught by the
// boundary) was measured as silently lost on beta.9
launch('YOUR_APP_TOKEN').catch(() => undefined).then(() => {   // placeholder: use your BUGSEE_APP_TOKEN value, never a literal
  createRoot(document.getElementById('root')!).render(
    <BugseeErrorBoundary fallback={<p>Something went wrong.</p>}>
      <App />
    </BugseeErrorBoundary>,
  );
});
```

(This delays first render by the launch time. A missing token resolves with a disabled client, so the app renders; to also render if launch ever rejects, use `.catch(() => undefined).then(render)`.)

Peer dependency: `react` >= 18. Optional: `createBugseeErrorHandlers()` as the React 19 root options of `createRoot`/`hydrateRoot` (the options object is the 2nd argument of `createRoot`, the 3rd of `hydrateRoot`; under `exactOptionalPropertyTypes` beta.9 needs a cast such as `as RootOptions`); `instrumentReactRouter(router)` for route-pattern naming (call it inside the `launch(...).then(...)`, before render: called earlier, a deep-link load loses its `route` trace — measured); `@bugsee/babel-plugin-component-annotate@<version>` (dev dependency) so clicks/errors are attributed to component names after minification. Preact is **not** usable with `@bugsee/react` on beta.9 despite the SDK README (the plain Browser recipe with `@bugsee/bugsee` is the untested fallback): `@bugsee/react` imports `Profiler` from `react`, which `preact/compat` does not export, so a Vite/Rollup build fails with `MISSING_EXPORT "Profiler"` (measured with preact 10.29 and 11.2); tell the user and report it to Bugsee.

### Vue / Svelte / Solid / Angular

Install `npm install --save-exact @bugsee/<vue|svelte|solid>@<version>` (Angular: `ng add`, below), `launch` from the adapter, plus the framework error hook:

- **Vue:** `installBugseeErrorHandler(app)` — **required**; Vue swallows component/hook/watcher errors, so without it Bugsee sees nothing from them. Mount after launch resolves, otherwise a setup/first-render error is lost (measured, no diagnostic): `installBugseeErrorHandler(app); launch(token).catch(() => undefined).then(() => app.mount('#app'));`. Optional `instrumentVueRouter(router)` (call it inside the `launch(...).then(...)`, before mount, for the same reason) (under `exactOptionalPropertyTypes` it needs `router as unknown as Parameters<typeof instrumentVueRouter>[0]`).
- **Svelte (plain):** `launch(token).catch(() => undefined).then(() => mount(App, { target }))` in `src/main.ts` (a bare `launch` loses a component-init error on first mount). **Client-only SvelteKit (`@bugsee/svelte`):** in `hooks.client.ts` call `await launch(PUBLIC_BUGSEE_APP_TOKEN)` at the top (the token and its import exactly as in the SvelteKit bullet below, so the same `PUBLIC_BUGSEE_APP_TOKEN` convention applies; do not read a `VITE_` name here) (per the docs, an early client load error is lost otherwise; needs an ES2022 build target, see the SvelteKit note below) and `export const handleError = handleErrorWithBugsee();`.
- **Solid (the recipe is for Solid 1.x; `solid-js` 2 has no `ErrorBoundary`/`catchError`, its `Errored` hands the fallback an error accessor, the SDK documents no Solid 2 recipe; measured working in a scratch app: `render` from `@solidjs/web`, `import { Errored } from 'solid-js'`, `fallback={(err) => { report(err()); … }}` inside `launch().then`; do not copy the SDK README's router-naming recipe to Solid 2, it does not compile against `@solidjs/router` 2):** `const report = solidErrorHandler();` then call `report(err)` inside the `ErrorBoundary` `fallback` callback, or pass `solidErrorHandler()` directly to `catchError`; render inside `launch(token).catch(() => undefined).then(() => render(...))`, otherwise a first-render error is lost.
- **Angular:** `ng add @bugsee/angular@<version>` (asks for the token; enables hidden script source maps in the production configuration, launches in `main.ts`, registers `BugseeErrorHandler`, adds a `build:bugsee` script). `ng add` writes `launch('…'); bootstrapApplication(...)`, which loses a root-component error thrown before launch settles (measured): rewrite `main.ts` to `launch(token).catch(() => undefined).then(() => bootstrapApplication(App, appConfig)).catch(console.error)`. After `ng add`, re-pin exactly (`npm install --save-exact @bugsee/angular@<version>`): the Angular CLI saves the dependency with a `^` range. **Caveats verified in the schematic:** it writes the token as a **literal** into `main.ts` (and into the plugin's local build env file), and if no token is given it writes the placeholder `'YOUR_APP_TOKEN'`, which is a non-empty string, so the SDK does **not** warn — pass `--app-token` or replace the literal (e.g. with a build-time `define`) and grep `main.ts` for `YOUR_APP_TOKEN`. Because the production configuration now emits hidden maps, **every** production `ng build` leaves `.map` files (with embedded sources) in `dist/`: any pipeline that still runs a plain `ng build` must run the upload step or delete/exclude `*.map` before publishing. **Angular SSR** (`@angular/ssr`, `src/server.ts`): `ng add` launches only in the browser `main.ts`; an error thrown during server render is logged but not reported (measured), and `bugsee-angular-upload` uploads and deletes only the browser maps, leaving `dist/<project>/server/*.mjs.map` (with `sourcesContent`) untouched. Also apply the Express recipe in `src/server.ts` (`launch` + `setupExpress(app)` from `@bugsee/express`; measured to report render and route errors; note `ng build` evaluates `server.ts`, so `launch` also runs at build time), and upload or delete the server maps yourself (`bugsee-cli sourcemaps inject` + upload on that directory, not run here). Release with the explicit steps in Source Maps (`ng build`, then `bugsee-angular-upload --fail-on-error`), not a bare `npm run build:bugsee`, which exits 0 when it cannot find the output or has no token.

### Next.js

Supported floor: the SDK's own e2e runs Next 15 and the client file needs 15.3+. On Next < 15 `instrumentation.ts` is behind `experimental.instrumentationHook` and `onRequestError` does not exist (Next behaviour, not verified against the SDK): tell the user to upgrade rather than wiring a recipe that silently captures nothing.

```bash
npm install --save-exact @bugsee/nextjs@<version>
```

**Turbopack (the default in Next 16, or `--turbopack`) needs an OpenTelemetry package that `@bugsee/nextjs` declares only as an optional peer:** a clean install fails `next build`/`next dev` with `Can't resolve '@opentelemetry/sdk-trace'` / `'@opentelemetry/sdk-trace-base'` (reproduced on Next 16.4.6 and 15.5.29 `--turbopack`, beta.9; webpack builds are unaffected; the SDK's own e2e misses it because the packages are devDependencies there). Install `npm install @opentelemetry/sdk-trace-base` (verified with 2.12.1; use 2.9+, which brings `@opentelemetry/sdk-trace`, the second module in the error; on an older OpenTelemetry line build with webpack instead, see below; this also activates the SDK's zero-config OpenTelemetry provider: `setupOtelProvider` defaults to true; opt out with `bugsee(token ?? '', { setupOtelProvider: false })` (the aliased `register` import in the snippet below) if you manage OpenTelemetry yourself; **on Next 16 projects with `cacheComponents: true` plus `partialPrefetching: true` (the `create-next-app` default pair) the provider makes every dynamically rendered page log "unstable value Math.random() while prerendering" (measured, pages still return 200): there use `setupOtelProvider: false`, which still builds under Turbopack**) or build with webpack (Next 16: `--webpack`; Next 15: drop `--turbopack`). This is an SDK packaging issue worth reporting to Bugsee.

**Pages Router:** `error.tsx` does not exist there; a client render error (first load or after a click) shows `_error` and sends nothing (measured). Add `pages/_error.tsx` whose `getInitialProps` returns `{ ...(await NextError.getInitialProps(ctx)), err: ctx.err }` (`NextError` from `next/error`) and whose component runs `useEffect(() => { if (err instanceof Error) void bugseeReady.then(() => reportReactError(err)); }, [err]);` (measured: client render errors on first load and after a click are reported once; `instanceof Error` matters because a `getServerSideProps` throw reaches the browser as `{}` and would otherwise add a junk `Object: {}` issue beside the real server one; `getServerSideProps` and API-route errors already report). `bugseeReady` is the export of `lib/bugsee.ts` below and `reportReactError` comes from `@bugsee/nextjs/client`.

**Client render errors:** a client error caught by `error.tsx`/`global-error.tsx` is not reported by the recipe below (measured on Next 15.5 and 16.4, webpack and Turbopack: zero Bugsee requests, while the same error without a boundary was reported). In those files report it after the client is ready: create the shared `lib/bugsee.ts` shown below (beside `instrumentation-client.ts`: inside `src/` in a `src/` project) and, in `error.tsx`/`global-error.tsx`, import `bugseeReady` from it (e.g. `@/lib/bugsee` if the `@/` alias exists, else a relative path) and use `useEffect(() => { void bugseeReady.then(() => reportReactError(error)); }, [error]);` with `import { reportReactError } from '@bugsee/nextjs/client';` (a bare `reportReactError` in the effect still loses an error thrown during hydration, because it runs before `registerClient` resolves; the promise form was verified to report both cases). A hydration-time *uncaught* error with no boundary can still be lost even if the client is awaited — an SDK limitation worth reporting to Bugsee. The server guard in `lib/bugsee.ts` matters: client components are also evaluated during SSR and `next build`, where an unguarded `registerClient` would launch the Node SDK in the build worker and again on every server start.

**File placement:** put `instrumentation.ts` and `instrumentation-client.ts` next to `app/`/`pages/` — inside `src/` when the project uses `src/`, otherwise the project root. A root-level `instrumentation.ts` in a `src/` project is silently ignored by webpack builds (no error, no warning, the server SDK never loads); after `next build` check that `.next/server/instrumentation.js` exists.

```ts
// instrumentation.ts  (server: Node.js and Edge runtimes)
import { register as bugsee } from '@bugsee/nextjs';
export function register() {
  const token = 'YOUR_APP_TOKEN';   // placeholder: use your BUGSEE_APP_TOKEN value, never a literal
  return bugsee(token);
}
export { onRequestError } from '@bugsee/nextjs';
```

```ts
// lib/bugsee.ts  (shared client module: imported by instrumentation-client.ts and by error.tsx / global-error.tsx)
import { type Bugsee, registerClient } from '@bugsee/nextjs/client';
const token = 'YOUR_APP_TOKEN';   // placeholder: the real value is your NEXT_PUBLIC_BUGSEE_APP_TOKEN, which Next inlines at build time
// Browser only: this module is also evaluated on the server (SSR, `next build`), where the guard below prevents a second SDK launch
export const bugseeReady: Promise<Bugsee | undefined> = typeof window === 'undefined' ? Promise.resolve(undefined) : registerClient(token);   // an empty token is reported by the SDK (inferred)
```

```ts
// instrumentation-client.ts  (Next.js 15.3+ per the adapter README; older Next never loads this file: no browser capture, no error)
import './lib/bugsee';
export { onRouterTransitionStart } from '@bugsee/nextjs/client';
```

Optional: wrap middleware with `withBugseeMiddleware` from `@bugsee/nextjs/middleware` (the SDK README says errors thrown in middleware are not delivered to `onRequestError`, and the adapter source (`packages/nextjs/src/middleware.ts`) cites Next bug vercel/next.js #83404, reported for the Node.js middleware runtime; the docs say Edge-runtime middleware is delivered with `routeType: 'middleware'`; this is Next behaviour, not verified against the SDK, and the SDK describes `withBugseeMiddleware` as Edge-oriented). **Next 16:** `middleware.ts` is deprecated in favour of `proxy.ts` (Node runtime); measured on `next start`: with an edge `middleware.ts` a thrown error created the issue but the bundle never uploaded, while `export const proxy = withBugseeMiddleware(...)` in `proxy.ts` uploaded issue and bundle (not verified on real Vercel). Source maps: wrap `next.config` with `withBugsee` (see Source Maps). `@bugsee/nextjs/config` is build-time only — never import it from app code.

### Nuxt / Remix / SvelteKit / Astro

Install `npm install --save-exact @bugsee/<nuxt|remix|sveltekit|astro>@<version>`.

- **Token for these adapters** comes from the build/server environment (`BUGSEE_APP_TOKEN`; client side via the framework's public exposure). Nuxt copies the token into runtime config when the config loads, so `BUGSEE_APP_TOKEN` is read at `nuxt build`; a runtime-only token needs Nuxt's runtime-config overrides (the docs mention environment overrides without naming them; `NUXT_PUBLIC_BUGSEE_APP_TOKEN` and `NUXT_BUGSEE_APP_TOKEN` follow Nuxt's convention for the keys the module writes and worked in a scratch app). An empty value is passed on to the SDK, which reports it (SvelteKit's static public env is the exception: it fails the build); confirm this on first run (the adapter-level behaviour was inferred from the code path, not exercised).
- Nuxt and Astro scaffolds ship no `@types/node`, so the Node environment object in their config files fails `nuxt typecheck`/`astro check` (TS2591): `npm i -D @types/node`.
- **Cloudflare warning (measured on beta.9, workerd 1.2026, wrangler 4.169).** The framework adapters launch the edge SDK at module scope, which workerd forbids ("Disallowed operation called within global scope"); the build is green and nothing is reported. Always run the built worker (`wrangler dev`/the platform emulator) and request a normal route plus one that throws before trusting a build. This is an SDK bug worth reporting to Bugsee; a plain worker with the generic `withBugsee` recipe works. Per framework:
  - **Nuxt** (`nitro.preset: 'cloudflare_module'`): the worker fails to start. The module has no option to disable only its server side and a Nitro worker has no handler object to give `withBugsee`: remove the module and launch the browser SDK manually, or confirm the setup with a built worker.
  - **Astro 7** with `@astrojs/cloudflare` 14 (`runtime: 'edge'`): every on-demand route returns 500 (Astro 5 with adapter 12 did not reproduce it, so the version matters); same remedy as Nuxt.
  - **SvelteKit** (`registerServerEdge` + `createEdgeHandle` with adapter-cloudflare, Kit 2 and 3): every route returns 500. Workaround: call `registerServerEdge` lazily inside `handle` on the first request, then delegate to `createEdgeHandle()` (worked on Kit 2 with adapter-cloudflare 7). On **Kit 3 with adapter-cloudflare 9** `event.platform` is undefined, so the upload's `waitUntil` is a no-op and nothing uploads: keep the client returned by `registerServerEdge`, import `{ waitUntil } from 'cloudflare:workers'` and wrap the handle as `try { return await edgeHandle(input); } finally { waitUntil(client.flush()); }` (measured to upload).
  - The Vercel Edge variants of these adapters were not run (unverified; they also launch at module scope).
- **Nuxt:** `modules: ['@bugsee/nuxt']` and `bugsee: { appToken: 'YOUR_APP_TOKEN' }` (placeholder: pass your `BUGSEE_APP_TOKEN` value, never a literal) in `nuxt.config.ts` (the token goes to public runtime config). An error thrown during the first client load (e.g. `onMounted` of the first page) shows Nuxt's 500 page and is **not reported** (measured; the adapter has no await seam), while later and navigation errors are: do not verify with a first-load page error.
- **Astro:** `integrations: [bugsee({ appToken: 'YOUR_APP_TOKEN', runtime: 'node' })]` (placeholder: pass your `BUGSEE_APP_TOKEN` value, never a literal) (`'edge'` for Vercel only, unverified; on Cloudflare see the Cloudflare warning above).
- **Remix / React Router 7:** `registerServer(token)` from `@bugsee/remix/server` (`token` = your app token from the server environment variable `BUGSEE_APP_TOKEN`) + `export { handleError } from '@bugsee/remix'` in `entry.server.tsx`; `registerClient(token)` (`token` = the `VITE_BUGSEE_APP_TOKEN` value, read from the Vite env object, on **Vite and React Router 7 only**; on Remix v2's classic compiler the Vite env object is left verbatim, `entry.client` throws "Cannot read properties of undefined", hydration never starts and nothing is reported (measured): there return `BUGSEE_APP_TOKEN` from the root `loader` (read from the server environment variable `BUGSEE_APP_TOKEN` at request time, never a literal) and read it as `window.ENV.BUGSEE_APP_TOKEN` from an inline script before `<Scripts />` (standard Remix pattern, not run); hydrate inside `registerClient(token).catch(() => undefined).then(() => startTransition(() => hydrateRoot(...)))`, otherwise a hydration-time render error is lost) + `<HydratedRouter onError={bugseeOnError} />` from `@bugsee/remix/client` (React Router **>= 7.11** for the stable `onError` prop; 7.8.2-7.10.x only have `unstable_onError`; older: upgrade or use the root-boundary path below, otherwise the seam silently never fires). If `app/entry.client.tsx`/`app/entry.server.tsx` do not exist (current React Router templates omit them), run `npx react-router reveal` first (Remix v2: `npx remix reveal`, from general Remix knowledge, not checked in the SDK repo). Remix v2: in the root `ErrorBoundary` call it from an effect, `const error = useRouteError(); useEffect(() => { captureRemixErrorBoundaryError(error); }, [error]);` (import from `@bugsee/remix/client`); calling it during render reports twice (SSR and hydration; measured 3 issues for one loader error and 2 for one client error, vs 2 and 1 with the effect). The remaining client copy of a server error is the sanitized "Unexpected Server Error".
- *Framework env caveats (framework behaviour, not verified here):* SvelteKit/Astro config and hooks may not see `.env` through the Node environment object; the variable must be in the real process environment, or, if the Node environment object is empty in SvelteKit server hooks, switch that side to SvelteKit's dynamic private env module (Kit 2; on Kit 3 the variable must also be declared in the Kit 3 env declaration file and read through the Kit 3 private env module, otherwise it is `undefined` even when set; declare it **optional**, e.g. `BUGSEE_APP_TOKEN: { schema: (v) => v ?? '' }`, because a schema-less declaration makes it required and an unset value fails the build and crashes the server at startup — measured in scratch builds). For the SvelteKit client use the static public env of the recipe below (Kit 2 SvelteKit's static public env module; Kit 3 declared in the Kit 3 env declaration file); use the dynamic variants (SvelteKit's dynamic public env module with `?? ''` on Kit 2) only when the token is a runtime-only value, knowing it is then read at runtime, not inlined at build. Astro inlines whatever `appToken` is at config-load time.
- **SvelteKit** (check `npm ls @sveltejs/kit vite` first; the client token import differs by major version). `hooks.server.ts` (both): `import { sequence } from '@sveltejs/kit/hooks'; import { registerServer } from '@bugsee/sveltekit/server'; import { handle as bugseeHandle, handleErrorWithBugsee } from '@bugsee/sveltekit';` then `registerServer('YOUR_APP_TOKEN');` (placeholder: pass your `BUGSEE_APP_TOKEN` value, never a literal) `export const handle = sequence(bugseeHandle as Parameters<typeof sequence>[0]);` (the cast is needed for strict type-checking; same for `createEdgeHandle()`) `export const handleError = handleErrorWithBugsee();` (`handle`/`handleErrorWithBugsee` come from the root package, not `/server`). `hooks.client.ts` (both): `import { registerClient, handleErrorWithBugsee } from '@bugsee/sveltekit/client';`, **`await registerClient(token);`** at the top (per the docs: the client error hook does nothing until a client is registered, so errors during early client load are lost otherwise) and **always** `export const handleError = handleErrorWithBugsee();`. Top-level `await` needs an ES2022 target: on **Vite <= 6** set `build: { target: 'es2022' }` in `vite.config` (verified to build), Vite 7+ needs no change; if the target cannot be raised, call `registerClient(...)` without `await` as the package README does. The token is inlined at **build** time and must exist when `vite build` runs (an undeclared/unset variable fails the build loudly):
  - **SvelteKit 2** (verified on 2.70.4): import the static public variable `PUBLIC_BUGSEE_APP_TOKEN` from SvelteKit's static public env module and pass it to `await registerClient(...)`.
  - **SvelteKit 3** (npm `latest`, needs Node 22.17+ per the adapter README; measured in a scratch build on 3.4.1, not covered by the SDK README or docs): an undeclared variable is not exported from SvelteKit's static public env module even when it is set. Declare it in the Kit 3 env declaration file — `import { defineEnvVars } from '@sveltejs/kit/env'; export const variables = defineEnvVars({ PUBLIC_BUGSEE_APP_TOKEN: { public: true, static: true } });` — then import it (the preferred module is the Kit 3 public env module; SvelteKit's static public env module is a deprecated alias that still builds once the variable is declared but has no type declarations on Kit 3, so `svelte-check` fails with "Cannot find module"). Confirm with a build.
  
  **Edge deployments:** `registerServerEdge(token)` and `createEdgeHandle` from `@bugsee/sveltekit/edge` replace `registerServer` and `handle`, but called at module scope they crash every route on Cloudflare (see the Cloudflare warning above: call `registerServerEdge` lazily in `handle`; on Kit 3 with adapter-cloudflare 9 also wrap the handle with `waitUntil(client.flush())`); Vercel is unverified.

### Node.js server (including Express)

```bash
npm install --save-exact @bugsee/express@<version>
```

```ts
// server.ts — launch first, before other imports run application code
import { launch, setupExpress } from '@bugsee/express';
import express from 'express';

const token = 'YOUR_APP_TOKEN';   // placeholder: use your BUGSEE_APP_TOKEN value, never a literal
launch(token);                     // returns the client synchronously; an empty token is reported and the SDK stays disabled

const app = express();
setupExpress(app);                       // request context + http.server transaction + error handler (installed at listen(); first request is the fallback)
// ... routes ...
app.listen(3000);
```

`setupExpress` always installs the request middleware and wraps `app.listen` (to insert the error handler); with no launched client the middleware just calls `next()` without instrumenting (`packages/express/src/setup.ts`, `middleware.ts`), and the missing-token warning comes from `launch`. If monitoring must be fully absent in some environment, do not install the adapter there. Other backends follow the same shape with `setupFastify(app)`, `setupNest(app)` (after `NestFactory.create`), `setupHono(app)`, `setupKoa(app)` (register first), `setupHapi(server as unknown as Parameters<typeof setupHapi>[0])` (before `server.start()`; the cast is needed for strict type-checking, measured with @hapi/hapi 21.4), `setupElysia(app as unknown as ElysiaAppLike)` (import the `ElysiaAppLike` type from `@bugsee/elysia`, per its README) (Elysia on Node: `.listen` is unsupported, use the fetch handler, per its README). Adapter options: `user: (req) => string | undefined` (end-user identity, off by default), `shouldReport(err)` (default: no status or 5xx reported, 4xx skipped; NestJS instead skips every `HttpException` including 500s and its default interceptor does not see errors thrown in guards — use `setupNest(app, { errorCapture: 'filter' })` or `'both'` for guard errors (option from the README, not run); an `HttpException` stays skipped unless you pass your own `shouldReport`; Hono treats `HTTPException` as control flow; verify with a plain `throw new Error`), `autoErrorHandler: false` (Express: then call `setupExpressErrorHandler(app)` **after your routes** and before your own error middleware; placed before the routes it reports nothing).

Incoming HTTP requests are auto-instrumented on Node (`node:http` server patch) and `Bun.serve` by default (`instrumentIncomingRequests: true`); adapters add route-pattern naming and error capture. For a plain Node app without an adapter import `launch` from `@bugsee/bugsee/node` (documented subpath; it gives TypeScript the synchronous return type under `moduleResolution: bundler`, where the root import resolves to the browser types; under `node16`/`nodenext` the root import is already typed for Node; under legacy `node`/`node10` the subpath does not resolve — switch resolution). It still gets crash capture (uncaught exceptions, unhandled rejections), console and `node:http` capture. Reports are buffered on disk (`dataDir`, default `<os tmpdir>/bugsee`) so a crash can be recovered on the next start; set `dataDir` to a writable, persistent path in containers.

### Bun

```bash
bun add --exact @bugsee/bun@<version>
```

```ts
import { launch } from '@bugsee/bun';
const token = 'YOUR_APP_TOKEN';   // placeholder: use your BUGSEE_APP_TOKEN value, never a literal
const bugsee = launch(token, { appVersion: '1.0.0' });
```

This is the documented Bun path (Bugsee docs, Bun 1.1.13+, tested on 1.3). Same options as Node; `captureLocalVariables` is always off on Bun. `@bugsee/bun` does **not** include the umbrella's extensions (performance monitoring, OpenTelemetry); to get them install `@bugsee/bugsee@<version>` and `import { launch } from '@bugsee/bugsee/bun'`. With a backend adapter on Bun the sources **disagree**: the docs say to install `@bugsee/bun` next to the adapter and import `launch` from it (then there is no `http.server` transaction), while the adapter READMEs say to install `@bugsee/bugsee` and import `launch` from `@bugsee/bugsee/bun` (keeps performance monitoring). This skill follows the adapter READMEs for adapters; either works — tell the user which you chose. `setupExpress`/`setupHono`/… always come from the adapter package.

### Electron

```bash
npm install --save-exact @bugsee/electron@<version>
```

```ts
// main.ts
import { launchMain } from '@bugsee/electron/main';
import { app, crashReporter, ipcMain } from 'electron';
// A packaged app has no developer shell: inject the token into the MAIN bundle at build time with your bundler's
// `define` (a pattern, not an SDK feature: `__BUGSEE_APP_TOKEN__` -> the JSON-stringified value of `BUGSEE_APP_TOKEN` from the build environment),
// with an empty fallback for dev runs (the SDK is then disabled). Add the define key ONLY when the variable is set (esbuild rejects an
// undefined define value; Vite tolerates it). The Electron package README does not document a token mechanism. If the main process is NOT bundled (plain `tsc`), there is no `define`: generate a small module or JSON from `BUGSEE_APP_TOKEN` at build time and import it, otherwise a packaged app falls back to an empty Node environment object and the SDK is disabled.
declare const __BUGSEE_APP_TOKEN__: string | undefined;
const token =
  typeof __BUGSEE_APP_TOKEN__ === 'string' ? __BUGSEE_APP_TOKEN__ : '';
launchMain(token, { ipcMain, app, crashReporter });
```

```ts
// preload.ts  — works with contextIsolation
import { registerBugseePreload } from '@bugsee/electron/preload';
import electron from 'electron';
registerBugseePreload(electron);
```

```ts
// renderer entry — launchRenderer REQUIRES the token too (without it the renderer gets a disabled client and
// never joins the session). The renderer has no Node environment object under contextIsolation/sandbox, so inject it at
// build time (Vite shown; other bundlers: `define`)
import { launchRenderer } from '@bugsee/electron/renderer';

const token = 'YOUR_APP_TOKEN';   // placeholder: use your BUGSEE_APP_TOKEN value, never a literal
launchRenderer(token, {           // returns a Promise of the client
  onSessionId: (id) => console.debug('Bugsee session joined', id),   // proves the handshake with main
});
```

Reference the preload from every window (`new BrowserWindow({ webPreferences: { preload: <path to the built preload.js> } })`, or call `registerBugseePreload(electron)` from your existing preload): without the bridge renderer posts are silent no-ops (no error, no session), visible only as a missing `onSessionId` log. The main process owns the session and uploads (a packaged app has no developer shell, so main's token must be baked in at build time as shown; if main never joins, renderers stay without a session and nothing is reported); renderers stream capture to it over IPC, and native crashes are meant to arrive via Electron's `crashReporter`, **but on Electron 45 (macOS, beta.9) they do not** (measured with `process.crash()` in the main process: dumps stayed in `Crashpad/pending/` and the next launch sent nothing, because the SDK reads `crashReporter.getCrashesDirectory`, which no longer exists, and harvests only `completed/`); a crashed renderer yields only a dump-less "Renderer process gone" issue (not measured here), so do not verify with `process.crash()`, and report it to Bugsee. Pass `screen` only after `app.whenReady()` (Electron's real `screen` throws before ready; without it there is no `displays` trace). Renderers are **sandboxed by default**, so the preload must be bundled into a single CommonJS file (e.g. `esbuild src/preload.ts --bundle --platform=node --format=cjs --external:electron --outfile=dist/preload.js`) unless you set `sandbox: false`; a `tsc`-only preload compiles green but fails at load with `module not found: @bugsee/electron/preload` and the renderer never joins the session (measured on Electron 45; listen for `webContents` `preload-error` and the `onSessionId` log). Pixel video is opt-in (`video: { source }`); DOM replay is the default.

### Cloudflare Workers / Vercel Edge

```bash
npm install --save-exact @bugsee/cloudflare@<version>
```

```toml
# wrangler.toml — REQUIRED: the SDK uses node:async_hooks for per-request context.
# Put it at TOP LEVEL, above the first [table] (after [vars] it would become a var and not apply).
# wrangler.jsonc: "compatibility_flags": ["nodejs_compat"]
compatibility_flags = ["nodejs_compat"]
```

```ts
import { withBugsee } from '@bugsee/cloudflare';
export default withBugsee((_env) => 'YOUR_APP_TOKEN', {   // placeholder only: rename `_env` to `env` and return its BUGSEE_APP_TOKEN binding (typed `unknown` by the SDK); never ship a literal token, an unchanged placeholder silently disables the SDK
  fetch: async (request, env, ctx) => new Response('ok'),
  // scheduled / queue / email / tail handlers are wrapped the same way
});
```

**Hono on Workers:** `withBugsee(cfg, { fetch: (request, env, ctx) => app.fetch(request, env as object, ctx as ExecutionContext) })` (`ExecutionContext` comes from `@cloudflare/workers-types`/`wrangler types`, or `import type { ExecutionContext } from 'hono'`; a Hono app is not accepted directly: TS2769). Hono turns a thrown route error into a 500 response itself, so `withBugsee` never sees it (measured: no report); rethrow in Hono's error hook: `app.onError((err) => { if (err instanceof HTTPException) return err.getResponse(); throw err; });` (this replaces Hono's own 500 body with the platform error page).

Durable Objects: `instrumentDurableObject((_env) => 'YOUR_APP_TOKEN', ClassBase)` (same placeholder rule: the callback must return the `BUGSEE_APP_TOKEN` binding from its `env` argument, not a literal). The `BUGSEE_APP_TOKEN` binding is a Worker secret/binding of that name, which the user sets in the Worker's settings; an unset secret reaches `launch`, which reports it instead of throwing (the Cloudflare config code is written for this case; not run end to end). Using `withBugsee` and `instrumentDurableObject` together makes the second launch report "called more than once in this isolate; the repeat call is ignored" through `onError` (expected, reporting still works), and a Durable Object error that propagates through the Worker's `fetch` produces two issues (measured under `wrangler dev`). Edge capture is **incident-driven**: data is buffered in memory and uploaded only on an incident (handled `logException`, thrown handler error, unhandled rejection); a clean request uploads nothing. In Next.js, `@bugsee/nextjs` already dispatches to the edge build.

Vercel Edge (non-Next): `npm install --save-exact @bugsee/vercel-edge@<version>`, then:

```ts
// api/edge.ts
import { launch, withBugseeFetch } from '@bugsee/vercel-edge';

export const config = { runtime: 'edge' };   // Vercel requires this to run on the Edge runtime (the SDK README omits it)

const bugsee = launch('YOUR_APP_TOKEN');   // placeholder: use your BUGSEE_APP_TOKEN value; returns the client directly (an empty token yields a disabled client)

// withBugseeFetch wraps a fetch-style handler; export it as the function handler (the README's `{ fetch }` object form is not verified on Vercel)
export default withBugseeFetch(bugsee, async (request: Request) => new Response('ok'));
```

### Web Workers / Service Workers

`npm install --save-exact @bugsee/webworker@<version>`, call `launch` inside the worker script, with the token injected at build time (a worker has no Node environment object; it is a separate JS context, the page keeps using `@bugsee/bugsee`; an uncaught throw inside the worker is then reported twice, once by the worker's session and once as `Uncaught Error` by the page's session (measured with webpack 5; `preventDefault()` in the page's `worker.onerror` is the untested way to avoid it)). It returns the client directly:

```ts
// worker.ts
import { launch } from '@bugsee/webworker';
const bugsee = launch('YOUR_APP_TOKEN');   // placeholder: use your BUGSEE_APP_TOKEN value, never a literal
```

For a Service Worker pass `{ platformType: 'service-worker' }` and wrap handlers with `withBugseeEvent(bugsee, handler)` so uploads ride `event.waitUntil`. No clicks, navigation, view hierarchy or replay in workers.

---

## Phase 4: Configure

Pass options as the second argument of `launch(appToken, options)`. Defaults below were read from `packages/browser/src/launch.ts` and `packages/node/src/launch.ts` on SDK `main`; rows not marked [next beta] also hold at tag `v0.1.0-beta.9`. **Options are read once at launch** — changing them later requires `stop()` and a new `launch()`; `capturePermissions` ([next beta]) in particular is a launch-time snapshot.

### Identity

| Option | Default | Notes |
|---|---|---|
| `appVersion`, `appBuild` | auto-detected | Order: launch option, build-time `__BUGSEE_APP_VERSION__`/`__BUGSEE_APP_BUILD__`, (browser) `<meta name="bugsee:app-version">`, (Node) `BUGSEE_APP_VERSION`/`BUGSEE_APP_BUILD` env, nearest `package.json` version, CI commit variables. Not found: reported as `0.0.0` / `0` with one console warning. The Vite/webpack plugins bake the constants in; `withBugsee` does so only when `BUGSEE_APP_TOKEN` is set (a tokenless Next build reports `0.0.0` in the browser; the server still falls back to `BUGSEE_APP_VERSION`/`package.json`). |
| `appId` | none (reported as `unknown`) | set explicitly (package/bundle id) |
| `endpoint` | Bugsee's hosted API origin | API origin (see the API origin in the Bugsee docs) |

### Capture streams

| Option | Default | Notes |
|---|---|---|
| `captureLogs`, `captureLogsLevel` | `true`, `verbose` | console → logs |
| `captureNetwork`, `captureNetworkBodies` | `true`, `true` | fetch/xhr/ws/sse (+ `node:http` on servers); `maxNetworkBodySize` default 20480 bytes |
| `captureNetworkDefaultSanitizer` | `true` | built-in PII sanitizer for URLs/headers/bodies. A `setNetworkEventFilter` **replaces** it; compose with it: `const s = getDefaultNetworkSanitizer(); client.setNetworkEventFilter((e) => s.sanitize(e));` (it returns an object, not a function; calling it directly throws on every event and drops all network capture) |
| `captureBreadcrumbs` | `true` | UI interaction breadcrumbs included in the browser |
| `captureSystemTraces`, `captureSystemEvents` | `true` | not produced at all on web/service workers and Cloudflare/Vercel edge (no `traces.system`/`events.system` files there, per the spec) |
| `captureInteractions`, `captureViewHierarchy` (browser) | `true` | interactions go to the `input` stream, never `events.user` |
| `detectCrashes` | `true` | window errors + unhandled rejections |
| `detectHttpErrors` | `false` | report HTTP 5xx once per session per (method, templated URL, status) |
| `captureAsyncOrigins` (browser) | `true` | call site for stackless platform rejections (`video.play()`, …) |
| `maxRecordingTime` | `60` s | rolling window |
| `maxDataSize` | browser 20 MB (30 with the IndexedDB store); Node/Bun/Electron main 50 MB; edge and workers 10 MB | rolling capture buffer size |
| `persist` (browser) | on when IndexedDB **and** Web Locks exist | `false` keeps everything in memory (nothing survives a reload) |
| `replay` (browser) | `true` | `false` disables; object customises (see Privacy) |
| `performanceMonitoring` | `true` (umbrella/adapters) | web vitals + transactions; `performanceSampleRate` default `1`; `propagateTrace` (W3C `traceparent` to your own backends, with `tracePropagationTargets`): browser — off by default (same-origin only once on); Node — on but sends nothing until `tracePropagationTargets` is set |
| Node: `detectHangs` | `true` | event-loop hang/ANR → `AppHang` report |
| Node: `profiling` | `false` | rolling CPU profile attached to reports |
| Node: `dataDir` | `<os tmpdir>/bugsee` | on-disk capture buffer and crash recovery |

### Privacy and redaction defaults

- Replay masking is **fail-closed**: `maskAllText`, `maskAllInputs`, `blockAllMedia` all default `true` (iframes become empty placeholders). `maskTextSelector`, `blockSelector` and `ignoreSelector` add **more** masking/blocking/ignoring; relax per element, not globally: `.bugsee-unmask` un-masks text, `.bugsee-show` / `data-bugsee-show` only un-blocks media/iframes/canvas (measured: text inside `data-bugsee-show` stayed masked). Canvas replay is built in, loaded lazily and opt-in via `replay: { canvas: true }` (do not install `@bugsee/replay-canvas`); canvas pixels are recorded **unmasked** per its README, so enable it only for canvases without sensitive content.
- `captureLocalVariables` and `captureSourceContext` (Node) are **off** by default on purpose; only `true`/an options object enables them.
- Opt-in, default **off**, only boolean `true` enables: `capturePermissions` ([next beta]; `app.permissions` — read-only Permissions API snapshot taken once at idle, never prompts), `captureGpu` ([next beta]; `hardware.gpu` from WebGPU; requesting an adapter can start the browser GPU process), `captureUserIdle` (`user_idle_state`: Chromium only, secure context, and only if the page already holds the `idle-detection` permission), `captureDiskSpace`, `persistUserIdentifier`.
- On by default: `captureEnvironmentHints` (gates only `private_mode_detected`, a private-browsing *heuristic*, never certain; `language_changed`/`timezone_changed` are always observed; never emitted in a WebView) and `captureUrl` (sanitized page address as the `url` trace; add `urlSanitizer` if paths carry secrets — the default does not redact ids/emails in path segments).
- Invalid values for privacy-relevant options fail safe: default-on capture switches treat an invalid value as OFF and report it through `onError`; `startInBlackout` treats it as ON.
- Blackout: `startBlackout()`/`endBlackout()` (or `startInBlackout: true`) suppress replay/input/UI breadcrumbs/view hierarchy; logs, network, traces and events continue.
- Filters on the client: `setNetworkEventFilter`, `setLogEventFilter`, `setBreadcrumbFilter`, `setSpanFilter` (the last scrubs/drops performance spans, e.g. an OpenTelemetry `db.statement`), `setReportHandler`. A `setNetworkEventFilter` REPLACES the built-in network sanitizer: compose with `getDefaultNetworkSanitizer()` from `@bugsee/bugsee` (see the options table). A network/log/breadcrumb/span filter or a `setReportHandler` `before` that throws **drops** the item (fail-closed); `ReportHandler.ignore` ([next beta]) is the exception and fails open (see below).
- **`*.user` streams belong to the application.** `events.user`/`traces.user` carry only what your code sends through `client.event()` / `client.trace()`. The SDK never writes into them; do not suggest otherwise.

### Environment details (browser)

[next beta] The environment carries the real OS/browser version from User-Agent Client Hints on Chromium (awaited at launch for at most 500 ms; Firefox and Safari fall back to parsing the user-agent string, so the precise keys are mostly absent there; the UA string itself is frozen), architecture, Android model/form factors, `navigator.languages`, `hardware.screen`, `browser.user_agent`, `automated`, `secure_context`, and so on. GPU and permission data appear **only** if you enabled `captureGpu` (WebGPU adapter info only, no WebGL fallback) / `capturePermissions` (fixed list: geolocation, notifications, camera, microphone, clipboard-read/write, persistent-storage, midi, push, screen-wake-lock; collected once at idle and merged only into reports built after it resolves). A newer environment shape needs the matching backend schema to be deployed — if new keys are missing in reports, that is a server-side gap, not an SDK bug (per the changeset; not re-verified against production).

### Dropping reports you do not want ([next beta])

> Not in `0.1.0-beta.9`: there `ignoreErrors` is silently ignored and `ReportHandler.ignore` does nothing. Check the installed version first (see Status).

Two mechanisms, both for crash and handled-error reports only (a user-initiated bug report is never dropped), both run before anything is persisted or uploaded:

```ts
launch('YOUR_APP_TOKEN', {   // placeholder: use your BUGSEE_APP_TOKEN value, never a literal; browser (returns a Promise); servers: launch() returns the client directly
  // string = substring match; RegExp = search (anchor for exact match)
  ignoreErrors: ['ResizeObserver loop', /^Script error\.$/],
}).then((client) => {
  // Programmatic, once launch has resolved. Runs before `before`.
  client.setReportHandler({
    ignore: (request) => request.report.summary?.includes('chat-widget') === true,
  });
});
```

- Rules match the report summary, the exception reason and `Name: reason`. The report is built first, so the opaque `Script error.` is visible to the filter.
- **Fail-open:** an invalid `ignoreErrors` value ignores nothing, a throwing `ignore` **sends** the report; both go to `onError`. A RegExp is never run on a message over 1000 characters (that report is sent), and catastrophic-backtracking patterns are your responsibility.
- **`ReportHandler.before` is the scrubber and stays fail-closed**: a throwing `before` drops the report (it may be half-redacted); returning `null` vetoes.
- Framework adapters that serialise options to JSON (Astro, Nuxt runtime config) turn a RegExp into `{}`; pass `{ source: '^Script error\\.$', flags: '' }` there.

### Handy client API

`addBreadcrumb({ message })`, `log(message, level)`, `event(name, params)`, `trace(name, value)`, `logException(error)`, `setUserIdentifier(id)` / `clearUserIdentifier()` (on Node/Bun/edge servers these, like `setAttribute`, are process-wide, so calling them in a request handler stamps concurrent requests' reports; per-request identity is the adapter `user: (req) => …` option; the identifier is stored in memory only unless `persistUserIdentifier: true`; call `clearUserIdentifier()` on logout), `setAttribute(key, value)`, `setRoute(pattern)` / `setView(name)` (pass the router **pattern**, not the concrete URL), `flush()`, `stop()`. Browser only: `showReportDialog()`.

---

## Source Maps (readable production stack traces)

Bugsee matches each frame to its map by a **debug ID** stamped into the bundle and the map, and reported by the SDK with each crash. Matching is by debug ID, not file name; `appVersion`/`appBuild` are recorded as fallback join keys. Without uploaded maps, minified frames stay minified (`symbolication_status: missing_sym` in the MCP).

| Build | Do this |
|---|---|
| **Vite** | `npm i -D --save-exact @bugsee/vite-plugin@<version>`; `build: { sourcemap: true }`, `plugins: [bugseeVitePlugin({ failOnError: true })]` |
| **webpack** | `npm i -D --save-exact @bugsee/webpack-plugin@<version>`; `devtool: 'source-map'`, `plugins: [bugseeWebpackPlugin({ failOnError: true })]` |
| **Rollup / esbuild / Rspack** | `bugseeRollupPlugin` / `bugseeEsbuildPlugin` / `bugseeRspackPlugin` exported from `@bugsee/bundler-plugin-core@<version>` (install it as a dev dependency; less exercised than the Vite/webpack plugins; Rspack needs `devtool: 'source-map'`) |
| **Next.js** | `withBugsee(nextConfig, { failOnError: true })` from `@bugsee/nextjs/config` in `next.config.mjs` — covers webpack and Turbopack (Turbopack: Next 15.4.0+; not with `experimental.sri`); uploads client, server and edge maps and deletes browser maps after a confirmed upload |
| **Angular** | `ng add @bugsee/angular@<version>`, then for releases (in CI, `BUGSEE_APP_TOKEN` must be set in the environment and a missing token must fail the job): `npx ng build --configuration production && npx bugsee-angular-upload --configuration production --fail-on-error` (in CI; locally `ng add` keeps the token in the plugin's local build env file; in a longer `set -e` script put each command on its own line; add `--project <name>` for several apps, `--output-path`/`--dist` if the output moved). `bugsee-angular-upload` exits **0** by default when it cannot locate the build output, has no token, or the upload fails (`packages/angular/src/sourcemaps/cli.ts`, `upload.ts`); `--fail-on-error` makes the first and third exit non-zero (a missing token is not caught by that flag, so add a CI step before the build that fails when the token is empty; in GitHub Actions a step condition cannot test a secret directly, so pass it to the job under the same name and add a step, conditioned on that value being empty, that runs `exit 1`). On a failed upload the hidden maps stay in the output: do not deploy it. |
| **Nuxt / SvelteKit / Astro / Remix** | The adapter READMEs document no source-map step, but the official docs (symbolication, Nuxt, Astro, Remix, Svelte pages) say to add `@bugsee/vite-plugin` for frameworks that build on Vite (Next.js has its own `withBugsee`). **Nuxt caveat (measured):** the Vite plugin stamped the client chunks but only a few of the Nitro server `.mjs` files in `.output/server`, with a green build and 23 server maps left; add a CLI step for the server output (`bugsee-cli sourcemaps inject --exclude '**/node_modules/**' ./.output/server`, then upload it as in the CLI recipe). Astro SSR and React Router were fully stamped. Otherwise use the CLI step and check with the doctor. |
| **Bun bundler, tsup, tsc/swc, anything else** | CLI after the build (below) |

The plugins and `withBugsee` take the user-supplied `BUGSEE_APP_TOKEN` build setting themselves, so the recipes omit `appToken` (passing an environment value, which is `string | undefined`, explicitly fails strict typing under `exactOptionalPropertyTypes`). Plugin behaviour: **without a token the plugin uploads nothing** (local builds unaffected; version/build constants are still baked in by the Vite/webpack plugins, though not by `withBugsee`, which adds no `define` without a token; the token must be in `BUGSEE_APP_TOKEN` in the build environment — the `VITE_`/`NEXT_PUBLIC_`/`PUBLIC_` copies are not read); it stamps debug IDs, uploads via the bundled `bugsee-cli`, and deletes the `.map` files from the output after a confirmed upload (`deleteMaps: true`). `failOnError` (exists on the plugins and `withBugsee`; default `false`) controls a failed upload: by default it only warns and the build succeeds, so the `.map` files stay in the output (they embed your source; `stripSourcesContent` only strips the uploaded copy, not the files on disk) and a deploy of that directory would serve them. **Set `failOnError: true` for release builds** so a failed upload stops the build before deploy. It does not cover a missing token (nothing is uploaded and the build still succeeds), so make the **CI** release job fail early when the token is empty (a pipeline guard that checks the token secret is configured; the plugins also read the plugin's local build env file, so for a local release check that file or the doctor's token check instead). **Tokenless builds still emit maps:** `sourcemap: true` / `devtool` are set unconditionally, so a preview/fork/local build without the token leaves `.map` files (with embedded sources) in the output. Gate the deploy by deleting the maps before publishing a tokenless build: `find <your build output dir> -name '*.map' -delete` (Vite `build.outDir`, webpack `output.path`; `dist` is only the default). (Do not use the doctor as that gate: on a tokenless build its `--strict` run exits non-zero even after the maps are gone, because nothing was stamped and the token is missing; use the doctor on token-bearing release builds (except Turbopack Next builds, see the doctor note below).) Other options: `appVersion`, `appBuild`, `stripSourcesContent` (keep original source off Bugsee's servers; frames still resolve to file/line/column), `dryRun`, `disabled`. Settings are read from the plugin option, then the environment, then the nearest the plugin's local build env file (only `BUGSEE_APP_TOKEN`/`BUGSEE_APP_VERSION`/`BUGSEE_APP_BUILD`).

CLI recipe (see [`bugsee-cli`](../bugsee-cli/SKILL.md); pin the version, `@bugsee/cli` 0.9.0 is current as of 2026-11-30):

```bash
set -euo pipefail                      # any failing step must fail the release job
# CI script, not for pasting into an interactive shell. The pipeline must provide BUGSEE_APP_TOKEN, APP_VERSION and APP_BUILD from its secret store; the upload step fails without the token.
: "${APP_VERSION:?APP_VERSION is not set}" "${APP_BUILD:?APP_BUILD is not set}"
npm i -D --save-exact @bugsee/cli@0.9.0
npx esbuild ./src/index.ts --bundle --outdir=dist --sourcemap=external   # any build with EXTERNAL maps (see the Bun note below)
npx bugsee-cli sourcemaps inject ./dist                           # BEFORE deploy; stamps bundle + map
npx bugsee-cli debug-files upload ./dist --type sourcemaps --version "$APP_VERSION" --build "$APP_BUILD"
find ./dist -name '*.map' -delete                                 # own line: only reached if the upload succeeded (set -e)
```

No delete-after-upload flag is documented for `bugsee-cli` (confirm with `debug-files upload --help`); the plugins do that step themselves, so with the CLI you must remove the maps from the deploy output yourself (keep the `find -delete` on its own line under `set -e`: a failing command inside an `&&` list does not stop a script, so an `&&` chain can let a later deploy step run with the maps still in `dist`). A build with linked maps (`--sourcemap`, tsup `sourcemap: true`) keeps its `//# sourceMappingURL` comment pointing at a file that is no longer there, which is harmless; `--sourcemap=external` (used above) emits no such comment.

Gotchas:

- **Bun's bundler writes its own `//# debugId=` (32 hex characters, undashed, mixed case) on every Bun version tested (1.1.13 to 1.4.5; measured in scratch builds during authoring, not part of the SDK sources):** `inject` warns that the map carries a different debug ID, keeps it and only adds the runtime registration (in the dashed lowercase spelling), and `bugsee-sourcemaps-doctor` reports `stamp.missing-debug-id`. Whether the backend treats the two spellings as the same ID is not verified; confirm with a symbolicated test crash, or use another bundler for the stamped build.
- `inject` rewrites only `.js`, `.cjs`, `.mjs`; other extensions are skipped silently (`js_injected=0`, exit 0) and the upload then fails for want of a debug ID.
- **Subresource Integrity:** stamping after the SRI hashes are computed makes browsers refuse the script. The plugins stamp inside the build (list the Bugsee plugin before SRI plugins), **and the SRI hashes must be computed over the final bundle bytes**: in a lazy-loading Vite app Vite can rewrite a chunk after a `transformIndexHtml` SRI step has hashed it, so hash in `generateBundle` with `order: 'post'` instead (otherwise the browser rejects the chunk); the CLI refuses (exit 20) an SRI build unless `--allow-sri`; Turbopack `experimental.sri` is left unuploaded.
- Make sure the shipped bundle is the one that was stamped: no minifier/post-processing step after `inject`, and maps must be the final composed maps.
- tsup always runs esbuild with `write: false`, so the esbuild plugin uploads nothing there — use the CLI step.
- **Diagnose offline:** `npx --package=@bugsee/bundler-plugin-core@<version> bugsee-sourcemaps-doctor dist` (use your real output directory: `.next` for Next.js; on a stamped **Turbopack** Next build it exits 2 with `map.no-sources` and `stamp.missing-debug-id` on server entry stubs (`server/pages/*.js`, `server/instrumentation.js`), the `static/chunks/turbopack-*.js` runtime chunk and an `@opentelemetry` server chunk map (webpack builds were clean): those are not a reason to re-stamp, and the doctor's exit code is not a usable release gate for Next; add `--json`, `--strict`, `--deployed`, `--exclude <glob>`). Always name the package; a bare `npx bugsee-sourcemaps-doctor` fails (that name is unclaimed on the registry) unless it is already linked in `node_modules/.bin`.
- Existing issues keep the data they were created with; confirm a fix against a **new** crash from the new build.

Full workflow and other symbol types: [`bugsee-upload-symbols`](../bugsee-upload-symbols/SKILL.md).

---

## Verification

1. **Build-time token (release builds):** confirm `BUGSEE_APP_TOKEN` is non-empty in the build/CI environment and that the plugin/CLI log shows an upload, not a silent no-op. `bugsee-sourcemaps-doctor` reports whether a token is present without printing it.
2. Run the app with a real token and trigger a test error:
   ```ts
   // Reuse the client from your entry module: a second launch() call is ignored and reports a
   // "called more than once" error through onError.
   // browser: bugseePromise.then((bugsee) => bugsee.logException(new Error('Bugsee test error')));   // returns a Promise of the upload result
   // servers/workers/edge (plain Node: launch from '@bugsee/bugsee/node'): launch() returns the client directly:
   // bugsee.logException(new Error('Bugsee test error'));
   // If the recipe did not keep the client (any recipe that calls launch()/register*() without binding the result, e.g. React, Vue, Express, Electron, Next server, Remix, SvelteKit; Nuxt and Astro are config-only), assign the launch()/registerClient() result in the entry, or trigger an uncaught error from a route/handler instead.
   // Next client code: from an effect or event handler, bugseeReady.then((bugsee) => bugsee?.logException(new Error('Bugsee test error')))
   // For a throwaway script instead of an app: const bugsee = launch('YOUR_APP_TOKEN', { onError: console.error });   // placeholder: use your BUGSEE_APP_TOKEN value, never a literal
   ```
   In a browser you can also `await bugsee.showReportDialog()` on the resolved client.
3. Check the Bugsee dashboard for a new issue of the `javascript` app (or use the MCP: `list_issues` for the app).
4. **Production build:** throw from minified code, then confirm via the MCP that the new issue has `symbolication_status: ready` and its frames show your source files. A green build and an arriving report do not prove maps were uploaded.
5. **Electron renderer:** a `logException` fired right when `launchRenderer(...)` resolves is silently dropped (`{ ok: false }`, no `onError`, no upload — measured); fire the test error after the `onSessionId` log (or from main via the `launchMain` client), and read `{ ok: false }` as "not sent".
6. **Run the artifact you ship, not just dev:** Electron — a packaged installer/app (no developer shell env) with the `onSessionId` log appearing in the renderer; web — the production build served from its real URL (build-time inlined variables); Node — the container/process manager environment, not your terminal. A dev run can pass while the packaged build has no token.
7. **Cloudflare Workers / Vercel Edge (Vercel unverified):** follow the check in the Cloudflare warning (run the built worker, request a normal route and one that throws); a clean request uploads nothing.
8. **Short-lived Node/Bun scripts:** `await bugsee.flush()` before exit (per the docs quick start) or the report may not leave the process.
9. Pass `onError: (e) => console.error(e)` while integrating — SDK failures (invalid option values, storage errors, upload errors) are otherwise silent.

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Report titled **`Script error.`** with no stack/file | The browser hides errors from cross-origin scripts. [next beta] The SDK adds *non-authoritative* attribution to the description (on beta.9 the report is the bare opaque error): up to five cross-origin script hosts the page loaded (ranked first when `captureNetwork` saw a failed request to the same site just before the error) and a hedged hint when a script has a finish time but zero transfer/body size ("likely no CORS / Timing-Allow-Origin"; a failed no-cors load can look identical). **Fix (both sides):** add `crossorigin="anonymous"` to the `<script>` tag **and** make the host send `Access-Control-Allow-Origin`. `anonymous` omits cookies/credentials; if the script needs them (an authenticated script), use `crossorigin="use-credentials"` with `Access-Control-Allow-Origin` set to your **exact** origin (no `*`) and `Access-Control-Allow-Credentials: true`. Treat the host list as candidates, not proof. If you cannot fix a third-party script, drop it with `ignoreErrors: [/^Script error\.$/]` ([next beta]; not available on beta.9). |
| Failed dynamic `import()` / chunk load shows no stack | Browsers report these without frames (Safari: bare `Importing a module script failed.`). The SDK emits one synthetic frame naming the failed module (from the message, else inferred from Resource Timing — same-origin only, flagged as inferred, else `<unknown module>`), plus (uncaught failures) route, online state and recently loaded scripts. Typical real causes: a deploy replaced hashed chunks under a still-open tab, or a CDN/offline failure. Older SDK builds titled these "TypeError at Unknown location"; the fix for handled reports is [next beta] (an uncaught failed import already gets the frame on beta.9). |
| Frames minified / `missing_sym` | No map uploaded for this bundle's debug ID. Run `bugsee-sourcemaps-doctor` on the deployed output; check `inject` ran after the last build step, SRI, `.jsbundle`-style extension, and that the token used for the upload belongs to the same Bugsee app. |
| Version shows `0.0.0` / build `0` | No version found. Pass `appVersion`/`appBuild`, define `__BUGSEE_APP_VERSION__`/`__BUGSEE_APP_BUILD__` in the bundler (Angular esbuild: `define` in `angular.json`; Rollup: `@rollup/plugin-replace`), or use a Bugsee plugin. |
| Vue errors never arrive | `installBugseeErrorHandler(app)` missing — Vue swallows them. |
| Next.js build fails with `Can't resolve '@opentelemetry/sdk-trace…'` | Turbopack needs an OpenTelemetry package that `@bugsee/nextjs` declares only as an optional peer: see the Next.js recipe (install `@opentelemetry/sdk-trace-base` 2.9+, or build with webpack). |
| Next.js client render errors never arrive though others do | `error.tsx`/`global-error.tsx` (App Router) or `_error` (Pages Router) swallow them: report from the boundary after the client is ready, see the Next.js recipe. |
| Nothing at all arrives | Next.js server capture absent: `instrumentation.ts` at the project root in a `src/` project is silently ignored by webpack builds (check `.next/server/instrumentation.js`); Token undefined at build/runtime: look for the console warning "Bugsee: the app token is missing ..." (or your `onError`); client-side variables (`VITE_`/`NEXT_PUBLIC_`) are inlined at BUILD time, so an unset one at build time is `undefined` in the bundle (SvelteKit's static public env instead fails the build; a SvelteKit `PUBLIC_` variable read dynamically, SvelteKit's dynamic public env module, is read at RUNTIME and must be set where the server runs); in a packaged Electron app main needs a build-time token too; `launch` called after the failure; browser blocked the request. For Content-Security-Policy, `connect-src` must allow the API origin (Bugsee's hosted API origin by default, or your `endpoint`) and the signed upload URL the API returns; replay is a lazily loaded chunk (needs `script-src` to allow your own origin). Content/ad blockers that block the Bugsee API will also stop uploads. *These CSP/blocker notes are inferred from how the SDK works; the exact upload host was not verified in the sources read.* |
| Reports vanish on reload (browser) | `persist` is in-memory: Web Locks (`navigator.locks`) needs a secure `https://` context; Safari < 15.4 and some WebViews lack it. Pass `persist: true` to store anyway (best effort). |
| Cloudflare Worker fails to start or every route returns 500 | `nodejs_compat` compatibility flag missing, or a framework adapter (Nuxt, SvelteKit, Astro 7) launching the SDK at module scope ("Disallowed operation called within global scope"): see the Cloudflare warning. |
| Electron: no `displays` trace / sandboxed renderer fails | `screen` not passed (or passed before `app.ready`); preload not bundled into one CJS file. |
| Option change has no effect | Options are launch-time snapshots; `stop()` then `launch()` again, or restart. `setReportHandler({ ignore })` only works after `launch` resolved — use `ignoreErrors` for startup errors (both [next beta]). |
| Config from a framework adapter ignored | JSON-serialised options (Astro, Nuxt) cannot carry functions or RegExps; use the adapter's documented seam or, for `ignoreErrors` ([next beta]), `{ source, flags }`. |
| Local variables / source context missing | Opt-in (`captureLocalVariables`, `captureSourceContext`); not available on Bun (`captureLocalVariables`). |
| Backend rejects a mobile-browser or prerelease SDK version | Server-side SDK floor checks were tracked as beta-readiness work (`docs/design/backend-beta-readiness.md` in the SDK repo, status not re-verified). Escalate to Bugsee support rather than working around it in the app. |

---

## Triage a JavaScript issue with the Bugsee MCP

Follow [`bugsee-fix-issues`](../bugsee-fix-issues/SKILL.md) for the general flow. JavaScript specifics:

1. `list_applications` → the app has `type: "javascript"`. Then `list_issues` / `get_issue` (use `issue_id` when the key is empty, i.e. `missing_sym`).
2. `get_issue` first: summary, environment (`runtime.type` is `web`/`node`/`bun`…; Electron reports show `node`; `platform.type` is the host OS (`macos`/`windows`/`linux`/`ios`/`android`), except on Cloudflare/Vercel edge, where it carries the runtime tag (`workers`/`edge-light`); web and service workers report the OS there and `web-worker`/`service-worker` in `runtime.type`; [next beta] Chromium browser reports carry real OS/browser versions), exception, frames, description ([next beta] the `Script error.` attribution, and the failed-import frame for handled reports (an uncaught failed import already has the frame and the route/online/scripts details on beta.9), are written into the report description; `get_issue` documents `# Description` for bug reports only, so if it is absent for an error issue look in the dashboard), `include_logs` with `entries: "errors"`. If frames are minified, go to Source Maps above before reasoning about code.
3. Pull what you need with `get_issue_resource` and a `resource_type`:
   - `crash` — the structured crash document (exception and frames)
   - `network` — captured requests (check for failed/4xx/5xx right before the error; also how a "Script error." host is identified, [next beta])
   - `replay` — rrweb session replay (browser/Electron); text and inputs are masked by default, so absence of content is expected
   - `traces.system` / `events.system` — absent for web/service workers and edge reports; otherwise memory, event-loop lag, `url`, `route`, `view`, connectivity, power; system events such as `private_mode_detected` (browser) and `child_process_gone` (Electron main)
   - `viewtree` — DOM view hierarchy at report time
   - `breadcrumbs`, `input` (SDK-captured pointer/key stream), `log`, `profile` (Node CPU profile when `profiling` is on), `performance`
   - `events.user` / `traces.user` — **application-supplied only**; they are empty unless the app calls `client.event()` / `client.trace()`
4. Root-cause against the source using symbolicated frames; for third-party `Script error.` issues the fix is usually the `crossorigin`/CORS header or an `ignoreErrors` rule ([next beta]), not an app code change.
5. The MCP cannot resolve issues; tell the user to verify in a new build and close from the dashboard.

---

## Known issues (tracked in bugsee/bugsee-javascript)

The warnings above that describe SDK defects are filed upstream (all verified still present on SDK `main` by source reading, not re-run on a main build; re-check before relying on them once a newer beta ships):

| Warning in this skill | Issue |
|---|---|
| Nuxt / SvelteKit / Astro 7 crash on Cloudflare (module-scope launch) | [#249](https://github.com/bugsee/bugsee-javascript/issues/249) |
| Next.js Turbopack needs an OpenTelemetry package | [#250](https://github.com/bugsee/bugsee-javascript/issues/250) |
| Hono on Workers reports nothing without an `onError` rethrow | [#251](https://github.com/bugsee/bugsee-javascript/issues/251) |
| Remix classic compiler: the Vite env object breaks hydration (README) | [#252](https://github.com/bugsee/bugsee-javascript/issues/252) |
| First-tick errors lost; `instrumentReactRouter`/`instrumentVueRouter` placement; Nuxt first load | [#253](https://github.com/bugsee/bugsee-javascript/issues/253) |
| Next `error.tsx` / `global-error.tsx` / `_error` errors not reported | [#254](https://github.com/bugsee/bugsee-javascript/issues/254) |
| Preact fails to build (`Profiler`) | [#255](https://github.com/bugsee/bugsee-javascript/issues/255) |
| Electron native crashes not delivered (45) | [#256](https://github.com/bugsee/bugsee-javascript/issues/256) (see also #110) |
| SvelteKit 3 + adapter-cloudflare 9: no `waitUntil`, nothing uploads | [#257](https://github.com/bugsee/bugsee-javascript/issues/257) |
| Next 16 edge `middleware.ts` bundle upload (use `proxy.ts`) | [#258](https://github.com/bugsee/bugsee-javascript/issues/258) |
| Next 16 `cacheComponents` + OpenTelemetry log noise | [#259](https://github.com/bugsee/bugsee-javascript/issues/259) |
| Nuxt Nitro server maps partly stamped | [#260](https://github.com/bugsee/bugsee-javascript/issues/260) (see also #181) |
| Strict-TS casts (hapi, Elysia, SvelteKit `sequence`, Vue router, React root options, Cloudflare `env`) | [#261](https://github.com/bugsee/bugsee-javascript/issues/261) |
| Electron renderer `logException` before the handshake; unbundled preload | [#262](https://github.com/bugsee/bugsee-javascript/issues/262) (see also #110) |
| `skipLibCheck: false` collision (`@types/css-font-loading-module`) | [#263](https://github.com/bugsee/bugsee-javascript/issues/263) |
| Bun bundler debug-ID spelling | [#264](https://github.com/bugsee/bugsee-javascript/issues/264) |
| Web Worker uncaught error reported twice | [#265](https://github.com/bugsee/bugsee-javascript/issues/265) |
| Durable Object + `withBugsee` double launch / two issues | [#266](https://github.com/bugsee/bugsee-javascript/issues/266) |
| `ng add` placeholder token | [#267](https://github.com/bugsee/bugsee-javascript/issues/267) |
| SvelteKit 3 README env example | [#268](https://github.com/bugsee/bugsee-javascript/issues/268) |
| Solid 2 recipe | tracked in [#213](https://github.com/bugsee/bugsee-javascript/issues/213) |

## Documentation Links

- Official JavaScript SDK docs (Beta), on the Bugsee docs site under SDKs → JavaScript: overview · installation · quick start · configuration · report handler · source maps · packages · FAQ · release notes
- SDK repository (source of truth for [next beta] items): <https://github.com/bugsee/bugsee-javascript> — per-package READMEs under `packages/*/README.md`, source maps in `docs/source-maps-usage.md`
- npm: <https://www.npmjs.com/package/@bugsee/bugsee>
- Bugsee CLI · [`bugsee-cli` skill](../bugsee-cli/SKILL.md)
- Bugsee MCP

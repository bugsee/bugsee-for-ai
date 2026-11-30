---
name: bugsee-javascript-sdk
description: Full Bugsee SDK setup for JavaScript runtimes (public beta). Use when asked to add Bugsee to a web app, Node.js server, Bun, Electron, Next.js, React, Vue, Angular, Svelte, Express, Cloudflare Workers or Vercel Edge project, install @bugsee/bugsee, upload JavaScript source maps, or troubleshoot JavaScript error capture.
license: MIT
category: sdk-setup
parent: bugsee-sdk-setup
disable-model-invocation: true
allowed-tools: Read, Edit, Write, WebFetch, Glob, Grep
---

> [All Skills](../../SKILL_TREE.md) > [SDK Setup](../bugsee-sdk-setup/SKILL.md) > JavaScript SDK

# Bugsee JavaScript SDK

Opinionated wizard for the **Bugsee JavaScript SDK**: one SDK family for browsers, Node.js, Bun, Electron, web/service workers and Cloudflare/Vercel edge, with adapters for the common frontend, meta-framework and backend frameworks. It captures crashes, handled errors, console logs, network traffic, breadcrumbs, system traces/events and (in the browser) session replay, and uploads them as Bugsee reports.

## Status — read first

- **Public beta.** Packages are published to npm under the `@bugsee` scope as `0.1.0-beta.N` (re-verified 2026-11-30: `@bugsee/bugsee` dist-tags `latest` and `beta` both point to `0.1.0-beta.9`). APIs can change between betas; check `npm view @bugsee/bugsee dist-tags` and pin the exact version you install.
- This skill was written from the SDK monorepo (`github.com/bugsee/bugsee-javascript`, `main`): package READMEs, `docs/PROGRESS.md`, `docs/source-maps-usage.md`, the launch option definitions in `packages/browser/src/launch.ts` and `packages/node/src/launch.ts`, and the changesets. **No docs.bugsee.com page for the JavaScript SDK was verified** — do not cite or invent one. It was also checked against the platform spec `sdk/reporting/platforms/javascript.md` on `bugsee/specs` `main` (status "Proposed"; its browser environment-key section is marked pending and not verified as deployed server-side).
- Not verified here: that the production backend accepts every report kind from every runtime. Always finish with the Verification step and confirm a report really arrives.
- **Deno is not supported** (dropped). Do not set Deno projects up with this SDK.
- Do not mention or compare other monitoring vendors; do not offer migration aliases.

## Invoke This Skill When

- User asks to add Bugsee to a web app, Node/Bun server, Electron app, Next.js/Nuxt/Remix/SvelteKit/Astro app, or an Express/Fastify/NestJS/Hono/Koa/hapi/Elysia service
- User mentions `@bugsee/bugsee`, `@bugsee/react`, `@bugsee/nextjs`, etc., or `launch(appToken, options)` in JavaScript/TypeScript
- User wants JavaScript source maps uploaded, or a JavaScript report shows `Script error.`, minified frames, or no stack
- User asks how to drop noisy errors (`ignoreErrors`) or tune JavaScript privacy/capture options

> React Native and Cordova apps have their own skills ([`bugsee-react-native-sdk`](../bugsee-react-native-sdk/SKILL.md), [`bugsee-cordova-sdk`](../bugsee-cordova-sdk/SKILL.md)). A page running inside a native app's WebView is instrumented by the **native** Bugsee SDK, which injects `@bugsee/webview` for you — do not install that package yourself.

---

## Phase 1: Detect

```bash
cat package.json
ls bun.lock bun.lockb pnpm-lock.yaml yarn.lock package-lock.json 2>/dev/null
ls next.config.* nuxt.config.* astro.config.* svelte.config.* vite.config.* webpack.config.* angular.json wrangler.toml wrangler.jsonc 2>/dev/null
grep -i bugsee package.json
```

**Precedence.** An edge/Workers target wins over any server framework in the same project: if `wrangler.toml`/`wrangler.jsonc`, `@cloudflare/workers-types`, or a Vercel Edge runtime is present, use the **Edge** recipe (`@bugsee/cloudflare` / `@bugsee/vercel-edge`) even when `hono` (or another framework) is also a dependency — the Hono/Node adapters are for Node and Bun, and the `@bugsee/hono` README sends edge runtimes to the edge packages. Then pick the target from dependencies, most specific first:

| Found in the project | Package to install | Recipe |
|---|---|---|
| `electron` | `@bugsee/electron` | Electron |
| `next` | `@bugsee/nextjs` | Next.js |
| `nuxt` | `@bugsee/nuxt` | Nuxt |
| `@remix-run/*` / `react-router` framework mode | `@bugsee/remix` | Remix |
| `@sveltejs/kit` | `@bugsee/sveltekit` | SvelteKit (edge deployments: see its recipe) |
| `astro` | `@bugsee/astro` | Astro |
| `@angular/core` | `@bugsee/angular` | Angular |
| `react` / `preact` | `@bugsee/react` | React |
| `vue` | `@bugsee/vue` | Vue |
| `svelte` | `@bugsee/svelte` | Svelte |
| `solid-js` | `@bugsee/solid` | Solid |
| `express` | `@bugsee/express` | Node server / Bun |
| `fastify` | `@bugsee/fastify` | Node server / Bun |
| `@nestjs/core` | `@bugsee/nestjs` (not `@bugsee/nest`, not `@bugsee/core`) | Node server / Bun |
| `hono` (Node/Bun only) | `@bugsee/hono` | Node server / Bun |
| `koa` | `@bugsee/koa` | Node server / Bun |
| `@hapi/hapi` | `@bugsee/hapi` | Node server / Bun |
| `elysia` | `@bugsee/elysia` | Node server / Bun |
| `wrangler.toml` / `@cloudflare/workers-types` (even with `hono`) | `@bugsee/cloudflare` | Edge |
| Vercel Edge function (non-Next) | `@bugsee/vercel-edge` | Edge |
| Web Worker / Service Worker script | `@bugsee/webworker` | called from inside the worker |
| Plain browser bundle (Vite/webpack/esbuild) | `@bugsee/bugsee` | Browser |
| Plain Node.js or Bun script/server | `@bugsee/bugsee` (Bun: or `@bugsee/bun`) | Node server / Bun |

Rules that apply to every row:

- A framework adapter **depends on and re-exports `@bugsee/bugsee`** (Electron has its own packages and does not need it). Install the adapter alone and import `launch` from it; do not add `@bugsee/bugsee` as well (exception: on Bun with a backend adapter, see Bun).
- `@bugsee/browser`, `@bugsee/node`, `@bugsee/webview`, `@bugsee/replay` and `@bugsee/performance` are internal building blocks; do not install them directly.
- **App token — one token, one naming convention.** Each Bugsee application has one token (dashboard → app settings; register the app as type `javascript`; use a separate application/token per environment if you have staging and production). It is the same value for the runtime SDK, the source-map upload and `bugsee-cli`; it is not a server secret (browser bundles ship it), but never hard-code it. Use these names everywhere in this skill:
  - **`BUGSEE_APP_TOKEN`** — the canonical variable for server runtimes, build/CI steps (Vite/webpack plugins, `withBugsee`, `bugsee-cli`; all of them read exactly this name) and the Cloudflare Worker secret/binding.
  - **A browser-exposed copy with the same value**, because bundlers only expose prefixed variables to client code: `VITE_BUGSEE_APP_TOKEN` (Vite, `import.meta.env`), `NEXT_PUBLIC_BUGSEE_APP_TOKEN` (Next.js), `PUBLIC_BUGSEE_APP_TOKEN` (SvelteKit, `$env/static/public`). Set both names from the same CI/dashboard value. Code running in a browser, an Electron renderer or a worker has no `process.env`; the token must be injected at build time.
  - **No silent skips — one policy.** Never wrap `launch` in `if (token)`. Pass the token straight through (`?? ''` only to satisfy TypeScript): a missing, empty or non-string token makes `launch` (and `launchMain`/`launchRenderer`/`registerClient`/`withBugsee`-callback paths) report one clear error through your `onError`, or `console.warn` when you gave none ("Bugsee: the app token is missing ... the SDK is disabled"), and return a disabled client that is safe to use. A guard that skips the call would hide exactly that diagnostic. Verified in `packages/core/src/app-token.ts`.
  - **Build-time check:** an empty `BUGSEE_APP_TOKEN` makes the source-map plugins silently do nothing, even with `failOnError: true`. Release jobs must assert it is set (see Source Maps and Verification).
- Server code needs **Node.js 18+**. Bun: tested on 1.3.
- `launch()` as early as possible, at the top of the entry module. It returns a **Promise** of the client in the browser and the client **directly** on server runtimes (Node, Bun, edge, workers). A missing/empty token does not crash the app: it reports one error through `onError` (or `console.warn`) and returns a disabled client.

Confirm the detected target with the user before editing files.

---

## Phase 2: Install and Initialize

Use the project's package manager. Examples use npm; pnpm/yarn/bun equivalents are the same package names.

### Browser (plain page / any bundler)

```bash
npm install @bugsee/bugsee@0.1.0-beta.9
```

```ts
// entry module, before anything else runs (Vite shown: import.meta.env; other bundlers: inject the token with `define`/DefinePlugin)
import { launch } from '@bugsee/bugsee';

const bugseePromise = launch(import.meta.env.VITE_BUGSEE_APP_TOKEN, {
  appVersion: '2.4.1',
  appBuild: '381',
});
```

`launch()` returns a Promise of the client in the browser; do not use top-level `await` (it fails on older bundler targets). If you need the client, use `const bugsee = await bugseePromise;` inside an async function. A bare `launch(...)` call without keeping the promise is fine. Replay (DOM recording) and performance monitoring (web vitals, navigation transactions) are **on by default** with the umbrella; see Configuration to turn them off.

### React

```bash
npm install @bugsee/react@0.1.0-beta.9      # peer: react >= 18
```

```tsx
// main.tsx
import { createRoot } from 'react-dom/client';
import { launch, BugseeErrorBoundary } from '@bugsee/react';
import App from './App';

launch(import.meta.env.VITE_BUGSEE_APP_TOKEN);

createRoot(document.getElementById('root')!).render(
  <BugseeErrorBoundary fallback={<p>Something went wrong.</p>}>
    <App />
  </BugseeErrorBoundary>,
);
```

Optional: `createBugseeErrorHandlers()` as the second argument of React 19 `createRoot`/`hydrateRoot`; `instrumentReactRouter(router)` for route-pattern naming; `@bugsee/babel-plugin-component-annotate` (dev dependency) so clicks/errors are attributed to component names after minification. Preact works through `preact/compat` aliases and reports no React component stack.

### Vue / Svelte / Solid / Angular

Same install shape (`@bugsee/vue`, `@bugsee/svelte`, `@bugsee/solid`, `@bugsee/angular`), `launch` from the adapter, plus the framework error hook:

- **Vue:** `installBugseeErrorHandler(app)` — **required**; Vue swallows component/hook/watcher errors, so without it Bugsee sees nothing from them. Optional `instrumentVueRouter(router)`.
- **Svelte/SvelteKit client:** `export const handleError = handleErrorWithBugsee();` in `hooks.client.ts`.
- **Solid:** pass `solidErrorHandler()` to `ErrorBoundary`/`catchError`.
- **Angular:** `ng add @bugsee/angular` (asks for the token; enables hidden script source maps in the production configuration, launches in `main.ts`, registers `BugseeErrorHandler`, adds a `build:bugsee` script). Release with `npm run build:bugsee` so maps are uploaded.

### Next.js

```bash
npm install @bugsee/nextjs@0.1.0-beta.9
```

```ts
// instrumentation.ts  (server: Node.js and Edge runtimes)
import { register as bugsee } from '@bugsee/nextjs';
export function register() {
  const token = process.env.BUGSEE_APP_TOKEN;
  return bugsee(token ?? '');
}
export { onRequestError } from '@bugsee/nextjs';
```

```ts
// instrumentation-client.ts  (Next.js 15.3+)
import { registerClient } from '@bugsee/nextjs/client';
const token = process.env.NEXT_PUBLIC_BUGSEE_APP_TOKEN;   // inlined by Next at build time
registerClient(token ?? '');            // an unset variable is reported by the SDK, not skipped
export { onRouterTransitionStart } from '@bugsee/nextjs/client';
```

Optional: wrap middleware with `withBugseeMiddleware` from `@bugsee/nextjs/middleware` (errors thrown in middleware do not reach `onRequestError`). Source maps: wrap `next.config` with `withBugsee` (see Source Maps). `@bugsee/nextjs/config` is build-time only — never import it from app code.

### Nuxt / Remix / SvelteKit / Astro

- **Token for these adapters** comes from the build/server environment (`BUGSEE_APP_TOKEN`; client side via the framework's public exposure). An unset value is passed on to the SDK, which reports it; confirm this on first run (the adapter-level behaviour was inferred from the code path, not exercised).
- **Nuxt:** `modules: ['@bugsee/nuxt']` and `bugsee: { appToken: process.env.BUGSEE_APP_TOKEN }` in `nuxt.config.ts` (the token goes to public runtime config).
- **Astro:** `integrations: [bugsee({ appToken: process.env.BUGSEE_APP_TOKEN, runtime: 'node' })]` (`'edge'` for Vercel/Cloudflare).
- **Remix / React Router 7:** `registerServer(token)` from `@bugsee/remix/server` (`token` from `process.env.BUGSEE_APP_TOKEN`) + `export { handleError } from '@bugsee/remix'` in `entry.server.tsx`; `registerClient(token)` (`token` from `import.meta.env.VITE_BUGSEE_APP_TOKEN`) + `<HydratedRouter onError={bugseeOnError} />` from `@bugsee/remix/client`. Remix v2: call `captureRemixErrorBoundaryError(useRouteError())` in the root `ErrorBoundary`.
- **SvelteKit:** `registerServer(process.env.BUGSEE_APP_TOKEN)` from `@bugsee/sveltekit/server` plus `handle`/`handleErrorWithBugsee` in `hooks.server.ts`; `registerClient(PUBLIC_BUGSEE_APP_TOKEN)` (imported from `$env/static/public`) and `handleErrorWithBugsee` from `@bugsee/sveltekit/client` in `hooks.client.ts`. **Edge deployments** (Cloudflare/Vercel adapters): use `registerServerEdge` and `createEdgeHandle` from `@bugsee/sveltekit/edge` in place of `registerServer` and `handle`.

### Node.js server (including Express)

```bash
npm install @bugsee/express@0.1.0-beta.9     # or @bugsee/bugsee for a plain Node app
```

```ts
// server.ts — launch first, before other imports run application code
import { launch, setupExpress } from '@bugsee/express';
import express from 'express';

const token = process.env.BUGSEE_APP_TOKEN;
launch(token ?? '');                     // returns the client synchronously; a missing token is reported and the SDK stays disabled

const app = express();
setupExpress(app);                       // request context + http.server transaction + error handler (appended on first request)
// ... routes ...
app.listen(3000);
```

`setupExpress` is a transparent no-op when the SDK is disabled or not launched, and the missing-token warning comes from `launch`. Other backends follow the same shape with `setupFastify(app)`, `setupNest(app)` (after `NestFactory.create`), `setupHono(app)`, `setupKoa(app)` (register first), `setupHapi(server)` (before `server.start()`), `setupElysia(app)`. Adapter options: `user: (req) => string | undefined` (end-user identity, off by default), `shouldReport(err)` (default: no status or 5xx reported, 4xx skipped), `autoErrorHandler: false` (Express: then call `setupExpressErrorHandler(app)` before your own error middleware).

Incoming HTTP requests are auto-instrumented on Node (`node:http` server patch) and `Bun.serve` by default (`instrumentIncomingRequests: true`); adapters add route-pattern naming and error capture. A plain Node app without an adapter still gets crash capture (uncaught exceptions, unhandled rejections), console and `node:http` capture. Reports are buffered on disk (`dataDir`, default `<os tmpdir>/bugsee`) so a crash can be recovered on the next start; set `dataDir` to a writable, persistent path in containers.

### Bun

```bash
bun add @bugsee/bun@0.1.0-beta.9
```

```ts
import { launch } from '@bugsee/bun';
const token = process.env.BUGSEE_APP_TOKEN;
const bugsee = launch(token ?? '', { appVersion: '1.0.0' });
```

Same options as Node. `captureLocalVariables` is always off on Bun. With a backend adapter on Bun, install `@bugsee/bugsee` too and import `launch` from `@bugsee/bugsee/bun`, while `setupExpress`/`setupHono`/… still come from the adapter package.

### Electron

```bash
npm install @bugsee/electron@0.1.0-beta.9    # no @bugsee/bugsee needed; no dependency on `electron` itself
```

```ts
// main.ts
import { launchMain } from '@bugsee/electron/main';
import { app, crashReporter, ipcMain } from 'electron';
// A packaged app has no developer shell: inject the token into the MAIN bundle at build time with your bundler's
// `define` (a pattern, not an SDK feature: `__BUGSEE_APP_TOKEN__` -> JSON.stringify(process.env.BUGSEE_APP_TOKEN)),
// falling back to process.env for dev runs. The Electron package README does not document a token mechanism.
declare const __BUGSEE_APP_TOKEN__: string | undefined;
const token =
  typeof __BUGSEE_APP_TOKEN__ === 'string' ? __BUGSEE_APP_TOKEN__ : (process.env.BUGSEE_APP_TOKEN ?? '');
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
// never joins the session). The renderer has no process.env under contextIsolation/sandbox, so inject it at
// build time (Vite shown; other bundlers: `define`)
import { launchRenderer } from '@bugsee/electron/renderer';

const token = import.meta.env.VITE_BUGSEE_APP_TOKEN;
launchRenderer(token ?? '', {           // returns a Promise of the client
  onSessionId: (id) => console.debug('Bugsee session joined', id),   // proves the handshake with main
});
```

The main process owns the session and uploads (a packaged app has no developer shell, so main's token must be baked in at build time as shown; if main never joins, renderers stay without a session and nothing is reported); renderers stream capture to it over IPC, and native crashes arrive via Electron's `crashReporter`. Pass `screen` only after `app.whenReady()` (Electron's real `screen` throws before ready; without it there is no `displays` trace). Sandboxed renderers need `@bugsee/electron/preload` bundled into a single CommonJS preload file. Pixel video is opt-in (`video: { source }`); DOM replay is the default.

### Cloudflare Workers / Vercel Edge

```bash
npm install @bugsee/cloudflare@0.1.0-beta.9
```

```toml
# wrangler.toml — REQUIRED: the SDK uses node:async_hooks for per-request context
compatibility_flags = ["nodejs_compat"]
```

```ts
import { withBugsee } from '@bugsee/cloudflare';
export default withBugsee((env) => env.BUGSEE_APP_TOKEN, {
  fetch: async (request, env, ctx) => new Response('ok'),
  // scheduled / queue / email / tail handlers are wrapped the same way
});
```

Durable Objects: `instrumentDurableObject((env) => env.BUGSEE_APP_TOKEN, ClassBase)`. `env.BUGSEE_APP_TOKEN` is a Worker secret/binding of that name (`wrangler secret put BUGSEE_APP_TOKEN`); an unset secret reaches `launch`, which reports it instead of throwing. Edge capture is **incident-driven**: data is buffered in memory and uploaded only on an incident (handled `logException`, thrown handler error, unhandled rejection); a clean request uploads nothing. In Next.js, `@bugsee/nextjs` already dispatches to the edge build.

Vercel Edge (non-Next): `npm install @bugsee/vercel-edge@0.1.0-beta.9`, then:

```ts
// api/edge.ts
import { launch, withBugseeFetch } from '@bugsee/vercel-edge';

const bugsee = launch(process.env.BUGSEE_APP_TOKEN ?? '');   // returns the client directly; an empty token yields a disabled client

export default {
  fetch: withBugseeFetch(bugsee, async (request: Request) => new Response('ok')),
};
```

### Web Workers / Service Workers

`npm install @bugsee/webworker@0.1.0-beta.9`, call `launch` inside the worker script, with the token injected at build time (a worker has no `process.env`; it is a separate JS context, the page keeps using `@bugsee/bugsee`). It returns the client directly:

```ts
// worker.ts
import { launch } from '@bugsee/webworker';
const bugsee = launch(import.meta.env.VITE_BUGSEE_APP_TOKEN);
```

 For a Service Worker pass `{ platformType: 'service-worker' }` and wrap handlers with `withBugseeEvent(bugsee, handler)` so uploads ride `event.waitUntil`. No clicks, navigation, view hierarchy or replay in workers.

---

## Phase 3: Configure

Pass options as the second argument of `launch(appToken, options)`. Defaults below are from `packages/browser/src/launch.ts` and `packages/node/src/launch.ts` (beta.9 era). **Options are read once at launch** — changing them later requires `stop()` and a new `launch()`; `capturePermissions` in particular is a launch-time snapshot.

### Identity

| Option | Default | Notes |
|---|---|---|
| `appVersion`, `appBuild`, `appId` | auto-detected | Order: launch option, build-time `__BUGSEE_APP_VERSION__`/`__BUGSEE_APP_BUILD__`, (browser) `<meta name="bugsee:app-version">`, (Node) `BUGSEE_APP_VERSION`/`BUGSEE_APP_BUILD` env, nearest `package.json` version, CI commit variables. Not found: reported as `0.0.0` / `0` with one console warning. The Vite/webpack plugins and `withBugsee` bake the constants in. |
| `endpoint` | `https://api.bugsee.com` | API origin |

### Capture streams

| Option | Default | Notes |
|---|---|---|
| `captureLogs`, `captureLogsLevel` | `true`, `verbose` | console → logs |
| `captureNetwork`, `captureNetworkBodies` | `true`, `true` | fetch/xhr/ws/sse (+ `node:http` on servers); `maxNetworkBodySize` default 20480 bytes |
| `captureNetworkDefaultSanitizer` | `true` | built-in PII sanitizer for URLs/headers/bodies. A `setNetworkEventFilter` **replaces** it; compose with `getDefaultNetworkSanitizer()` |
| `captureBreadcrumbs` | `true` | UI interaction breadcrumbs included in the browser |
| `captureSystemTraces`, `captureSystemEvents` | `true` | not produced at all on web/service workers and Cloudflare/Vercel edge (no `traces.system`/`events.system` files there, per the spec) |
| `captureInteractions`, `captureViewHierarchy` (browser) | `true` | interactions go to the `input` stream, never `events.user` |
| `detectCrashes` | `true` | window errors + unhandled rejections |
| `detectHttpErrors` | `false` | report HTTP 5xx once per session per (method, templated URL, status) |
| `captureAsyncOrigins` (browser) | `true` | call site for stackless platform rejections (`video.play()`, …) |
| `maxRecordingTime` | `60` s | rolling window |
| `maxDataSize` | 20 MB (30 with IndexedDB store) | browser; edge/workers: in-memory buffer size |
| `persist` (browser) | on when IndexedDB **and** Web Locks exist | `false` keeps everything in memory (nothing survives a reload) |
| `replay` (browser) | `true` | `false` disables; object customises (see Privacy) |
| `performanceMonitoring` | `true` (umbrella/adapters) | web vitals + transactions; `performanceSampleRate` default `1`; `propagateTrace` (W3C `traceparent` to your own backends, with `tracePropagationTargets`) is off by default |
| Node: `detectHangs` | `true` | event-loop hang/ANR → `AppHang` report |
| Node: `profiling` | `false` | rolling CPU profile attached to reports |
| Node: `dataDir` | `<os tmpdir>/bugsee` | on-disk capture buffer and crash recovery |

### Privacy and redaction defaults

- Replay masking is **fail-closed**: `maskAllText`, `maskAllInputs`, `blockAllMedia` all default `true` (iframes become empty placeholders). Relax per element/selector (`maskTextSelector`, `blockSelector`, `ignoreSelector`, `.bugsee-show`), not globally. Canvas replay is a separate opt-in add-on (`replay: { canvas: true }`, `@bugsee/replay-canvas`).
- `captureLocalVariables` and `captureSourceContext` (Node) are **off** by default on purpose; only `true`/an options object enables them.
- Opt-in, default **off**, only boolean `true` enables: `capturePermissions` (`app.permissions` — read-only Permissions API snapshot taken once at idle, never prompts), `captureGpu` (`hardware.gpu` from WebGPU; requesting an adapter can start the browser GPU process), `captureUserIdle` (`user_idle_state`: Chromium only, secure context, and only if the page already holds the `idle-detection` permission), `captureDiskSpace`, `persistUserIdentifier`.
- On by default: `captureEnvironmentHints` (gates only `private_mode_detected`, a private-browsing *heuristic*, never certain; `language_changed`/`timezone_changed` are always observed; never emitted in a WebView) and `captureUrl` (sanitized page address as the `url` trace; add `urlSanitizer` if paths carry secrets — the default does not redact ids/emails in path segments).
- Invalid values for privacy-relevant options fail safe: default-on capture switches treat an invalid value as OFF and report it through `onError`; `startInBlackout` treats it as ON.
- Blackout: `startBlackout()`/`endBlackout()` (or `startInBlackout: true`) suppress replay/input/UI breadcrumbs/view hierarchy; logs, network, traces and events continue.
- Filters on the client: `setNetworkEventFilter`, `setLogEventFilter`, `setBreadcrumbFilter`, `setSpanFilter` (the last scrubs/drops performance spans, e.g. an OpenTelemetry `db.statement`), `setReportHandler`. A filter that throws **drops** the item (fail-closed).
- **`*.user` streams belong to the application.** `events.user`/`traces.user` carry only what your code sends through `client.event()` / `client.trace()`. The SDK never writes into them; do not suggest otherwise.

### Environment details (browser)

The environment carries the real OS/browser version from User-Agent Client Hints on Chromium (awaited at launch for at most 500 ms; Firefox and Safari fall back to parsing the user-agent string, so the precise keys are mostly absent there; the UA string itself is frozen), architecture, Android model/form factors, `navigator.languages`, `hardware.screen`, `browser.user_agent`, `automated`, `secure_context`, and so on. GPU and permission data appear **only** if you enabled `captureGpu` (WebGPU adapter info only, no WebGL fallback) / `capturePermissions` (fixed list: geolocation, notifications, camera, microphone, clipboard-read/write, persistent-storage, midi, push, screen-wake-lock; collected once at idle and merged only into reports built after it resolves). A newer environment shape needs the matching backend schema to be deployed — if new keys are missing in reports, that is a server-side gap, not an SDK bug (per the changeset; not re-verified against production).

### Dropping reports you do not want

Two mechanisms, both for crash and handled-error reports only (a user-initiated bug report is never dropped), both run before anything is persisted or uploaded:

```ts
const client = await launch(import.meta.env.VITE_BUGSEE_APP_TOKEN, {   // browser; servers: launch() returns the client directly
  // string = substring match; RegExp = search (anchor for exact match)
  ignoreErrors: ['ResizeObserver loop', /^Script error\.$/],
});

// Programmatic, once launch has resolved. Runs before `before`.
client.setReportHandler({
  ignore: (request) => request.report.summary?.includes('chat-widget') === true,
});
```

- Rules match the report summary, the exception reason and `Name: reason`. The report is built first, so the opaque `Script error.` is visible to the filter.
- **Fail-open:** an invalid `ignoreErrors` value ignores nothing, a throwing `ignore` **sends** the report; both go to `onError`. A RegExp is never run on a message over 1000 characters (that report is sent), and catastrophic-backtracking patterns are your responsibility.
- **`ReportHandler.before` is the scrubber and stays fail-closed**: a throwing `before` drops the report (it may be half-redacted); returning `null` vetoes.
- Framework adapters that serialise options to JSON (Astro, Nuxt runtime config) turn a RegExp into `{}`; pass `{ source: '^Script error\\.$', flags: '' }` there.

### Handy client API

`addBreadcrumb({ message })`, `log(message, level)`, `event(name, params)`, `trace(name, value)`, `logException(error)`, `setUserIdentifier(id)` / `clearUserIdentifier()` (the identifier is stored in memory only unless `persistUserIdentifier: true`; call `clearUserIdentifier()` on logout), `setAttribute(key, value)`, `setRoute(pattern)` / `setView(name)` (pass the router **pattern**, not the concrete URL), `flush()`, `stop()`. Browser only: `showReportDialog()`.

---

## Source Maps (readable production stack traces)

Bugsee matches each frame to its map by a **debug ID** stamped into the bundle and the map, and reported by the SDK with each crash. Matching is by debug ID, not file name; `appVersion`/`appBuild` are recorded as fallback join keys. Without uploaded maps, minified frames stay minified (`symbolication_status: missing_sym` in the MCP).

| Build | Do this |
|---|---|
| **Vite** | `npm i -D @bugsee/vite-plugin`; `build: { sourcemap: true }`, `plugins: [bugseeVitePlugin({ appToken: process.env.BUGSEE_APP_TOKEN, failOnError: true })]` |
| **webpack** | `npm i -D @bugsee/webpack-plugin`; `devtool: 'source-map'`, `plugins: [bugseeWebpackPlugin({ appToken: process.env.BUGSEE_APP_TOKEN, failOnError: true })]` |
| **Rollup / esbuild / Rspack** | `bugseeRollupPlugin` / `bugseeEsbuildPlugin` / `bugseeRspackPlugin` exported from `@bugsee/bundler-plugin-core` (less exercised than the Vite/webpack plugins; Rspack needs `devtool: 'source-map'`) |
| **Next.js** | `withBugsee(nextConfig, { appToken: process.env.BUGSEE_APP_TOKEN, failOnError: true })` from `@bugsee/nextjs/config` in `next.config.mjs` — covers webpack and Turbopack (Turbopack: Next 15.4.0+; not with `experimental.sri`); uploads client, server and edge maps and deletes browser maps after a confirmed upload |
| **Angular** | `ng add @bugsee/angular`, then `npm run build:bugsee` (`bugsee-angular-upload`) |
| **Nuxt / SvelteKit / Astro / Remix** | The adapter READMEs document no source-map step. Where the framework builds with Vite, `@bugsee/vite-plugin` is the likely route (**unverified** for these frameworks; Next.js has its own `withBugsee`). Otherwise use the CLI step and check with the doctor. |
| **Bun bundler, tsup, tsc/swc, anything else** | CLI after the build (below) |

Plugin behaviour: **without a token the plugin does nothing** (local builds unaffected; the token must be in `BUGSEE_APP_TOKEN` in the build environment — the `VITE_`/`NEXT_PUBLIC_`/`PUBLIC_` copies are not read); it stamps debug IDs, uploads via the bundled `bugsee-cli`, and deletes the `.map` files from the output after a confirmed upload (`deleteMaps: true`). `failOnError` (exists on the plugins and `withBugsee`; default `false`) controls a failed upload: by default it only warns and the build succeeds, so the `.map` files stay in the output (they embed your source unless `stripSourcesContent`) and a deploy of that directory would serve them. **Set `failOnError: true` for release builds** so a failed upload stops the build before deploy. It does not cover a missing token: with no token the plugin does nothing at all, so make the release job fail early when `BUGSEE_APP_TOKEN` is empty (e.g. `test -n "$BUGSEE_APP_TOKEN"`). Other options: `appVersion`, `appBuild`, `stripSourcesContent` (keep original source off Bugsee's servers; frames still resolve to file/line/column), `dryRun`, `disabled`. Settings are read from the plugin option, then the environment, then the nearest `.env.bugsee-build-plugin` (only `BUGSEE_APP_TOKEN`/`BUGSEE_APP_VERSION`/`BUGSEE_APP_BUILD`).

CLI recipe (see [`bugsee-cli`](../bugsee-cli/SKILL.md); pin the version, `@bugsee/cli` 0.9.0 is current as of 2026-11-30):

```bash
# CI: export BUGSEE_APP_TOKEN, APP_VERSION and APP_BUILD first; fail early if the token is empty
test -n "$BUGSEE_APP_TOKEN" || { echo 'BUGSEE_APP_TOKEN is not set' >&2; exit 1; }
npm i -D @bugsee/cli@0.9.0
bun build ./src/index.ts --outdir dist --sourcemap=external      # any build with EXTERNAL maps
npx bugsee-cli sourcemaps inject ./dist                           # BEFORE deploy; stamps bundle + map
npx bugsee-cli debug-files upload ./dist --type sourcemaps \
    --version "$APP_VERSION" --build "$APP_BUILD" \
  && find ./dist -name '*.map' -delete                              # only after a successful upload
```

`bugsee-cli` has no delete-after-upload flag; the plugins do that step themselves, so with the CLI you must remove the maps from the deploy output yourself (chain with `&&` so a failed upload leaves them and fails the job). The shipped bundles keep their `//# sourceMappingURL` comment pointing at a file that is no longer there, which is harmless.

Gotchas:

- `inject` rewrites only `.js`, `.cjs`, `.mjs`; other extensions are skipped silently (`js_injected=0`, exit 0) and the upload then fails for want of a debug ID.
- **Subresource Integrity:** stamping after the SRI hashes are computed makes browsers refuse the script. The plugins stamp inside the build (list the Bugsee plugin before SRI plugins), **and the SRI hashes must be computed over the final bundle bytes**: in a lazy-loading Vite app Vite can rewrite a chunk after a `transformIndexHtml` SRI step has hashed it, so hash in `generateBundle` with `order: 'post'` instead (otherwise the browser rejects the chunk); the CLI refuses (exit 20) an SRI build unless `--allow-sri`; Turbopack `experimental.sri` is left unuploaded.
- Make sure the shipped bundle is the one that was stamped: no minifier/post-processing step after `inject`, and maps must be the final composed maps.
- tsup always runs esbuild with `write: false`, so the esbuild plugin uploads nothing there — use the CLI step.
- **Diagnose offline:** `npx --package=@bugsee/bundler-plugin-core bugsee-sourcemaps-doctor dist` (add `--json`, `--strict`, `--deployed`, `--exclude <glob>`). Always name the package; a bare `npx bugsee-sourcemaps-doctor` resolves an unrelated registry name.
- Existing issues keep the data they were created with; confirm a fix against a **new** crash from the new build.

Full workflow and other symbol types: [`bugsee-upload-symbols`](../bugsee-upload-symbols/SKILL.md).

---

## Verification

1. **Build-time token (release builds):** confirm `BUGSEE_APP_TOKEN` is non-empty in the build/CI environment (`test -n "$BUGSEE_APP_TOKEN"`) and that the plugin/CLI log shows an upload, not a silent no-op. `bugsee-sourcemaps-doctor` reports where the token came from (`env.token-source`) without printing it.
2. Run the app with a real token and trigger a test error:
   ```ts
   // `launch` is imported from the package you installed (e.g. '@bugsee/bugsee')
   // browser: launch() returns a Promise
   launch(import.meta.env.VITE_BUGSEE_APP_TOKEN).then((bugsee) =>
     bugsee.logException(new Error('Bugsee test error')),   // returns a Promise of the upload result
   );
   // servers/workers/edge: launch() returns the client directly
   // launch(process.env.BUGSEE_APP_TOKEN ?? '').logException(new Error('Bugsee test error'));
   ```
   In a browser you can also `await bugsee.showReportDialog()` on the resolved client.
3. Check the Bugsee dashboard for a new issue of the `javascript` app (or use the MCP: `list_issues` for the app).
4. **Production build:** throw from minified code, then confirm via the MCP that the new issue has `symbolication_status: ready` and its frames show your source files. A green build and an arriving report do not prove maps were uploaded.
5. **Run the artifact you ship, not just dev:** Electron — a packaged installer/app (no developer shell env) with the `onSessionId` log appearing in the renderer; web — the production build served from its real URL (build-time inlined variables); Node — the container/process manager environment, not your terminal. A dev run can pass while the packaged build has no token.
6. Edge/Workers: a clean request uploads nothing; trigger an error path.
7. Pass `onError: (e) => console.error(e)` while integrating — SDK failures (invalid option values, storage errors, upload errors) are otherwise silent.

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Report titled **`Script error.`** with no stack/file | The browser hides errors from cross-origin scripts. The SDK adds *non-authoritative* attribution to the description: up to five cross-origin script hosts the page loaded (ranked first when `captureNetwork` saw a failed request to the same site just before the error) and a hedged hint when a script has a finish time but zero transfer/body size ("likely no CORS / Timing-Allow-Origin"; a failed no-cors load can look identical). **Fix:** add `crossorigin="anonymous"` to the `<script>` tag **and** make the host send `Access-Control-Allow-Origin`. Treat the host list as candidates, not proof. If you cannot fix a third-party script, drop it with `ignoreErrors: [/^Script error\.$/]`. |
| Failed dynamic `import()` / chunk load shows no stack | Browsers report these without frames (Safari: bare `Importing a module script failed.`). The SDK emits one synthetic frame naming the failed module (from the message, else inferred from Resource Timing — same-origin only, flagged as inferred, else `<unknown module>`), plus route, online state and recently loaded scripts. Typical real causes: a deploy replaced hashed chunks under a still-open tab, or a CDN/offline failure. Older SDK builds titled these "TypeError at Unknown location" — upgrade. |
| Frames minified / `missing_sym` | No map uploaded for this bundle's debug ID. Run `bugsee-sourcemaps-doctor` on the deployed output; check `inject` ran after the last build step, SRI, `.jsbundle`-style extension, and that the token used for the upload belongs to the same Bugsee app. |
| Version shows `0.0.0` / build `0` | No version found. Pass `appVersion`/`appBuild`, define `__BUGSEE_APP_VERSION__`/`__BUGSEE_APP_BUILD__` in the bundler (Angular esbuild: `define` in `angular.json`; Rollup: `@rollup/plugin-replace`), or use a Bugsee plugin. |
| Vue errors never arrive | `installBugseeErrorHandler(app)` missing — Vue swallows them. |
| Nothing at all arrives | Token undefined at build/runtime: look for the console warning "Bugsee: the app token is missing ..." (or your `onError`); client-side variables (`VITE_`/`NEXT_PUBLIC_`/`PUBLIC_`) are inlined at BUILD time, so an unset one at build time is `undefined` in the bundle; in a packaged Electron app main needs a build-time token too; `launch` called after the failure; browser blocked the request. For Content-Security-Policy, `connect-src` must allow the API origin (`https://api.bugsee.com` by default, or your `endpoint`) and the signed upload URL the API returns; replay is a lazily loaded chunk (needs `script-src` to allow your own origin). Content/ad blockers that block the Bugsee API will also stop uploads. *These CSP/blocker notes are inferred from how the SDK works; the exact upload host was not verified in the sources read.* |
| Reports vanish on reload (browser) | `persist` is in-memory: Web Locks (`navigator.locks`) needs a secure `https://` context; Safari < 15.4 and some WebViews lack it. Pass `persist: true` to store anyway (best effort). |
| Cloudflare Worker fails to start | `nodejs_compat` compatibility flag missing. |
| Electron: no `displays` trace / sandboxed renderer fails | `screen` not passed (or passed before `app.ready`); preload not bundled into one CJS file. |
| Option change has no effect | Options are launch-time snapshots; `stop()` then `launch()` again, or restart. `setReportHandler({ ignore })` only works after `launch` resolved — use `ignoreErrors` for startup errors. |
| Config from a framework adapter ignored | JSON-serialised options (Astro, Nuxt) cannot carry functions or RegExps; use the adapter's documented seam or `{ source, flags }`. |
| Local variables / source context missing | Opt-in (`captureLocalVariables`, `captureSourceContext`); not available on Bun (`captureLocalVariables`). |
| Backend rejects a mobile-browser or prerelease SDK version | Server-side SDK floor checks were tracked as beta-readiness work (`docs/design/backend-beta-readiness.md` in the SDK repo, status not re-verified). Escalate to Bugsee support rather than working around it in the app. |

---

## Triage a JavaScript issue with the Bugsee MCP

Follow [`bugsee-fix-issues`](../bugsee-fix-issues/SKILL.md) for the general flow. JavaScript specifics:

1. `list_applications` → the app has `type: "javascript"`. Then `list_issues` / `get_issue` (use `issue_id` when the key is empty, i.e. `missing_sym`).
2. `get_issue` first: summary, environment (`platform.type` is `web`/`node`/`electron-main`…; Chromium browser reports carry real OS/browser versions), exception, frames, description (the `Script error.` attribution and failed-import details live here), `include_logs` with `entries: "errors"`. If frames are minified, go to Source Maps above before reasoning about code.
3. Pull what you need with `get_issue_resource` and a `resource_type`:
   - `crash` — the structured crash document (exception and frames)
   - `network` — captured requests (check for failed/4xx/5xx right before the error; also how a "Script error." host is identified)
   - `replay` — rrweb session replay (browser/Electron); text and inputs are masked by default, so absence of content is expected
   - `traces.system` / `events.system` — absent for web/service workers and edge reports; otherwise memory, event-loop lag, `url`, `route`, `view`, connectivity, power; system events such as `private_mode_detected` (browser) and `child_process_gone` (Electron main)
   - `viewtree` — DOM view hierarchy at report time
   - `breadcrumbs`, `input` (SDK-captured pointer/key stream), `log`, `profile` (Node CPU profile when `profiling` is on), `performance`
   - `events.user` / `traces.user` — **application-supplied only**; they are empty unless the app calls `client.event()` / `client.trace()`
4. Root-cause against the source using symbolicated frames; for third-party `Script error.` issues the fix is usually the `crossorigin`/CORS header or an `ignoreErrors` rule, not an app code change.
5. The MCP cannot resolve issues; tell the user to verify in a new build and close from the dashboard.

---

## Documentation Links

- SDK repository (source of truth for this skill): <https://github.com/bugsee/bugsee-javascript> — per-package READMEs under `packages/*/README.md`, source maps in `docs/source-maps-usage.md`
- npm: <https://www.npmjs.com/package/@bugsee/bugsee>
- [Bugsee CLI](https://docs.bugsee.com/cli/) · [`bugsee-cli` skill](../bugsee-cli/SKILL.md)
- [Bugsee MCP](https://docs.bugsee.com/mcp/)

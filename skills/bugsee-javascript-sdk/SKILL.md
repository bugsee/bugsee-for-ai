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

TEMPORARY STUB (bisecting a directory scan finding; the full skill returns in the next release).

Install the package for your runtime (`@bugsee/bugsee` for browsers and Node, plus the framework adapters such as `@bugsee/nextjs`, `@bugsee/nuxt`, `@bugsee/sveltekit`, `@bugsee/remix`, `@bugsee/cloudflare`), call `launch` as early as possible with your application token, and upload source maps with the build plugins or `bugsee-cli` (see the [`bugsee-cli` skill](../bugsee-cli/SKILL.md)). Check the official Bugsee JavaScript SDK docs for the current API before writing code.

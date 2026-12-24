<div align="center">

# Oniya Labs

**Zero-dependency, low-RAM UI framework, Markdown API & local-first AI tools for humans and agents.**

[![Oniya Core](https://img.shields.io/npm/v/@oniya-labs/ui?label=core&color=0f766e)](https://www.npmjs.com/package/@oniya-labs/ui)
[![Oniya Browser](https://img.shields.io/github/v/release/oniya-labs/oniya-browser?label=browser&color=2563eb)](https://github.com/oniya-labs/oniya-browser/releases)
[![Docs](https://img.shields.io/badge/docs-oniya--labs.github.io-111827)](https://oniya-labs.github.io/core/)
[![Plugins](https://img.shields.io/badge/plugins-21%20zero--dep-0ea5e9)](https://oniya-labs.github.io/core/plugins.html)
[![Agent Studio](https://img.shields.io/badge/demo-Agent%20Studio-2563eb)](https://oniya-labs.github.io/agent-studio/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/oniya-labs/core/blob/main/LICENSE)

</div>

---

## Repositories

| Project | Description | Live Demo / Docs |
| --- | --- | --- |
| [**`core`**](https://github.com/oniya-labs/core) | Zero-dep, low-RAM UI & full-stack framework (**v0.7.5**): **72 core & 72 mobile components**, **300 Lite / 1,000 Full icons**, **21 opt-in plugins**, **Markdown UI + Markdown API** (`api.js`, `client.js`, OpenAPI 3.1), `@oniya-labs/ui/db` (pure-Go SQLite + JS), **12 templates**, **9 signature themes**, and a single-binary **Go CLI + WASM + MCP server**. | [oniya-labs.github.io/core](https://oniya-labs.github.io/core/) |
| [**`oniya-browser`**](https://github.com/oniya-labs/oniya-browser) | Ephemeral, **WebGPU-accelerated** Chromium browser built with **Rust + CEF 158** and **Oniya Core** (Markdown UI + Markdown API + OKLCH themes + Duotone icons): zero history/cookies, **4 layouts** (2-Row, Single Bar, Vertical Tabs, Floating Dock), Live Outgoing Request Inspector, Force Google Fonts, and TLS Certificate Details. | [Releases](https://github.com/oniya-labs/oniya-browser/releases) |
| [**`agent-studio`**](https://github.com/oniya-labs/agent-studio) | Zero-backend, 100% local AI Agent Studio powered by Oniya Core + `@nio-labs/web-sdk` (WebGPU / WASM SIMD) with live `OniyaSpec` JSON-to-UI preview. | [oniya-labs.github.io/agent-studio](https://oniya-labs.github.io/agent-studio/) |
| [**`shiplog`**](https://github.com/oniya-labs/shiplog) | Changelog, roadmap & feature voting micro-SaaS built with Oniya Markdown UI + Markdown API, auto-generated `client.js` & `openapi.json`, and an offline-first PWA. | [oniya-labs.github.io/shiplog](https://oniya-labs.github.io/shiplog/) |

---

## Quick Start

```bash
# Scaffold a new Oniya app interactively
npx -y @oniya-labs/ui init my-app

# Compile Markdown UI + Markdown API (api.js, client.js, openapi.json) & wrap as offline PWA
oniya watch ./src -o ./dist
oniya pwa ./dist --name "My App"

# Validate HTML/templates against the Oniya manifest
npx -y @oniya-labs/ui validate index.html

# Install Oniya Browser (Linux / macOS / WSL)
curl -fsSL https://raw.githubusercontent.com/oniya-labs/oniya-browser/main/install.sh | bash
```

## Design Principles

- **Zero dependencies** — `< 10 KB` gz core CSS, `3.4 KB` gz mobile CSS, 21 tiny opt-in vanilla JS plugins, `@oniya-labs/ui/db`, and a standalone Go CLI.
- **Markdown to Full Stack** — author UI in `.oniya.md` and universal `fetch(request)` APIs in `api.oniya.md` (runs in Service Workers, Cloudflare Workers, Deno, Bun & Node).
- **Built for humans & AI agents** — strict class manifest validation, `llms.txt`, `OniyaSpec` safe JSON-to-UI rendering, and a built-in MCP server.
- **Mobile & desktop ready** — offline-first PWA, Tauri v2, and Capacitor guides for 10+ stacks.
- **Local-first AI** — run quantized models directly in the browser via WebGPU / WASM SIMD with OPFS caching.

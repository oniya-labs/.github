<div align="center">

# Oniya Labs

**Zero-dependency, low-RAM UI framework & local-first AI tools for humans and agents.**

[![Oniya Core](https://img.shields.io/npm/v/@oniya-labs/ui?label=core&color=0f766e)](https://www.npmjs.com/package/@oniya-labs/ui)
[![Docs](https://img.shields.io/badge/docs-oniya--labs.github.io-111827)](https://oniya-labs.github.io/core/)
[![Agent Studio](https://img.shields.io/badge/demo-Agent%20Studio-2563eb)](https://oniya-labs.github.io/agent-studio/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/oniya-labs/core/blob/main/LICENSE)

</div>

---

## Repositories

| Project | Description | Live Demo / Docs |
| --- | --- | --- |
| [**`core`**](https://github.com/oniya-labs/core) | Zero-dep, low-RAM UI framework for humans & AI agents: 44 core + 47 mobile components, Markdown UI, icons, opt-in router & reactivity, 12 templates, and a Go CLI + MCP server. | [oniya-labs.github.io/core](https://oniya-labs.github.io/core/) |
| [**`agent-studio`**](https://github.com/oniya-labs/agent-studio) | Zero-backend, 100% local AI Agent Studio powered by Oniya Core + `@nio-labs/web-sdk` (WebGPU / WASM SIMD) with live `OniyaSpec` JSON-to-UI preview. | [oniya-labs.github.io/agent-studio](https://oniya-labs.github.io/agent-studio/) |
| [**`shiplog`**](https://github.com/oniya-labs/shiplog) | Changelog, roadmap & feature voting micro-SaaS built with Oniya Markdown UI + Markdown API, auto-generated `client.js` & `openapi.json`, and an offline-first PWA. | [oniya-labs.github.io/shiplog](https://oniya-labs.github.io/shiplog/) |

---

## Quick Start

```bash
# Scaffold a new Oniya app interactively
npx -y @oniya-labs/ui init my-app

# Or validate HTML/templates against the Oniya manifest
npx -y @oniya-labs/ui validate index.html
```

## Design Principles

- **Zero dependencies** — pure CSS custom properties, tiny opt-in vanilla JS modules, and a standalone Go CLI.
- **Built for humans & AI agents** — strict class manifest validation, `llms.txt`, `OniyaSpec` safe JSON-to-UI rendering, and a built-in MCP server.
- **Mobile & desktop ready** — PWA, Tauri v2 Mobile, and Capacitor guides for 10+ stacks.
- **Local-first AI** — run quantized models directly in the browser via WebGPU / WASM SIMD with OPFS caching.

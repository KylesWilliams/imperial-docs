# Imperial Open Source Documentation

**Development documentation · English · MIT**

A collection of independent Garry's Mod and Source Engine developer tools. Most libraries are early development previews; the loading page is a separate web project.

| Project | Technology | Current scope |
|---|---|---|
| [imperial-model-tools](https://github.com/KylesWilliams/imperial-model-tools) | Python | QC generation, SMD audits, Blender preflight and optional local compiler |
| [imperial-devkit](https://github.com/KylesWilliams/imperial-devkit) | GLua | Opt-in instrumentation, network counters, entity aggregation and frame-time metrics |
| [imperial-ui](https://github.com/KylesWilliams/imperial-ui) | GLua | Client VGUI components, custom palettes and anchored HUD widgets |
| [imperial-test](https://github.com/KylesWilliams/imperial-test) | Lua / GLua | Synchronous runner, structural assertions, JSON reports and scoped mocks |
| [imperial-cli](https://github.com/KylesWilliams/imperial-cli) | Python | Realm-specific scaffolds, ZIP preview and local GMad packaging |
| [imperial-localization](https://github.com/KylesWilliams/imperial-localization) | Lua / GLua | Translation catalogs, regional fallback, plural variants and local JSON |
| [imperial-asset-manager](https://github.com/KylesWilliams/imperial-asset-manager) | Python | Read-only inventory, duplicate audit and literal VMT texture references |
| [imperial-database](https://github.com/KylesWilliams/imperial-database) | GLua | SQLite transactions and migrations; optional asynchronous MySQL key-value adapter |
| [imperial-net](https://github.com/KylesWilliams/imperial-net) | GLua | Bounded bidirectional messages, schema validation and request/response RPC |
| [imperial-loading](https://github.com/KylesWilliams/imperial-loading) | HTML/CSS/JS | Theme-neutral loading interface, localized labels and genuine client file counts |
| [imperial-discord-bridge](https://github.com/KylesWilliams/imperial-discord-bridge) | GLua | Opt-in server-only Discord webhook queue |

## Guides

- [Getting started](docs/getting-started.md)
- [Compatibility and validation](docs/compatibility.md)
- [Architecture and trust boundaries](docs/architecture.md)
- [Contributing](docs/contributing.md)
- [Staging integration checklist](docs/staging-integration.md)
- [Development update: v0.2.0 previews](docs/development-2026-12-16.md)

Use each repository's README and Actions tab as the source of truth for its actual features and validation. The ecosystem is not a production-certified framework and has no verified adoption figures at this time. No private Imperial server code or proprietary assets are part of these docs.

Independent community projects, not affiliated with Facepunch, Valve or Discord.

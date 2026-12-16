# Development update — 2026-12-16

Six standalone tools have received incremental source and regression-test updates on main. The v0.2.0 designation refers to a development preview, not a tagged GitHub Release.

| Project | Implemented changes | Remaining validation |
|---|---|---|
| [Localization](https://github.com/KylesWilliams/imperial-localization) | Regional locale matching, English/Turkish plural variants and fallback | Full CLDR rules, external files and in-game validation |
| [Test](https://github.com/KylesWilliams/imperial-test) | Structural assertions, numeric tolerance, resettable spies and JSON reports | Engine integration |
| [CLI](https://github.com/KylesWilliams/imperial-cli) | Shared/client/server scaffolds and package content preview | GMA and Workshop integration |
| [Asset Manager](https://github.com/KylesWilliams/imperial-asset-manager) | Per-category size totals and opt-in SHA-256 duplicate grouping | Binary model/material dependency analysis |
| [Database](https://github.com/KylesWilliams/imperial-database) | Bounded SQLite batch operations with commit/rollback and prevalidation | Actual SQLite/GLua runtime validation, MySQL and migrations |
| [Net](https://github.com/KylesWilliams/imperial-net) | Strict schema compilation and independent registration snapshots | Engine transport verification, RPC and server-to-client messages |

Consult the linked repositories' Actions pages for current CI status. Automated tests are not evidence of production security or verified game compatibility. No private server code, proprietary assets or adoption claims are included.

Next: live staging validation, fixes, release packaging and community feedback before broader feature expansion.

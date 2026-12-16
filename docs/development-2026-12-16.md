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

## Second development batch

- [Imperial UI](https://github.com/KylesWilliams/imperial-ui): themed native text entry and dropdown, context-menu helper, scrollable demo and guarded confirmation callback.
- [Imperial Model Tools](https://github.com/KylesWilliams/imperial-model-tools): extra QC animation sequences, external animation includes, example animated character manifest and regression tests. No rigging, Blender integration or engine compilation verification.
- [Imperial DevKit](https://github.com/KylesWilliams/imperial-devkit): explicit per-channel payload-bit counters, reset/report commands and entity class aggregation. No automatic packet interception or wire-bandwidth measurement.

These changes are development previews on main. Consult each Actions page for validation; engine acceptance remains outstanding.

## Third development batch

- [Imperial Net v0.3.0](https://github.com/KylesWilliams/imperial-net): explicit authorized server-to-client unicast, separate outbound channel IDs, recipient rate limiting, and mocked transport tests. Inbound names beginning with s2c_ are now reserved. RPC is not implemented.
- [Imperial UI v0.3.0](https://github.com/KylesWilliams/imperial-ui): native checkbox, slider, tab and data-table wrappers, a second showcase (imperial_ui_controls), and mocked class registration tests. Native rendering is still unverified.
- [Imperial Model Tools](https://github.com/KylesWilliams/imperial-model-tools): read-only SMD hierarchy comparison by bone and parent names.

No live Garry's Mod or dedicated server validation has taken place. Use the staging integration guide when a disposable server is available.

## Fourth development batch

- [Imperial Database v0.3.0](https://github.com/KylesWilliams/imperial-database): append-only SQLite schema migrations, per-version transactions, recorded version numbers, repeat-run skipping, rollback and mocked regression tests. Migration definitions are trusted developer SQL; historical checksums, MySQL and live engine tests remain pending.
- [Imperial Asset Manager v0.3.0](https://github.com/KylesWilliams/imperial-asset-manager): optional read-only VMT texture reference scanning, local-addon resolution, case mismatches and skipped-file reporting. This is a heuristic; it does not resolve mounted assets or full KeyValues syntax.

Before combined staging tests, exercise migration re-runs and forced rollback with a disposable database, and inspect material reports against known fixture assets. Do not deploy previews to production simply because CI passes.

## Fifth development batch

[Imperial Discord Bridge v0.1.0](https://github.com/KylesWilliams/imperial-discord-bridge) is now initialized with an opt-in outbound webhook queue, bounded delivery attempts, local secret configuration, disabled mentions and mocked queue tests. There is no inbound bot or automatic player logging. Live Discord/GMod testing is pending.

- [Imperial CLI v0.3.0](https://github.com/KylesWilliams/imperial-cli): local GMA packaging through a user-selected trusted GMad executable, temporary addon staging, generated metadata, no overwrite and no Steam upload. Tests mock the executable; real GMad compatibility still requires a local installation.

## RPC and Blender preflight batch

- [Imperial Net v0.4.0](https://github.com/KylesWilliams/imperial-net): bounded request/response endpoints, schema-checked bodies, explicit request and recipient authorization, request correlation, timeouts, cancellation and mocked tests. Timeouts do not undo server-side work. No automatic retries or exactly-once guarantee.
- [Imperial Model Tools v0.3.0](https://github.com/KylesWilliams/imperial-model-tools): optional Blender mesh audit panel, local JSON report of material slots, bone hierarchy summary and vertex influence/weight anomalies; calculation tests use mock objects. Real Blender installation and Source compilation remain unverified.

Next acceptance: run an authorized RPC round trip and rejection/timeout on an isolated GMod server; install the Blender audit add-on and compare a known fixture mesh report against the Blender UI. Neither live acceptance test has been performed.

## Localization, diagnostics and test helpers

- [Imperial Localization v0.3.0](https://github.com/KylesWilliams/imperial-localization): explicit bounded local JSON catalog loading, injectable decoder and dictionary exports. No automatic download or network synchronization.
- [Imperial DevKit v0.3.0](https://github.com/KylesWilliams/imperial-devkit): bounded frame-time sample windows, mean/P50/P95/P99 summaries, visible-panel sampling and periodic local refresh. Not a server latency or whole-session benchmark.
- [Imperial Test v0.3.0](https://github.com/KylesWilliams/imperial-test): scoped synchronous table-member mocks with error-safe restoration and argument-aware spies.

All changes are development previews. The staging test plan remains the acceptance gate; game and Blender runtime validation are not yet performed.

## Imperial Loading redesign

[Imperial Loading](https://github.com/KylesWilliams/imperial-loading) now has an original, theme-neutral static interface with three palettes, English/Turkish labels, editable configuration and client-reported file counts. The former Jedi vs Sith page is preserved on the legacy-jedi-vs-sith branch; it is not part of the new MIT-licensed interface. Browser demo mode is explicit. No external assets or SteamID tracking are required. Node callback tests are included; actual browser rendering, hosting and game callback delivery remain unverified.

## Compiler and MySQL preview

- Imperial Database v0.4.0: optional async MySQLOO 9 prepared-statement store, explicit caller-managed connection, set/get/delete and per-store pending query limit. MySQL migrations and transactions are not implemented; mock tests do not verify actual driver behavior.
- Imperial Model Tools v0.4.0: explicit local StudioMDL command with default dry run, execution opt-in, timeout and diagnostic report. Use trusted QC inputs and staging game directories; the compiler may overwrite model outputs. No real compiler has been run.
- Imperial UI v0.4.0: copied custom palettes and anchored opt-in progress HUD widgets, with pure layout tests. Runtime rendering is unverified.

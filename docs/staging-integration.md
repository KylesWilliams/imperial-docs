# Staging integration checklist

Use a separate clean Garry's Mod installation or disposable dedicated test server. Do not point these previews at production databases or install them over a live Imperial server. Download the public projects from their own repositories, unpack only the addon directories, and record the exact commit IDs used.

## Stage 1 — independent smoke tests

| Addon/tool | Action | Expected |
|---|---|---|
| Imperial UI | Client console: imperial_ui_demo | Showcase opens; controls work; no Lua errors |
| Imperial DevKit | Server console: imperial_devkit_enabled 1, then imperial_devkit_report and imperial_devkit_entities | Report and aggregate class counts; no private player data |
| Imperial DevKit client | Client console: imperial_devkit | Local metrics panel opens |
| Imperial Net | Register a fixed test message with a server-side authorization callback | Authorized test input succeeds; malformed and unauthorized input fails |
| Imperial Database | Use a new disposable namespace | Set/get/delete and batch rollback work; no live records touched |
| Imperial Localization | Register English and Turkish example catalogs | Regional fallback and plural variants work |
| Imperial Test | Execute the sample suite via the documented API | Counts match expectations; avoid os.exit inside the game |
| Model Tools | Run validate, qc and skeleton on user-owned local exports | Expected QC and hierarchy report; separately verify compilation |
| Imperial CLI | Scaffold a disposable addon, preview and package it | ZIP file list matches preview |
| Asset Manager | Audit a disposable addon with duplicate fixtures | Read-only report and expected duplicate groups |

## Discord Bridge smoke test

Leave the bridge disabled by default. On an isolated server configure a dedicated private Discord test-channel webhook using the server-local data file. Enable the addon and publish one fixed non-sensitive fixture message from trusted server code. Verify delivery, disabled mentions and status counters. Disable the bridge after testing and remove or rotate the test webhook. Never paste credentials or real player data in test reports. Mock tests do not establish actual Discord delivery.

## Stage 2 — combined test

Install the GLua addons together on staging. Check both server and client logs during startup and reconnect. Verify addon globals remain separate. Use a new local test database namespace. Test a deliberately authorized network message with non-sensitive fixture data and ensure the server still validates permissions and state.

Record map, game branch, operating system, commit IDs, test date, expected result, actual result and sanitized console output. Record whether the client is a normal player or a server administrator. Never report secrets or raw player identifiers.

## Exit criteria

- All smoke tests pass or have reproducible issues.
- No startup or reconnect errors.
- No unauthorized network actions.
- No data loss in disposable transaction tests.
- Actual engine screenshots and compiler logs are recorded where applicable.

CI success alone does not meet these criteria. These manual checks have not been executed yet.

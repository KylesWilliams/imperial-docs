# Compatibility and validation

| Component | Intended environment | Verification boundary |
|---|---|---|
| Python tools | Python 3.10+ | Unit tests in GitHub Actions; engine compilation not implied |
| Lua core helpers | Lua 5.1 | Standalone tests, sometimes mocked APIs |
| GLua addons | Garry's Mod server/client | Actual engine integration pending |
| Database | GMod built-in SQLite | Mock adapter tests; MySQL not implemented |
| Net | GMod net API | Schema and limiter tests; live framing and abuse tests pending |
| Loading | Browser/GMod loading page | Separate project; no shared API guarantee |

Consult each project's Actions tab for the latest CI result. No performance, 128-player scalability, external usage or compatibility claims have been established for the entire suite.

The Discord bridge repository is planned and not yet created.

# Architecture

Imperial Open Source consists of standalone tools, not the private Imperial Core or Imperial Medieval game mode. APIs and versions are independent; the project does not promise cross-library compatibility without integration testing.

- Core: Net, Database, Localization, UI.
- Developer tooling: Test, CLI, DevKit.
- Asset pipeline: Model Tools, Asset Manager.
- Web: Loading.
- Integration: Discord Bridge (planned, repository not yet created).

Trust boundaries: the server owns permission and game-state decisions; client input is untrusted. Database adapters must use trusted escaping or parameter binding. Asset tools operate on user-selected local files; inspect packages before publishing. No shared secret or telemetry infrastructure is required by these previews.

Future direction: versioned integration examples, acceptance testing, compatibility matrix and stable release process.

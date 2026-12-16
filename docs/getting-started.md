# Getting started

## Install independently

For a GLua addon, clone or download the specific repository into garrysmod/addons/<repository-name>. Verify that lua/autorun is directly inside the addon folder. Restart a staging server or local game. Follow its README for realm-specific APIs. Do not install directly on production.

Python tools require Python 3.10 or later. Use a virtual environment for Model Tools, whose README explains editable installation. CLI and Asset Manager can be run directly with Python. All tools work independently; there is no requirement to install the entire suite.

## Suggested evaluation

1. Use Imperial CLI to create a fresh synthetic addon.
2. Add a Lua test suite and run Imperial Test with Lua 5.1 outside GMod.
3. Use Localization for local text dictionaries; it does not synchronize them automatically.
4. Use the UI demo and DevKit on a staging game instance.
5. Inspect assets using Asset Manager and generate basic QC with Model Tools.
6. Evaluate Net and Database in a disposable test environment before considering production.

Never include credentials, private player data, paid assets, or private Imperial server code in a public example. These projects are early previews, not a production support guarantee.

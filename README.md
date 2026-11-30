# WoW Task Manager

Performance, diagnostics and addon profiling for World of Warcraft. Think of it as a task manager for your UI: which addon costs CPU and memory, where frame time goes, when and why the game stutters, and which Lua errors happen.

Supports Retail, Classic Era, Burning Crusade Classic, Mists of Pandaria Classic and the other current clients (one TOC per client).

## Install

- **Wago Addons** (recommended, works with the Wago app): search for *WoW Task Manager*.
- **Manual:** download the zip from the [latest release](../../releases/latest) and extract the `WoWTaskManager` folder into `World of Warcraft/_retail_/Interface/AddOns/` (use `_classic_`, `_classic_era_` and so on for the other clients).

## Use

- `/wtm` opens the window, `/wtm help` lists every command.
- Settings has a switch for each feature, and the window shows what your client can and cannot measure (`/wtm caps`).

## Releasing (maintainers)

1. Change `## Version:` in every `.toc` file, `C.VERSION` in `Core/Constants.lua` and add the entry to `CHANGELOG.md`. All three must be the same number.
2. Commit, then `git tag v<version>` and `git push --tags`.
3. The *Release* workflow packages the addon with the BigWigs packager, attaches the zip to a GitHub release and uploads it to Wago.

One-time setup: add the repository secret `WAGO_API_TOKEN` and put `## X-Wago-ID: <id>` into every `.toc` file.

## Bugs and ideas

Open an [issue](../../issues). Please include the client version and, for Lua errors, the text from `/wtm errors`.

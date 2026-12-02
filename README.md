# WoW Task Manager

Performance, diagnostics and addon profiling for World of Warcraft. Think of it as a task manager for your UI: which addon costs CPU and memory, where frame time goes, when and why the game stutters, and which Lua errors happen.

Supports Retail, Classic Era, Burning Crusade Classic, Mists of Pandaria Classic and the other current clients (one TOC per client). What a client cannot measure is shown as unavailable, with the reason, instead of as a made-up number.

## What it does

- **Processes:** CPU and memory per addon, sortable, with history graphs, dependencies and a detail page for each addon. CPU figures need the `scriptProfile` setting (`/wtm profiling`, then reload).
- **Frame analysis and incidents:** exact frame times, 1 % and 0.1 % lows, and every stutter or freeze with its time, size and the zone, instance or boss it happened in.
- **Lua errors:** every error grouped by cause, with count, stack and the context it arrived in. Errors that overlap a stutter are shown together; the addon never claims one caused the other.
- **Alerts:** your own thresholds, evaluated on data that is already being sampled. Rules: FPS below, frame time, world latency, Lua memory, total addon CPU, the single busiest addon (CPU or memory, named in the alert), event rate and this addon's own cost. Each rule has a cooldown and can write to chat, drop a timeline marker or play a sound.
- **Compare:** two sessions side by side, with the change per metric and the addons whose CPU or memory moved most. Use it to answer "did that change help?". The comparison can be copied as text.
- **Reports:** plain text for bug reports and support threads: a problem report with a timeline marker, all Lua errors, a session summary, the single worst error and an addon list with version, memory and CPU.
- **Also:** network and latency, event rates, memory growth, Blizzard's addon profiler (`/wtm profiler`), addon sets, export and import of settings, a live monitor, a data broker source, and a flat dark window with an optional rounded art style (`/wtm art off` switches it off).

The addon measures its own cost and keeps it low: sampling is adaptive, nothing runs on a timer that is not needed, and `/wtm overhead` shows what it uses.

## Install

- **Wago Addons** (works with the Wago app): search for *WoW Task Manager*.
- **WowUp:** add the repository URL in WowUp (Install from URL); it reads the GitHub releases.
- **Manual:** download the zip from the [latest release](../../releases/latest) and extract the `WoWTaskManager` folder into `World of Warcraft/_retail_/Interface/AddOns/` (use `_classic_`, `_classic_era_` and so on for the other clients).

## Use

- `/wtm` opens the window, `/wtm help` lists every command.
- Settings has a switch for each feature, and the window shows what your client can and cannot measure (`/wtm caps`).
- To report a stutter while it is fresh: open **Reports**, type one line about what happened, press *Report a problem now*, and paste the text where you are asking for help.

## Releasing (maintainers)

1. Change `## Version:` in every `.toc` file, `C.VERSION` in `Core/Constants.lua` and add the entry to `CHANGELOG.md`. All three must be the same number.
2. Commit, then `git tag v<version>` and `git push --tags`.
3. The *Release* workflow packages the addon with the BigWigs packager, attaches the zip to a GitHub release and uploads it to Wago.

One-time setup: add the repository secret `WAGO_API_TOKEN` and put `## X-Wago-ID: <id>` into every `.toc` file.

## Bugs and ideas

Open an [issue](../../issues). Please include the client version and, for Lua errors, the text from `/wtm errors`.

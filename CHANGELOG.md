# Changelog

## 0.15.0

- Diagnostics: new findings about the addon list itself. An addon that is switched on but did not load (out of date, missing files, a missing or disabled dependency) is named with the reason and what usually fixes it.
- Diagnostics: a single addon that holds most of the addon CPU or memory is called out, with its share. The finding only appears once the numbers are large enough to matter, and it clicks through to the addon.
- New "Addon setup" category on the Diagnostics page. The findings also appear in the printed report.

## 0.14.0

- Alerts: three new rules. FPS below a threshold, and the busiest single addon by CPU or by memory; the alert names the addon.
- Compare: shows the addons whose CPU or memory changed most between the two sessions, and can be copied as text.
- Reports: new addon list with version, memory and CPU per loaded addon. Every report now carries its own title instead of "Error Report".
- Fix: the Compare page listed the oldest saved session first and preselected it. It now lists the newest first, preselects the newest, and highlights the chosen row on each side.
- Fix: a saved session with damaged or non-finite values (NaN, infinity, wrong types) no longer breaks the comparison; such values are treated as missing.
- README rewritten with the feature list.

## 0.13.1

- The addon detail page lists the Wago project ID of other addons instead of the old store ID.
- Removed leftover packager comments from the embedded libraries. No change in behaviour.

## 0.13.0

- New flat look: layered dark surfaces, softer outlines, larger spacing, rounded navigation pills in the sidebar, a status card at the foot of the sidebar, solid accent buttons.
- Readings that are not finite numbers (NaN, infinity) from latency, CPU or memory are now dropped instead of staying in the history.

## 0.12.0

- Embedded libraries: LibStub, CallbackHandler, LibDataBroker, LibDBIcon, LibSharedMedia, LibSerialize, LibDeflate. A copy already loaded by another addon is used instead when it is newer.
- Export strings are compressed (`WTM2:`), about five times shorter. Older `WTM1:` strings still import.
- Fonts from LibSharedMedia can be chosen in Settings.
- Optional shared minimap button through LibDBIcon.
- Blizzard addon profiler page (`/wtm profiler`), shown in ms per tick as the game reports it.
- Locations page: FPS and stutters per zone, instance and boss (`/wtm locations`).
- Addon sets: save and load named lists of enabled addons (`/wtm sets`).
- Data broker source for Titan Panel, ChocolateBar and similar.
- Scrollbars on every scrollable area, with adjustable width.
- Graph zoom and pan.
- Low-impact sampling, on by default, to avoid frame hitches from profiling calls.
- Key bindings.

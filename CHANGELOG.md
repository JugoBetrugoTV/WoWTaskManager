# Changelog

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

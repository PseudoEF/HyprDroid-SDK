# Plugin API v1 and v2

The versioned contract snapshot is in src/hyprdroid_sdk/contract.json.
The supported deployment surface is external tiles, and the three official projects
in examples are pinned to HyprDroid-Packages fa92592.

## v1 external tiles

Use hypr.ui.render(tree), hypr.ui.getState(), hypr.ui.setState(string) and
hypr.ui.on(id, callback). The external worker recognizes increment and reset.
Hello Tile uses a compatibility adapter for adding a bounded decimal string and an
integer. Core also recognizes older manifest capabilities for its other trusted v1
adapters. The SDK external tile harness does not emulate DroidFetch, Android windows,
or terminal access.

## v2

Use ui.render(tree) or hypr.ui.render(tree). Both names refer to the same local interface.
ui.on(kind, id, callback) registers one callback for that pair. The module entrypoint
runs for each request, then Core delivers one event. Event kinds are onClick, onChange,
onSubmit, onTimer and onResume. Switch provides a boolean event.value. TextInput
onChange/onSubmit provide a string. onResume uses an empty ID.

TextInput keeps its text while the user types. From HyprDroid 1.0.0-alpha.2 Core sends
onChange once typing pauses and onSubmit with the full text on Done, so a value confirmed
quickly may arrive only through onSubmit: handle both when the text should be kept.
After onSubmit the field shows the value the module renders next.

## Sandbox

The v2 sandbox exposes only ui, hypr.ui, state, system and timer. There is no Lua standard
library: no string, table, math, utf8, os, pairs, ipairs, tostring or tonumber. Use the
language core: numeric for loops, `#`, `..` (numbers concatenate as text), comparison,
arithmetic and bitwise operators. Numbers stored with state.set come back as floats
(3 becomes 3.0); `(n // 1) | 0` restores an integer before concatenation. ISO dates and
HH:MM:SS times compare correctly as strings, so they can be parsed by binary search over
formatted candidates; see pomodoro-tile in HyprDroid-Packages.

Declare each timer once per run: the entrypoint and the delivered event both execute, so a
render function that calls timer.every needs a guard.

## UI components

| Type | Required fields beyond type |
| --- | --- |
| text | value |
| button | id, text |
| column, row, card, scrollableColumn | children |
| progress | value in 0..1 |
| spacer | integer size in 0..32 |
| divider (v2) | none |
| switch (v2) | id, boolean value |
| textInput (v2) | id, value up to 128 UTF-8 bytes, no control characters |
| list (v2) | children, at most 12 |
| icon (v2) | glyph from CLOCK, BATTERY, REFRESH, INFO |
| mediaArt (v2, system.media) | none; Core draws the album art, the module never gets the image |
| mediaBars (v2, system.media) | none; Core draws a spectrum when the user enabled the visualizer |

Limits are six levels, 48 nodes, 256 UTF-16 units per text, 4096 units overall and
unique ID tokens. scrollableColumn is root-only. The SDK rejects undeclared node
fields so values ignored by the native encoder do not become accidental contracts.

## State and timers

state.get(key, default) reads the current snapshot. state.set(key, value) requires
state.local. State values are string, finite number or boolean. Core retains at most
16 keys and 512 bytes per snapshot. v1 uses a single string with a 512-byte limit.
timer.every(id, milliseconds) declares one of up to two timers, with intervals from
1000 to 86400000 ms. Android Core owns the actual scheduler and pauses invisible tiles.
The SDK deterministically supplies explicit timer events from a test vector.

## Capabilities and system data

v2 requires ui.tile. state.local enables local state; system.time grants device.time
with date, time12 and time24, plus utcOffset (minutes, HyprDroid 1.0.0-alpha.4+); system.battery grants battery.level and battery.charging; system.device (HyprDroid 1.0.0-alpha.2+)
grants device.info, a table with model (text), android (release text), sdk and uptime (seconds).
ui.language (HyprDroid 1.0.0-alpha.3+, part of ui.tile, no extra permission) is the interface
language as a primary subtag such as en or ru; use it to pick the module's strings.
system.weather (HyprDroid 1.0.0-alpha.4+) grants weather.now: place, temp (°C), code (WMO) and
updated (HH:MM) for the place the user chose in HyprDroid Settings. HyprDroid fetches it from
Open-Meteo; modules never reach the network.
system.media (HyprDroid 1.0.0-alpha.5+) grants media.now (title, artist, playing) for the active media
session when the user enabled notification access for HyprDroid, and media.control(action) with
play, pause, next or previous; Core performs the action after the run. A test step can expect
media (the requested action, or an empty string).
Unknown system fields fail. Known unavailable or ungranted fields return nil.
The SDK uses only synthetic caller-supplied data.

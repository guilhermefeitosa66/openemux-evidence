# Issue 1043: Android cheats per game (design spec)

Design artifact: https://claude.ai/artifact/1dAeihY7p9ScMoq1nkh1v4

Follows the existing screens: `ArtworkProvidersScreen` (back link, Display title, lead text, Card list
with switches), `RenameSheet` (OeSheet with fields and Cancel/primary buttons), theme tokens `Oe.*`.

## Game details row
- The disabled "Cheats · Coming soon" row becomes an active `ListRow` "Cheats".
- Value: "No cheats" / "{count} enabled" / "{count} cheats, none enabled"; in hardcore with enabled
  cheats: "Off in hardcore". Tap → full screen `cheats/{key}` (Navigation Compose, like Artwork).
- Tabletop layout: same row in `SettingTiles`.

## Cheats screen (`cheats/{key}`)
- `BackLink(game title)`; Display title "Cheats"; an import/export icon button (44 dp) next to it
  opening a small menu: "Import .cht file…", "Export .cht file…" (export disabled when empty).
- Hardcore banner (Warn tones, `liveRegion`): "Hardcore mode is on, so cheats are not applied. Turn it
  off in Settings › Achievements to use them."
- Lead: "Enabled cheats are applied when the game starts. A change takes effect the next time you play."
- Card list, one row per cheat: name (Body), codes joined with " + " (monospace, 13 sp, Muted, one
  line, ellipsized), a Switch (role Switch, contentDescription = name), and a "More options" button
  (40 dp) with a dropdown: Edit, Move up, Move down, Delete (Danger color). Move up/down disabled at
  the ends. Tapping the row = Edit.
- Footer: "{enabled} of {total} enabled".
- Primary "Add cheat" button (extended FAB style, bottom end, above the hint bar).
- Empty: icon, "No cheats", "Add a code or import a .cht file.", buttons "Import…" and "Add cheat".
- Gamepad: every control has `gamepadFocus`; hints A choose, B back, X add.

## Add / edit sheet (OeSheet)
- Title "Add cheat" / "Edit cheat".
- `OeTextField` "Name" (optional; empty → "Cheat {number}").
- Multi-line field "Codes, one per line" (monospace, 4 lines min).
- Hint: "Formats for {console}: {formats}" or "Use a code format this console's core accepts."
- Cancel / Save (Save disabled with no code).

## Toasts
- "Imported {count} cheat(s)", "Imported {count} cheat(s), skipped {skipped} without a code",
  "Imported {count} cheat(s); {left} left out, a game holds at most {limit}", "No cheats found in this
  file", "Could not read the file", "Cheats exported", "Could not export".

## Themes
Dark and light come from `Oe.*`; user themes apply automatically.

# Issue 1042: Cheats per game (UI spec)

Design artifact: https://claude.ai/artifact/8k7wixT2Ej2jDZQRQpxbUQ

## Entry point
Game details > "Settings for this game": a new activatable `Adw.ActionRow` after the core/shader/color rows.
- Title "Cheats"; subtitle "No cheats" / "{count} enabled" / "{count} cheats, none enabled"; suffix `go-next-symbolic`.
- Activating opens the Cheats dialog over Game details.

## Cheats dialog (`Adw.Dialog`, 480 wide)
- Header: title "Cheats", subtitle = game name; start: "+" (`list-add-symbolic`, tooltip "Add cheat"); end: menu (`view-more-symbolic`) with "Import .cht file…" and "Export .cht file…" (export insensitive with no cheats).
- Hardcore banner (`Adw.Banner`, revealed only while RetroAchievements is on, signed in, and hardcore on): "Hardcore mode is on, so cheats are not applied. Turn it off in Preferences to use them."
- Description line: "Enabled cheats are applied when the game starts. A change takes effect the next time you play."
- List (`Adw.PreferencesGroup`, boxed): one `Adw.ActionRow` per cheat: title = name, subtitle = codes joined with " + " in monospace, ellipsized; suffix `Gtk.Switch` (on/off) and a `view-more-symbolic` menu button: Edit, Move up, Move down, Delete (destructive). Row activation = Edit.
- Empty: `Adw.StatusPage`, icon `applications-games-symbolic`, "No cheats", "Add a code or import a .cht file.", pill buttons "Add cheat" (suggested) and "Import…".

## Edit cheat dialog (`Adw.Dialog`, 400 wide)
- Title "Add cheat" / "Edit cheat". `Adw.EntryRow` "Name"; codes in a monospace `Gtk.TextView` labelled "Codes, one per line"; hint "Formats for {console}: {formats}".
- Buttons Cancel / Save (suggested). Save insensitive while there is no code. Empty name becomes "Cheat {n}".

## States
Default list, empty, hardcore banner, narrow (rows ellipsize; the dialog follows the window width), light and dark: shown on the artifact.

## Toasts
- "Imported {count} cheats" (plus ", skipped {skipped} without a code" when any)
- "No cheats found in this file"; "Could not read the file: {error}"; "Cheats exported to {path}"; "Could not export: {error}"

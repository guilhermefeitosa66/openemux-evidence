# AI Agents preferences page (issue 1031)

New `Adw.PreferencesPage` "AI Agents" (icon `system-run-symbolic`), last page of the Settings dialog, name `"agents"` for `show_page`.

1. Group, no title, description: "AI agents such as Claude Code, Codex or Gemini CLI can use OpenEmux on this computer through the Model Context Protocol (MCP): change themes, sort your library, fill in game details or start a game."
   - `Adw.SwitchRow` "Allow AI agents to control OpenEmux" / "Agents can change your library and settings. Each change shows a notification." Off by default.
2. Group "Set Up Your Agent", description "Commands for the <package> version of OpenEmux, the one running now." (<package>: Flatpak, AppImage, Windows, a system package (.deb, .rpm, Arch), source checkout).
   - One `Adw.ExpanderRow` per client: Claude Code, Codex CLI, Gemini CLI ("One command in a terminal"); Claude Desktop, Cursor, VS Code (Copilot), Windsurf, Zed, Antigravity ("A snippet for its settings file").
   - Expanded: a selectable monospace label (`.monospace`, wraps) in a `.card`-like box and a flat "Copy" icon button (`edit-copy-symbolic`, tooltip "Copy") → clipboard + toast "Copied".
   - Group footer label: "Chat apps that only connect to servers on the internet, such as Grok, cannot reach OpenEmux."
3. Group with one `Adw.ActionRow` "What Agents Can Do" / "The tools, and what stays out of reach: passwords, sign-ins and Share", suffix `adw-external-link-symbolic`, opens docs/MCP.md on GitHub.

States: switch off (default) — setup rows stay usable (setting up first is fine; calls are refused until on); switch on. Adapts at 360 px (expander rows, wrapping code). Light/dark from libadwaita. All strings translatable.

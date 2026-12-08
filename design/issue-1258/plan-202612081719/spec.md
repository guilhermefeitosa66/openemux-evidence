# 1258 Play together from Game details: spec

Desktop Game details (Summary hero): third pill after Play and Favorite, `Adw.ButtonContent` icon `system-users-symbolic`, label "Play together"; visible only when `win.can_play_together(rom)`. Click: `captures.show_menu` popover with "Host a game" / "Join someone's game" (icons as the context menu: none). Picking one runs `leave()` (unsaved-edit question like Play), closes the dialog, then `win.play_together(rom)` / `win.join_game(rom)`.

Big Picture details: `Row` (ROW_ACTION) "Play together", subtitle "Host a game or join one on this network", under Start fresh; same visibility. A: Chooser page, title "Play together", lead "Two players, on the same network, each with this same game.", rows Host a game (subtitle "Show an address and a code for the other player") and Join someone's game (subtitle "Type the address and the code the other player sees"). B backs out.

Big Picture host page (`NetplayHostPage`): crumbs "<game> › Play together", heading, "<game> · <console>", instruction (Big Picture wording: "open this same game"), Address and Code panels (large), notice for a joiner that failed, spinner + status, footnote with ports. Hints: B Cancel. B or leaving the page = Cancel (same as the dialog's Cancel).

Big Picture join page (`NetplayJoinPage`): crumbs "<game> › Join someone's game", subtitle + instruction, ROW_TEXT Address and Code (A opens the on-screen keyboard; code masked to K7P-4QX), primary Join row (insensitive until both are valid), inline notice for errors, spinner + status while checking/starting. B Cancel.

Alerts (errors, the other player left) stay `Adw.AlertDialog`, already drawn big and pad-driven in the mode.

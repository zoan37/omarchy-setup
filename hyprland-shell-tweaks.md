# Hyprland + shell tweaks (XPS 13)

Small customizations that weren't written up anywhere. All live in user config
(`~/.config/`), so `omarchy update` leaves them alone — but `omarchy refresh
hyprland` / `omarchy refresh shell` resets them (with a `.bak` backup).

## `~/.config/hypr/input.lua`

- **Swap left Super/Alt** (macOS-style Cmd position):
  `kb_options = "compose:caps,shift:both_capslock_cancel,altwin:swap_lalt_lwin"`
  — the first two options are Omarchy's defaults, repeated because `kb_options`
  replaces the whole string.
- **Natural scroll**: `touchpad.natural_scroll = true`.
- **`touchpad.disable_while_typing = false`** — libinput otherwise mutes the
  pad after every keystroke, which kills the camera in WASD browser games.
  Full story and the four dead ends:
  [browser-game-pointer-lock.md](browser-game-pointer-lock.md).
- **Three-finger horizontal workspace swipe**, tuned hair-trigger over three
  iterations (macOS-loose is the preference — don't re-tune conservative):
  ```lua
  hl.gesture({ fingers = 3, direction = "horizontal", action = "workspace" })
  -- gestures section:
  workspace_swipe_distance = 150
  workspace_swipe_cancel_ratio = 0.1
  workspace_swipe_min_speed_to_force = 2
  ```
- Leftover TODO comment about kinetic-scroll `interval_ms=8`: obsolete — the
  replacement plugin emits at panel refresh natively and is runtime-tunable;
  see [touchpad-momentum-scroll.md](touchpad-momentum-scroll.md). The comment
  in `input.lua` can be deleted next time the file is touched.

## `~/.config/hypr/looknfeel.lua`

Resize windows by grabbing borders (with a generous grab area):

```lua
general.resize_on_border = true
general.extend_border_grab_area = 15
general.hover_icon_on_border = true
```

## `~/.config/hypr/bindings.lua`

Reorder tabs within a Hyprland group (browser-tab style, pairs with the
hypr-tab-drag plugin — groups are a core part of the workflow):

```lua
SUPER+CTRL+SHIFT+LEFT  -> hl.dsp.group.move_window({ forward = false })
SUPER+CTRL+SHIFT+RIGHT -> hl.dsp.group.move_window({ forward = true })
```

These keys collide with stock "Move window to left/right monitor". On 4.5,
`o.rebind` only removed the stock bind when the modifiers were written in
Omarchy's order, `"SUPER + SHIFT + CTRL + LEFT"`. Written as `SUPER + CTRL + SHIFT`,
both binds stayed listed in `omarchy menu keybindings --print`.

**SUPER+A = select all**, to complete Omarchy's macOS-ish `SUPER+C/V/X`
clipboard set (which stock leaves without a select-all). Copy the
`send_shortcut_once` helper verbatim from
`/usr/share/omarchy/default/hypr/bindings/clipboard.lua` — the explicit-mods
send with no window target is what reaches layer-shell surfaces (Omarchy
panels) too, and the down/up split works around Hyprland leaving the synthetic
key stuck ([hyprwm/Hyprland#14099](https://github.com/hyprwm/Hyprland/discussions/14099)).
A virtual keyboard (`wtype`) does **not** work here: the physically held SUPER
merges into the injected chord at the seat.

```lua
local function send_shortcut_once(mods, key)
  return function()
    hl.dispatch(hl.dsp.send_key_state({ mods = mods, key = key, state = "down" }))

    hl.timer(function()
      hl.dispatch(hl.dsp.send_key_state({ mods = mods, key = key, state = "up" }))
    end, { timeout = 50, type = "oneshot" })
  end
end

o.bind("SUPER + A", "Universal select all", send_shortcut_once("CTRL", "A"))
```

**Retired 2026-10-22:** Omarchy 4.5 ships the same bind as "Select all" in
`default/hypr/bindings/clipboard.lua`, so the local copy was removed (both
fired on one press). Kept below for history.

SUPER+A was unbound in stock Omarchy before 4.5, so no `hl.unbind` was needed. Deliberately
**not** terminal-special-cased the way copy/paste is (stock swaps to
`CTRL+Insert` / `SHIFT+Insert` there): terminals have no universal select-all,
so in a terminal SUPER+A just sends CTRL+A = beginning-of-line. Fine as-is;
revisit only if a tmux prefix ever lands on CTRL+A.

Verify: `hyprctl reload && hyprctl configerrors`, then
`omarchy menu keybindings --print | grep -i "select all"`.

**SUPER+SHIFT+S = screenshot**, a Print-Screen stand-in for keyboards without
the key (the SER8's Logitech board). Unlike SUPER+A this collides — Quattro's
stock `applications.lua` binds it to the Google Maps webapp — so the `hl.unbind`
is mandatory, not decoration:

```lua
hl.unbind("SUPER + SHIFT + S")
o.bind("SUPER + SHIFT + S", "Screenshot", "omarchy-capture-screenshot")
```

Restored 2026-08-19; the Omarchy 3 `.conf` version of this bind was a casualty
of the Quattro migration, and because the key kept doing *something* it went
unnoticed for four days ([quattro-lua-migration.md](quattro-lua-migration.md)).
The stock `PRINT` / `ALT+PRINT` / `SUPER+CTRL+PRINT` capture binds are
untouched and still work.

Verify: `omarchy menu keybindings --print | grep -i screenshot` — the
SUPER+SHIFT+S line must say Screenshot, not Google Maps.

`SUPER+SHIFT+W` was Typora under Omarchy 3 and is now Quattro's Omawrite.
Left on the default deliberately; Typora is still installed at `/usr/bin/typora`
if the bind is ever wanted back.

**SUPER+M = Alt+M in terminals (Antigravity CLI), minimize to dock elsewhere**
(added 2026-11-20). With `altwin:swap_lalt_lwin` in `input.lua`, pressing the
physical **Left Alt + M** emits `SUPER + M`, which stock Omarchy binds to
`omarchy-hyprland-window-minimize` (`default/hypr/bindings/tiling.lua`). On a
tiled workspace that script silently exits `0` (it only minimizes on floating
workspaces), so physical Left Alt + M did nothing in Antigravity (`agy`) while
Right Alt + M and physical Win + M worked. Simply unbinding `SUPER + M` isn't
enough either, because the terminal would then see `super+m` rather than
`alt+m`.

Rebinding `SUPER + M` with the same `send_key_state` down/up helper and
`terminal` tag check from `default/hypr/bindings/clipboard.lua` injects a real
Wayland `ALT + m` event into any terminal window (letting Ghostty/Kitty encode
it as legacy `\em` or CSI-u depending on the active TUI) while keeping stock
minimize-to-dock everywhere else:

```lua
local function send_shortcut_once(mods, key)
  return function()
    hl.dispatch(hl.dsp.send_key_state({ mods = mods, key = key, state = "down" }))

    hl.timer(function()
      hl.dispatch(hl.dsp.send_key_state({ mods = mods, key = key, state = "up" }))
    end, { timeout = 50, type = "oneshot" })
  end
end

local function active_window_is_terminal()
  local window = hl.get_active_window()
  if not window then
    return false
  end

  for _, tag in ipairs(window.tags or {}) do
    if tag:gsub("%*$", "") == "terminal" then
      return true
    end
  end

  return false
end

o.rebind("SUPER + M", "Alt+M in terminal / minimize to dock", function()
  if active_window_is_terminal() then
    send_shortcut_once("ALT", "m")()
  else
    hl.exec_cmd("omarchy-hyprland-window-minimize")
  end
end)
```

Verify:

```sh
hyprctl reload && hyprctl configerrors
omarchy menu keybindings --print | grep -E '^SUPER \+ M\b'
```

Expected: no config errors, and a single `SUPER + M` entry reading
`Alt+M in terminal / minimize to dock`. In Antigravity (`agy`), physical Left
Alt + M now toggles queued/immediate send just like Right Alt + M and Win + M.
To undo, remove the block from `~/.config/hypr/bindings.lua` and run
`hyprctl reload`.

## `~/.config/hypr/monitors.lua`

- `omarchy_monitor_scale = 1.6` (stock "auto" picked 2 — too zoomed on the
  2560x1600 panel).
- `omarchy_gdk_scale` is **2 and should stay 2** — it's an intentional Omarchy
  default (keeps XWayland GTK apps from rendering microscopic). It was once set
  to 1 and omarchy tooling put it back; that's fine, leave it.

## Omarchy shell (`~/.config/omarchy/`)

- `shell.json`: clock format `"ddd d MMM HH:mm"` (stock is `"dddd HH:mm"`);
  tray has `"pinned": ["Slack_status_icon_1"]` so Slack's status icon stays
  visible; dock disabled (`"dock": { "visibility": "off" }`) via
  `omarchy dock visibility off` (`hidden` still pops the dock up when the
  pointer hits the bottom screen edge, while `off` turns it off completely and
  hot-reloads immediately; restore with `omarchy dock visibility hidden`,
  `first-app`, or `always`).
- `shell.toml` (user-added file): `[font] base-size = 12` — the global text
  size. Pairs with the ghostty decouple in
  [terminal-font-size.md](terminal-font-size.md); other terminals follow the
  global knob at 9pt **on purpose** (only ghostty is pinned, to 11).

### Tray: pinning is the only "always visible"

The tray widget has **no always-expanded setting**. `Tray.qml` reads exactly
two keys off its `shell.json` entry — `pinned` and `hidden` — and sorts every
item into pinned / hidden / drawer. The drawer is hover-reveal only
(`onHoveredChanged: root.expanded = hovered`), so an unpinned item is always
one hover away. Pinning it is the whole mechanism:

```json
{ "id": "omarchy.tray", "pinned": ["Slack_status_icon_1"] }
```

Right-click → Pin in the bar does the same thing and writes the same key.

**Getting the item ID is the annoying part**, because it is the SNI `Id`, not
the app name or the DBus path:

```sh
busctl --user get-property org.kde.StatusNotifierWatcher /StatusNotifierWatcher \
  org.kde.StatusNotifierWatcher RegisteredStatusNotifierItems
# -> ":1.79/org/chromium/StatusNotifierItem/1"
busctl --user get-property :1.79 /org/chromium/StatusNotifierItem/1 \
  org.kde.StatusNotifierItem Id
# -> s "Slack_status_icon_1"
```

Note the path says **chromium**: Slack ran as a Chrome webapp on the XPS 13, so
the DBus path names the host process and only `Id` names the app. Do not try to
guess the ID from the path.

**The path is not stable across installs** (XPS 16, 2026-09-17). With the native
`slack-desktop` Electron package there is no chromium anywhere: the item
registers as `org.freedesktop.StatusNotifierItem-<pid>-1` with path
`/StatusNotifierItem/1`, and the watcher returns a well-known bus name rather
than a `:1.79`-style unique name (`busctl` accepts either as the service
argument). The `Id` was still `Slack_status_icon_1`. The rule holds in the form
that matters: **the path tells you nothing, only `Id` does** — so read it, never
derive it. `Title` is empty on this build, which is why `Id` is the only handle,
and the trailing `_1` is an instance index, so re-read it if Slack is
reinstalled or a second tray item appears.

Pinning is per item, so a newly installed tray app lands back in the drawer and
needs its own pin. Making the drawer unconditional would mean cloning the
widget (`omarchy plugin clone omarchy.tray`) and forcing `expanded: true` —
846 lines of forked QML to re-sync on every update, deliberately not done.

Restored 2026-08-19: the pin was documented here but absent from the live
`shell.json`, so it had been dropped at some point without being noticed. Edit
`shell.json` with a targeted replace and re-parse it before saving — the file
is machine-written with sorted keys, and a naive `json.dump` reformats the
whole thing into a useless diff. Verify: the icon sits in the bar with no
hover, and `journalctl --user` shows no quickshell errors.

## Default apps

`~/.config/mimeapps.list`: default browser switched to Google Chrome
(`google-chrome.desktop` for http/https/html), `mailto` → HEY.

## Services & packages beyond stock

- `syncthing` (pacman) + `systemctl --user enable --now syncthing.service` —
  syncs `~/Sync`.
- `lsp-plugins-lv2` — required by the speaker tuning
  ([xps13-speaker-pops-and-eq.md](xps13-speaker-pops-and-eq.md)).
- AUR/foreign: `google-chrome`, `slack-desktop`.
- mise tools (`~/.config/mise/config.toml`): claude, codex, gh, node 26.7.0.
  Claude Code is upgraded **manually** when its banner appears:
  `MISE_MINIMUM_RELEASE_AGE=0 mise install claude@$(npm view @anthropic-ai/claude-code version)`
  — the mise-backend/PATH workarounds were tried and deliberately reverted;
  `~/.bashrc` stays stock Omarchy.

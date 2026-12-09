# Herdr

[Herdr](https://github.com/ogulcancelik/herdr) is an open-source terminal multiplexer (like tmux) for running several AI coding agents (Claude Code, Codex, Copilot CLI, ...) side by side. A sidebar shows the state of every agent: blocked, working, done or idle.

Docs: <https://herdr.dev/docs/>

## How to start, detach and reattach a session

```bash
# Start herdr in the directory where your work lives (also reattaches to a running session)
herdr

# Detach: sessions (and agents) keep running in the background
# Press ctrl+b, release, then press q
```

## Fix: Claude sessions are gone after closing the terminal (WSL)

Two things combine here:

1. **Closing the terminal shuts down WSL, and the herdr server goes with it.** The client detaches as expected, but about 15 seconds later the server logs `headless server exiting`. Once no Windows terminal is connected, WSL stops its virtual machine after a short idle time, killing every process (herdr and Claude included). A very low herdr PID the next morning (e.g. ~595) shows WSL booted again. This is WSL behaviour, not a herdr bug: herdr's live persistence (Claude keeps running) only works while the server process stays alive.
2. **After a restart herdr only restores the layout, because the Claude integration isn't installed.** The saved session file holds workspaces, tabs, panes and working folders, but no Claude session IDs. The integration adds a hook that tells herdr each Claude session's ID when it starts. With it, herdr runs `claude --resume <id>` in each pane after a restart (on by default via `[session] resume_agents_on_restore`). Without it, the panes come back as plain shells.

Fix: install the Claude integration (run it in a shell tab):

```bash
# Check which integrations are installed (shows "claude: not installed" when missing)
herdr integration status

# Install the Claude integration
herdr integration install claude
```

## How to reload the Herdr config

After editing `config.toml`, apply the changes without restarting herdr or its panes:

- Inside herdr: press `F5` (bound by `reload_config = "f5"` under `[keys]`)
- From a shell:

```bash
# Optional: check the config for errors first
herdr config check

# Reload the config
herdr server reload-config
```

## How to switch panes

Default keys, pressed after the prefix `ctrl+b` (release, then press the key):

| Key         | Action                |
| ----------- | --------------------- |
| `h`         | focus pane left       |
| `j`         | focus pane down       |
| `k`         | focus pane up         |
| `l`         | focus pane right      |
| `tab`       | cycle to next pane    |
| `shift+tab` | cycle to previous pane |
| `z`         | zoom the current pane |

You can also click a pane with the mouse to focus it.

To skip the prefix, bind direct keys under `[keys]` (see [My keybindings](#my-keybindings)) and reload with `F5`:

```toml
focus_pane_left = "alt+l"
focus_pane_down = "alt+d"
focus_pane_up = "alt+u"
focus_pane_right = "alt+r"
```

## How to close the active pane

Bind a direct key under `[keys]` (see [My keybindings](#my-keybindings)) and reload with `F5`:

```toml
close_pane = "alt+x"
```

Now `alt+x` closes the active pane.

## Useful commands

```bash
# Update herdr to the latest version
herdr update

# Show the resolved config path
herdr --help

# Print the full default config (a good starting point)
herdr --default-config

# Apply config changes without restarting panes
herdr server reload-config

# Check the config for errors
herdr config check
```

Set the `HERDR_CONFIG_PATH` environment variable to use a different config file.

Main sections: `[keys]`, `[theme]`, `[ui]`, `[terminal]`, `[worktrees]`, `[remote]`, `[server]`, `[session]`.

## My keybindings

Herdr works with a config file. The file lives at:

- Linux / macOS: `~/.config/herdr/config.toml`
- Windows: `C:\Users\<user-name>\AppData\Roaming\herdr\config.toml`

```toml
# C:\Users\<YOUR_USERNAME>\AppData\Roaming\herdr\config.toml
# nano ~/.config/herdr/config.toml
onboarding = false

[ui.sound]
enabled = false

[theme]
name = "catppuccin"
auto_switch = false

[theme.custom]
panel_bg = "none"
active_row_bg = "#585b70"
selection_bg = "#3f5f9f"
surface0 = "#313244"
surface1 = "#45475a"
surface_dim = "#1e1e2e"
overlay0 = "#6c7086"
overlay1 = "#7f849c"
text = "#fff"
subtext0 = "#bac2de"
red = "#f38ba8"
green = "#a6e3a1"
yellow = "#FFFF00"
blue = "#89b4fa"
mauve = "#cba6f7"
teal = "#94e2d5"
peach = "#fab387"
accent = "#a6e3a1"

[ui]
status_indicators = "symbols"
prompt_new_tab_name = false
sidebar_width = 32
sidebar_max_width = 48

# Sidebar: which columns each row shows for agents and for spaces.
[ui.sidebar.agents]
row_gap = 0
rows = [
  ["state_icon", {token = "terminal_title_stripped", dim = false, fg = "#a0a0a0"}],
  [{token = "workspace", dim = true, bold = false, fg ="#FFFF00" }],
]

[ui.sidebar.spaces]
row_gap = 0
rows = [
  ["state_icon", {token = "workspace", dim = true, bold = false, fg ="#FFFF00" }],
  ["branch", "git_status"],
]

[ui.toast]
delivery = "herdr"

[keys]
# Tabs: alt+left/right, alt+1..9 for direct jump
previous_tab = "alt+left"
next_tab = "alt+right"
switch_tab = "alt+1..9"
new_tab = "alt+t"
close_tab = "alt+w"
rename_tab = "f2"
move_tab_previous = "alt+shift+left"
move_tab_next = "alt+shift+right"

# F5: reload this config without restarting herdr
reload_config = "f5"

# Spaces (workspaces): alt+up/down
previous_workspace = "alt+up"
next_workspace = "alt+down"
new_workspace = ["alt+shift+t", "ctrl+n"]
close_workspace = "alt+shift+w"

# Panes: move focus without the prefix
focus_pane_left = "alt+l"
focus_pane_down = "alt+d"
focus_pane_up = "alt+u"
focus_pane_right = "alt+r"

# Alt+/: split the active pane, new pane opens on the right
split_vertical = "alt+/"

# Close the active pane
close_pane = "alt+x"

# F1: jump to the target of the latest notification (e.g. an agent that finished)
open_notification_target = "f1"

# Move the active workspace up/down in the sidebar (no native key exists; uses the socket API)
# The script (see below) is in ~/.config/herdr/scripts/move-workspace.py (Linux/macOS) or %APPDATA%\herdr\scripts\move-workspace.py (Windows).
[[keys.command]]
key = "alt+shift+up"
type = "shell"
command = "python3 ~/.config/herdr/scripts/move-workspace.py up"
description = "move workspace up"

[[keys.command]]
key = "alt+shift+down"
type = "shell"
command = "python3 ~/.config/herdr/scripts/move-workspace.py down"
description = "move workspace down"


[[keys.command]]
key = "prefix+f"
type = "plugin_action"
command = "herdr-file-viewer.open-file-viewer-windows"
description = "open file viewer in split"

[[keys.command]]
key = "prefix+shift+f"
type = "plugin_action"
command = "herdr-file-viewer.open-file-viewer-tab-windows"
description = "open file viewer in tab"


```

```bash
# ~/.config/herdr/scripts/move-workspace.py
#!/usr/bin/env python3
"""Usage: move-workspace.py up|down  (moves the active workspace one place in the sidebar)."""
import json, os, socket, sys

direction = sys.argv[1] if len(sys.argv) > 1 else ""
if direction not in ("up", "down"):
    sys.exit("usage: move-workspace.py up|down")

sock_path = os.environ.get("HERDR_SOCKET_PATH") or os.path.expanduser("~/.config/herdr/herdr.sock")

def send(method, params):
    # The server closes the connection after each response: one connection per request.
    with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as s:
        s.settimeout(2)
        s.connect(sock_path)
        s.sendall((json.dumps({"id": "r", "method": method, "params": params}) + "\n").encode())
        buf = b""
        while not buf.endswith(b"\n"):
            chunk = s.recv(65536)
            if not chunk:
                break
            buf += chunk
    return json.loads(buf)

workspaces = send("workspace.list", {})["result"]["workspaces"]
ids = [w["workspace_id"] for w in workspaces]
active = os.environ.get("HERDR_ACTIVE_WORKSPACE_ID")
if active not in ids:
    active = next((w["workspace_id"] for w in workspaces if w.get("focused")), None)
if active is None:
    sys.exit("no active workspace found")

idx = ids.index(active)
if direction == "up":
    if idx == 0:
        sys.exit(0)
    target = idx - 1
else:
    if idx == len(ids) - 1:
        sys.exit(0)
    target = idx + 2  # insert_index is evaluated before the workspace is removed

r = send("workspace.move", {"workspace_id": active, "insert_index": target})
if r.get("error"):
    sys.exit(json.dumps(r["error"]))
```

## Plugin: herdr-file-viewer

[herdr-file-viewer](https://github.com/smarzban/herdr-file-viewer) is a plugin that opens a file viewer in a split or a tab inside herdr (Windows details: [windows.md](https://github.com/smarzban/herdr-file-viewer/blob/main/docs/windows.md)).

Install (on Windows herdr must be on its pre-release update channel; requires Windows PowerShell 5.1):

```bash
herdr plugin install smarzban/herdr-file-viewer
```

The shortcuts (`prefix+f` for a split, `prefix+shift+f` for a tab) are already in the `config.toml` under [My keybindings](#my-keybindings) above. They use the Windows `-windows` action IDs; on Linux/macOS drop the `-windows` suffix. Reload with `F5` after editing.

### Fix: "Markdown renderer (glow) not found; showing plain text."

The file viewer renders Markdown files with [glow](https://github.com/charmbracelet/glow). Without it, `.md` files are shown as plain text. Install it on Windows with winget:

```powershell
winget install charmbracelet.glow
```

Check the install, then restart the terminal (so `PATH` is refreshed) and reopen herdr:

```powershell
glow --version
```

## Open/edit config.toml file in Herdr in nano (or your preferred editor)

Add a `herdr-config` function to your PowerShell profile. It opens the config in nano (or your preferred editor), checks it and reloads it:

```powershell
# add the herdr-config function to your PowerShell profile (if not already present)
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force | Out-Null }

Add-Content $PROFILE @'

function herdr-config {
    $nano = if (Get-Command nano -ErrorAction SilentlyContinue) { 'nano' } else { 'C:\Program Files\Git\usr\bin\nano.exe' }
    & $nano "$env:APPDATA\herdr\config.toml"
    herdr config check
    herdr server reload-config
}
'@

. $PROFILE

# when added, you can run the following command to open the config file in Herdr:
herdr-config
```

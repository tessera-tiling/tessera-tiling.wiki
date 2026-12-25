# Troubleshooting on XFCE

[[Home]] · [[XFCE (X11)|profile-xfce-x11]] · [[CLI and diagnostics|cli-and-diagnostics]] · [[Configuration reference|configuration]] · [[Platform support|Support]]

This page is for the XFCE (X11) profile with Xfwm4. For other systems, read their profile page: [[GNOME (Wayland)|profile-gnome-wayland]], [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]], [[macOS|profile-macos]] or [[Windows|profile-windows]].

Tessera does not replace Xfwm4. It asks Xfwm4 to move, resize and focus windows. Most problems have one of these causes:

- Another program uses the shortcut.
- Xfwm4 or the application refused a request.
- The configuration tells Tessera not to tile the window.

## Collect diagnostics first

These commands do not change your session:

```sh
tessera --debug-info
tessera debug windows --include-unmanaged --redact-window-titles
```

Add `--json` to get JSON output. To get a log, stop Tessera, then run `tessera --autostart --log` in a terminal. When Tessera started without a terminal, read `$XDG_STATE_HOME/tessera/logs/tessera.log`, normally `~/.local/state/tessera/logs/tessera.log`. When the systemd user service runs Tessera, you can also run `journalctl --user -u tessera -e`.

Read [[CLI and diagnostics|cli-and-diagnostics]] for the lines of `--debug-info`. On XFCE, examine these lines first:

| Line | Expected value |
|---|---|
| `session-type` | `x11` |
| `desktop` | An XFCE desktop |
| `display` | A value that is not empty |
| `window-manager` | Xfwm4. `-` means that no window manager answered. |
| `config` | The path of `tessera.yml` and `loaded`, or `missing` if you have no file. Not `invalid`. |

### Before you share output

| Output | What it can show | What to do |
|---|---|---|
| `tessera debug windows` | Window titles | Always add `--redact-window-titles`. |
| `tessera.yml` | Application names and title patterns in your rules | Remove the rules that you do not want to show. |
| The log | Tessera does not remove personal data from the log. | Read the log before you attach it. |

## Quick checks

Run these commands in sequence. Stop at the first command that does not give the expected result.

```sh
echo "$XDG_SESSION_TYPE"                 # x11
xprop -root _NET_SUPPORTING_WM_CHECK     # Write down the window id. Then:
xprop -id <window-id> _NET_WM_NAME       # "Xfwm4"
pgrep -a tessera                         # One Tessera process only
xrandr --listmonitors                    # The monitors that you expect
tessera --debug-info                     # The config line says "loaded" or "missing"
```

Then use the shortcut of the action `reevaluate-windows`. By default it is `mod1+Z`. Tessera then examines all windows again. When the windows tile, the problem was temporary. When they do not tile, find the symptom below.

## Symptoms

### A shortcut does nothing

**Cause:** Another program uses the shortcut.

**Check:**

- Start Tessera with `--log`. Find one of these messages:
  - `shortcut collision: <chord> is already bound to <command>`: XFCE or Xfwm4 uses the shortcut.
  - `shortcut collision: <chord> is already taken by another application`: another X11 program holds the key.
- The **Shortcuts** page in Preferences also shows each conflict.
- List the XFCE shortcuts: `xfconf-query -c xfce4-keyboard-shortcuts -lv`.

**Fix:** Change one of the two shortcuts. Change the XFCE shortcut in the XFCE settings, or change the Tessera shortcut on the **Shortcuts** page. A keyboard layout switch on the same keys can also cause this problem. Run `setxkbmap -query` to see it.

### Nothing tiles

| Check | Fix |
|---|---|
| The layout is `floating`. | Use the `cycle-layout` shortcut (default `mod1+Space`), or select another layout. |
| Tiling is off. | Use the `toggle-tiling` shortcut (default `mod2+T`), or start Tessera with `--tiling-enabled`. |
| `floating-is-blacklist: false` is in `tessera.yml`. | With `false`, only the applications in the `floating` list tile. Set it to `true`, which is the default. |
| The window is small. | When **Float small windows** is on, a window floats when its width and its height are both less than `small-window-size` (default 500). Decrease the value, or turn the option off. |

### One application never tiles

Run `tessera debug windows --include-unmanaged --redact-window-titles` and find the row of the window.

| `MANAGED` | `UNMANAGED_REASON` | Cause |
|---|---|---|
| `false` | `non_tileable_type` | The window is a dock, a splash screen, the desktop or a similar type. This is the expected result. |
| `false` | `modal` | The window is a modal dialog. This is the expected result. |
| `false` | `fixed_size` | The application does not let you change the window size. This is the expected result. |
| `false` | `transient` | The window belongs to another window, for example a dialog. This is the expected result. |
| `true` | `-`, and `PLACEMENT` is `floating` | Tessera manages the window as floating. Check your floating rules and the **Float small windows** setting. |

The command does not show that you made a window float with `toggle-float` (default `mod1+T`). Use `toggle-float` again to put the window back in the layout.

To write a rule, use the `CLASS` or `INSTANCE` value of the same row. Read [[Rules|rules]].

### A window is some pixels from its position

**Cause:** The application sets size steps, a minimum size or a maximum size. Terminals, for example, change size in character cells. Xfwm4 then changes the size that Tessera asked for.

**Check:** `xprop -id <window-id> WM_NORMAL_HINTS _NET_FRAME_EXTENTS`

**Fix:** Make the application float, or decrease `window-minimum-width` and `window-minimum-height` if you set them.

### Tessera shows "Could not place …"

**Cause:** Tessera moved a window, but the window did not go to that position. Another program, for example another tiling tool, also moves the window.

**Check:** Open **About and diagnostics** in Preferences. It shows the window, the position that Tessera asked for and the position that it found. Run `pgrep -a tessera` to make sure that only one Tessera runs.

**Fix:** Stop the other tool, or make the application float. Use only one method to start Tessera at login.

### The layout is wrong after a monitor change

- Use the `reevaluate-windows` shortcut (default `mod1+Z`).
- Each workspace keeps its own layout when **Remember layout per workspace** is on. This is the default (`per-workspace-layouts: true`).

### Focus does not work as you expect

- **Focus window under pointer** in Tessera (`focus-follows-mouse`) is not the same as the focus setting of Xfwm4. Examine the Xfwm4 setting with `xfconf-query -c xfwm4 -p /general/click_to_focus`.
- The pointer moves to the focused window when **Move pointer to focused window** (`mouse-follows-focus`) is on. Turn it off on the **Mouse** page.

### Title bars are missing after Tessera was stopped by force

**Cause:** **Titlebars and borders** is set to **Hide on arranged windows** (`window-decorations: hide-tiled`). When Tessera stops correctly, it gives the title bars back. After a crash or `SIGKILL`, it cannot. Tessera keeps the original value on each window in the X11 property `_TESSERA_SAVED_MOTIF_WM_HINTS`.

**Fix:** Start Tessera again. To give the title bars back to all windows, set **Titlebars and borders** to **Keep on all windows** (`window-decorations: keep`).

### Tessera does not start

| Message or symptom | Cause | Fix |
|---|---|---|
| "this desktop session has no window-management backend" | The session is not X11, or the desktop is not XFCE. | Log in to an XFCE session on X11. |
| "the window-management backend could not be initialized" | Tessera cannot connect to the X11 display or to Xfwm4. | Examine the `display` and `window-manager` lines of `tessera --debug-info`. |
| "Tessera is already running in this session" | Another Tessera runs. | Run `pgrep -a tessera`. Use only one start method. |
| "the command-line arguments are invalid" | A flag is not valid. | Run `tessera --help`. |
| The service is `inactive (dead)` after login. | The unit needs `DISPLAY` (`ConditionEnvironment=DISPLAY`), and the user manager started before `DISPLAY` was set. | Run `systemctl --user import-environment DISPLAY XAUTHORITY` from the session start, or use **Start at login** instead. |
| The service starts again many times. | The unit has `Restart=on-failure`, a limit of 3 starts in 60 seconds and a 30-second watchdog. | Read `journalctl --user -u tessera -e`. |

Run `tessera service status` to see the state of the service.

### The interface looks wrong

The interface comes from the `ui-style` setting (default `auto`) or from `TESSERA_UI`. `TESSERA_UI` has priority. When Tessera cannot use the selected interface, it uses another one. The `ui-provider-fallback` line of `--debug-info` tells you why.

```sh
TESSERA_UI=gtk tessera --debug-info        # Plain GTK. It follows the desktop theme.
TESSERA_UI=adwaita tessera --debug-info    # libadwaita 1.5 or newer
```

When the Preferences window is 680 logical pixels wide or less, it uses a compact layout without the sidebar. You can change only the height of the window.

## Core and Pro

Tiling, the built-in layouts, rules, shortcuts, the tray and the HUD are core features. They are free. These features need [[Tessera Pro|tessera-pro]]: custom JavaScript layouts, AI agents (MCP), context profiles, window sessions, config sync and layout presets.

When a Pro command or Pro action is not licensed, Tessera shows "This feature requires Tessera Pro. Activate a license key to use it." A build without Tessera Pro shows "this build of Tessera does not include this command".

## Report a problem

Open an issue at <https://github.com/tessera-tiling/tessera-tiling/issues>. Give this information:

1. What you did, what you expected and what occurred.
2. The distribution, `xfce4-session --version`, `xfwm4 --version`, `tessera --version` and the installation method.
3. The output of `tessera --debug-info` and `tessera debug windows --include-unmanaged --redact-window-titles`. You can also use **Copy report** under **Report to share** on the **About and diagnostics** page.
4. The related part of `tessera.yml`, without private data.
5. The log lines near the problem, from `tessera --autostart --log`.
6. Whether the problem occurs again, and the keys or windows that cause it.

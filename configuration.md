# Configuration reference

[[Home]] · [[Preferences|preferences]] · [[Shortcuts|shortcuts]] · [[Rules|rules]] · [[Layouts|layouts]]

Tessera keeps its settings in one YAML file, `tessera.yml`. [[Preferences|preferences]] changes most of these settings and saves valid changes automatically. This page explains the most used keys.

The file and most keys are free core features. The keys for [[Tessera Pro|tessera-pro]] features say so. Without a license, Tessera keeps these keys in the file.

For each setting with its values, its default and its description, see [[Settings reference|settings-reference]].

## The file

| System | Path |
|---|---|
| Linux | `$XDG_CONFIG_HOME/tessera/tessera.yml`. Without `XDG_CONFIG_HOME`, the path is `~/.config/tessera/tessera.yml`. |
| macOS | `~/Library/Application Support/Tessera/tessera.yml` |
| Windows | See the list below. |

On Windows, Tessera uses the first of these folders that applies:

1. `%XDG_CONFIG_HOME%\tessera`, if `XDG_CONFIG_HOME` is set to an absolute path.
2. `%HOME%\.config\tessera`, if a `tessera.yml` file is already there.
3. `%APPDATA%\Tessera`.

If folder 1 does not apply and a `tessera.yml` file is in both folders 2 and 3, Tessera does not start. Keep one file and remove the other.

Rules for the file:

- If the file does not exist, Tessera uses the default values.
- Tessera keeps keys that it does not know. It does not remove them when it saves the file.
- Tessera can replace an invalid value with a default, limit it to the allowed range, or skip an invalid entry. It reports these issues under **Issues** on the page **About and diagnostics**. Tessera does not change the value in the file when it reads it.
- If a value has the wrong type, for example text in place of a number, Tessera cannot read the file.
- [[Custom JavaScript layouts|custom-layouts]] are in the folder `layouts` next to `tessera.yml`.

## When Tessera cannot read the file

If Tessera cannot read the file when it starts, organization stops and no window moves. [[Sync|sync]] stops too. Tessera does not change the file, and Preferences cannot change a setting until the file is correct.

Preferences shows what is wrong. If Tessera knows the line or the setting, the message names it.

1. Click **Open the file**. This item is also in the [[tray menu|tray-and-hud]].
2. Correct the file and save it. Tessera reads it again in 5 seconds or less. You do not have to restart Tessera.

To read the file immediately, click **Try again**. If you delete the file, Tessera starts with the default values.

If you make an error in the file while Tessera runs, Tessera keeps the settings that it already uses.

## Load the file again

After you edit the file, do one of these steps:

- Click **Restart Tessera** in the **Help** submenu of the [[tray menu|tray-and-hud]].
- On Linux and macOS, run `tessera service reload`. On Windows, run `tessera service restart`.
- On Linux, run `systemctl --user reload tessera`.

## Tiling and gaps

| Key | Type | Default | What it does |
|---|---|---|---|
| `tiling-enabled` | boolean | `true` | Turns automatic tiling on or off. |
| `window-max-count` | integer | `0` | The maximum number of tiled windows on each monitor. Tessera minimizes the other windows. `0` sets no limit. |
| `overflow-policy` | choice | `move-to-output` | What Tessera does with a window that does not fit: `move-to-output`, `float`, `shrink-neighbors` or `minimize`. See [[Layouts|layouts]]. |
| `overflow-hud-warning` | boolean | `false` | Shows a notice also for `shrink-neighbors`. The other policies show a notice regardless of this setting. Presentation mode suppresses all these notices. |
| `window-margins` | boolean | `false` | Puts gaps between tiled windows. |
| `window-margin-size` | integer | `0` | The size of the gaps, in pixels. |
| `smart-window-margins` | boolean | `false` | Uses the gaps only when more than one tiled window shows. |
| `smart-gaps` | choice | `off` | When the outer gaps go away automatically: `off`, `single-tiled` or `single-or-zoomed`. |
| `window-minimum-width` | integer | `0` | The minimum width of a tiled window, in pixels. `0` sets no minimum. |
| `window-minimum-height` | integer | `0` | The minimum height of a tiled window, in pixels. `0` sets no minimum. |
| `screen-padding-top`, `screen-padding-right`, `screen-padding-bottom`, `screen-padding-left` | integer | `0` | Space at each edge of the screen, in pixels. |
| `disable-padding-on-builtin-display` | boolean | `false` | Uses no screen padding on the built-in display of a laptop. |
| `ignore-menu-bar` | boolean | `false` | Ignores panels, docks and the menu bar when Tessera calculates the work area. |
| `window-decorations` | choice | `keep` | Title bars and borders of tiled windows: `keep` or `hide-tiled`. |

## Window rules

These keys are on the [[Rules|rules]] page.

| Key | Type | Default | What it does |
|---|---|---|---|
| `floating` | list | `[]` | The exceptions to the default for other windows. |
| `floating-is-blacklist` | boolean | `true` | `true`: the windows in `floating` float. `false`: only the windows in `floating` tile. |
| `float-small-windows` | boolean | `true` | Floats a window if its width and its height are both below `small-window-size`. |
| `small-window-size` | integer | `500` | The limit for `float-small-windows`, in pixels. |
| `workspace-assignments` | list | `[]` | Rules that open windows on a workspace. The first rule that matches decides. |

## Layouts and workspaces

| Key | Type | Default | What it does |
|---|---|---|---|
| `layouts` | list | `tall`, `wide`, `maximized`, `column` | The layouts in the cycle, in order. Tessera reads the old key `fullscreen` as `maximized`. |
| `active-layout` | text | empty | The layout in use. Empty means the first layout in `layouts`. Tessera writes this key. |
| `restore-layouts-on-launch` | boolean | `true` | Restores the layout of each monitor when Tessera starts. |
| `independent-layouts-per-output` | boolean | `false` | Keeps a different layout for each monitor. |
| `per-workspace-layouts` | boolean | `true` | Keeps a different layout for each workspace. |
| `layout-suggestions` | boolean | `true` | Suggests a layout for each monitor. See [[Layout suggestions|layout-suggestions]]. |
| `centered-max-width-percent` | integer | `60` | The width of one window in the `centered` layout, in percent of the area (30 to 100). |
| `adaptive-column-min-width-mm` | integer | `300` | The minimum column width of the `adaptive-columns` layout, in millimetres (150 to 800). |
| `new-windows-to-main` | boolean | `false` | Puts a new window in the main pane, not in the stack. |
| `return-windows-with-monitor` | boolean | `true` | Puts windows back in their places when a monitor comes back. See [[User guide|user-guide]]. |
| `workspace-auto-back-and-forth` | boolean | `false` | When you select the workspace that you are on, Tessera goes back to the previous workspace. |
| `presets` | map | none | Layout presets, by name. A [[Tessera Pro|tessera-pro]] feature. |
| `profiles` | list | none | Context profiles. A [[Tessera Pro|tessera-pro]] feature. See [[Context profiles|context-profiles]]. |
| `window-sessions-launch` | boolean | `true` | Starts the applications that do not run when you restore a window session. A [[Tessera Pro|tessera-pro]] feature. See [[Window sessions|window-sessions]]. |
| `tessera-output-layouts` | map | `{}` | The layout of each monitor. Tessera writes this key. |
| `tessera-workspace-layouts` | map | `{}` | The layout of each workspace. Tessera writes this key. |
| `tessera-layout-suggestions` | map | none | The suggestions that you dismissed. Tessera writes this key. |

## Names of monitors

Tessera writes a name for each monitor in its files. It uses the monitor’s reported data when available. If connected monitors report the same data, Tessera adds the port to distinguish them. It uses the port alone when the monitor reports no data.

| Name | When Tessera uses it |
|---|---|
| `del-a0b1-0012ab34` | The monitor reports its maker, its model and a serial number. |
| `boe-0a1b` | The monitor reports no serial number. All monitors of this model have the same name. |
| `del-a0b1-0012ab34-dp-1` | Two connected monitors report the same data. Each name then ends with the port. |
| `port-dp-1` | The monitor does not report its data. This is usual for a virtual screen. |

Some makers give the same serial number to many monitors. If you use two such monitors one at a time, they share their settings.

Names that an earlier version wrote, such as `DP-1`, stay valid. Tessera reads such an entry only when the file has no entry with the new name of the monitor. For two equal monitors, Tessera reads the name with the port first, then the port, and then the name that the two monitors share.

The next save writes an entry with the new name. The old entry stays in the file, but it has no more effect for that monitor. If you edit the file by hand, edit the entry with the new name.

A monitor keeps its layout when you move it to another port and its name stays the same. If `return-windows-with-monitor` is on, Tessera also returns the windows it recorded when the monitor left.

Tessera makes the name from the same data on Linux and Windows. The name of one monitor can still be different on two computers:

- Two connected monitors report the same data. The port is then a part of the name, and each system has its own names for ports.
- The monitor does not report its data. For the same HDMI port, the name can be `port-hdmi-1` on GNOME and `port-hdmi-a-1` on KDE Plasma.
- A dock or an adapter hides the data of the monitor or sends its own data.
- One of the computers is a Mac. Do not expect the same name on macOS and on another system.

## Mouse and focus

| Key | Type | Default | What it does |
|---|---|---|---|
| `focus-follows-mouse` | boolean | `false` | Gives the focus to the window below the pointer. Works on KDE Plasma, XFCE and macOS. |
| `mouse-follows-focus` | boolean | `false` | Moves the pointer to the window that gets the focus. Works on XFCE and macOS. |
| `mouse-swaps-windows` | boolean | `true` | When you drag a tiled window onto another, the two windows change positions. |
| `mouse-resizes-windows` | boolean | `true` | When you drag the edge of a tiled window, the split changes, and the neighbours follow. When this is off, the original split returns when you release the button. On KDE Plasma and GNOME, update the KWin script or the Shell extension if the switch is missing. |
| `window-resize-step` | number | `5.0` | The step of `expand-main` and `shrink-main`, in percent (1 to 100). |
| `follow-space-thrown-windows` | boolean | `true` | When you send a window to another workspace, the focus goes with it. |
| `follow-monitor-thrown-windows` | boolean | `false` | When you send a window to another monitor, the focus goes with it. |

## Notices, look and language

See [[Tray and HUD|tray-and-hud]].

| Key | Type | Default | What it does |
|---|---|---|---|
| `notification-style` | choice | `system` | How Tessera shows notices: `system` or `hud`. |
| `hud-duration-ms` | integer | `1200` | How long the on-screen notice shows, in milliseconds (600 to 5000). |
| `enables-layout-hud` | boolean | `true` | Shows a notice when the layout changes. |
| `enables-layout-hud-on-space-change` | boolean | `true` | Shows a notice when you change the workspace. |
| `enables-window-count-hud` | boolean | `false` | Shows the number of windows in the layout notice. |
| `hide-menu-bar-icon` | boolean | `false` | Hides the tray icon or the menu bar icon. |
| `theme` | choice | `auto` | The appearance of Preferences: `auto`, `light` or `dark`. |
| `accent-follow` | boolean | `true` | Uses the accent color of the system. |
| `accent-color` | text | empty | Your accent color as `#rrggbb`. Tessera uses it when `accent-follow` is `false`. |
| `ui-style` | choice | `auto` | The look of the interface: `auto`, `gtk`, `adwaita`, `qt`, `appkit`, `winui` or `iced`. The change applies at the next start. The variable `TESSERA_UI` overrides it. |
| `language` | text | `auto` | The language of the interface: `auto`, `en`, `pt-BR`, `es`, `fr`, `de`, `it`, `ru`, `zh-CN`, `ja` or `ko`. |
| `debug-layout-info` | boolean | `false` | Writes more layout data to the log. |
| `notify-new-version` | boolean | `false` | Looks for a new version once a day. See [[Upgrading|upgrading]]. |

Tessera selects the language in this order: the variable `TESSERA_LANG`, the key `language`, the system language, English.

## AI agents

These keys are for the MCP server. The server is a [[Tessera Pro|tessera-pro]] feature. See [[AI agents|ai-agents]].

| Key | Type | Default | What it does |
|---|---|---|---|
| `mcp-enabled` | boolean | `false` | Lets agents connect. |
| `mcp-mode` | choice | `read-only` | `read-only` lets agents read the state. `control` also lets them move windows and change layouts. |
| `mcp-allowed-tools` | list | `[]` | The tools that agents can use. An empty list allows all tools of the mode. |

## Sync

`sync-local-keys` is a list of keys that [[sync|sync]], a [[Tessera Pro|tessera-pro]] feature, does not copy to other computers.

## Shortcuts

The keys `mod1` to `mod4` set the modifier groups. Each action key, for example `cycle-layout`, takes `{ mod: mod1, key: space }`, or `false` to turn off the shortcut.

```yaml
mod1: [option, shift]
mod2: [option, shift, control]

cycle-layout:
  mod: mod1
  key: space
swap-screen-1: false
```

See [[Shortcuts|shortcuts]] for the list of actions, the default shortcuts and the key names.

# Shortcuts

[[Home]] · [[Preferences|preferences]] · [[Configuration reference|configuration]] · [[CLI and diagnostics|cli-and-diagnostics]]

Almost every Tessera action can have a keyboard shortcut. This page lists the actions and their default keys. It also tells you how to change, disable and troubleshoot a shortcut. For each action of this version, see [[Shortcuts reference|shortcuts-reference]].

Shortcuts are a free core feature. The actions for custom layouts (`command1` to `command4`) need [[Tessera Pro|tessera-pro]].

![The Shortcuts page of Preferences](images/screenshots/xfce-x11/light/preferences-shortcuts.png)

*The Shortcuts page of Preferences on XFCE (X11), light theme.*

## See your shortcuts on the screen

Press mod1+/ to show your shortcuts on top of your windows. This is Alt+Shift+/ on Linux and Windows, and Option+Shift+/ on macOS. No window moves. You can also use one of these ways:

- Select **Shortcuts on screen** in the [[tray menu|tray-and-hud]].
- Click **Shortcut guide** on the **Shortcuts** page of Preferences.
- Run `tessera do show-shortcuts`.

The panel puts the main actions in groups by the keys that you hold. It shows only actions that have a shortcut without a conflict. The layout in use has a mark.

To close the panel, press Esc, press mod1+/ again or click outside the panel. Another Tessera shortcut also closes it and does its action. Click **Change shortcuts…** to open the **Shortcuts** page.

To copy the shortcuts of the **Shortcuts** page as Markdown text, click **Copy Markdown** there.

## Base combinations

A shortcut is a base combination plus one key. Tessera has four base combinations. The configuration file calls them `mod1` to `mod4`.

| Base | Default on Linux and Windows | Default on macOS |
|---|---|---|
| `mod1` | Alt+Shift | Option+Shift |
| `mod2` | Alt+Shift+Ctrl | Option+Shift+Control |
| `mod3` | Not set | Not set |
| `mod4` | Not set | Not set |

In `tessera.yml`, a base is a list of modifiers. The modifier names are `shift`, `ctrl` (or `control`), `alt` (or `option`) and `super` (or `command`, or `meta`). Case is not important.

A change to a base changes each shortcut that uses that base.

## Actions with a default shortcut

| Action id | Name in Preferences | Default |
|---|---|---|
| `cycle-layout` | Cycle layout forward | mod1+Space |
| `cycle-layout-backward` | Cycle layout backward | mod2+Space |
| `select-tall-layout` | Use Main on left | mod1+A |
| `select-wide-layout` | Use Main on top | mod1+S |
| `select-maximized-layout` | Use Maximized | mod1+D |
| `select-column-layout` | Use Columns | mod1+F |
| `shrink-main` | Shrink main pane | mod1+H |
| `expand-main` | Expand main pane | mod1+L |
| `increase-main` | More windows in the main pane | mod1+, |
| `decrease-main` | Fewer windows in the main pane | mod1+. |
| `focus-ccw` | Focus previous window | mod1+J |
| `focus-cw` | Focus next window | mod1+K |
| `focus-main` | Focus main window | mod1+M |
| `swap-ccw` | Swap with previous window | mod2+J |
| `swap-cw` | Swap with next window | mod2+K |
| `swap-main` | Swap with main window | mod1+Enter |
| `focus-screen-ccw` | Focus previous monitor | mod1+P |
| `focus-screen-cw` | Focus next monitor | mod1+N |
| `swap-screen-ccw` | Move window to previous monitor | mod2+H |
| `swap-screen-cw` | Move window to next monitor | mod2+L |
| `throw-space-left` | Move window to workspace on the left | mod2+B |
| `throw-space-right` | Move window to workspace on the right | mod2+F |
| `toggle-float` | Float or organize the window | mod1+T |
| `toggle-tiling` | Enable or disable window organization | mod2+T |
| `reevaluate-windows` | Reorganize windows now | mod1+Z |
| `display-current-layout` | Show current layout | mod1+I |
| `show-shortcuts` | Show the shortcuts on screen | mod1+/ |
| `toggle-focus-follows-mouse` | Toggle “activate the window under the pointer” | mod2+X |
| `relaunch-controller` | Relaunch Tessera | mod2+Z |
| `focus-screen-1` to `focus-screen-5` | Focus monitor 1 to 5 | mod1+W, E, R, Q, G |
| `throw-screen-1` to `throw-screen-5` | Move window to monitor 1 to 5 | mod2+W, E, Y, Q, G |
| `throw-space-1` to `throw-space-10` | Move window to workspace 1 to 10 | mod2+1 to mod2+9, then mod2+0 |

`throw-screen-3` uses Y and not R, because GNOME uses Alt+Shift+Ctrl+R for screen recording.

## Actions without a default shortcut

You can give each of these actions a shortcut.

| Action id | Name in Preferences |
|---|---|
| `enable-tiling` | Enable window organization |
| `disable-tiling` | Disable window organization |
| `restore-window-positions` | Stop arranging and put windows back |
| `toggle-new-windows-to-main` | Open new windows in the main pane |
| `increase-window-max-count` | Increase maximum window count |
| `decrease-window-max-count` | Decrease maximum window count |
| `toggle-zoom-focused` | Toggle zoom for focused window |
| `assign-scratchpad` | Assign focused window to scratchpad |
| `toggle-scratchpad` | Toggle scratchpad window |
| `focus-left`, `focus-right`, `focus-up`, `focus-down` | Focus window to the left, to the right, above, below |
| `swap-left`, `swap-right`, `swap-up`, `swap-down` | Swap focused window left, right, up, down |
| `focus-previous-window` | Focus previous window |
| `select-previous-workspace` | Switch to previous workspace |
| `toggle-presentation-mode` | Toggle presentation mode |
| `equalize-splits` | Equalize splits |
| `flip-bsp-split` | Flip BSP split |
| `focus-mru-back` | Focus previous recent window |
| `focus-next-same-app`, `focus-prev-same-app` | Focus next window of same app, Focus previous window of same app |
| `save-focused-window-rule` | Save rule for focused window |
| `throw-space-11` to `throw-space-16` | Move window to workspace 11 to 16 |
| `swap-screen-1` to `swap-screen-5` | The same action as `throw-screen-1` to `throw-screen-5` |
| `command1` to `command4` | Custom layout command 1 to 4. Needs [[Tessera Pro|tessera-pro]]. See [[Custom JavaScript layouts|custom-layouts]]. |

Only the layouts `tall`, `wide`, `maximized` and `column` can have a shortcut of their own. For another [[layout|layouts]], use the cycle or the [[tray menu|tray-and-hud]].

The Shortcuts page of Preferences does not show all these actions. To set a shortcut for an action that has no row, edit `tessera.yml`.

The action `toggle-sticky` (Toggle sticky for focused window) has no shortcut. `tessera.yml` does not accept a shortcut for it.

Workspace actions show on the Shortcuts page only when the system lets Tessera move windows between workspaces.

To run an action one time from a terminal, use `tessera do <action>`. This command does not work on macOS. See [[CLI and diagnostics|cli-and-diagnostics]].

## Change a shortcut in Preferences

Open **Preferences** > **Shortcuts**.

- Use the filter buttons to show fewer rows. **Main** shows the most used actions. The group buttons (**Layouts**, **Windows**, **Monitors**, **Workspaces**, **Session**) show one group. **All** shows each row. **Conflicts** shows only the shortcuts that have a problem.
- Type in **Search shortcut** to find an action by its name or by its keys. The search ignores the filter.
- To change a shortcut, click **Change** on its row. Then press the new combination. Press Esc to cancel.
- To remove a shortcut, open **More…** on its row and choose **Disable**. Tessera writes `false` for the action in `tessera.yml`. On Linux and Windows, you can still run the action with `tessera do <action>`.
- To go back to the built-in shortcut, choose **Restore default** in the same menu.
- To change a base, open **Base combinations**. Select the modifier keys for each base. Each base shows how many shortcuts use it.

Preferences refuses these changes:

- A combination that another Tessera action uses.
- A combination with no Ctrl, Alt or Super for a key that types text.
- A base with only Shift.
- An empty base that shortcuts still use.

## Set shortcuts in `tessera.yml`

A shortcut is a map with `mod` and `key`. The value `false` disables the shortcut. Write a digit in quotes, for example `"1"`.

This example moves the two default bases away from Alt+Shift. Many Linux desktops use Alt+Shift to change the keyboard layout. The example also uses `mod3` for a layout and `mod4` for a custom layout command.

```yaml
mod1: [super, alt]
mod2: [super, alt, shift]
mod3: [ctrl, super]
mod4: [ctrl, alt, super]

select-tall-layout:
  mod: mod3
  key: b

command1:
  mod: mod4
  key: "1"

throw-space-left:
  mod: mod2
  key: bracketleft

relaunch-controller: false
```

Key names include letters, digits, `space`, `enter`, `comma`, `period`, `minus`, `equal` and `bracketleft`.

## When a shortcut does not work

The **Conflicts** filter and the text below each row tell you the cause. On KDE Plasma and macOS, Tessera does not know when another application holds a combination. The page then shows no conflict. If a shortcut does not work there, choose a different combination.

| Message | What to do |
|---|---|
| Already used by … | Another Tessera action or another application uses the combination. Choose a different key, or change the base. |
| Another application already holds this combination, so it does not work. | Choose a different combination, or remove it from the other application. On XFCE, see [[Troubleshooting XFCE|troubleshooting-xfce]]. |
| macOS reserves this combination for a system shortcut, so it does not work. | Choose a different combination, or disable the system shortcut in System Settings. |
| This key is missing from the current keyboard layout, so the shortcut does not work. | Choose a key that your keyboard layout has. |
| The system does not recognize this key, so the shortcut does not work. | Choose a different key. |
| This key types text, so GNOME does not allow it as a global shortcut without Ctrl, Alt or Super. | Add Ctrl, Alt or Super to the base. The entry stays in the configuration. |
| The shortcuts are not registered with the desktop, so conflicts could not be checked and the combinations may not work. | Check the window manager integration on **About and diagnostics**. |

The **Issues** card on **About and diagnostics** also lists shortcut conflicts.

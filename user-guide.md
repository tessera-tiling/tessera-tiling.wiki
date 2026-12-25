# User guide

[[Home]] · [[Installation and channels|install]] · [[Preferences|preferences]] · [[Layouts|layouts]] · [[Shortcuts|shortcuts]] · [[Platform support|Support]]

This page is an overview of the daily use of Tessera. Each section links to the page that gives the full data.

## What Tessera does

Tessera arranges your windows in a layout. It does not replace your window manager. Tessera calculates where each window goes. Then it tells your window manager or desktop to move and resize the windows. Your system continues to draw the title bars, to control `Alt+Tab` and to own the workspaces.

## Free core and Tessera Pro

The free core has all the functions on this page: layouts, rules, shortcuts, monitors and workspaces, the tray menu, Preferences and the diagnostics.

[[Tessera Pro|tessera-pro]] adds these features:

- [[Custom JavaScript layouts|custom-layouts]].
- Layout presets.
- [[AI agents|ai-agents]].
- [[Context profiles|context-profiles]].
- [[Window sessions|window-sessions]].
- [[Sync|sync]].

## The first start

1. Read "Before the first start" on [[Installation and channels|install]] for your system.
2. Run `tessera --debug-info`. Make sure that the report shows your session and your monitors. See [[CLI and diagnostics|cli-and-diagnostics]].
3. Start Tessera from the application menu, or run `tessera --preferences`. On GNOME, use the command, because the application menu does not show Tessera.
4. On a new installation, follow the welcome steps for your system. Tessera moves no window before you click **Arrange my windows**.
5. To start Tessera when you log in, see [[Start at login|start-at-login]].

## Layouts

Tessera has 20 built-in layouts. Your cycle is the list of layouts that the cycle shortcut uses. Change the cycle on the **Layouts** page of [[Preferences|preferences]]. See [[Layouts|layouts]].

Some default shortcuts:

| Action | Default |
|---|---|
| Cycle layout forward | mod1+Space |
| Cycle layout backward | mod2+Space |
| Shrink or expand the main pane | mod1+H, mod1+L |
| Focus the next or previous window | mod1+K, mod1+J |
| Float or organize the window | mod1+T |
| Reorganize windows now | mod1+Z |
| Show current layout | mod1+I |

`mod1` is Alt+Shift and `mod2` is Alt+Shift+Ctrl. On macOS, `mod1` is Option+Shift and `mod2` is Option+Shift+Control. See [[Shortcuts|shortcuts]] for all actions.

Tessera can also suggest a layout for each monitor. See [[Layout suggestions|layout-suggestions]].

## Floating windows and rules

A floating window keeps its position and size. It has no place in the layout, so it can cover other windows.

- To float one window, press mod1+T. Press it again to put the window back in the layout.
- To stop all organization, press mod2+T, or clear **Arrange windows** in the tray menu.
- To float an application each time it opens, make a rule. See [[Rules|rules]].

## Monitors and workspaces

Tessera arranges each monitor in its usable area, without the panels and docks. On GNOME, KDE Plasma and XFCE, each workspace can have its own layout, and rules can open an application on a workspace. See [[Rules|rules]] and [[Configuration reference|configuration]].

### When a monitor comes back

Tessera remembers the places of your windows for each set of connected monitors. When you connect a monitor again, Tessera waits until the set of monitors is the same for two seconds. Then it puts the windows that are still open back on their monitors, in their places.

- On GNOME, KDE Plasma and Xfce, a window also goes back to its workspace.
- On macOS, a window stays on its Space. On Windows, it stays on its virtual desktop.
- A window that you opened after you disconnected the monitor stays where it is.

To turn this off, open **Areas and windows** in Preferences and turn off **Bring windows back when a monitor returns** in the section **Monitors**. The key is `return-windows-with-monitor`.

## Settings

[[Preferences|preferences]] has all settings. To find a setting, use the **Search** field or press **Ctrl+K** (**Command+K** on macOS). On KDE Plasma, widen Preferences to show the search field. Preferences writes each valid change to `tessera.yml` immediately. See [[Configuration reference|configuration]] for the keys and the file paths.

## The tray menu and notices

The tray icon gives the state, the layout menu and the **Help** submenu. See [[Tray and HUD|tray-and-hud]].

## Problems

1. Read the [[FAQ|faq]].
2. Run `tessera --debug-info`, or click **Copy report** in **Help > Report to share** on the **About and diagnostics** page.
3. Read the page for your system. See [[Platform support|Support]].
4. Report the problem as described on [[Platform support|Support]].

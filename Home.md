# Tessera documentation

[[Installation and channels|install]] · [[User guide|user-guide]] · [[Platform support|Support]] · [[FAQ|faq]] · [[Tessera Pro|tessera-pro]]

![Tessera logo](images/app.tesseratiling.Tessera.svg)

## What Tessera is

Tessera arranges your windows in layouts. It works with the window manager that you use. It does not replace it. Tessera calculates where each window goes. Then it tells your window manager or desktop to move and resize the windows.

Tessera has a tray icon and a Preferences window. It works on XFCE (X11), macOS and Windows 11. GNOME (Wayland) and KDE Plasma (Wayland) are experimental. See [[Platform support|Support]].

## Free core and Tessera Pro

The free core has these features:

- 20 built-in [[layouts|layouts]] and [[layout suggestions|layout-suggestions]]
- [[Rules|rules]] for floating windows and workspaces
- [[Shortcuts|shortcuts]] that you can change
- [[Preferences|preferences]] with search, the [[tray menu and notices|tray-and-hud]] and a [[YAML configuration file|configuration]]
- [[Command line and diagnostics|cli-and-diagnostics]]

[[Tessera Pro|tessera-pro]] adds these features, for one payment:

- [[Custom JavaScript layouts|custom-layouts]]
- Layout presets
- [[AI agents|ai-agents]] through an MCP server (Linux and macOS)
- [[Context profiles|context-profiles]]
- [[Window sessions|window-sessions]]
- [[Sync|sync]] between computers

![Layouts page, GNOME (Wayland), light theme](images/screenshots/gnome-wayland/light/preferences-layouts.png)

![Tray menu on macOS, light theme](images/screenshots/macos/light/tray-menu.png)

## Start here

- [[Installation and channels|install]]: download, install and check Tessera.
- [[User guide|user-guide]]: an overview of the daily use.
- [[Start at login|start-at-login]]: start Tessera when you log in.
- [[Upgrading|upgrading]]: update Tessera.

## Configure Tessera

- [[Preferences|preferences]]: the pages of the settings window.
- [[Layouts|layouts]]: the 20 built-in layouts.
- [[Layout suggestions|layout-suggestions]]: a layout for the shape of each monitor.
- [[Rules|rules]]: what Tessera does with a window when it opens.
- [[Shortcuts|shortcuts]]: the actions and their keys.
- [[Tray and HUD|tray-and-hud]]: the tray menu and the notices.
- [[Configuration reference|configuration]]: the keys of `tessera.yml`.

## Tessera Pro

- [[Tessera Pro|tessera-pro]]: buy, activate and recover a key.
- [[Custom JavaScript layouts|custom-layouts]]: write your own layouts.
- [[AI agents|ai-agents]]: let an AI agent read or arrange windows.
- [[Context profiles|context-profiles]]: change settings for a monitor, a time, an application or a network.
- [[Window sessions|window-sessions]]: save and restore your windows.
- [[Sync|sync]]: the same settings on more than one computer.

## Your system

- [[XFCE (X11)|profile-xfce-x11]]
- [[GNOME (Wayland)|profile-gnome-wayland]]
- [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]]
- [[macOS|profile-macos]]
- [[Windows|profile-windows]]

## Problems

- [[FAQ|faq]]: short answers.
- [[CLI and diagnostics|cli-and-diagnostics]]: `tessera --debug-info` and the other commands.
- [[Troubleshooting XFCE|troubleshooting-xfce]]: problems on XFCE.
- [[Platform support|Support]]: report a problem.
- [[Comparison|comparison]]: Tessera and other tiling tools.

## Contribute

- [[Architecture|architecture]]
- [[UI architecture|ui-architecture]]
- [[Development|development]]
- [[Adding a backend|adding-a-backend]]

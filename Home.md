# Tessera documentation

[[Installation and channels|install]] · [[User guide|user-guide]] · [[Platform support|Support]] · [[FAQ|faq]] · [[Tessera Pro|tessera-pro]]

![Tessera logo](images/app.tesseratiling.Tessera.svg)

## What Tessera is

Tessera arranges your windows in layouts. It works with the window manager that you use. It does not replace it. Tessera calculates where each window goes. Then it tells your window manager or desktop to move and resize the windows.

Tessera has a tray icon and a Preferences window. It works on XFCE (X11), GNOME (Wayland), KDE Plasma (Wayland), macOS and Windows 11. See [[Platform support|Support]].

## Free core and Tessera Pro

The free core has these features:

- 20 built-in [[layouts|layouts]] and [[layout suggestions|layout-suggestions]].
- [[Rules|rules]] for floating windows and workspaces.
- [[Shortcuts|shortcuts]] that you can change.
- The [[Preferences|preferences]] window with search, the [[tray menu and notices|tray-and-hud]] and a [[YAML configuration file|configuration]].
- [[Command line and diagnostics|cli-and-diagnostics]].

[[Tessera Pro|tessera-pro]] adds these features, for one payment:

- [[Custom JavaScript layouts|custom-layouts]].
- Layout presets.
- [[AI agents|ai-agents]] through an MCP server.
- [[Context profiles|context-profiles]].
- [[Window sessions|window-sessions]].
- [[Sync|sync]] between computers.

![Layouts page, GNOME (Wayland), light theme](images/screenshots/gnome-wayland/light/preferences-layouts.png)

![Tray menu on macOS, light theme](images/screenshots/macos/light/tray-menu.png)

## Start here

- [[Installation and channels|install]]: Download, install and check Tessera.
- [[User guide|user-guide]]: An overview of the daily use.
- [[Start at login|start-at-login]]: Start Tessera when you log in.
- [[Upgrading|upgrading]]: Update Tessera.

## Configure Tessera

- [[Preferences|preferences]]: The pages of the settings window.
- [[Layouts|layouts]]: The 20 built-in layouts.
- [[Layout suggestions|layout-suggestions]]: A layout for the shape of each monitor.
- [[Rules|rules]]: What Tessera does with a window when it opens.
- [[Shortcuts|shortcuts]]: The actions and their keys.
- [[Tray and HUD|tray-and-hud]]: The tray menu and the notices.
- [[Accessibility|accessibility]]: Keyboard, screen reader, contrast and motion.
- [[Configuration reference|configuration]]: The keys of `tessera.yml`.

## Tessera Pro

- [[Tessera Pro|tessera-pro]]: Buy, activate and recover a key.
- [[Custom JavaScript layouts|custom-layouts]]: Write your own layouts.
- [[AI agents|ai-agents]]: Let an AI agent read or arrange windows.
- [[Context profiles|context-profiles]]: Change settings for a monitor, a time, an application or a network.
- [[Window sessions|window-sessions]]: Save and restore your windows.
- [[Sync|sync]]: The same settings on more than one computer.

## Your system

- [[XFCE (X11)|profile-xfce-x11]]
- [[GNOME (Wayland)|profile-gnome-wayland]]
- [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]]
- [[macOS|profile-macos]]
- [[Windows|profile-windows]]

## Problems

- [[FAQ|faq]]: Short answers.
- [[CLI and diagnostics|cli-and-diagnostics]]: `tessera --debug-info` and the other commands.
- [[Troubleshooting XFCE|troubleshooting-xfce]]: Problems on XFCE.
- [[Platform support|Support]]: Report a problem.
- [[Comparison|comparison]]: Tessera and other tiling tools.

## Contribute

- [[Architecture|architecture]]
- [[UI architecture|ui-architecture]]
- [[Development|development]]
- [[Adding a backend|adding-a-backend]]

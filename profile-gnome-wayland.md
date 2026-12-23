# GNOME (Wayland)

[[Home]] · [[Installation and channels|install]] · [[Platform support|Support]] · [[CLI and diagnostics|cli-and-diagnostics]]

This page describes the `gnome-wayland` profile: Linux with GNOME Shell on Wayland.

> **Verified.** The GNOME backend is verified. It needs the Tessera GNOME Shell extension, which you install yourself.

## What you need

| Item | Value |
|---|---|
| System | Linux with a GNOME session |
| Session | Wayland |
| GNOME Shell | Version 51. The extension declares only this version. |
| Integration | The Tessera extension for GNOME Shell. You install it with a command. |
| Interface package | `tessera-ui-gtk`, with GTK 4.18 or newer and libadwaita 1.5 or newer |

## How Tessera works with GNOME Shell

On Wayland, GNOME does not let a program move the windows of other programs. For this reason, Tessera ships a GNOME Shell extension with the id `tessera-integration@tesseratiling.app`. The extension does these tasks for Tessera:

- It lists, focuses, moves and resizes windows.
- It registers the global shortcuts of Tessera in the Shell.
- It draws the panel indicator of Tessera, with the layout thumbnail and the menu.

Tessera connects to the extension through the socket `$XDG_RUNTIME_DIR/tessera-gnome.sock`. Only your user can open this socket. The extension accepts one controller at a time. It accepts only a `tessera` program from a known path, for example `/usr/bin/tessera`. It sends window titles only when Tessera asks for them.

The backend id is `gnome_wayland`. The configuration also accepts the aliases `gnome` and `mutter`.

## Install the extension

Tessera does not install or change a GNOME Shell extension without your consent. Each command below asks before it makes a change. Add `--yes` to answer yes automatically.

```sh
tessera gnome-extension status    # Is the extension installed, and does it match this build?
tessera gnome-extension install   # Installs the extension and asks GNOME to enable it.
tessera gnome-extension remove    # Disables the extension and deletes its files.
```

1. Run `tessera gnome-extension install`.
2. Log out, then log in again. GNOME then loads the extension.
3. Start Tessera.

If GNOME did not load the extension, the command tells you to log out and log in again. It then shows the command `gnome-extensions enable tessera-integration@tesseratiling.app`.

When the extension is not installed, Tessera does not tile. It tells you that the integration is absent and how to install it.

## User interface

On GNOME, Tessera opens the libadwaita interface. The interface comes from the `tessera-ui-gtk` package.

## What this profile does not do

- It does not run in a GNOME session on X11. No Tessera backend serves that session.
- Tessera cannot set **Start at login** from inside the Flatpak sandbox.

## Core and Pro

Tiling, the built-in layouts, rules, shortcuts, the tray and the HUD are core features. They are free. These features need [[Tessera Pro|tessera-pro]]: custom JavaScript layouts, AI agents (MCP), context profiles, window sessions, config sync, layout presets, and the license and its seats.

## Where files are

| What | Where |
|---|---|
| Configuration | `$XDG_CONFIG_HOME/tessera/tessera.yml`. When `XDG_CONFIG_HOME` is not set: `~/.config/tessera/tessera.yml`. |
| Extension | `$XDG_DATA_HOME/gnome-shell/extensions/tessera-integration@tesseratiling.app/`, usually under `~/.local/share` |
| Log | `~/.local/state/tessera/logs/tessera.log`. In a terminal, Tessera writes the log only to the terminal. When the systemd user service runs Tessera, you can also read the messages with `journalctl --user -u tessera`. |

## Problems

- `tessera gnome-extension status` says that the installed extension differs from this build. Run `tessera gnome-extension install` to update it.
- The extension is installed, but Tessera does not tile. Log out and log in again, then start Tessera.
- Run `tessera --debug-info` and read the `backend-status` line before you report a problem.

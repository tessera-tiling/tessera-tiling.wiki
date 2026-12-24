# KDE Plasma (Wayland)

[[Home]] · [[Installation and channels|install]] · [[Platform support|Support]] · [[CLI and diagnostics|cli-and-diagnostics]] · [[GNOME (Wayland)|profile-gnome-wayland]]

This page describes the `plasma-wayland` profile: Linux with KDE Plasma on Wayland and the KWin compositor.

> **Verified.** The KWin backend is verified. It needs the Tessera KWin script, which Tessera installs with your consent.

## What you need

| Item | Value |
|---|---|
| System | Linux with a Plasma 6 session |
| Session | Wayland. Plasma 6.8 has no X11 session. |
| Compositor | KWin. Tessera was tested with KWin 6.8.2. |
| Integration | The Tessera KWin script. Tessera installs it with your consent. |
| Interface package | `tessera-ui-qt`, with Qt 6.8 or newer and Kirigami 6.13 or newer. You do not need the GTK package. |

## How Tessera works with KWin

KWin runs a small script with the id `tessera-kwin-wayland`. The script talks to Tessera on your session D-Bus, through the name `app.tesseratiling.Tessera.KWin`. The script opens no listening socket.

The script can do only a fixed set of operations:

- Move and resize a window.
- Focus a window.
- Set the state of a window.
- Activate a workspace.
- Move a window to a workspace.
- Remove or restore the border of a window.

The script cannot run other JavaScript code, start programs or open files.

Tessera opens a session only with the D-Bus connection that owns `org.kde.KWin`. That process must run `/usr/bin/kwin_wayland` as your user. Tessera refuses all other callers.

The backend id is `kwin_wayland`. The configuration also accepts the aliases `kwin`, `kde` and `plasma`.

## Install the script

Tessera does not install or enable a KWin script without your consent. The package does not install the script, because the script belongs to your user.

1. Start Tessera.
2. Click **Install…** in the window **Welcome to Tessera**. If this window does not open, the button is on the page **Areas and windows** of [[Preferences|preferences]].
3. Click **Install** to confirm. Tessera writes the script in your home folder and turns it on in KWin. You do not need to log out.

If KWin does not turn the script on, turn it on in **System Settings**, on the page **KWin Scripts**.

After an update of Tessera, click **Update…** on the page **About and diagnostics**.

Before you uninstall Tessera, click **Remove…** on the same page. This turns the script off and deletes its files.

You can also use commands. Each command below asks before it makes a change. Add `--yes` to answer yes automatically.

```sh
tessera kwin-script status    # Is the script installed, and does it match this build?
tessera kwin-script install   # Installs the script for your user.
tessera kwin-script remove    # Deletes the script.
```

When the script is not installed, Tessera does not tile. It tells you that the integration is missing and how to install it. When the script starts, Tessera connects to it.

## User interface

On Plasma, Tessera opens the Qt interface. The interface comes from the `tessera-ui-qt` package.

## Limits

- A KWin script cannot prove its identity to Tessera. Another program of your user can take the D-Bus name `app.tesseratiling.Tessera.KWin` when Tessera does not hold it. Tessera keeps the name while it runs, and it reports at start when another process owns the name.
- Tessera cannot set **Start at login** from inside the Flatpak sandbox.

## Core and Pro

Tiling, the built-in layouts, rules, shortcuts, the tray and the HUD are core features. They are free. These features need [[Tessera Pro|tessera-pro]]: custom JavaScript layouts, AI agents (MCP), context profiles, window sessions, config sync, layout presets, and the license and its seats.

## Where files are

| What | Where |
|---|---|
| Configuration | `$XDG_CONFIG_HOME/tessera/tessera.yml`. When `XDG_CONFIG_HOME` is not set: `~/.config/tessera/tessera.yml`. |
| KWin script | `$XDG_DATA_HOME/kwin/scripts/tessera-kwin-wayland/`, usually under `~/.local/share` |
| Log | `$XDG_STATE_HOME/tessera/logs/tessera.log`, usually under `~/.local/state`. In a terminal, Tessera writes the log only to the terminal. When the systemd user service runs Tessera, you can also read the messages with `journalctl --user -u tessera`. |

## Problems

- Tessera says "The KDE Plasma integration is missing". Click **Install…** next to this message, or run `tessera kwin-script install`.
- Tessera says that the installed script differs from the shipped script. Run `tessera kwin-script install` again.
- Run `tessera --debug-info` before you report a problem.

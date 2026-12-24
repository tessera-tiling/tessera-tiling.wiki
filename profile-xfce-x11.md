# XFCE (X11)

[[Home]] · [[Installation and channels|install]] · [[Platform support|Support]] · [[Troubleshooting XFCE|troubleshooting-xfce]] · [[CLI and diagnostics|cli-and-diagnostics]]

This page describes the `xfce-x11` profile: Linux with an XFCE session on X11 and the Xfwm4 window manager. The Tessera backend for this profile is verified, not experimental.

## What you need

| Item | Value |
|---|---|
| System | Linux with an XFCE session |
| Session | X11. The command `echo "$XDG_SESSION_TYPE"` prints `x11`. |
| Window manager | Xfwm4. Tessera follows the shortcut behavior of Xfwm4 4.20.0. |
| Monitors | X11 with XRandR |
| Interface package | `tessera-ui-gtk`, with GTK 4.18 or newer. The Adwaita style also needs libadwaita 1.5 or newer. |

Read [[Installation and channels|install]] for the installation steps.

## How Tessera works with Xfwm4

Xfwm4 stays your window manager. Tessera does not replace it and does not write its configuration.

- Tessera reads and changes windows through the EWMH protocol of X11.
- Tessera reads monitors through XRandR.
- Tessera registers its global shortcuts on the X11 root window, as Xfwm4 does.

The backend id is `xfwm4`. The configuration also accepts the aliases `x11`, `xfce` and `xfwm`.

Tessera selects this backend when the session is X11 and the desktop is XFCE or has no name. Each operation of the backend is reported separately. Run `tessera --debug-info` and read the `capabilities` and `unavailable-operations` lines.

## User interface

On XFCE, Tessera opens the plain GTK interface. Plain GTK follows the GTK theme of your desktop. To use the libadwaita interface, set **Preferences style** on the **Application** page to **Adwaita**, or start Tessera with `TESSERA_UI=adwaita`. Both interfaces come from the `tessera-ui-gtk` package.

## No consent step

This profile needs no compositor extension and no permission grant.

## What this profile does not do

- It does not run in a Wayland session. For Wayland, use the [[GNOME (Wayland)|profile-gnome-wayland]] or [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]] profile.
- It does not take a shortcut that XFCE or Xfwm4 already uses. Tessera reports the conflict, and XFCE keeps the shortcut.
- It does not run a custom JavaScript layout without a sandbox. Custom layouts are a [[Tessera Pro|tessera-pro]] feature. They need Linux 5.13 or newer with Landlock enabled.

## Core and Pro

Tiling, the built-in layouts, rules, shortcuts, the tray and the HUD are core features. They are free. These features need [[Tessera Pro|tessera-pro]]: custom JavaScript layouts, AI agents (MCP), context profiles, window sessions, config sync, layout presets, and the license and its seats.

## Where files are

| What | Where |
|---|---|
| Configuration | `$XDG_CONFIG_HOME/tessera/tessera.yml`. When `XDG_CONFIG_HOME` is not set: `~/.config/tessera/tessera.yml`. |
| Custom layouts | The `layouts` folder next to `tessera.yml` |
| Log | `$XDG_STATE_HOME/tessera/logs/tessera.log`, usually under `~/.local/state`. In a terminal, Tessera writes the log only to the terminal. When the systemd user service runs Tessera, you can also read them with `journalctl --user -u tessera`. |
| UI plugins | `/usr/lib/tessera` |

## Problems

Read [[Troubleshooting XFCE|troubleshooting-xfce]] for problems with shortcuts, focus and window decorations. Run `tessera --debug-info` before you report a problem.

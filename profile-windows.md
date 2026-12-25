# Windows

[[Home]] · [[Installation and channels|install]] · [[Platform support|Support]] · [[Start at login|start-at-login]] · [[CLI and diagnostics|cli-and-diagnostics]] · [[macOS|profile-macos]]

This page describes the `windows-11` profile: Windows 11. The Windows backend is verified, not experimental.

## What you need

| Item | Value |
|---|---|
| System | Windows 11 |
| Architecture | `x86_64` or `aarch64`. There are packages for both. |
| Interface | The WinUI 3 Preferences window. You do not need GTK or Qt. |

## How Tessera works with Windows

Tessera reads and moves windows through the Win32 and DWM interfaces: `User32`, `DwmApi` and `IVirtualDesktopManager`. The Preferences window uses WinUI 3. The notification-area icon, the on-screen notice and **Start at login** use Win32.

**Start at login** writes the value `Tessera` in the registry key `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

The backend id is `windows`. The configuration also accepts the aliases `win32` and `dwm`.

There are two programs:

- `tessera.exe` is the command-line program.
- `tessera-gui.exe` is the same program without a console window.

## Security warnings at install

The `.msi` installs Tessera for all users, so Windows asks for administrator permission. Tessera itself asks for no extra permission and installs no system integration.

The Windows files have no Authenticode signature. Thus, Windows SmartScreen shows a warning the first time that you run or install them. Do these steps:

1. Compare the download with the `SHA256SUMS` file of the release. Read [[Installation and channels|install]].
2. In the SmartScreen warning, choose **More info** > **Run anyway**.
3. For the `.zip` file: before you extract it, right-click the file, choose **Properties** and select **Unblock**.

## What this profile does not do

- `tessera service` has only one command on Windows: `tessera service restart`. It stops the running Tessera and starts a new one. To start Tessera when you log in, use **Start at login**.
- It has no system sandbox for custom JavaScript layouts. The layout worker starts with an empty environment, and Tessera stops it when it runs too long. Read [[Custom JavaScript layouts|custom-layouts]].

## Core and Pro

Tiling, the built-in layouts, rules, shortcuts, the tray and the HUD are core features. They are free. These features need [[Tessera Pro|tessera-pro]]: custom JavaScript layouts, AI agents (MCP), context profiles, window sessions, config sync and layout presets.

## Where files are

| What | Where |
|---|---|
| Configuration | `%USERPROFILE%\.config\tessera\tessera.yml`. Read the rules below. |
| Log | `%LOCALAPPDATA%\Tessera\Logs\tessera.log` |
| State | `%LOCALAPPDATA%\Tessera` |

When `XDG_CONFIG_HOME` holds an absolute path, the file is `%XDG_CONFIG_HOME%\tessera\tessera.yml`.

Earlier releases used `%APPDATA%\Tessera`. The desktop program moves the configuration from there one time. Read [[Upgrading|upgrading]].

## Problems

- SmartScreen blocks the installer. Do the steps in "Security warnings at install".
- Run `tessera --debug-info` before you report a problem.

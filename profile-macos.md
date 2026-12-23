# macOS

[[Home]] · [[Installation and channels|install]] · [[Platform support|Support]] · [[Start at login|start-at-login]] · [[CLI and diagnostics|cli-and-diagnostics]] · [[Windows|profile-windows]]

This page describes the `macos` profile: macOS on Apple silicon (arm64). The macOS backend is verified, not experimental.

> **Read this before you install.** A release without a Developer ID signature has an ad-hoc signature and is not notarized. The release notes tell you which signature a release has. macOS blocks an ad-hoc signed app the first time you open it. Choose **Open Anyway** in System Settings > Privacy & Security ([Apple's steps](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac)). Then allow Tessera under **Accessibility** ([Apple's steps](https://support.apple.com/guide/mac-help/allow-accessibility-apps-to-access-your-mac-mh43185/mac)).

## What you need

| Item | Value |
|---|---|
| System | macOS 27 or newer |
| Architecture | arm64 (Apple silicon) |
| Permission | Accessibility. You give it in System Settings. |
| Interface | The native AppKit interface in `Tessera.app`. You do not need GTK or Qt. |

## How Tessera works with macOS

Tessera reads and moves windows through the macOS Accessibility API. It can do this only when it has the Accessibility permission. The Preferences window, the menu bar icon, the notices and the login item use AppKit.

The backend id is `macos`. The configuration also accepts the aliases `ax`, `accessibility` and `aqua`.

## The Accessibility permission

When you open Tessera without the permission, Preferences opens on the **Permissions** page. Give the permission there:

1. Click **Open System Settings**.
2. Turn on Tessera under **Privacy & Security > Accessibility**.
3. Go back to Preferences. The page shows "Permission granted".

macOS asks for the permission only when you click **Request access** on this page. Tessera checks the permission again while it runs. When you remove the permission, Tessera cannot move, resize, focus, minimize or pick windows. It also cannot read monitor changes.

macOS connects the permission to the app identifier `app.tesseratiling.Tessera` and to the code signature. An ad-hoc signature changes with each version. Thus, after each update of an ad-hoc signed release, do these steps:

1. Run `tccutil reset Accessibility app.tesseratiling.Tessera`.
2. Start Tessera.
3. Allow Tessera again in System Settings > Privacy & Security > Accessibility.

System Settings can show Tessera as allowed while Tessera says that it is not. If this occurs, remove Tessera from the list and add it again.

> **Caution:** Do not start Tessera from a terminal while you have unsaved work. When that terminal has the Accessibility permission, Tessera moves your real windows.

## What this profile does not do

macOS has no public interface for these operations. Thus, Tessera cannot do them on macOS:

- Maximize a window, or restore a maximized window.
- List, watch or activate Spaces.
- Move a window to another Space.

Run `tessera --debug-info` and read the `unavailable-operations` line for the full list on your Mac.

## Core and Pro

Tiling, the built-in layouts, rules, shortcuts, the tray and the HUD are core features. They are free. These features need [[Tessera Pro|tessera-pro]]: custom JavaScript layouts, AI agents (MCP), context profiles, window sessions, config sync, layout presets, and the license and its seats.

## Where files are

| What | Where |
|---|---|
| Configuration | `~/Library/Application Support/Tessera/tessera.yml`. The XDG variables do not change this path. |
| Custom layouts | The `layouts` folder next to `tessera.yml` |
| Log | `~/Library/Logs/Tessera/tessera.log`. Read it in Console or with `tail -f`. |
| Login item | **Start at login** in Preferences. Read [[Start at login|start-at-login]]. |

At start, Tessera moves a configuration folder of an older version from `~/.config/tessera` to Application Support. Read [[Upgrading|upgrading]].

## Install, update and remove

- **Install:** Open the `.dmg` file and move `Tessera.app` to `/Applications`. Open the app, then allow it as this page tells you.
- **First start:** On a new installation, Tessera opens the welcome window. Click **Give permission…** there if the permission is missing. No window moves before you click **Arrange my windows**. At later starts from Finder, Tessera opens Preferences. When it starts at login, it shows only the menu bar icon. If the permission is missing, the menu of the icon says so.
- **Command line:** The `tessera` command is `/Applications/Tessera.app/Contents/MacOS/tessera`. To put it on your `PATH`, write that folder into `/etc/paths.d/tessera`, then open a new terminal.
- **Update:** Quit Tessera from its menu bar icon. Replace the app in `/Applications`. Give the Accessibility permission again.
- **Remove:** Turn off **Start at login**. Quit Tessera from the menu bar icon. Move `Tessera.app` to the Trash. Then run these commands:

  ```sh
  tccutil reset Accessibility app.tesseratiling.Tessera
  rm -r ~/Library/Application\ Support/Tessera
  rm -f ~/Library/LaunchAgents/app.tesseratiling.Tessera.plist
  ```

## Problems

- Tessera does not move windows. The Accessibility permission is missing or not current. Do the steps in "The Accessibility permission".
- Tessera stopped after a crash. The login item does not start Tessera again. Run `tessera service install`. This command writes a LaunchAgent that starts Tessera again after a crash. It does not start Tessera after you quit it.
- Run `tessera --debug-info` before you report a problem.

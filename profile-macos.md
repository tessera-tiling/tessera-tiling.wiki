# macOS

[[Home]] · [[Installation and channels|install]] · [[Platform support|Support]] · [[Start at login|start-at-login]] · [[CLI and diagnostics|cli-and-diagnostics]] · [[Windows|profile-windows]]

This page describes the `macos` profile: macOS on Apple silicon (arm64). The macOS backend is verified, not experimental.

> **Read this before you install.** A release without a Developer ID signature has an ad-hoc signature and is not notarized. The release notes tell you which signature a release has. macOS blocks an ad-hoc signed app the first time you open it. Choose **Open Anyway** in System Settings > Privacy & Security ([Apple's steps](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac)). Then give Tessera its permission. "What Tessera accesses" on this page tells you how, and what Tessera does with it.

## What you need

| Item | Value |
|---|---|
| System | macOS 27 or newer |
| Architecture | arm64 (Apple silicon) |
| Permission | System & App Protection Override. On macOS 27.0 to 27.2: Device Control and Data Access. |
| Interface | The native AppKit interface in `Tessera.app`. You do not need GTK or Qt. |

## How Tessera works with macOS

Tessera reads and moves windows through a public macOS interface. It can do this only when it has the permission in "What Tessera accesses". The Preferences window, the menu bar icon and the notices use AppKit.

The backend id is `macos`. The configuration also accepts the aliases `ax`, `accessibility` and `aqua`.

## What Tessera accesses

Tessera needs one macOS permission to arrange the windows of other apps. It is in **System Settings > Privacy & Security**. Its name depends on the version of macOS:

| macOS | Name of the permission |
|---|---|
| 27.3 or newer | **System & App Protection Override** |
| 27.0 to 27.2 | **Device Control and Data Access**. Tessera still shows the older name, Accessibility. |

On macOS 27.3 or newer, macOS shows five warnings before you give the full permission. One of them is "Monitor Everything You Do". The warnings are the same for each app that asks for it. They tell you what the permission allows, not what Tessera does. macOS has no smaller permission that only moves windows. Read [Apple's page about this permission](https://support.apple.com/en-us/149699).

| Tessera does | Tessera does not |
|---|---|
| Reads the title, type, position, size and state of windows, and the names of their apps. | Read the text or the pictures inside a window. |
| Reads the position of the pointer, and when and where you press and release the left mouse button. It uses this for drags, for clicks on a window, to find the window and the monitor under the pointer, and to place its notices. | Click or press keys for you. |
| Gets the shortcuts that you set in Tessera, and the keys that you press in its own windows. While you pick a window with a click, it also gets that click and the keys that you press. It uses only Esc. | Listen to what you type in other apps. |
| Moves and resizes windows, minimizes and restores them, changes full screen, gives them the focus and brings them to the front. | Record the screen or take pictures of it. |
| Moves the pointer to the window with the focus, only if you turn on **Move pointer to focused window**. This option is off by default. Before it moves the pointer, it checks that no mouse button is held. | Use the permission to read your files, messages, photos or websites. |
| Turns off the setting of an app for assistive tools while it moves a window of that app, then tries to turn it on again. It does this only if the setting is on. | |

A window title can contain the name of a document, a chat or a web page. Tessera reads the title, not the content.

Tessera also reads the identifier, process number and program name of apps, the type of the part of a window that you click, your keyboard layout, the shortcuts of macOS, and the settings of Stage Manager and of the tiling of macOS.

### Where window titles go

- **Rules:** Tessera compares titles with your rules. A title that you put in a rule is saved in `tessera.yml`.
- **Screen:** Preferences and the notices of Tessera can show a title.
- **Log and debug report:** Tessera does not write the titles of your windows to its log. If a title pattern in one of your rules is not valid or contains `*`, the log can contain that pattern. `tessera --debug-info` contains no titles and no patterns. Both can contain app names. `tessera debug windows` prints titles in your terminal. Add `--redact-window-titles` before you share its output.
- **Window sessions (Pro):** A saved session contains its name, the apps, and the monitor, workspace, position and state of their windows, not the titles. It contains a title pattern only if you write one in the file. Tessera can open the apps of a session when you restore it. Read [[Window sessions|window-sessions]].
- **Sync (Pro):** Sync is off until you choose a folder. It copies your shared settings, your floating rules with their title patterns, your custom layouts, your saved window sessions and the name of your computer to that folder. A saved session names the apps that you had open. If a cloud service copies the folder, the service gets all of this too. Read [[Sync|sync]].
- **AI agents (Pro):** Access for agents is off by default. If you turn it on, an agent can get the app, position, size and state of each window, but not its title. Title patterns in rules are hidden. The agent can send this data to its own service. An agent can only read, unless you also allow it to change windows and settings. Read [[AI agents|ai-agents]].

Tessera itself uses the network for two things: to look for a new version, which is off by default, and to activate, check and release a Pro license. It sends no window data for them.

### Give the permission

When you open Tessera without the permission, Preferences opens on the **Permissions** page. On a new installation, click **Give permission…** in the welcome window to open this page. Click **Open System Settings** there. Then, on macOS 27.3 or newer:

1. In **System & App Protection Override**, click **+** and choose Tessera.
2. Click **Bypass System Protections**.
3. Confirm the five warnings.
4. Click **Allow System & App Protection Override**, type your password and click **Modify Settings**.
5. Go back to Preferences. The page shows "Permission granted".

On macOS 27.0 to 27.2, turn on Tessera under **Device Control and Data Access**.

If you click **Choose Apps** instead, Tessera can arrange only the apps that you choose. It may not tell you that it cannot arrange the others.

Tessera checks the permission again while it runs. When you remove the permission, Tessera cannot move, resize, focus, minimize or pick windows. It also cannot read monitor changes.

### After an update

macOS connects the permission to the app identifier `app.tesseratiling.Tessera` and to the code signature. An ad-hoc signature changes with each version. Thus, after each update of an ad-hoc signed release, give the permission again:

1. In the list of the permission, select Tessera and click **−**.
2. Start Tessera.
3. Do the steps in "Give the permission".

System Settings can show Tessera as allowed while Tessera says that it is not. If this occurs, do the same steps.

> **Caution:** Do not start Tessera from a terminal while you have unsaved work. When that terminal has this permission, Tessera moves your real windows.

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
- **Update:** Quit Tessera from its menu bar icon. Replace the app in `/Applications`. Give the permission again.
- **Remove:** Turn off **Start at login**. Quit Tessera from the menu bar icon. In the list of the permission, select Tessera and click **−**. Move `Tessera.app` to the Trash. If you made the file `/etc/paths.d/tessera`, delete it. Then run these commands:

  ```sh
  rm -r ~/Library/Application\ Support/Tessera
  rm -f ~/Library/LaunchAgents/app.tesseratiling.Tessera.plist
  ```

## Problems

- Tessera does not move windows. The permission is missing or not current, or you chose only some apps with **Choose Apps**. Do the steps in "After an update".
- Preferences shows "Windows unreadable". Tessera has the permission, but it cannot read the windows of other apps. Do the steps in "After an update".
- A window that you drop changes its size and then moves back. This is the window tiling of macOS. In **System Settings > Desktop & Dock**, turn off edge tiling, Option-drag tiling and Stage Manager.
- Tessera stopped after a crash. The login item does not start Tessera again. Run `tessera service install`, then `tessera service start`. These commands set up a LaunchAgent that starts Tessera again after a crash. It does not start Tessera after you quit it.
- Run `tessera --debug-info` before you report a problem.

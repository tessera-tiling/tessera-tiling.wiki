# Window sessions

[[Home]] · [[Preferences|preferences]] · [[Tray and HUD|tray-and-hud]] · [[Tessera Pro|tessera-pro]] · [[CLI and diagnostics|cli-and-diagnostics]]

A window session is a saved list of your open windows. For each window, it keeps the application, the monitor, the workspace, the position and the size. You can restore the session later. Window sessions are a [[Tessera Pro|tessera-pro]] feature on Linux, macOS and Windows.

A session does not keep the content of an application. Open documents, tabs and unsaved work are not in the session.

Without Pro, you can list, show and delete sessions on the command line. To save, restore or rename a session, you need Pro. When Pro stops, Tessera deletes no session.

## Save and restore a session

1. Open the **Window sessions** page of [[Preferences|preferences]].
2. Click **Save what is open now…** and type a name. Use lowercase letters, digits and hyphens, with a maximum of 64 characters.
3. Clear the windows that you do not want in the session. Then click the save button. It shows the number of windows.
4. To open a session, click **Open** next to it.

If you use the name of a saved session, Tessera replaces its windows. The session keeps its shortcut.

## Open a session with a shortcut

1. Click **Set shortcut** next to the session.
2. Press a combination with Ctrl, Alt or the system key. Tessera refuses a combination that an action or another session uses.

To change the shortcut, click **Change**. To remove it, click **Remove**. The shortcut stays on this computer. It works from each application.

When a session opens, a card shows the progress. To stop, click **Cancel** on the card, or press the same shortcut again. Windows that Tessera already moved stay in their new places. If a window does not get to its place, the card gives the reason and shows **Try again**.

Without Pro, the shortcut moves no window. The session stays saved.

## Manage your sessions

The page lists each session with its number of windows and its date. It also has **Rename** and **Delete**. Before Tessera deletes a session, it asks you to confirm.

The [[tray menu|tray-and-hud]] has a **Restore session** submenu with all sessions. Without Pro, the tray menu does not have this submenu, and Preferences does not show the **Window sessions** page.

## Command line

These commands do not work on macOS. Use the **Window sessions** page there. See [[Control the running Tessera|cli-and-diagnostics#control-the-running-tessera]].

```sh
tessera session save work
tessera session save work --replace
tessera session restore work
tessera session restore work --no-launch
tessera session list
tessera session show work
tessera session rename work office
tessera session delete office
tessera session delete office --force
```

- `--replace` replaces a session with the same name.
- `--no-launch` places only the windows that are open. It starts no application.
- `--force` deletes a session file that Tessera cannot read.
- `--json` gives JSON output.

Only one restore can run at a time.

## What a session keeps

For each managed window, a session keeps:

- The identity of the application. This is the `WM_CLASS` on X11, the `app_id` on Wayland, the bundle ID on macOS and the AppUserModelID on Windows when available. Tessera falls back to the window’s application identity when it cannot resolve a Windows ID.
- The monitor and the workspace. On macOS and Windows, a session does not keep the workspace. The session contains the [[name of the monitor|configuration#names-of-monitors]].
- The position of the window in the layout. For a floating window, its frame in the work area.
- If the window was maximized, fullscreen or on all workspaces.

A session does not keep window titles, process IDs, command lines or file paths. Tessera does not save its own windows. It also does not save dialogs and windows without an application identity.

## Session files

Each session is one JSON file that only you can read.

| System | Folder |
|---|---|
| Linux | `$XDG_STATE_HOME/tessera/sessions/`. Usually this is `~/.local/state/tessera/sessions/`. |
| macOS | `~/Library/Application Support/Tessera/sessions/` |
| Windows | `%LOCALAPPDATA%\Tessera\sessions\` |

A session file can have a maximum of 256 KiB and 512 windows. Tessera does not replace a file that it cannot read. Tessera refuses a file from a newer version of Tessera. [[Sync|sync]] copies your sessions to your other computers.

## How a restore works

1. Tessera compares the open windows with the session. A window matches when its application identity is the same. Tessera uses each window one time. It does not place windows that are not in the session, but such a window can change places with one that is.
2. If an application has no open window, Tessera starts it. To prevent this, clear **Launch missing applications**, or use `--no-launch`.
3. Tessera moves each window to its monitor, workspace and position.
4. Tessera waits a maximum of 20 seconds for each application that it starts. The full restore stops after 60 seconds. A window that opens later gets your usual rules.

When all windows are in place, the card shows "Everything is in place.". A restore from the command line has no card. The notice then shows "Session restored: *name*". The page shows the result of each window under **Last restore**.

### Which applications Tessera starts

Tessera starts only applications that are installed. It never runs a command from a session file.

| System | How Tessera starts an application |
|---|---|
| Linux | From an installed desktop entry. The `StartupWMClass` must be the same as the window class, or the entry ID must be the same as the `app_id`. |
| macOS | `open -b <bundle ID>`. |
| Windows | From the applications folder of the system. |

## Results

| Result | Meaning |
|---|---|
| **Placed** | Tessera moved the window to its position. |
| **Already in place** | The window was already in its position. |
| **Launched and placed** | Tessera started the application and moved its window. |
| **Not found to launch** | Tessera cannot find or start the application. |
| **Did not appear in time** | The window did not open before the time limit. |
| **Monitor missing; placed on the main monitor** | The monitor is not connected. |
| **Workspace not supported on this system or monitor** | The system cannot move windows between workspaces, or the monitor shows the same windows on all workspaces. Tessera put the window on the current workspace. |
| **Could not be placed** | Tessera could not move the window. |
| **Not running** | The application has no open window, and Tessera must not start missing applications. |
| **Not an application window; skipped** | The window is a part of the desktop, for example a panel. |
| **Canceled before this window.** | You stopped the restore before this window. |

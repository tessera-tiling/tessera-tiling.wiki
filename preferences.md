# Preferences

[[Home]] · [[Shortcuts|shortcuts]] · [[Rules|rules]] · [[Configuration reference|configuration]] · [[Tray and HUD|tray-and-hud]]

Preferences is the settings window of Tessera. Each valid change goes into `tessera.yml` immediately. You do not need a save button.

Preferences is a free core feature. The pages in the **Pro** group are for [[Tessera Pro|tessera-pro]] features. Without a license, this group has only the **Activate** page. The other Pro pages and their search results appear when you activate a key.

To open Preferences, do one of these steps:

- Click **Preferences…** in the [[tray menu|tray-and-hud]].
- Start Tessera from the application menu of your system.
- Run `tessera --preferences`.

![Areas and windows page, macOS, light theme](images/screenshots/macos/light/preferences-areas-and-windows.png)

*Areas and windows page. Profile: macOS. Theme: light.*

## The pages

The sidebar puts the pages in groups. Tessera hides a page when the system cannot use its feature.

| Group | Page | What you set |
|---|---|---|
| General | **Application** | Language, theme, accent color, start at login, tray icon and notices. |
| Organization | **Areas and windows** | The windows on each workspace and monitor. Select windows and click **Move to…**, or click **Create rule…**. The section **Monitors** has the switch **Bring windows back when a monitor returns**. |
| Organization | **Layouts** | Your layout cycle, the startup layout, new windows, window limits, monitors and custom layouts. See [[Layouts|layouts]]. |
| Organization | **Rules** | Windows that float, windows that open in the main pane, and workspace rules. See [[Rules|rules]]. |
| Organization | **Spacing** | Gaps between windows, screen edges, the usable area and title bars. |
| Input | **Shortcuts** | Keyboard shortcuts. See [[Shortcuts|shortcuts]]. |
| Input | **Mouse** | Focus with the pointer, and window drag. |
| Pro | **Activate** | Enter a Tessera Pro license key. See [[Tessera Pro|tessera-pro]]. |
| Pro | **Sync** | A folder to sync the configuration. See [[Sync|sync]]. |
| Pro | **AI agents** | The MCP server for AI agents. See [[AI agents|ai-agents]]. |
| Pro | **Window sessions** | Save and restore window sessions. See [[Window sessions|window-sessions]]. |
| Pro | **Context profiles** | Settings that change with the monitors, the time, the application or the network. See [[Context profiles|context-profiles]]. |
| | **About and diagnostics** | Version, health, system capabilities and the diagnostic report. |

The switch **Organize windows** at the top of the window turns window organization on or off.

![Layouts page, GNOME (Wayland), light theme](images/screenshots/gnome-wayland/light/preferences-layouts.png)

*Layouts page. Profile: GNOME (Wayland). Theme: light.*

## Sections of each page

| Page | Sections |
|---|---|
| Application | Language & appearance · Startup & tray · Notices · Updates |
| Layouts | Your cycle · On startup · New windows and adjustments · When windows do not fit · Monitors · Custom layouts |
| Spacing | Between windows · Screen edges · Usable area · Titlebars |
| Mouse | Focus & pointer · Dragging |

### Application

| Control | What it does |
|---|---|
| **Language** | Sets the interface language. |
| **Theme** | **Follow system**, **Light** or **Dark**. Key: `theme` (`auto`, `light`, `dark`). |
| **Follow the system color** | Uses the accent color of the system. Key: `accent-follow`. |
| **Accent color** | Sets your own accent color when you do not follow the system color. Key: `accent-color`. |
| **Preferences style** | Selects the toolkit of the Preferences window: Automatic, GTK, Adwaita, Qt, Iced, AppKit or WinUI. The change takes effect at the next start. Key: `ui-style`. |
| **Start at login** | Starts Tessera when you log in. See [[Start at login|start-at-login]]. |
| **Show icon in system tray** | Shows or hides the tray icon. On macOS, the label is **Show icon in menu bar**. See [[Tray and HUD|tray-and-hud]]. |
| **Notices** | Notice settings. See [[Tray and HUD|tray-and-hud]]. |
| **Tell me about new versions** | Looks for a new version once a day. **Check now** looks one time. See [[Upgrading|upgrading]]. Key: `notify-new-version`. |

### Mouse

| Control | Key | Default | Effect |
|---|---|---|---|
| **Focus window under pointer** | `focus-follows-mouse` | Off | The window under the pointer becomes the active window, without a click. Works on KDE Plasma, XFCE and macOS. |
| **Move pointer to focused window** | `mouse-follows-focus` | Off | When you change windows with the keyboard, the pointer moves to the center of the window. Works on XFCE and macOS. |
| **Swap positions when dragging a window** | `mouse-swaps-windows` | On | Drop a window onto another window to swap the two windows. |
| **Resize split when dragging an edge** | `mouse-resizes-windows` | On | The split between two windows follows your drag. Works on XFCE and macOS. |

### About and diagnostics

The page shows these parts, in this order:

1. The version card. Click **Copy version & environment** to copy the version data.
2. **Session health**.
3. The window manager integration.
4. **This system**: the features that this system supports.
5. **What this system does not support**.
6. **Issues**.
7. **Help**: **Tessera log**, **Report to share**, **Recovery**, **Advanced log** and **License**.

See [[CLI and diagnostics|cli-and-diagnostics]] for the same report on the command line.

## Undo a change

After you change a setting, a message shows the old value and the new value, for example "Gap size: 8 px → 12 px.". Click **Undo** in the message to go back to the old value. The message stays for 9 seconds, or longer while the pointer or the focus is on **Undo**.

To undo earlier changes, press **Ctrl+Z**. On macOS, press **Command+Z**. Each press undoes one change, also when the change is on a different page. You can undo the changes that you made since you opened the window. When you close the window, Tessera forgets them.

In a text field and in the shortcut recorder, these keys have their usual function. If a setting got a different value after your change, Tessera keeps the later value.

## Restore a page

Pages with settings have the button **Restore this page…** at the end. The text next to the button tells you how many settings do not have the default value.

1. Click **Restore this page…**. Tessera shows each setting that will change, with its value and its default value.
2. Click **Restore**, or click **Cancel** to change nothing.

One undo brings all the values back. The restore does not delete a rule, a custom layout, a session or a profile.

## Search

Type in the **Search** field at the top of the sidebar. Press **Ctrl+K** to go to the field. The search also finds related words. For example, "notifications" finds the **Notices** section. Each result shows its section, for example "In Layouts". When no result matches, the list shows "Nothing found.".

## Badges

Some rows show a badge:

- **Saved**: Tessera wrote the value to `tessera.yml`.
- **This session**: the value applies only until Tessera stops. For example, the main pane count and size on the **Layouts** page apply to this session only.
- **Unavailable**: this system does not support the setting.

The footer of the window shows "Valid changes are saved automatically".

## Narrow windows

When the window is narrower than 680 pixels, Preferences uses a compact layout. A **Section** list replaces the sidebar.

## Language

Tessera has 10 interface languages: `en`, `pt-BR`, `es`, `fr`, `de`, `it`, `ru`, `zh-CN`, `ja` and `ko`. Tessera selects the language in this order:

1. The `TESSERA_LANG` environment variable.
2. The `language` key in `tessera.yml`.
3. The language of the system.
4. English.

For all configuration keys, see [[Configuration reference|configuration]].

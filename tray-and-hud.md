# Tray and HUD

[[Home]] · [[Preferences|preferences]] · [[Shortcuts|shortcuts]] · [[Configuration reference|configuration]]

Tessera shows an icon in the tray. On macOS, the tray is the menu bar. On Windows, the tray is the notification area. Tessera also shows short notices when the layout or the workspace changes. This page describes the tray menu and the notices.

## The tray menu

![Tray menu on macOS, light theme](images/screenshots/macos/light/tray-menu.png)

*Tray menu. Profile: macOS. Theme: light.*

The tray menu and the notices are free core features. Three menu items show [[Tessera Pro|tessera-pro]] features: custom layouts, **Profile** and **Restore session**. Without a license, the tray menu does not show them.

Click the icon to open the menu. The menu shows these items, in this order:

1. **State line**: the organization state and the current layout, for example "Organization active · Main on left". When organization is off, the line starts with "Organization disabled".
2. **Arrange windows**: a check box. It turns window organization on or off.
3. **Stop arranging and put windows back**: puts each window that Tessera moved back to its position and size from before Tessera, and turns organization off. You cannot click it when no window has a position to go back to. See [Put your windows back](#put-your-windows-back).
4. **Layout: *layout***: a submenu with the layouts of your cycle and your custom layouts. Click a layout to use it. When Tessera knows the current workspace or monitor, the title is "Layout in *place*". Without a Pro license, the submenu has only built-in layouts.
5. **Profile**: a submenu with **Automatic** and the names of your [[context profiles|context-profiles]]. Tessera shows this submenu only when Pro is active.
6. **Reorganize windows now**: arranges all windows again.
7. **Restore session**: a submenu with your saved [[window sessions|window-sessions]]. Tessera shows this submenu only when Pro is active and the system supports window sessions.
8. **Shortcuts on screen**: shows your shortcuts on top of your windows. See [[Shortcuts|shortcuts]].
9. **Preferences…**: opens [[Preferences|preferences]].
10. **Help**: a submenu with these items:
   - **About & Diagnostics**: opens the **About and diagnostics** page in Preferences.
   - **Copy report**: copies the diagnostic report to the clipboard.
   - **Restore layouts from config…**: asks "Restore layouts?". Then it replaces the layouts in use with the layouts in `tessera.yml`.
   - **Restart Tessera**: starts Tessera again.
11. **Quit Tessera**: stops Tessera. Before it stops, Tessera puts the windows back in the same way. Organization is on again at the next start, if it was on.

The tooltip of the icon shows the same state, for example "Tessera: Organization active, layout Main on left".

### Put your windows back

**Stop arranging and put windows back** returns each window that Tessera moved to the position and size that it had before. Tessera does not move a window that only you moved. If a window was on a monitor that is not connected now, it goes to the nearest monitor.

The command also turns organization off. To turn it on again, click **Arrange again** in the notice, or select **Arrange windows** in the tray menu.

You can also run `tessera do restore-window-positions`, but not on macOS. To give the command a shortcut, open the **Shortcuts** page of [[Preferences|preferences]] and look in the group **Session**. The command has no default shortcut.

The command also works after a crash or a restart of Tessera. Tessera then finds a window by its application and its last position and size. If you moved a window while Tessera did not run, Tessera uses the new place as the original place. Tessera stores these positions only on this computer, without window titles.

### Accessibility permission on macOS

Tessera cannot move windows without the Accessibility permission. When the permission is missing:

- The state line shows "Organizing paused: Accessibility permission missing".
- The menu shows **Give permission…** in the place of **Arrange windows**. Click it to open the **Permissions** page of Preferences.

See [[macOS|profile-macos]].

### Hide the icon

To hide the icon, turn off **Show icon in system tray** on the **Application** page of [[Preferences|preferences]]. On macOS, the label is **Show icon in menu bar**. The configuration key is `hide-menu-bar-icon: true`.

Without the icon, use [[shortcuts|shortcuts]], or run `tessera --preferences` to open Preferences.

### The menu on Linux

On Linux, the panel shows the icon through the StatusNotifierItem service. On GNOME, the Tessera Shell extension shows the indicator in the top bar. See [[GNOME (Wayland)|profile-gnome-wayland]].

On GNOME and KDE Plasma, Tessera needs its integration to arrange windows. While it is missing, old or off, the menu shows another item in the place of **Arrange windows**. This item is **Install the integration…**, **Update the integration…** or **Turn on the integration…**. See [[Areas and windows|preferences#areas-and-windows]].

![Tray menu on XFCE, light theme](images/screenshots/xfce-x11/light/tray-menu.png)

*Tray menu. Profile: XFCE (X11). Theme: light.*

![Tray menu on GNOME, light theme](images/screenshots/gnome-wayland/light/tray-menu.png)

*Tray menu. Profile: GNOME (Wayland). Theme: light.*

![Tray menu on KDE Plasma, light theme](images/screenshots/kde-plasma-wayland/light/tray-menu.png)

*Tray menu. Profile: KDE Plasma (Wayland). Theme: light.*

## Notices

A notice is a short message about a change. Tessera shows a notice in one of two places:

- **System notifications**: the notification center of the system. The label names the system, for example **macOS notifications**, **Windows notifications**, **GNOME notifications**, **Plasma notifications** or **Xfce notifications**. This is the default.
- **Heads-up display (HUD)**: a brief card in the middle of the monitor, with the drawing of the layout.

![On-screen notice on macOS, light theme](images/screenshots/macos/light/on-screen-notice.png)

*HUD after a layout change. Profile: macOS. Theme: light.*

### Notice settings

Open the **Application** page of [[Preferences|preferences]]. Go to the **Notices** section.

| Setting | Default | What it does | Key |
|---|---|---|---|
| **Show notices in** | System notifications | Selects system notifications or the HUD. | `notification-style` (`system` or `hud`) |
| **Display duration** | 1200 ms | Sets how long the HUD stays on screen. The range is 600 to 5000 ms. | `hud-duration-ms` |
| **When switching layouts** | On | Shows the name of the new layout. | `enables-layout-hud` |
| **When switching workspaces** | On | Shows the layout of the workspace when you change workspaces. | `enables-layout-hud-on-space-change` |
| **Include window count** | Off | Adds the number of organized windows. | `enables-window-count-hud` |
| **Test notice** | | Shows a sample notice now, in the place you selected. | |

### Other notices

Tessera also shows a notice for these events:

- The window manager adjusts or rejects the size that Tessera requests.
- Tessera cannot place a window.
- Tessera moves, floats or minimizes a window to make room. Shrinking neighboring windows shows a notice only when `overflow-hud-warning` is on. See [[Layouts|layouts#window-limit]].
- A window cannot fit its size limits and floats.
- The number of connected [[AI agents|ai-agents]] changes.
- The [[context profile|context-profiles]] changes.
- A [[window session|window-sessions]] is restored.
- A [[layout suggestion|layout-suggestions]] is ready.
- On macOS, the Accessibility permission is removed or granted.
- Tessera cannot save the window sizes and layouts.
- The system refuses a shortcut, or Tessera ignores a setting in `tessera.yml`.
- The first arrangement of the windows fails.

In presentation mode, Tessera shows no notices. To turn this mode on or off, assign a [[shortcut|shortcuts]] to `toggle-presentation-mode`. On Linux and Windows, you can also run `tessera do toggle-presentation-mode`.

![On-screen notice on GNOME, light theme](images/screenshots/gnome-wayland/light/on-screen-notice.png)

*HUD after a layout change. Profile: GNOME (Wayland). Theme: light.*

On Wayland, the compositor controls where the HUD appears. Tessera cannot set its position there.

### Notification permission on macOS

macOS can block notifications from Tessera. The **Notices** section then shows the state of the permission and an **Open System Settings** button. On macOS, system notifications work only when Tessera runs as an installed application.

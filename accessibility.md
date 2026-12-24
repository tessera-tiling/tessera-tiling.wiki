# Accessibility

[[Home]] · [[Preferences|preferences]] · [[Shortcuts|shortcuts]] · [[Tray and HUD|tray-and-hud]]

This page tells you what works in Tessera with the keyboard, with a screen reader and with the display settings of your system. It also lists what does not work yet. Automatic tests check most of these functions. Where a person or a screen reader checked a part, this page says so.

This page is not about the **Accessibility** permission of macOS. Tessera needs that permission to move windows. See [[macOS|profile-macos]].

## Use Tessera with the keyboard

- **Your windows**: shortcuts change the focus, the layout and the place of a window. See [[Shortcuts|shortcuts]].
- **Preferences**: press **Tab** and **Shift+Tab** to move between the controls. Press **Ctrl+K** to search. On macOS, press **Command+K**.
- **The order of your layouts**: on the **Layouts** page, go to a row in **Your cycle**. Press **Alt+Up** or **Alt+Down** to move it. On macOS, use the **Option** key.
- **Questions and editors**: press **Esc** to close them.
- **All shortcuts on the screen**: press **Alt+Shift+/**. On macOS, press **Option+Shift+/**. Press **Esc** to close the panel.

On macOS, turn on **Keyboard navigation** in the system settings. Without it, **Tab** can miss some controls.

## Use a screen reader

The controls in Preferences have names and roles that a screen reader can read. When a control is off, its description gives the reason.

These parts were heard with the Orca screen reader in December 2026, in development versions before this release:

| Part | GNOME | XFCE | KDE Plasma |
|---|---|---|---|
| The name of the Preferences window | Yes | Yes | Yes |
| The reason why a control is off | Yes | Yes | Yes |
| The new place of a layout that you move | Yes | Yes | Yes |
| The results of the search | Yes | Yes | No |
| A new shortcut after you record it | Not checked | Yes | Only "Saved", not the keys |

On macOS and Windows, nobody has made a full check with VoiceOver or Narrator. Automatic tests check the names of the controls there.

## High contrast

On GNOME, KDE Plasma and Windows, an open Preferences window follows the setting when you turn it on or off. On XFCE and macOS, nobody has checked this with an open window.

| System | Setting |
|---|---|
| GNOME | **High Contrast** |
| XFCE | The theme **HighContrast** or **HighContrastInverse** |
| KDE Plasma | A color scheme with high contrast |
| macOS | **Increase contrast** |
| Windows | A contrast theme |

## Less motion

When you turn animations off in your system, the notice card appears without motion. On GNOME, XFCE and macOS, the layout pictures in Preferences do not move either.

| System | Setting |
|---|---|
| GNOME | Turn off the animations |
| XFCE | Turn off the animations of GTK |
| KDE Plasma | Set **Animation speed** to **Instant** |
| macOS | **Reduce motion** |
| Windows | Tessera does not read the setting |

## Larger text

On GNOME, XFCE and KDE Plasma, Preferences uses the text size of your system. On KDE Plasma, start Tessera again after you change the size. On Windows, Preferences follows the display scale.

## More time to read a notice

The card in the middle of the monitor stays for 1.2 seconds. You can set up to 5 seconds. See [[Notice settings|tray-and-hud#notice-settings]].

## Known problems

| System | Problem |
|---|---|
| All systems | The shortcuts panel shows the keys for "previous" and "next" in the reverse order. This concerns the focus, the swap of windows and the move to a monitor. |
| GNOME | When a question opens, the screen reader stays silent. |
| GNOME | The notice card takes the keyboard while it is on the screen. Keys that you press in that time do not go to your window. |
| XFCE | When a question opened, the screen reader was silent in the last check. The question was changed after that check, and nobody has heard it since. |
| GNOME, XFCE | On some pages, **Tab** stops one more time before a button. |
| GNOME, XFCE | A screen reader can miss the announcement of the notice card that shows the current layout. |
| KDE Plasma | Orca did not read the notice card in the last check. The card was changed after that check, and nobody has heard it since. |
| KDE Plasma | When you press **Tab**, the page does not always scroll to the control. |
| KDE Plasma | A row of the sidebar does not open from the screen reader. |
| KDE Plasma | High contrast does not change the notice card and the shortcuts panel. |
| KDE Plasma | On **Window sessions**, after you record a shortcut, **Space** does not start a new recording. Press **Tab** first. |
| KDE Plasma | With Qt older than 6.11.2, for example on Debian 13, the **Shortcuts** page can show an action without its keys when Tessera is not in English. The shortcuts work. |
| macOS | In dark mode, the **Undo** button in the notice at the bottom of Preferences is hard to read: white text on light gray. |
| macOS | Preferences does not follow a text size of the system. |
| Windows | The screen reader does not read some messages by itself, for example "Saved." and the reason why Tessera refuses a value. You can see each message in the window. |
| Windows | On the **Layouts** page, **Enter** and **Space** on a row do not show that layout. |
| Windows | Sometimes the shortcuts panel opens without the keyboard. **Esc** does not close it then. |
| Windows | When the screen has less room than the normal width of Preferences, for example 1280 pixels wide at a scale of 150%, some names and details are cut or missing. On **Window sessions**, the name of a session can be missing completely. At the normal width, this occurs when Windows refuses the shortcut of the session. |

These parts were not checked:

- The first window that Tessera shows, with only the keyboard, on macOS and Windows. On GNOME and XFCE, a test uses **Tab**, **Space** and **Esc** there, but not the two buttons. On KDE Plasma, it uses only **Esc**.
- The tray menu, with only the keyboard.
- The notice card on macOS and Windows, with a screen reader.
- The shortcuts panel on GNOME and macOS, with only the keyboard.
- The names of the items in the **Move** menu on GNOME and XFCE. They were empty on December 14, 2026.

## Tell us about a problem

Write an issue in the [issue tracker](https://github.com/tessera-tiling/tessera-tiling/issues). Name your system, your screen reader and the page where the problem is.

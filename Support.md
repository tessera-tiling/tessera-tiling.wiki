# Platform support

[[Home]] · [[Installation and channels|install]] · [[User guide|user-guide]] · [[FAQ|faq]]

Tessera works on five desktop profiles. Each profile has a backend that moves the windows and an interface for Preferences and the tray.

The free core works on all five profiles. Some [[Tessera Pro|tessera-pro]] features are not on all profiles. See the table at the end of this page.

## The five profiles

| Profile | System and session | Integration | State | Page |
|---|---|---|---|---|
| `xfce-x11` | Linux, XFCE on X11 with Xfwm4 | X11 and EWMH. GTK 4 interface. | Verified | [[XFCE (X11)|profile-xfce-x11]] |
| `gnome-wayland` | Linux, GNOME Shell on Wayland | A GNOME Shell extension that you install. GTK 4 interface. | Experimental, opt-in | [[GNOME (Wayland)|profile-gnome-wayland]] |
| `plasma-wayland` | Linux, KDE Plasma on Wayland with KWin | A KWin script that you install. Qt 6 and Kirigami interface. | Experimental, opt-in | [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]] |
| `macos` | macOS | The Accessibility permission. AppKit interface. | Verified | [[macOS|profile-macos]] |
| `windows-11` | Windows 11 (`x86_64`, `aarch64`) | Win32. WinUI 3 interface. | Verified | [[Windows|profile-windows]] |

**Experimental** means that the backend works, but it is not fully supported. When Tessera uses an experimental backend, the log shows "this window-management backend is experimental and not yet supported".

**Opt-in** means that you install the integration yourself. Tessera never installs a desktop extension automatically:

- GNOME: run `tessera gnome-extension install`.
- KDE Plasma: run `tessera kwin-script install`.

## Pro features on each system

| Feature | Linux | macOS | Windows |
|---|---|---|---|
| [[Custom JavaScript layouts|custom-layouts]] | Yes | Yes | Yes |
| Layout presets | Yes | Yes | Yes |
| [[Sync|sync]] | Yes | Yes | Yes |
| [[Context profiles|context-profiles]] | Yes | Yes | Yes |
| [[Window sessions|window-sessions]] | Yes | Yes | Yes |
| [[AI agents|ai-agents]] (MCP) | Yes | Yes | No |

## What Tessera can do on your system

Run `tessera --debug-info`. The report shows the backend and the operations that it cannot do. The **About & Diagnostics** page of [[Preferences|preferences]] shows the same report. See [[CLI and diagnostics|cli-and-diagnostics]].

Tessera counts a change as done only when the window manager shows the change.

## Report a problem

First, read the page for your profile, the [[FAQ|faq]] and the [[User guide|user-guide]]. On XFCE, also read [[Troubleshooting XFCE|troubleshooting-xfce]].

Give this data in your report:

1. What you did, what you expected and what occurred.
2. The Tessera version (`tessera --version`), the system and its version, the session type and the window manager.
3. How you installed Tessera. See [[Installation and channels|install]].
4. The output of `tessera --debug-info`. You can also click **Copy report** on the **About & Diagnostics** page.
5. For a problem with one window, the output of `tessera debug windows --include-unmanaged --redact-window-titles`.

On macOS, if the terminal does not find `tessera`, run `/Applications/Tessera.app/Contents/MacOS/tessera --debug-info`.

**Warning:** a report can contain application names, paths and window data. Read all of it before you share it. Remove secrets and personal data. Do not report a security problem in public. Follow `SECURITY.md` in the repository.

Report problems at [Tessera issues on GitHub](https://github.com/tessera-tiling/tessera-tiling/issues).

# FAQ

[[Home]] · [[User guide|user-guide]] · [[Preferences|preferences]] · [[CLI and diagnostics|cli-and-diagnostics]] · [[Platform support|Support]]

Short answers to frequent questions. Each answer links to the page with the full data.

## General

**Does Tessera replace my window manager?**
No. Tessera calculates where the windows go. Your window manager or desktop moves them. See [[User guide|user-guide]] and [[Comparison|comparison]].

**On which systems does Tessera work?**
On XFCE (X11), GNOME (Wayland), KDE Plasma (Wayland), macOS and Windows 11. See [[Platform support|Support]].

**Is Tessera free?**
The core is free. It has the layouts, rules, shortcuts, the tray menu and Preferences. [[Tessera Pro|tessera-pro]] adds custom JavaScript layouts, layout presets, AI agents, context profiles, window sessions and sync. You pay one time.

**Is Tessera open source?**
The core is free software under GPL-3.0-or-later. The source of the Pro features is public under the Elastic License 2.0. That license is source-available, not open source. The official programs are under the [Tessera EULA](https://tesseratiling.app/license/).

**Do I need a different download for Pro?**
No. Each release package has the Pro features. Activate a license key to unlock them. The Flatpak is the exception: its sandbox has no network, so it cannot activate Pro. See [[Tessera Pro|tessera-pro]].

## Installation

**Where do I download Tessera?**
From [pkg.tesseratiling.app](https://pkg.tesseratiling.app/). See [[Installation and channels|install]].

**How do I know that a download is correct?**
Check the signature of `SHA256SUMS`, then check your file against `SHA256SUMS`. See "Check a download" on [[Installation and channels|install]].

**macOS does not open Tessera.**
The release has no Apple notarization. Tessera needs macOS 27 or newer. If macOS blocks Tessera, follow the first-open steps. See [[Installation and channels|install]] and [[macOS|profile-macos]].

**After an update on macOS, Tessera does not move windows.**
If Tessera asks for permission again after an update, remove it from the permission list and grant access again. See [[macOS|profile-macos]] and [[Upgrading|upgrading]].

**Why does macOS show five warnings for Tessera?**
They tell you what the permission allows, not what Tessera does. macOS shows the same warnings for each app that asks for this permission. See "What Tessera accesses" on [[macOS|profile-macos]].

**Windows SmartScreen shows a warning.**
The Windows files have no code signature. Check the download, then click **More info > Run anyway**. See [[Windows|profile-windows]].

**Tessera does nothing on GNOME or KDE Plasma.**
Tessera needs its GNOME Shell extension or its KWin script. Click **Install…** on the **Areas and windows** page of Preferences. See [[GNOME (Wayland)|profile-gnome-wayland]] and [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]].

**How do I start Tessera at login?**
Turn on **Start at login** on the **Application** page of Preferences. See [[Start at login|start-at-login]].

## Daily use

**Where is the configuration file?**
See [[Configuration reference|configuration]].

**A shortcut does nothing.**
Another application can use the same keys. The **Shortcuts** page of Preferences shows conflicts. On KDE Plasma and macOS, Tessera does not know when another application holds a combination. See [[Shortcuts|shortcuts]].

**How do I stop Tessera from arranging one application?**
Make a rule with **Keep floating**. See [[Rules|rules]].

**How do I get my windows back as they were before?**
Select **Stop arranging and put windows back** in the tray menu. On Linux and Windows, you can also run `tessera do restore-window-positions`. This also turns organization off. See [[Tray and HUD|tray-and-hud]].

**How do I add my own layout?**
Write a JavaScript layout. This needs Tessera Pro. See [[Custom JavaScript layouts|custom-layouts]].

**Can an AI agent move my windows?**
Only if you allow it. The MCP server is a Tessera Pro feature. It is off by default. See [[AI agents|ai-agents]].

**I lost my license key.**
[[Tessera Pro|tessera-pro]] tells you what to do. See "Recover a lost key".

## Problems

**What do I put in a problem report?**
See "Report a problem" on [[Platform support|Support]].

**How do I see what Tessera sees?**
Run `tessera --debug-info`, `tessera debug windows` or `tessera debug apps`. See [[CLI and diagnostics|cli-and-diagnostics]].

**How can I help with the code?**
See [[Development|development]] and [[Architecture|architecture]].

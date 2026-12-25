# Comparison with other tools

[[Home]] · [[Platform support|Support]] · [[FAQ|faq]]

This page compares Tessera with other tools that tile or arrange windows on top of the window manager of your system. The page shows at most two tools for each system. Names and trademarks belong to their owners.

The data about the other tools comes from their public documentation, read on 2026-11-13. Each cell has a footnote with the source, the version and the date. When the documentation does not give a value, the cell says "Not stated in the documentation". The values can be older than the current releases of these tools.

Window managers and compositors, for example i3, Sway and Hyprland, are not in the table. They replace your window manager. Tessera works with your window manager. XFCE has no column, because we did not evaluate a tool for XFCE.

| | Tessera | Amethyst | Rectangle | FancyZones (PowerToys) | komorebi | Tiling Shell | Polonium |
|---|---|---|---|---|---|---|---|
| Systems covered | Linux with XFCE on X11, GNOME on Wayland and KDE Plasma on Wayland, macOS 27 or newer on Apple silicon, and Windows 11. [^1] | macOS 10.15 or newer [^2] | macOS 14 or newer [^3] | Windows 10 and 11 [^4] | Windows 10 or newer [^5] | GNOME Shell 42 to 51, X11 and Wayland [^6] | KDE Plasma 6.4 or newer, Wayland. X11 is not supported [^7] |
| How the documentation describes the integration | Asks the window manager of the session to move the windows. Does not replace it. Uses a GNOME Shell extension on GNOME and a KWin script on Plasma. [^8] | Tiling window manager for macOS. Requires Accessibility permission [^9] | Window management app for macOS [^10] | PowerToys utility to arrange windows in layouts [^11] | Tiling window manager that works as an extension to the Windows Desktop Window Manager [^12] | GNOME Shell extension [^13] | Automatic tiling manager for Plasma 6 (KWin script) [^14] |
| License | Core: GPL-3.0-or-later. Source of the Pro features: public under the Elastic License 2.0 (source-available, not open source). Official programs: Tessera EULA, free to use. Some features need a paid Tessera Pro license. [^15] | MIT [^16] | MIT [^17] | MIT [^18] | Komorebi License 2.0.0 (derived from PolyForm Strict 1.0.0): free for personal use, paid license required for commercial use [^19] | GPL-3.0 [^20] | MIT for most of the project [^21] |
| Built-in layouts | 20, including the floating layout [^22] | 14 layouts listed, plus custom layouts (beta) [^23] | Not stated in the documentation | Not stated in the documentation | Not stated in the documentation | Not stated in the documentation | Not stated in the documentation |
| Custom layouts | Yes, with Tessera Pro. Written in JavaScript and run in a separate process. Linux uses Landlock and seccomp, and macOS uses a Seatbelt profile. Windows has no system sandbox. [^24] | Yes, in JavaScript (beta) [^25] | Not stated in the documentation | Yes, in the layout editor [^26] | Not stated in the documentation | Yes, in the built-in editor or by importing a JSON file [^27] | Not stated in the documentation |
| Configuration | Preferences window, YAML file and command line [^28] | App window and YAML file in the home folder [^29] | Settings window. Imports and exports a JSON file [^30] | PowerToys settings and layout editor [^31] | Configuration files and command line [^32] | Extension preferences and layout editor. Imports and exports JSON [^33] | KWin settings and a KWin graphical interface for tile sizes [^34] |
| Interface languages | 10 languages [^35] | Not stated in the documentation | Has translations, though the number is not stated [^36] | Not stated in the documentation | Not stated in the documentation | Not stated in the documentation | Not stated in the documentation |
| Latest stable release | No stable release yet. The newest version is the beta 1.0.0-beta.4, 2026-12-24, on [pkg.tesseratiling.app](https://pkg.tesseratiling.app/) [^37] | v0.25.0, 2026-11-06 [^38] | v2.0.4, 2026-10-20 [^39] | v0.102.3101, 2026-11-06 [^40] | v0.1.41, 2026-05-03 [^41] | 18.0, 2026-10-17 [^42] | v1.2.2, 2026-10-23 [^43] |

The Tessera cells describe the current Tessera code. Read [[Platform support|Support]] for the state of each profile and [[Tessera Pro|tessera-pro]] for the paid features. The free core includes tiling, the built-in layouts, rules and shortcuts. Tessera Pro adds custom JavaScript layouts, AI agents (MCP), context profiles, window sessions, config sync and layout presets.

If a cell is wrong or old, [open an issue](https://github.com/tessera-tiling/tessera-tiling/issues). Give the cell and a public source.

[^1]: Tessera, systems covered: project claim A-16, A-17, A-18, A-19, A-20, kept in the claim register of the project. It describes this project, not another tool.
[^2]: Amethyst, systems covered: <https://github.com/ianyh/Amethyst/blob/development/README.md>, Amethyst v0.25.0, read on 2026-11-13.
[^3]: Rectangle, systems covered: <https://github.com/rxhanson/Rectangle/blob/main/README.md>, Rectangle v2.0.4, read on 2026-11-13.
[^4]: FancyZones (PowerToys), systems covered: <https://learn.microsoft.com/en-us/windows/powertoys/>, FancyZones (PowerToys) v0.102.3101, read on 2026-11-13.
[^5]: komorebi, systems covered: <https://github.com/LGUG2Z/komorebi/blob/master/README.md>, komorebi v0.1.41, read on 2026-11-13.
[^6]: Tiling Shell, systems covered: <https://github.com/domferr/tilingshell/blob/main/README.md>, Tiling Shell 18.0, read on 2026-11-13.
[^7]: Polonium, systems covered: <https://github.com/zeroxoneafour/polonium/blob/master/readme.md>, Polonium v1.2.2, read on 2026-11-13.
[^8]: Tessera, how the documentation describes the integration: project claim A-01, kept in the claim register of the project. It describes this project, not another tool.
[^9]: Amethyst, how the documentation describes the integration: <https://github.com/ianyh/Amethyst/blob/development/README.md>, Amethyst v0.25.0, read on 2026-11-13.
[^10]: Rectangle, how the documentation describes the integration: <https://github.com/rxhanson/Rectangle/blob/main/README.md>, Rectangle v2.0.4, read on 2026-11-13.
[^11]: FancyZones (PowerToys), how the documentation describes the integration: <https://learn.microsoft.com/en-us/windows/powertoys/fancyzones>, FancyZones (PowerToys) v0.102.3101, read on 2026-11-13.
[^12]: komorebi, how the documentation describes the integration: <https://github.com/LGUG2Z/komorebi/blob/master/README.md>, komorebi v0.1.41, read on 2026-11-13.
[^13]: Tiling Shell, how the documentation describes the integration: <https://github.com/domferr/tilingshell/blob/main/README.md>, Tiling Shell 18.0, read on 2026-11-13.
[^14]: Polonium, how the documentation describes the integration: <https://github.com/zeroxoneafour/polonium/blob/master/readme.md>, Polonium v1.2.2, read on 2026-11-13.
[^15]: Tessera, license: project claim A-32, kept in the claim register of the project. It describes this project, not another tool.
[^16]: Amethyst, license: <https://github.com/ianyh/Amethyst/blob/development/LICENSE.md>, Amethyst v0.25.0, read on 2026-11-13.
[^17]: Rectangle, license: <https://github.com/rxhanson/Rectangle/blob/main/LICENSE>, Rectangle v2.0.4, read on 2026-11-13.
[^18]: FancyZones (PowerToys), license: <https://github.com/microsoft/PowerToys/blob/main/LICENSE>, FancyZones (PowerToys) v0.102.3101, read on 2026-11-13.
[^19]: komorebi, license: <https://github.com/LGUG2Z/komorebi/blob/master/README.md>, komorebi v0.1.41, read on 2026-11-13.
[^20]: Tiling Shell, license: <https://github.com/domferr/tilingshell/blob/main/LICENSE>, Tiling Shell 18.0, read on 2026-11-13.
[^21]: Polonium, license: <https://github.com/zeroxoneafour/polonium/blob/master/readme.md>, Polonium v1.2.2, read on 2026-11-13.
[^22]: Tessera, built-in layouts: project claim A-02, kept in the claim register of the project. It describes this project, not another tool.
[^23]: Amethyst, built-in layouts: <https://github.com/ianyh/Amethyst/blob/development/README.md>, Amethyst v0.25.0, read on 2026-11-13.
[^24]: Tessera, custom layouts: project claim A-03, A-04, kept in the claim register of the project. It describes this project, not another tool.
[^25]: Amethyst, custom layouts: <https://github.com/ianyh/Amethyst/blob/development/README.md>, Amethyst v0.25.0, read on 2026-11-13.
[^26]: FancyZones (PowerToys), custom layouts: <https://learn.microsoft.com/en-us/windows/powertoys/fancyzones>, FancyZones (PowerToys) v0.102.3101, read on 2026-11-13.
[^27]: Tiling Shell, custom layouts: <https://github.com/domferr/tilingshell/blob/main/README.md>, Tiling Shell 18.0, read on 2026-11-13.
[^28]: Tessera, configuration: project claim A-07, A-30, kept in the claim register of the project. It describes this project, not another tool.
[^29]: Amethyst, configuration: <https://github.com/ianyh/Amethyst/blob/development/README.md>, Amethyst v0.25.0, read on 2026-11-13.
[^30]: Rectangle, configuration: <https://github.com/rxhanson/Rectangle/blob/main/README.md>, Rectangle v2.0.4, read on 2026-11-13.
[^31]: FancyZones (PowerToys), configuration: <https://learn.microsoft.com/en-us/windows/powertoys/fancyzones>, FancyZones (PowerToys) v0.102.3101, read on 2026-11-13.
[^32]: komorebi, configuration: <https://github.com/LGUG2Z/komorebi/blob/master/README.md>, komorebi v0.1.41, read on 2026-11-13.
[^33]: Tiling Shell, configuration: <https://github.com/domferr/tilingshell/blob/main/README.md>, Tiling Shell 18.0, read on 2026-11-13.
[^34]: Polonium, configuration: <https://github.com/zeroxoneafour/polonium/blob/master/readme.md>, Polonium v1.2.2, read on 2026-11-13.
[^35]: Tessera, interface languages: project claim A-05, kept in the claim register of the project. It describes this project, not another tool.
[^36]: Rectangle, interface languages: <https://github.com/rxhanson/Rectangle/blob/main/README.md>, Rectangle v2.0.4, read on 2026-11-13.
[^37]: Tessera, latest stable release: project claim A-36, kept in the claim register of the project. It describes this project, not another tool.
[^38]: Amethyst, latest stable release: <https://github.com/ianyh/Amethyst/releases/tag/v0.25.0>, Amethyst v0.25.0, read on 2026-11-13.
[^39]: Rectangle, latest stable release: <https://github.com/rxhanson/Rectangle/releases/tag/v2.0.4>, Rectangle v2.0.4, read on 2026-11-13.
[^40]: FancyZones (PowerToys), latest stable release: <https://github.com/microsoft/PowerToys/releases/tag/v0.102.3101>, FancyZones (PowerToys) v0.102.3101, read on 2026-11-13.
[^41]: komorebi, latest stable release: <https://github.com/LGUG2Z/komorebi/releases/tag/v0.1.41>, komorebi v0.1.41, read on 2026-11-13.
[^42]: Tiling Shell, latest stable release: <https://github.com/domferr/tilingshell/releases/tag/18.0>, Tiling Shell 18.0, read on 2026-11-13.
[^43]: Polonium, latest stable release: <https://github.com/zeroxoneafour/polonium/releases/tag/v1.2.2>, Polonium v1.2.2, read on 2026-11-13.

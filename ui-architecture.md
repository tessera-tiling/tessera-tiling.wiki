# UI architecture

[[Home]] · [[Architecture|architecture]] · [[Development|development]] · [[Platform support|Support]]

This page is for contributors. It describes how Tessera builds its user interface: the Preferences window, the HUD, the tray menu and the notifications. For the full crate list, read [[Architecture|architecture]].

## Principle

One crate, `tessera-ui`, declares each surface. It does not depend on an operating system or a GUI toolkit. The provider crates (`tessera-ui-*`) make native widgets from these declarations.

1. **`tessera-ui` declares** the node tree, the stable node ids, the layout rules, the semantic tokens, the defaults, the validation and the state of each surface.
2. **Each provider applies** the declaration. It maps each semantic name to a native value through one table. It binds each `ControlKind` and `NodeKind` to a native widget.
3. **Fix visual defects in `tessera-ui` first.** When a spacing, alignment or size defect occurs in one toolkit, change the declared data in `tessera-ui`. Then all providers get the same fix.

`tessera-ui` never draws pixels. It never names a toolkit widget or an OS handle.

```mermaid
flowchart TD
    UI["tessera-ui: node tree (NodeKind, ControlKind, NodeId)"] --> Solver["LayoutSpec solver and DrawnValues"]
    Solver --> Tokens["Semantic names (Spacing, Color, Text, ControlSize, Measure)"]
    Tokens --> Tables["tessera-ui-tables: native value of each name, one module per system"]
    UI --> Model["PreferencesModel, UiEvent, ApplicationHandle"]

    Model -->|"static link (macOS, Windows)"| MacOS["tessera-ui-macos (AppKit)"]
    Model -->|"static link (Windows)"| Win["tessera-ui-windows (WinUI 3)"]
    Model -->|"run-time plugin (Linux)"| Plugin["libtessera_ui_plugin_gtk / _qt / _iced"]

    Plugin --> GTK["tessera-ui-gtk (plain GTK 4)"]
    Plugin --> Adw["tessera-ui-adwaita (libadwaita)"]
    Plugin --> Qt["tessera-ui-qt (Qt 6, Kirigami)"]
    Plugin --> Iced["tessera-ui-iced (experimental)"]
    GTK --> Kit["tessera-ui-gtk-toolkit"]
    Adw --> Kit
```

## Node tree

The code is in `crates/tessera-ui/src/toolkit/`.

- **Stable ids:** Each surface is a tree of nodes (`component.rs`). Each node has a stable `NodeId` (`id.rs`). `realize.rs` and `diff.rs` calculate the difference between two trees by `NodeId`. The provider then changes only the nodes that changed. It does not make the full widget tree again.
- **`NodeKind`** (`component.rs`): the structure and content parts. Examples are containers, stacks, grids, headings, labels, banners, cards and controls.
- **`ControlKind`** (`crates/tessera-ui/src/view_model/descriptor.rs`): the meaning of each control. Examples are a switch, a slider, a spin box, a drop-down list and a shortcut recorder. A provider must use the native control of the toolkit first. It draws a control itself only when the toolkit has no such control.
- **`LayoutSpec`** (`layout.rs`): a pure layout solver. It calculates padding, gaps, alignment, wrapping and size limits. It does not ask a GUI toolkit.
- **`DrawnValues`** (`drawn.rs`): the one logical value of each drawn token and measure, for example of layout preview cards and of the HUD. Thus drawn surfaces have the same proportions on all systems.

## Surfaces other than Preferences

The Preferences pages are in `crates/tessera-ui/src/preferences/pages/`. `tessera-ui` also declares these surfaces:

- **HUD:** `toolkit/hud.rs`, `src/hud/` (placement and fit) and `src/view_model/hud_model.rs`.
- **Tray:** `toolkit/tray.rs` and `src/tray/`.
- **Notifications:** `src/notification/` (`NotificationStrategy`).
- **Autostart:** `src/autostart/` (`AutostartProvider`).

The OS services that show these surfaces are in the platform crates: `tessera-ui-platform-freedesktop`, `tessera-ui-platform-macos` and `tessera-ui-platform-windows`.

## Semantic names and native exceptions

`tessera-ui` contains no color palette, no toolkit pixel constant and no OS font name. `crates/tessera-ui/src/toolkit/names.rs` defines closed enums with an `ALL` list for each: `Spacing`, `Color`, `Text`, `ControlSize` and `Measure`.

The native value of each name for each system is in `tessera-ui-tables`, in the modules `adwaita`, `gtk`, `iced`, `macos` and `windows`. This crate is pure data. Thus each host can calculate the geometry of each system. Each table uses an exhaustive `match`. Thus the compiler shows a missing name.

`crates/tessera-ui/src/toolkit/native_exceptions.rs` defines the closed list **E1 to E5**. These are the only native values that a provider can keep:

| Exception | What stays in the provider |
|---|---|
| **E1** | System semantic colors. The core has no hex values. |
| **E2** | System font family and text scale. |
| **E3** | Natural sizes of native controls. |
| **E4** | Constants of protocols and platform APIs. |
| **E5** | Conversion of platform units (points, DIPs, logical pixels). |

`PEER_TOLERANCE_CEILING` (same file) sets the maximum position tolerance of each provider library. The value can only decrease.

## State and events

All UI state is in `tessera-ui`. Providers keep no state of their own that has authority.

- **State:** `PreferencesModel` (`src/preferences/model.rs`) holds the values that the Preferences window shows. `PreferencesDraft` (`src/view_model/`) holds the edits that are not yet applied. `WindowSession` and `RefreshGate` (`src/preferences/window_session.rs`, `src/preferences/refresh_gate.rs`) decide when an open window can rebuild.
- **Validation:** `src/preferences/parse.rs` checks text input, for example numbers, shortcut chords and rule lists. It returns typed errors with `tessera-i18n` message ids.
- **Events:** Native widgets send neutral `UiEvent` values (`src/toolkit/event.rs`). `src/preferences/edit/` changes them into typed `PreferencesChange` values (`src/preferences/change.rs`) or into named actions, for example `RESET_LAYOUTS_ACTION` and `SET_LANGUAGE_ACTION`.
- **Application duties (`src/application/`):** A provider talks to the host only through `ApplicationHandle`. Its duty traits are `AppLifecycle`, `ActionBus`, `Timers`, `Clipboard`, `HudHost`, `PreferencesHost` and `TrayHost`.

## Providers

Each provider implements `UiProviderFactory` (`crates/tessera-ui/src/provider/probe.rs`). `UiRegistry` (`src/provider/registry.rs`) selects a provider. The user selects the provider with **Preferences style** on the **Application** page, or with `TESSERA_UI`. Read [[Preferences|preferences]].

| Crate | System | What it does |
|---|---|---|
| `tessera-ui-gtk-toolkit` | Linux | GTK 4 code that the next two providers share: the Preferences window, the HUD, the peers and the application runtime. |
| `tessera-ui-gtk` | Linux | Plain GTK 4 provider. It follows the desktop theme. Default on XFCE. |
| `tessera-ui-adwaita` | Linux | libadwaita provider. Tessera loads libadwaita when it runs. Default on GNOME. |
| `tessera-ui-qt` | Linux | Qt 6 and Kirigami provider for KDE Plasma. The Preferences window and the HUD are in QML. |
| `tessera-ui-iced` | Linux, macOS, Windows | Experimental iced provider. You must select it. On macOS and Windows it is in the build only with the `ui-iced` feature of `tessera-app`. |
| `tessera-ui-macos` | macOS | AppKit provider. |
| `tessera-ui-windows` | Windows 11 | WinUI 3 provider. |

## Run-time plugins on Linux

On Linux, the `tessera` binary links no GUI toolkit. `tessera-app` (`src/platform/ui_plugin.rs`) loads the provider plugins when it runs:

| Plugin crate | Library | Linux package |
|---|---|---|
| `tessera-ui-plugin-gtk` | `libtessera_ui_plugin_gtk.so` (GTK and libadwaita) | `tessera-ui-gtk` |
| `tessera-ui-plugin-qt` | `libtessera_ui_plugin_qt.so` | `tessera-ui-qt` |
| `tessera-ui-plugin-iced` | `libtessera_ui_plugin_iced.so` | Not packaged |

Tessera looks for the plugins in `TESSERA_UI_PLUGIN_DIR`, or in `/usr/lib/tessera`.

The plugin ABI is in `crates/tessera-ui/src/plugin.rs` and `src/plugin/`:

- **Entry:** A plugin uses `export_ui_plugin!` to export `ENTRY_SYMBOL`. This function returns a `PluginHeader`. Optional symbols set the language (`LANGUAGE_SYMBOL`), the color scheme (`SCHEME_SYMBOL`) and the accent color (`ACCENT_SYMBOL`) when the user changes them.
- **Header check (`src/plugin/validate.rs`):** The header starts with `ABI_VERSION`, the `rustc` version and the `tessera-ui` version. `build.rs` calculates `TESSERA_UI_FINGERPRINT` from the `tessera-ui` boundary sources and `Cargo.lock`. `check_header` runs before the loader uses a Rust trait object. It checks that the plugin and the host have the same `rustc`, the same target and the same fingerprint. When they are different, the loader refuses the plugin.
- **Safety:**
  - Only the plugin module of `tessera-ui` uses `unsafe`.
  - No workspace crate sets a `#[global_allocator]`.
  - `entry` runs in `std::panic::catch_unwind`. Thus a panic never crosses the C ABI.
  - The loader never unloads a plugin. The `'static` references stay valid, and GObject and Qt types cannot be unregistered.

## Conformance

The shared conformance suite is in `tessera-ui-test-support` (`src/conformance/`). It checks that each provider shows all `ControlKind` values, section rows and navigation states in the same way. It also checks probes (`assert_probe_follows`) and the tolerance limit (`assert_tolerance_ratchet` against `PEER_TOLERANCE_CEILING`).

Each provider also has the test target `provider_core_values`. It fails when a provider repeats a value that the core decides.

Focused tests:

```sh
cargo nextest run --locked -p tessera-ui --test provider_conformance --test control_plan --test os_providers_contract_test --test plugin_abi
```

`crates/tessera-app/tests/preferences/` holds the tests of provider selection, plugin loading and parity between providers.

## Add a preference row

1. **Settings and configuration:** Add the key, the default and the limits to `tessera-settings`. Add the `CONFIG_KEYS` entry (`KeyKind::Preference`) to `tessera-config`.
2. **Text:** Add the label, the description and the error messages to all 10 catalogs in `crates/tessera-i18n/i18n/<locale>/tessera.ftl`.
3. **Model and tree (`tessera-ui`):**
   1. Add the field to `PreferencesModel` and to `PreferencesChange`.
   2. Add a `ControlId` in `src/preferences/edit/control_id.rs`. Handle the edit and the validation in `src/preferences/edit/` and `parse.rs`.
   3. Declare the row in the page that holds the setting, under `src/preferences/pages/`. Use the existing `NodeKind`, `ControlKind` and semantic names.
4. **Providers:** When you add a `ControlKind` or a semantic name, the exhaustive `match` statements show each provider and table that must change.
5. **Tests:** Run `cargo nextest run --locked -p tessera-ui` and `cargo nextest run --locked -p tessera-i18n --test locale_parity`.

## Add a UI provider

1. Make the crate `crates/tessera-ui-<name>`. On Linux, also make a plugin crate that uses `export_ui_plugin!`.
2. Implement `UiProviderFactory`. Add a module with the native values of all semantic names to `tessera-ui-tables`. Build the `NodeId` tree with `realize` and `diff`.
3. Use `ApplicationHandle` for the application duties. Send `UiEvent` values. Do not change local state.
4. Register the provider in `crates/tessera-app/src/platform/ui.rs`. Add it to the conformance suite. Check all controls against `PEER_TOLERANCE_CEILING`.

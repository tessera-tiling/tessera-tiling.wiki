# Architecture

[[Home]] · [[UI architecture|ui-architecture]] · [[Development|development]] · [[Adding a backend|adding-a-backend]] · [[Platform support|Support]]

This page is for contributors. It describes how the Tessera code is divided and how the parts work together.

Tessera is a **cooperative tiling controller**. It is not a window manager, and it does not replace the window manager or the compositor of the session. Tessera reads the windows and the monitors and calculates the positions in a pure Rust core. Then it asks the window manager of the system to apply them.

## Overview

```mermaid
flowchart TD
    App["tessera-app: composition root, CLI, controller loop, platform seam"]
    Core["tessera-core: tiling policy, layouts, workspaces, conciliation"]
    Backend["tessera-backend: capability facets, SessionDriver, EventQueue, registry"]
    UI["tessera-ui: neutral UI tree, LayoutSpec solver, tokens, plugin ABI"]
    Ext["Extensions: ports for optional features"]
    Adapters["Backend adapters: x11, gnome, kwin, macos, windows"]
    Providers["UI providers: gtk, adwaita, qt, iced, macos, windows"]

    App --> Core
    App --> Backend
    App --> UI
    App --> Ext
    App --> Adapters --> Backend
    Providers --> UI
```

The dependencies always point to the pure domain crates:

- `tessera-core` has no dependency on an operating system, a GUI toolkit, YAML or i18n.
- `tessera-backend` depends on `tessera-core`. `tessera-core` does not depend on `tessera-backend`.
- `tessera-app` is the composition root. It connects the core, the backends, the UI providers, the configuration and the extensions.
- The test `cargo nextest run --locked -p tessera-backend --test dependency_rules` checks these rules.

## Extension seam

The workspace builds the binaries `tessera` and `tessera-gui` from `tessera-app`. `tessera_app::run` takes a `tessera_app::Extensions` value (`crates/tessera-app/src/extensions.rs`). This value holds the ports that an extension can fill:

| Port | What it does |
|---|---|
| `gate` | Decides whether a command can run before it has an effect. |
| `handlers` | Run the commands that the core does not run. |
| `services` | Services that the controller starts and stops. |
| `cli` | Subcommands that the extension adds to `tessera`. |
| `license` | Decides which extension features are available. The core value, `NoLicense`, makes none available. |
| `custom_layouts` | Makes the custom layout engine of each session. |
| `mcp_listener` | Makes the MCP listener of each session. |
| `context_profiles` | Follows the context profiles in each session. |
| `session_launcher` | Starts the applications of a window session that you restore. |
| `sync_folder` | Opens the folder that sync uses. |
| `mcp_tools` | The MCP tools that Preferences lists. |
| `sections`, `section_pages`, `pages` | The Preferences pages that the extension adds, with their state. |
| `tray` | The entries that the extension adds to the tray menu. |
| `icons` | The icons of the added pages and entries. |
| `program_license` | The license of the program that Preferences shows. |

`Extensions::none()` fills no port. With this value, a command that only an extension runs fails with `error-command-unavailable`. The `tessera` and `tessera-gui` binaries of `tessera-app` pass this value.

Tessera Pro fills these ports. Its source is in `crates/tessera-pro/` under the Elastic License 2.0. The crate `tessera-official` builds the official programs, which are the core with Tessera Pro. No core crate depends on that folder.

## Crates

This table lists the crates of the core. They are under GPL-3.0-or-later. The GNOME Shell extension and the KWin script are under GPL-2.0-or-later.

| Group | Crate | What it does |
|---|---|---|
| Domain | `tessera-core` | Tiling policy: geometry, layouts, state, rules, commands and conciliation. No OS, GUI, YAML or i18n dependency. |
| Settings | `tessera-settings` | Typed preferences, defaults, limits and validation. No YAML or file access. |
| | `tessera-config` | YAML configuration (`AppConfig`), diagnostics (`CONFIG_KEYS`) and file writes. It keeps keys that it does not know. |
| Localization | `tessera-i18n` | Fluent catalogs for 10 languages (`de`, `en`, `es`, `fr`, `it`, `ja`, `ko`, `pt-BR`, `ru`, `zh-CN`) and locale negotiation. |
| Control | `tessera-control` | Contract of the controller control port: requests, answers, session views and the local peer check. |
| | `tessera-frame` | Length-prefixed byte framing for the Rust IPC channels. |
| | `tessera-logfile` | Log file with size rotation, readable only by the owner, written together with standard error. |
| Backend port | `tessera-backend` | Backend registry, capability facets and the session contract. |
| | `tessera-backend-bridge` | Shared driver of the GNOME and KWin backends: wire types, session driver and wire policy. |
| | `tessera-backend-test-support` | Conformance kit for the adapters (`ConformanceHarness`). |
| Backend adapters | `tessera-backend-x11` | Xfwm4 on X11. |
| | `tessera-backend-gnome` | GNOME Shell on Wayland, through the Tessera GNOME Shell extension. |
| | `tessera-backend-kwin` | KWin on Wayland, through the Tessera KWin script. |
| | `tessera-backend-macos` | macOS Accessibility (AX). |
| | `tessera-backend-windows` | Win32, User32 and DWM on Windows. |
| UI model | `tessera-ui` | Neutral Preferences model, UI provider registry, HUD text, tray and notifications. It also defines the plugin ABI. |
| | `tessera-ui-tables` | Design values of each system (GNOME HIG, Xfce Greybird, libadwaita, Qt, iced, AppKit, Win32). |
| UI providers | `tessera-ui-gtk-toolkit` | GTK 4 code that the GTK and libadwaita providers share. |
| | `tessera-ui-gtk` | Plain GTK 4 provider. |
| | `tessera-ui-adwaita` | libadwaita provider. Tessera loads libadwaita when it runs. |
| | `tessera-ui-qt` | Qt 6 and Kirigami provider for KDE Plasma. |
| | `tessera-ui-iced` | Experimental iced provider. You must select it. The native providers stay the default. |
| | `tessera-ui-macos` | AppKit provider. |
| | `tessera-ui-windows` | WinUI 3 provider. |
| UI plugins | `tessera-ui-plugin-gtk`, `tessera-ui-plugin-qt`, `tessera-ui-plugin-iced` | Shared libraries that export the providers through the plugin ABI. |
| OS services of the UI | `tessera-ui-platform-freedesktop` | Linux tray (StatusNotifierItem), notifications and autostart. |
| | `tessera-ui-platform-macos` | Menu bar item, notifications, LaunchAgent autostart and run loop. |
| | `tessera-ui-platform-windows` | Notification area icon, toasts, `Run` registry autostart, HUD window and single-instance mutex. |
| Composition root | `tessera-app` | The `tessera` and `tessera-gui` binaries, the CLI, the controller loop and the platform seam (`src/platform*`). |
| Support | `tessera-app-build-support`, `tessera-app-test-support`, `tessera-ui-test-support`, `tessera-ui-linux-test-support` | Build and test helpers. |

The crates of Tessera Pro are in `crates/tessera-pro/`. They are under the Elastic License 2.0:

| Folder | Crate | What it does |
|---|---|---|
| `features/` | `tessera-pro` | The extension that adds the Pro features to the core. |
| `licensing/` | `tessera-license` | Reads and checks license keys. |
| `mcp/` | `tessera-mcp` | The MCP server for AI agents. |
| `protocol/` | `tessera-protocol` | The messages between Tessera and the layout worker (`PROTOCOL_VERSION`). |
| `worker/` | `tessera-worker` | The separate program `tessera-layout-worker`, which runs custom layouts. |
| `official/` | `tessera-official` | The official programs: the core with Tessera Pro. |
| `preview/` | `tessera-pro-preview` | Previews of the Pro pages for tests. |

## The `Session` model

The tiling state is a pure state machine around `tessera_core::model::Session`. `Session` keeps five parts apart. Thus an assumption never replaces an observed fact.

1. **Observed state:** `windows`, `outputs`, `workspaces`, `active_window`, `observed_seq` (`ObsSeq`) and `validity` (`SessionValidity`). `Session::observe` writes these fields.
2. **User intent:** `intent` (`SessionIntent`). It holds the user actions that a later snapshot must show, for example a focus change or a workspace change.
3. **Model:** `areas`, one `Area` for each workspace and output. An area holds the window order, the weights, the BSP trees and the focus history. The model also holds `layouts` (`LayoutSlot` to `SlotLayout`) and `natural_sizes`.
4. **Policy:** `policy: Arc<Policy>`. A configuration reload or a toggle replaces it in one step. It controls margins, gaps, minimum sizes and layout memory.
5. **Placements:** The target `Rect` of each window, from `Session::placements_for_output`. Backend requests, overflow checks and diagnostic output use this result.

The flow of one tick:

```mermaid
flowchart TD
    Tick["Backend tick (events + snapshot)"] --> Capture["FrameConciliation::capture"]
    Capture --> Observe["Session::observe"]
    Observe --> Command["apply_command(&mut Session, Command) → Result#60;Applied, CoreError#62;"]
    Command --> Plan["FrameConciliation::plan_frames"]
    Plan --> Conciliate["LayoutConciliator::reconcile + Gate"]
    Conciliate --> Decision["Decision (released intents, corrections)"]
    Decision --> Execute["App::reconcile_now -> SessionDriver facets"]
    Execute -->|"next tick"| Settle["SettleOutcome -> LayoutConciliator::settle"]
    Settle -.-> Capture
```

- **Commands and effects:** `apply_command` (`crates/tessera-core/src/commands.rs`) receives a `Command` and returns `Result<Applied, CoreError>`. On success, `Applied` holds the `Effect` values. `tessera-core` does no I/O. `tessera-app` applies each `Effect` to the backend or the UI.
- **Observed confirmation:** A move or a resize is `Applied` only when the adapter reads the requested geometry from the session.

## LayoutConciliator

`LayoutConciliator` (`crates/tessera-core/src/conciliation/`) decides which geometry and state requests go to the backend, and when to stop. It does not read a clock. The caller gives `now: Instant` to `reconcile(observed, held, now)`.

- **Orders:** Each window has a maximum of one order for each `Slot` (`Frame`, `Iconify`, `Workspace`).
- **Planned frames and one-off frames:** `plan_frames(&[Placement])` sets the layout result for the active workspace. It removes the planned orders of windows that are not in the placements. `order_frame(window, frame)` sends one frame, for example to move a floating window to another output. This order stays until it is satisfied or Tessera stops it.
- **Generation:** Each order gets a `u64` generation that always increases. Each stop (`GiveUp`) is reported a maximum of one time for each generation.
- **Retry budget (`RetryPolicy`):** The defaults are `max_attempts = 2` and `settle_timeout = 500ms` (`conciliation/settle.rs`). The budget is filled again only when the order stays satisfied or explained for `settle_timeout`.
- **Rearm backoff:** When a frame order uses all its attempts, `rearm_backoff` waits before the next attempt. The wait starts at `REARM_FLOOR` (2 s), doubles after each stop, and stops at `REARM_CEILING` (30 s).
- **Slow windows (`Gate`):** A window that applies requests after `late_threshold()` is slow. `Gate` holds the frame requests whose target overlaps a slow window that moves on the same workspace. When windows swap positions in a cycle with no other block, `Gate` releases the full cycle together.
- **Settlement:** `SettleOutcome` has a `SettleStatus`: `Applied`, `Clamped`, `Rejected` or `Suppressed`. `explains(outcome, observed)` accepts a `Clamped` result whose size changed to the observed size. A `Clamped` frame that kept the requested size but moved is a displacement by the window manager, for example by a panel. It stays a divergence.
- **Result:** `reconcile` returns `Reconciliation { corrections, divergences, explained, pending, give_up }`. Divergences are `FrameMismatch`, `StillMapped`, `WrongWorkspace` and `Missing`. A `GiveUp` has a `GiveUpAction`: `Teach`, `Release` or `Announce`.

## FrameConciliation

`FrameConciliation` (`crates/tessera-app/src/wiring/frame_conciliation/`) connects `Session`, `LayoutConciliator` and the side effects of `tessera-app`:

- **Planned placements:** It keeps the last placements of each output on the active workspace. A workspace change clears them. When you disconnect an output, its placements go away.
- **Late outcomes:** Outcomes that arrive after the last snapshot wait in `unobserved_outcomes`. `capture` gives them to `LayoutConciliator::settle` before it reads the new snapshot.
- **One executor:** `App::reconcile_at` gets `held_windows()` (pointer drags and drops), calls `FrameConciliation::reconcile` and executes each correction. This is the only path in `tessera-app` that sends geometry requests to the backend.
- **Window limit:** `LimitIconified` records the windows that Tessera minimized because of the window limit. Tessera minimizes such a window only one time while the window stays over the limit. Thus, when the user restores the window from the taskbar, Tessera does not minimize it again.
- **Relayout debt:** `owe(RelayoutCause)` records the first reason for a relayout. `take_owed()` pays it.

## Window decorations

`crates/tessera-app/src/wiring/decorations/` applies the `window-decorations` setting (`keep` or `hide-tiled`):

- **Recovery without state:** When Tessera first sees a window, `DecorationPolicy` asks the backend to restore it if it is not tiled. The window holds its own restore data. Thus a new controller restores windows that a crashed controller left without title bars.
- **Partial restore:** When a window is full screen or on another workspace, the adapter can return `OperationResult::Partial`. Tessera completes the restore when the window comes back.
- **Timing:** After Tessera hides decorations, it waits until the session shows the change, but not longer than `HIDE_SETTLE` (500 ms). After failures, the wait starts at `RETRY_BASE` (1 s) and doubles a maximum of `RETRY_MAX_SHIFT` (6) times (`crates/tessera-core/src/timing.rs`).
- **Restore at exit:** When Tessera stops, or when you change the setting, `restore_all` restores all windows.

## Overflow and window limit

`crates/tessera-core/src/overflow.rs` and `crates/tessera-core/src/window_limit.rs` handle windows that do not fit:

- **Learned minimum sizes (`LearnedMinimum`):** When the window manager keeps a window larger than its target, Tessera records the accepted size. The layout then uses it as the minimum.
- **Overflow actions (`OverflowPolicy`):** When the minimum sizes do not fit in the output, Tessera uses one of these actions: `MoveToOutput`, `Float`, `ShrinkNeighbors` or `Minimize`.
- **Window limit:** When `window_max_count` is not zero, Tessera minimizes the windows over the limit. `window_limit_range` keeps the main panes. `new_windows_to_main` decides which end of the order the oldest window is on.

## Window rules

`should_float` (`crates/tessera-core/src/rules/float.rs`) decides if a window floats. Read [[Rules|rules]] for the user view.

- Rules match an `IdentityField` (for example `WmClass`, `BundleId`, `ProcessName`, `AppUserModelId`, `AppId`) with `*` patterns. These patterns are case-sensitive. The patterns of the `id` key ignore case.
- `window_titles` entries are regular expressions. They are case-sensitive and not anchored.

## Controller loop

`crates/tessera-app/src/runtime/` runs the controller:

- **Tick order (`poller/tick.rs`):**
  1. Read the pending `SignalIntent` (reload or stop).
  2. Apply the backend events. When `next_deadline()` is due, use `tick_fresh()`. An inventory read failure counts as a failed poll.
  3. Count the failures in sequence. At `BACKEND_FAILURE_LIMIT` (10), `stop_arranging` turns tiling off and Tessera shows a notice. When a service manager supervises Tessera, the loop then stops and the service manager starts Tessera again.
  4. Run the queued tray actions (`TrayAction`), then the queued MCP jobs.
  5. Show the queued HUD messages and announcements.
  6. Update the tray menu and handle quit or relaunch.
- **Wake state (`wakeup/machine.rs`):** `WakeState` decides when the loop sleeps or runs a tick. `HEARTBEAT` (1 s) is the longest sleep, so the watchdog continues. `next_wake` ignores a deadline at or before the start of the tick. Thus a past deadline does not cause a busy loop.
- **Service manager (`daemon.rs`):** `DaemonNotifier` sends `Ready`, `Reloading`, `Watchdog` and `Stopping`. On Linux these are `sd-notify` messages. The watchdog moves only when the loop makes real progress. On macOS and Windows these messages do nothing. `ReadinessGate` sends `READY=1` one time, after the first good layout pass.

## Backend port

The backend integration uses ports and adapters. Read [[Adding a backend|adding-a-backend]] for the steps.

- **Static registration:** `backend_registry()` (`crates/tessera-app/src/platform/entry.rs`) puts the adapters of the target OS into a `BackendRegistry`. There are no backend plugins. One adapter serves a session. When the user requests an unknown or unavailable backend, selection fails. Tessera does not silently use another backend.
- **Factory:** Each adapter implements `BackendFactory` (`crates/tessera-backend/src/registry.rs`). `probe()` examines the session without changes and returns an available `OperationSet`, a degraded set, or an `UnavailableReason`. `open()` returns a `Box<dyn SessionDriver>`.
- **Facets:** `SessionDriver` (`crates/tessera-backend/src/session.rs`) requires only `snapshot()`, `events()`, `tick_fresh()` and `screen_space()`. All other capabilities are optional facets that return `None` by default. A missing operation returns an `UnsupportedReason`. It never returns a false success.
- **Event queue:** `EventQueue` (`crates/tessera-backend/src/events/queue.rs`) starts to drop events at `EVENT_QUEUE_LIMIT` (4096). Its `Eviction` policy decides which event goes first. After a loss, `ResyncTracker` asks for a full snapshot.
- **Backoff:** `tessera_core::backoff::Backoff` uses `FREE_FAILURES = 3`, `BASE_COOLDOWN = 100ms` and `MAX_COOLDOWN = 5s`. Time comes in as an `Instant` parameter.
- **Conformance:** Each adapter runs the shared contract suite. The suite tests only the operations that `probe()` declares.

## UI

`tessera-ui` owns the node tree of each surface, the `LayoutSpec` solver, the semantic tokens and the state. The providers map these names to native widgets.

On Linux, the `tessera` binary links no GUI toolkit. It loads `libtessera_ui_plugin_gtk.so`, `libtessera_ui_plugin_qt.so` or `libtessera_ui_plugin_iced.so` when it runs, through the plugin ABI (`ABI_VERSION` in `crates/tessera-ui/src/plugin.rs`). Read [[UI architecture|ui-architecture]].

## Settings and configuration

- **`tessera-settings`:** Preferences, limits, defaults, the shortcut grammar and validation. It has no YAML and no file access.
- **`tessera-config`:** YAML (`serde-saphyr`), `AppConfig`, `CONFIG_KEYS` and file writes. Preference keys (`KeyKind::Preference`) stay as written in `AppConfig::extra`. Thus `save_config` keeps the spelling of the user, and keeps comments and unknown keys.

## Boundaries

- **Environment:** `clippy.toml` forbids `std::env::var`, `var_os`, `vars`, `vars_os` and `home_dir`. The lint is on at the root of each crate that is not an adapter. The platform seam (`crates/tessera-app/src/platform*`) reads the environment and passes the values down.
- **Platform code:** Only `crates/tessera-app/src/platform*`, the backend adapters and the UI providers contain OS conditions. The `AGENTS.md` of a crate names each exception. Neutral crates get `tessera_ui::Platform` as a value.
- **Unsafe code:** `tessera-core`, `tessera-config`, `tessera-backend`, `tessera-i18n` and `tessera-control` forbid or deny `unsafe`. In `tessera-ui`, only the plugin module uses `unsafe`.
- **Errors:** Ports and adapters use typed `thiserror` errors. `tessera-app` converts them to `AppError` and translates them.
- **Text:** Core translation catalogs live in `crates/tessera-i18n/i18n/<locale>/tessera.ftl` for all 10 languages. `cargo nextest run --locked -p tessera-i18n --test locale_parity` checks parity between these catalogs.

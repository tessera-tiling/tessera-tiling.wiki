# Adding a window-manager backend

[[Home]] · [[Architecture|architecture]] · [[UI Architecture|ui-architecture]] · [[Development|development]] · [[Platform support|Support]]

A backend is the adapter between the tiling core and one window manager or compositor. This page describes the traits in `tessera-backend` and the rules for coordinates and window frames. It also describes the conformance tests and the evidence that a profile needs before Tessera announces support. Send questions and proposals to the [issue tracker](https://github.com/tessera-tiling/tessera-tiling/issues).

> [!IMPORTANT]
> An adapter alone does not make a profile supported. Tessera announces support for one complete profile only: OS, version, session, integration and architecture. [Announcing support](#announcing-support) lists the evidence.

## Rules

| Rule | Where the code is |
|---|---|
| Tessera never becomes the window manager. It reads the state and asks the window manager of the session to do each operation. | `tessera-core`, `tessera-backend` |
| Each backend compiles into the binary. There is no backend plugin loader. Each OS file in `crates/tessera-app/src/platform/` registers its adapters in `compiled_backends()`. | `linux.rs`, `macos.rs`, `windows.rs`, `other.rs` |
| One adapter serves a session. When the user requests a backend that is unknown or unavailable, selection fails. The registry does not select a different backend in its place. | `BackendRegistry::select` |
| Each operation that can fail on a platform is a separate `BackendOperation`. An adapter reports an operation that it does not implement as unsupported, never as a success. | `crates/tessera-backend/src/capabilities/` |
| A change counts as applied only when the session shows the new state. A request that the window manager received is not an applied change. | `OperationResult::Applied { observed, at }` in `crates/tessera-backend/src/operation.rs` |

The crates that you work with:

| Crate | Role |
|---|---|
| `tessera-core` | The tiling policy. It has no protocol, toolkit or configuration dependency. |
| `tessera-backend` | `BackendFactory`, `BackendRegistry`, `BackendSlug`, `SupportTier`, `SessionDriver`, the facet traits and the event queue. |
| `tessera-backend-test-support` | The shared contract suite (`contract` module) and the conformance kit (`ConformanceHarness`). |
| `tessera-backend-x11` | The xfwm4 adapter. It is the reference adapter. |
| `tessera-backend-kwin`, `tessera-backend-gnome` | The KWin and GNOME Shell adapters. They talk to a KWin script or a GNOME Shell extension through `tessera-backend-bridge`. |
| `tessera-backend-macos`, `tessera-backend-windows` | The macOS Accessibility adapter and the Windows User32 and DWM adapter. |
| `tessera-app` | The composition root. It registers the adapters for each OS. |

## The adapter contract

```mermaid
flowchart LR
    Factory["BackendFactory (id, serves, probe)"] --> Probe["Probe (OperationSet)"]
    Probe -->|"available / available_degraded"| Open["open(&Probe) -> SessionDriver"]
    Open --> Core["Required: snapshot(), events(), tick_fresh(), screen_space()"]
    Open --> Facets["Optional facets (geometry, focus, workspace, outputs, shortcuts, ...)"]
```

### `BackendFactory`

`BackendFactory` is in `crates/tessera-backend/src/registry.rs`.

| Method | What your adapter must do |
|---|---|
| `id()` | Return the `BackendSlug` of the adapter. The xfwm4 adapter returns `BackendSlug::new("xfwm4")`. |
| `aliases()` | Return the other names that the configuration accepts. The default is no alias. |
| `support_tier()` | Return `SupportTier::Verified` or `SupportTier::Experimental`. The default is `Verified`. Every shipped adapter uses `Verified`. |
| `primary_identity_field()` | Return the `IdentityField` that holds the application id: `WmClass`, `BundleId`, `ProcessName`, `AppUserModelId` or `AppId`. The default is `WmClass`. |
| `serves(&SessionFacts)` | Tell which sessions the adapter is for. |
| `probe()` | Examine the session. Do not take the role of the window manager. Return `Probe::available(OperationSet)`, `Probe::available_degraded(…)` or `Probe::unavailable(UnavailableReason)`. Declare only the operations that you implement. |
| `open(&Probe)` | Return a `Box<dyn SessionDriver>`. |
| `open_inspection()`, `probe_inspection()` | Optional. They give the read-only session that the diagnostic dumps use. |
| `endpoint()`, `package()`, `permission_gate()` | Optional. Use them for a compositor endpoint, an installable compositor package or an OS permission. |

### `SessionDriver` and facets

`SessionDriver` is in `crates/tessera-backend/src/session.rs`. Four methods have no default:

- `snapshot()` returns the windows, the workspaces and the outputs.
- `events()` returns the pending `BackendEvent` values. It must not block.
- `tick_fresh()` is a `tick()` that always reads the windows from the session. When your `tick()` always does this, return `self.tick()`.
- `screen_space()` tells which `ScreenSpace` the coordinates use.

The other methods have defaults. Examples are `tick()`, `wake_fd()`, `next_deadline()`, `held_windows()`, `native_drag_tiling()`, `builtin_output()` and `output_handle()`.

Each other capability is a facet. The facet traits are in `crates/tessera-backend/src/facets/`:

| Module | Traits |
|---|---|
| `geometry.rs` | `GeometryRequest`, `GeometrySubmit`, `WindowMinimize`, `WindowMaximize`. A geometry result has a `GeometryStatus`: `Applied`, `Clamped`, `Rejected` or `Suppressed`. |
| `focus.rs` | `WindowFocusRead`, `WindowFocusRequest` |
| `workspace.rs` | `WorkspaceEnumeration`, `WorkspaceActivation`, `WindowWorkspaceMove`, `WindowSticky` |
| `outputs.rs` | `OutputEnumeration`, `OutputGeometry`, `PointerPosition` |
| `above.rs`, `background.rs` | `WindowAbove`, `WindowBackground` |
| `fullscreen.rs` | `WindowFullscreen` |
| `size_limits.rs` | `WindowSizeLimitsRead` |
| `decorations.rs` | `DecorationFacet` |
| `shortcuts.rs` | `GlobalHotkeyRegister`, `GlobalHotkeyUnregister` |
| `picker.rs` | `PickerFacet`. A pick stops after `PICK_TIMEOUT` (10 seconds). |

`crates/tessera-backend/src/inspection.rs` holds `InspectionFacet` for the diagnostic dumps.

Tiling needs the 9 operations in `BackendOperation::TILING_REQUIRED`: `WindowEnumerate`, `WindowObserve`, `WindowGeometryRead`, `WindowMove`, `WindowResize`, `WindowFocusRead`, `OutputEnumerate`, `OutputGeometryRead` and `OutputObserve`. When an adapter has fewer, it can open only for diagnostics (`BackendRegistry::select_diagnostic`). The `OperationSet` from `probe()` must agree with the facets that your `SessionDriver` gives.

## Coordinates and window frames

### `ScreenSpace`

`ScreenSpace` is in `crates/tessera-backend/src/facets/inventory.rs`. It has two values:

- `ScreenSpace::Root`: all outputs share one plane with one origin. An output to the left of or above the primary output has negative coordinates.
- `ScreenSpace::OutputRelative`: each output has its own origin.

### Scale

On Windows, the adapter uses per-monitor DPI awareness (`SetProcessDpiAwarenessContext`) and reads the effective DPI of each monitor (`MDT_EFFECTIVE_DPI`). `RationalScale::from_dpi` in `crates/tessera-core/src/geometry/scale.rs` changes the DPI to an exact ratio. This prevents rounding errors from floating-point values.

### Frame extents

`FrameExtents` in `crates/tessera-backend/src/facets/inventory.rs` gives the size of the window decorations around the client area. A window reports `extents: Option<FrameExtents>`:

- Use `None` when the size is not known.
- Use `Some(FrameExtents::default())` only when you know that the window has no border.

The Windows adapter reads `DWMWA_EXTENDED_FRAME_BOUNDS` to find the visible frame of a window. The xfwm4 adapter reads `_NET_FRAME_EXTENTS` (`crates/tessera-backend-x11/src/xfwm4/ewmh/read.rs`).

## Rules that the tests check

- **Unsupported is explicit.** A missing operation returns an `UnsupportedReason`, for example `NotImplemented`. It never returns a success.
- **Declare reduced operation.** When an operation works with less accuracy, return `Probe::available_degraded` with a `DegradedReason`.
- **Applied means observed.** Return `Applied` only after you read the new frame from the session. When the window manager changed or refused the request, return `Clamped` or `Rejected`.

## Steps

1. Make the crate `crates/tessera-backend-<name>`. Implement `BackendFactory` and `SessionDriver`. `Xfwm4BackendFactory` in `crates/tessera-backend-x11/src/adapter.rs` is the reference.
2. In your factory, set `id()`, `aliases()`, `support_tier()` and `primary_identity_field()`. A new adapter starts as `SupportTier::Experimental`. Set this value yourself, because the default is `Verified`.
3. Register the factory in `compiled_backends()` in the platform file of its OS under `crates/tessera-app/src/platform/`. Add the crate to `[workspace.dependencies]` in the root `Cargo.toml` and to `crates/tessera-app/Cargo.toml`. The registration must do nothing until a caller starts `probe` or `open`.
4. If selection needs a compositor endpoint, add a function to `INTEGRATIONS` in `crates/tessera-app/src/platform/linux.rs`. `serve_kwin` and `connect_gnome` are the examples. The function must return at once for a session that the adapter does not serve.
5. Add new unavailable reasons to `UnavailableReason` in `crates/tessera-backend/src/error.rs`. Add the text for each reason in `unavailable_reason_text` in `crates/tessera-app/src/error/reason_text.rs`. Add each message id to all 10 catalogs in `crates/tessera-i18n/i18n/<locale>/tessera.ftl`.
6. Write the tests in the next section.

## Tests

| Level | Where | What it shows |
|---|---|---|
| Backend selection | `crates/tessera-app/tests/windows_and_platform/platform_backend_selection.rs` | Each session selects the correct adapter or refuses. |
| Registry and facets | `crates/tessera-backend/tests/`, for example `backend_registry.rs`, `registry_permutations.rs`, `atomic_capabilities_contract.rs` and `capability_matrix_and_unsupported_contract.rs` | Probe and refusal behavior. An unsupported operation never returns a success. |
| Conformance | `crates/tessera-backend-<name>/tests/backend_conformance.rs`. For X11, the file is in `tests/contract/`. | The adapter passes the full contract. |
| Adapter | `crates/tessera-backend-<name>/tests/` | Protocol behavior, coordinate math and frame extents. See `crates/tessera-backend-x11/tests/` for examples. |

For the conformance test, implement `ConformanceHarness` from `tessera_backend_test_support::contract::conformance` on a fake of your session. Then call `run(&harness)`. It returns a `Vec<Violation>`, and the test must check that the vector is empty. The kit runs every check, the capability table of the profile and the declared unsupported cases. A check that fails must have a `Waiver` with a date and a reason. A waiver for a check that passes is also a violation. Each of the five adapters has a `backend_conformance.rs` file that you can copy.

Run the tests with Nextest:

```sh
cargo nextest run --locked -p tessera-backend-<name>
cargo nextest run --locked -p tessera-backend --test dependency_rules
```

On Linux, a test that opens a window must run under a private X server and session bus: `xvfb-run -a dbus-run-session -- cargo nextest run --locked …`. Never run it on your own desktop session. [[Development|development]] gives the other test rules.

## Announcing support

A new adapter stays experimental until all of these conditions are true for the complete profile:

1. The profile covers the latest stable release of the OS and the window manager. The support manifest pins the exact version. The xfwm4 adapter uses xfwm4 4.20.0 as its reference.
2. The conformance test and the shared contract tests pass.
3. CI evidence exists for the same commit.
4. A smoke run passes in a real session of that profile. A virtual server or a container is for development only. It does not prove a real session.

Support depends only on public, documented platform APIs.

## Consent for compositor integrations

Some adapters need code inside the compositor: a GNOME Shell extension or a KWin script. Tessera never installs or removes this code without the user.

- The user installs and removes it on the page **Areas and windows** of [[Preferences|preferences]], or with `tessera gnome-extension install|remove|status` or `tessera kwin-script install|remove|status`. The command asks for confirmation on the terminal. The `--yes` flag gives the consent in advance.
- The adapter checks the handshake, the health and the version before it uses the integration. A missing or incompatible integration gives `UnavailableReason::IntegrationAbsent` or `UnavailableReason::IntegrationIncompatible`.
- A persistent OS permission, such as macOS Accessibility, needs the consent of the user. Tessera checks the permission again while it runs. When the user removes the permission, the operation becomes unsupported.

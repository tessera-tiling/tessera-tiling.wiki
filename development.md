# Development

[[Home]] · [[Architecture|architecture]] · [[UI Architecture|ui-architecture]] · [[Adding a backend|adding-a-backend]] · [[Platform support|Support]]

This page tells you how to build Tessera from source, run the tests, read the logs, change a translation and prepare a commit. Before you change code, read [[Architecture|architecture]], the repository `AGENTS.md` and `CONVENTIONS.md`, and the `AGENTS.md` file of each crate that you change.

## Toolchain

`rust-toolchain.toml` pins Rust **1.100.1**. The workspace uses edition 2024 and Cargo resolver 3. The root `Cargo.toml` sets `rust-version = "1.100"`.

| Platform | What you must install |
|---|---|
| Linux, GTK and libadwaita | GTK 4.18 or later with development headers, libadwaita, `pkg-config`, a C toolchain, D-Bus and libxkbcommon. Tests that open a window also need `xvfb-run` and `dbus-run-session`. |
| Linux, Qt | Qt 6 with Qt Quick Controls, Kirigami and Kirigami Addons, a C++ compiler and CMake. |
| macOS | Xcode Command Line Tools on Apple silicon. |
| Windows | The MSVC build tools. |

On Linux, `.github/actions/install-distro-packages/install.sh` lists the exact packages for each distribution.

## Workspace

The workspace holds the crates under `crates/`. [[Architecture|architecture]] lists each crate and its layer. The core is under GPL-3.0-or-later. The source of Tessera Pro is in `crates/tessera-pro/` under the Elastic License 2.0. Read its [README](https://github.com/tessera-tiling/tessera-tiling/blob/beta/crates/tessera-pro/README.md) before you change or build it.

## Build and run

```sh
# Type-check every crate
cargo check --workspace --all-targets --locked

# Build the controller and the GTK user-interface plugin
cargo build -p tessera-app -p tessera-ui-plugin-gtk

# Run the controller with the plugin that you built
TESSERA_UI_PLUGIN_DIR="$PWD/target/debug" target/debug/tessera
```

The `tessera-app` crate builds two binaries: `tessera` and `tessera-gui`. They are the core, without the Pro features. The crate `tessera-official` builds the programs with the Pro features. [[Installation and channels|install]] gives the command. On Linux, the binary contains no GUI toolkit. It loads `libtessera_ui_plugin_gtk.so` or `libtessera_ui_plugin_qt.so` at run time. `TESSERA_UI_PLUGIN_DIR` is an override for developers and tests. A process that runs with elevated rights ignores it.

## Tests

Use [Nextest](https://nexte.st) for all Rust tests. `.config/nextest.toml` defines the profiles `default`, `tier1`, `tier2`, `tier3` and `tier4`. Use `cargo test` only for doctests and for test programs with their own harness, for example the Qt tests in `tessera-ui-qt`.

```sh
# One crate
cargo nextest run --locked -p tessera-core

# One test target
cargo nextest run --locked -p tessera-i18n --test locale_parity
cargo nextest run --locked -p tessera-backend --test dependency_rules

# Doctests
cargo test --workspace --doc --locked
```

Obey these rules:

- On Linux, a test that opens a window must run under a private X server and a private session bus. Use `xvfb-run -a dbus-run-session -- cargo nextest run --locked …`. Never run it on your own display or your own session bus.
- A test that cannot find a tool did not run. A skipped test is not a pass.
- On macOS, a test that needs the Accessibility permission must run from a signed test bundle. The section "macOS Accessibility" in the repository `AGENTS.md` gives the procedure. Do not run such a test as a bare `cargo` binary. Each bare run adds an entry in System Settings that you must remove by hand.

The Linux job in `.github/workflows/ci.yml` runs these commands:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
xvfb-run -a dbus-run-session -- cargo nextest run --profile tier3 --workspace --all-targets --locked --no-fail-fast
xvfb-run -a dbus-run-session -- cargo test --workspace --doc --locked --no-fail-fast
```

## Logs and diagnostics

Tessera writes logs through `tracing`. The `RUST_LOG` variable sets the filter:

```sh
RUST_LOG=tessera_app=debug,tessera_backend=debug target/debug/tessera
```

To see what Tessera finds in the session, use `tessera --debug-info` and the `tessera debug` commands. [[CLI and diagnostics|cli-and-diagnostics]] describes them.

## Translations

All text that a user can see comes from the Fluent catalogs in `crates/tessera-i18n/i18n/<locale>/tessera.ftl`. There are 10 locales: `en`, `pt-BR`, `es`, `fr`, `de`, `it`, `ru`, `zh-CN`, `ja` and `ko`. `en` is the default and the fallback. The text of the Pro features is in `crates/tessera-pro/features/i18n/<locale>/tessera-pro.ftl`.

1. Give each new message an id in lowercase, with hyphens and no dots.
2. Start the id with `error-`, `ui-`, `hud-`, `log-`, `cli-` or `language-`.
3. Add the id to all 10 catalogs.
4. Run `cargo nextest run --locked -p tessera-i18n --test locale_parity`.

`tessera-core` returns typed error codes and never translated text. The presentation crates map each code to a catalog id.

## Code rules

The repository `AGENTS.md` holds the full list. These rules apply most often:

- **Platform code.** A platform `cfg` is permitted only in `crates/tessera-app/src/platform.rs`, in `crates/tessera-app/src/platform/` and in the adapter crates (`tessera-backend-<name>`, `tessera-ui-<name>`). Tests and build scripts are exempt. For any other file, write the reason in the `AGENTS.md` of its crate.
- **Environment.** Only the composition root reads the process environment. Tests, build scripts and a toolkit crate that reads its own variable are exempt. `clippy.toml` forbids `std::env::var`, `var_os`, `vars`, `vars_os` and `home_dir` in other code.
- **Errors.** Each port and adapter returns its own `thiserror` enum and never `AppError`. Do not add `Result<_, String>` in crate `src/` code.
- **Dependencies.** Add a dependency only when you need it. `.cargo/config.toml` sets `global-min-publish-age = "3 days"`, so Cargo does not use a release younger than 3 days. Run `cargo deny check` after you add a dependency. `deny.toml` bans `serde_yaml` and `global-hotkey`.
- **Signatures.** When you change a signature, change every caller, fixture and export in the same commit. Do not add shims or aliases.

## Commits

1. Run `cargo fmt --all --check`.
2. Run `cargo clippy --workspace --all-targets --locked -- -D warnings`.
3. Run the tests for each crate that you changed.
4. Stage each file by its path. Do not use `git add -A`, `git add .` or `git commit -a`.
5. Sign the commit with `git commit -S`. Use the Conventional Commits form, for example `fix(backend-x11): …`.
6. Put changes to the core and changes to `crates/tessera-pro/` in two commits.
7. Add the line of the contributor agreement to the description of the pull request. See the next section.

Do not edit `CHANGELOG.md`. The release tool writes it from the commit messages.

### Contributor agreement

The core is under GPL-3.0-or-later, and the folder `crates/tessera-pro/` is under the Elastic License 2.0. A pull request is merged only after its author accepts the Contributor Licence Agreement in [CONTRIBUTING.md](https://github.com/tessera-tiling/tessera-tiling/blob/beta/CONTRIBUTING.md). To accept it, add this line to the description of the pull request:

```text
I accept the Tessera Contributor Licence Agreement.
```

## Documentation

The website is in the `homepage` repository. The wiki is the `wiki/` submodule of that repository. Run `git submodule update --init` to get it.

```sh
# In the homepage repository
npm ci
npm run dev     # local preview with Astro
npm run build   # static build
npm run check   # build, then run the site checks
```

Wiki images are in `wiki/images/`. A page refers to an image by a path from the wiki root, for example `images/layouts/tall.svg`.

The layout diagrams come from an example program in `tessera-ui`:

```sh
cargo run -p tessera-ui --example generate_layout_svgs
```

The program writes the SVG files into `crates/tessera-ui/assets/layouts/`. The wiki keeps its own copies in `images/layouts/`.

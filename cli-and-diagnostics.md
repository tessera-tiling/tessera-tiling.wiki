# CLI and diagnostics

[[Home]] · [[Configuration reference|configuration]] · [[AI agents|ai-agents]] · [[FAQ|faq]]

This page lists the `tessera` command, its flags and its subcommands. Only the start modes (`tessera`, `--preferences`, `--autostart`, `--preferences-window`) open a user interface. All other commands print their result and stop, except `layout watch` and `mcp`, which continue to run. An unknown flag or subcommand gives a usage error. It does not start Tessera.

On Windows, `tessera-gui.exe` is the same program without a console window. It accepts only the start modes.

## Core and Pro

Most commands are core commands. They are free. These commands or actions need [[Tessera Pro|tessera-pro]]:

- `mcp`
- `profile use` and `profile auto`
- `session save`, `session restore` and `session rename`
- `sync set-folder`, `sync now` and `sync resolve`
- `layout new`, `layout check` and `layout watch`

When Pro is not active, Tessera refuses these commands with "This feature requires Tessera Pro. Activate a license key to use it." A build without Tessera Pro refuses them with "this build of Tessera does not include this command". The `license` commands work without an active license.

The exit status is 0 for success and 1 for an error. It is 4 when a command needs Pro, and 5 when `session restore` cannot put all windows in place.

For each command with its options and its description, see [[Commands reference|commands-reference]].

## Start Tessera

```sh
tessera [--preferences | --autostart]
```

| Command | What it does |
|---|---|
| `tessera` or `tessera --preferences` | Starts Tessera and opens the **Preferences** window. When Tessera already runs, it shows the Preferences window of the running Tessera. |
| `tessera --autostart` | Starts Tessera without a window. The login entry uses this mode. Only the welcome window can open, if you did not answer it yet. |
| `tessera --preferences-window` | Opens only the Preferences window, as a client of the running Tessera. Tessera itself uses this mode when its interface cannot show the window. |

When the last flag of these three is in the command, it is the flag that applies.

## Global flags

| Flag | What it does |
|---|---|
| `-h`, `--help` | Shows the help and stops. |
| `-V`, `--version` | Shows the version and stops. You cannot use it with other flags. |
| `-v`, `--verbose`, `--log` | Changes the log level from `info` to `debug`. `RUST_LOG` has priority over this flag. |

Tessera writes its log to standard error. Thus, `--json` output on standard output stays clean. Tessera also writes the log to a file. It does not write the file when you start it in a terminal.

| System | Log file |
|---|---|
| Linux | `$XDG_STATE_HOME/tessera/logs/tessera.log`. Usually this is `~/.local/state/tessera/logs/tessera.log`. |
| macOS | `~/Library/Logs/Tessera/tessera.log` |
| Windows | `%LOCALAPPDATA%\Tessera\Logs\tessera.log` |

To open the folder, click **Open the log folder** on the **About and diagnostics** page of [[Preferences|preferences]]. Read the log before you share it. It can have personal data.

## Settings for one run

These flags apply only when you start Tessera. They have priority over `tessera.yml` for that run. They do not change the file. The subcommands do not accept them.

| Flag | What it does |
|---|---|
| `--tiling-enabled`, `--tiling-disabled` | Turns tiling on or off. |
| `--window-margins`, `--no-window-margins` | Turns the window margins on or off. |
| `--window-max-count <N>` | Sets the maximum number of tiled windows. |
| `--window-margin-size <N>` | Sets the window margin size in pixels. |

## Diagnostics

### `--debug-info`

```sh
tessera --debug-info [--include-apps] [--json]
```

Shows a report about the environment. Use it before you report a problem. Each line has a key. These are the most useful keys:

| Key | What it shows |
|---|---|
| `tessera` | The version |
| `desktop`, `session-type` | The desktop and the session type that Tessera found |
| `ui-provider` | The interface that Tessera uses |
| `ui-plugin` | Each Linux interface plugin that Tessera loaded |
| `backend-status` | Shows only when the backend is experimental |
| `capabilities`, `unavailable-operations` | What the backend can do, and what it cannot do |
| `config` | The path of `tessera.yml` and its state: missing, loaded or invalid |
| `monitors`, `windows` | The monitors, and the windows that Tessera manages |

Add `--include-apps` to show the open applications. Add `--json` to get JSON output.

### `debug windows` and `debug apps`

```sh
tessera debug windows [--include-unmanaged] [--redact-window-titles] [--json]
tessera debug apps [--include-unmanaged] [--json]
```

- `debug windows` lists the windows that the backend sees, with their id, class, position and size, and management state.
- `debug apps` lists the open applications and the values that identify them. Use these values to write [[Rules|rules]].
- `--include-unmanaged` also lists the windows that Tessera does not tile. `debug windows` gives the reason.
- `--redact-window-titles` hides the window titles. Use it before you share the output.

### `config doctor` and `config diff`

```sh
tessera config doctor [--json]
tessera config diff [--json]
```

- `config doctor` reads `tessera.yml` and lists each problem with its code. When the file has no problem, it prints `OK`.
- `config diff` lists each setting that is different from the default value.

## Control the running Tessera

These commands send a request to the running Tessera. Tessera must run.

On macOS, the commands `do`, `layout suggest`, `profile`, `session` and `sync` cannot reach the running Tessera in this version. Use the menu bar icon, the shortcuts and Preferences there.

### `do`

```sh
tessera do <action> [--json]
```

Runs one action, for example `tessera do cycle-layout` or `tessera do toggle-float`. The action names are the same as the shortcut action names. Read [[Shortcuts|shortcuts]].

### `layout suggest`

```sh
tessera layout suggest [--output <key>] [--apply] [--json]
```

Shows the layout that Tessera suggests for each monitor. `--output` selects one monitor. `--apply` uses the suggestion. Read [[Layout suggestions|layout-suggestions]].

### `profile`

```sh
tessera profile list | status | use <name> | auto [--json]
```

`list` and `status` show the context profiles. `use` selects a profile. `auto` lets the conditions select the profile again. Both need [[Tessera Pro|tessera-pro]]. Read [[Context profiles|context-profiles]].

### `session`

```sh
tessera session save <name> [--replace]
tessera session restore <name> [--no-launch]
tessera session list | show <name>
tessera session delete <name> [--force]
tessera session rename <from> <to>
```

All `session` commands accept `--json`. `save`, `restore` and `rename` need Tessera Pro. Read [[Window sessions|window-sessions]].

### `sync`

```sh
tessera sync status
tessera sync set-folder <path>
tessera sync disable
tessera sync now
tessera sync resolve <key> --take local|remote
```

`status` and `disable` are free. `set-folder`, `now` and `resolve` need Tessera Pro. Read [[Sync|sync]].

## Tessera Pro commands

A Pro build adds these commands:

| Command | What it does |
|---|---|
| `tessera license activate <file>` | Activates a license key from a file. Use `-` to read the key from standard input. |
| `tessera license status` | Shows the license state. |
| `tessera license deactivate` | Releases the seat of this computer. The seat counts until its lease ends, up to 30 days. The key file stays. |
| `tessera license remove` | Deletes the key file. The seat stays in use until you deactivate it or its lease ends. |
| `tessera layout new <slug>` | Makes a new custom JavaScript layout. |
| `tessera layout check <file>` | Checks a custom layout. |
| `tessera layout watch <file>` | Checks a custom layout again each time that you save it. |

Read [[Tessera Pro|tessera-pro]] and [[Custom JavaScript layouts|custom-layouts]].

## System integration

### `service`

```sh
tessera service install | uninstall | status | start | stop | enable | disable | reload | restart [--json]
```

- On Linux, these commands control the systemd user unit `tessera.service` through `systemctl --user`. A normal start of Tessera does not use `systemctl`.
- On macOS, these commands control the LaunchAgent of Tessera through `launchctl`. This LaunchAgent starts Tessera again after a crash.
- On Windows, only `restart` is available. It stops the running Tessera and starts a new one.

### `gnome-extension` and `kwin-script`

```sh
tessera gnome-extension install [--yes] | remove [--yes] | status
tessera kwin-script install [--yes] | remove [--yes] | status
```

These commands install, remove or check the integration for GNOME Shell or KWin. Each command asks before it makes a change, unless you add `--yes`. When no terminal can show the question, you must add `--yes`. Read [[GNOME (Wayland)|profile-gnome-wayland]] and [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]].

### `mcp`

```sh
tessera mcp
```

Connects standard input and standard output to the MCP server of the running Tessera. An AI client uses this command. It needs Tessera Pro. The server uses the socket `$XDG_RUNTIME_DIR/tessera/mcp.sock` on Linux, the socket `$TMPDIR/tessera/mcp.sock` on macOS and a named pipe on Windows. Read [[AI agents|ai-agents]].

## Shell completions and manual page

The Linux packages include these files:

| File | For |
|---|---|
| `tessera.bash` | Bash completion |
| `_tessera` | Zsh completion |
| `tessera.fish` | Fish completion |
| `tessera.1` | The manual page |

## Environment variables

| Variable | What it does |
|---|---|
| `TESSERA_LANG` | Sets the interface language. It has priority over the **Language** preference and the system language. `auto` is the same as no value. |
| `TESSERA_UI` | Selects the interface, for example `adwaita`, `gtk`, `qt` or `winui`. It has priority over the `ui-style` setting. |
| `TESSERA_UI_PLUGIN_DIR` | Linux only. The folder of the interface plugins. Tessera ignores it when it runs with elevated rights. The path must be absolute. The default folder is `/usr/lib/tessera`. |
| `RUST_LOG` | A `tracing` filter, for example `RUST_LOG=tessera_app=debug`. It has priority over `--verbose`. |
| `TESSERA_OPERATION_TRACE_DIR` | A folder. Tessera writes timing traces of window operations into it. |
| `TESSERA_OPERATION_TRACE_NAME` | The name part of the trace file when `TESSERA_OPERATION_TRACE_DIR` is set. |
| `XDG_CONFIG_HOME` | Changes the configuration folder on Linux and Windows. macOS ignores it. |

The configuration path for each system is on its profile page: [[XFCE (X11)|profile-xfce-x11]], [[macOS|profile-macos]] and [[Windows|profile-windows]].

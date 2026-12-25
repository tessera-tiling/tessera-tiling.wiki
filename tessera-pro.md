# Tessera Pro

[[Home]] · [[Preferences|preferences]] · [[Custom JavaScript layouts|custom-layouts]] · [[AI agents|ai-agents]] · [[CLI and diagnostics|cli-and-diagnostics]]

Tessera Pro is an individual license. You pay one time. There is no subscription. One key works on a maximum of 3 computers at the same time.

Tiling stays free on all systems. Layouts, rules, shortcuts and the tray menu need no license.

## What Pro unlocks

| Feature | Systems |
|---|---|
| [[Custom JavaScript layouts|custom-layouts]] | Linux, macOS, Windows |
| [[MCP server for AI agents|ai-agents]] | Linux, macOS, Windows |
| Named layout presets | Linux, macOS, Windows |
| [[Sync between machines|sync]] | Linux, macOS, Windows |
| [[Context profiles|context-profiles]] | Linux, macOS, Windows |
| [[Window sessions|window-sessions]] | Linux, macOS, Windows |

A layout preset keeps a layout, the main pane size and the main pane count under a name. On macOS, an authorized [[AI agent|ai-agents]] can use the MCP tools `save_preset` and `apply_preset`. On Linux and Windows, run these actions with [[tessera do|cli-and-diagnostics#do]]:

- `save-preset-<name>` saves the current layout as a preset.
- `apply-preset-<name>` uses the preset.
- `delete-preset-<name>` deletes the preset. This also works without Pro.

## Without a license

Without a license, Tessera shows no Pro items. In the **Pro** group of [[Preferences|preferences]], you see only **Activate**. This page lists the features of Pro. The other Pro pages, their search results, the custom layouts on the **Layouts** page and the Pro entries of the tray menu are not there.

- A shortcut, a command or an AI agent that asks for a Pro action gets the answer "This feature requires Tessera Pro. Activate a license key to use it."
- `tessera sync status` and `tessera sync disable` work without a license.

When you activate a key, the Pro items appear in the open window. You do not have to start Tessera again.

### When Pro stops

Pro stops when you deactivate this computer, when you remove the license, or when the license service ends the license, for example after a refund. Then:

- Tessera shows "Tessera Pro is no longer active."
- The Pro items go away. If a Pro page is open, **Activate** takes its place.
- Sync and the MCP server stop. The base configuration replaces the active context profile, and a built-in layout replaces a custom layout.
- Tessera deletes nothing. Your custom layout files, presets, profiles, window sessions, sync folder and settings stay saved. They are available again when Pro is active.

## Buy a key

Tessera Pro costs US$ 19.99. To buy it, open the [Pro page](https://tesseratiling.app/en/pro/). The payment uses Stripe. The key comes by e-mail.

To ask for a refund, write to `contact@tesseratiling.app` in 14 days or less after you buy. After a refund, the Pro features stop. The free features continue to work.

## Recover a lost key

1. Open [keys.tesseratiling.app/recover](https://keys.tesseratiling.app/recover).
2. Type the e-mail address that you used to buy the key, and send the form.
3. Open the link in the e-mail. The link works one time, for 30 minutes.
4. Copy the key from the page. Then activate it.

The same page can deactivate all seats of the license. Use this if you no longer have a computer that uses a seat.

If you get no e-mail, write to `contact@tesseratiling.app` with your receipt.

## Activate a key

1. Open the **Activate** page of [[Preferences|preferences]].
2. Paste the key in **License key**.
3. Click **Activate**.

Activation goes online and uses one of the 3 seats of the license. The page then shows "Licensed to *name*" and "Seat lease valid until *time*".

- **Deactivate this computer** releases the seat of this computer. The key stays on the computer.
- **Remove license** removes the key from this computer. This works offline, but it does not release the seat. To free the seat for another computer, deactivate first.

On the command line:

```sh
tessera license activate key.txt
tessera license activate -
tessera license status
tessera license deactivate
tessera license remove
```

On macOS, the running Tessera does not learn of a key that you activate with this command. Activate the key in Preferences, or start Tessera again.

`activate -` reads the key from standard input. The command reads a maximum of 4096 bytes. Tessera removes spaces and line breaks at the start and at the end of the key. If Tessera refuses a key, the message gives the reason.

## Seats and leases

- A key works on a maximum of 3 computers at the same time. Each active computer uses one seat.
- Activation gives the computer a lease of 30 days. Tessera renews the lease every 7 days.
- Pro keeps working offline, also after the 30 days. It stops when the license service refuses a renewal, for example after a refund. The free features continue to work.
- You can move a seat between your own computers as often as you want. A released seat becomes free when its last lease ends, at most 30 days later.

## The key file

Tessera keeps the key in the file `license.key` in its state folder. Tessera never puts the key in `tessera.yml`, because you can sync and share that file. A copied key file does not activate Pro. Activate the key on each computer.

| System | File |
|---|---|
| Linux | `$XDG_STATE_HOME/tessera/license.key`. Usually this is `~/.local/state/tessera/license.key`. |
| macOS | `~/Library/Application Support/Tessera/license.key` |
| Windows | `%LOCALAPPDATA%\Tessera\license.key` |

`tessera license status` shows the status of the running Tessera when it can contact it. If no instance answers, including on macOS, the command checks the local license state. If the running Tessera reads a different file, or has a different status, the command shows a warning. This can occur when Tessera starts with a different `XDG_STATE_HOME`, for example as a systemd user service.

## The source code

The source of the Pro features is public in the folder [`crates/tessera-pro/`](https://github.com/tessera-tiling/tessera-tiling/tree/beta/crates/tessera-pro) of the Tessera repository. It is under the Elastic License 2.0. This license is source-available, not open source. The official programs are under the [Tessera EULA](https://tesseratiling.app/license/). The core is under GPL-3.0-or-later.

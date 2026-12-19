# Sync between machines

[[Home]] · [[Preferences|preferences]] · [[Configuration reference|configuration]] · [[Tessera Pro|tessera-pro]] · [[CLI and diagnostics|cli-and-diagnostics]]

Sync keeps your settings the same on more than one computer. It is a [[Tessera Pro|tessera-pro]] feature on Linux, macOS and Windows.

Tessera uses no server and no account for sync. Tessera writes your shared settings to a folder. A sync client that you use copies the folder to your other computers. Examples are Syncthing, Nextcloud, Dropbox, iCloud Drive and a network share. Tessera then reads the settings of the other computers from the folder.

## Turn on sync

1. Make a folder that your sync client shares between the computers.
2. Open the **Sync** page of [[Preferences|preferences]].
3. Next to **Sync folder**, click **Choose folder…** and select the folder.
4. Do steps 2 and 3 on each other computer. Select the copy of the folder on that computer.

On the command line, run `tessera sync set-folder <path>`.

The folder must be an absolute path to a folder that exists and that you can write to. Tessera refuses a folder in its own configuration or state folders. Tessera reads and writes only in `<folder>/Tessera/`. Each computer writes only to its own folder in `Tessera/machines/`.

Tessera keeps the folder path only on this computer.

## Turn off sync

Click **Turn off sync**, or run `tessera sync disable`. You do not need Pro to turn off sync or to see its status.

## What Tessera syncs

- The settings of `tessera.yml`, except the local settings below.
- Your [[custom JavaScript layouts|custom-layouts]].

## What Tessera does not sync

- [[Window sessions|window-sessions]].
- [[Context profiles|context-profiles]].
- Keys that Tessera does not know, for example keys from a newer version.
- These local keys: `active-layout`, `debug-layout-info`, `disable-padding-on-builtin-display`, `hide-menu-bar-icon`, `ignore-menu-bar`, `restore-layouts-on-launch`, `show-support-requests`, `tessera-output-layouts`, `tessera-workspace-layouts`, `workspace-assignments`, `sync-local-keys` and all keys that start with `mcp-`.

## Keep a setting local

To keep a setting different on one computer, add its key to `sync-local-keys` on that computer. Tessera does not send this setting and does not take it from other computers.

```yaml
sync-local-keys:
  - window-margin-size
```

## When Tessera syncs

Tessera reads the settings of the other computers at these times:

- When Tessera starts.
- When Tessera loads the configuration again.
- Every 60 seconds.
- When you click **Sync now**, or run `tessera sync now`.

Tessera writes the settings of this computer after you save a change to a shared setting.

A sync client can copy files in any order. Tessera applies the settings of another computer only after all its files are complete. Until then, the page shows "Waiting for the sync client to deliver" and the names of the computers. When all is done, the page shows **Up to date**.

## Conflicts

If two computers change different settings, each computer gets both changes.

If two computers change the same setting before they sync, each computer keeps its own value. The **Sync** page then shows "Some settings changed on two machines at once. Choose which value to keep." For each setting, click **Keep this machine's value** or **Take the other machine's value**.

On the command line:

```sh
tessera sync status
tessera sync resolve window-margin-size --take local
tessera sync resolve window-margin-size --take remote
```

`tessera sync status` shows the folder, the last export, the last import, the computers and the conflicts. Add `--json` for JSON output.

## Privacy

The folder holds your settings as plain files. Tessera does not encrypt them. All persons who can read the folder can read your settings. This includes your sync provider. Use a sync client and a folder that you trust.

# Sync between machines

[[Home]] · [[Preferences|preferences]] · [[Configuration reference|configuration]] · [[Tessera Pro|tessera-pro]] · [[CLI and diagnostics|cli-and-diagnostics]]

Sync keeps your settings the same on more than one computer. It is a [[Tessera Pro|tessera-pro]] feature on Linux, macOS and Windows. Without Pro, Preferences does not show the **Sync** page. When Pro stops, sync stops, and Tessera keeps the folder.

Tessera uses no server and no account for sync. Tessera writes your shared settings to a folder. A sync client that you use copies the folder to your other computers. Examples are Syncthing, Nextcloud, Dropbox, iCloud Drive and a network share. Tessera then reads the settings of the other computers from the folder.

## Turn on sync

1. Make a folder that your sync client shares between the computers.
2. Open the **Sync** page of [[Preferences|preferences]].
3. Next to **Folder**, click **Choose folder…** and select the folder.
4. Do steps 2 and 3 on each other computer. Select the copy of the folder on that computer.

On the command line, run `tessera sync set-folder <path>`. The `tessera sync` commands do not work on macOS. See [[Control the running Tessera|cli-and-diagnostics#control-the-running-tessera]].

The folder must be an absolute path to a folder that exists and that you can write to. Tessera refuses a folder in its own configuration or state folders. Tessera reads and writes only in `<folder>/Tessera/`. Each computer writes only to its own folder in `Tessera/machines/`.

Tessera keeps the folder path only on this computer.

## The first sync

A new computer takes the settings of the folder for each setting that still has its built-in value. A setting that you changed on this computer stays, and Tessera shares it. If you changed the same setting on two computers, Tessera shows a conflict.

Under **Computers**, the **Sync** page shows each computer with its name, its system and the time of its last change. On Linux and Windows, `tessera sync status` shows this information in the terminal.

## Turn off sync

Click **Turn off**. On Linux and Windows, you can also run `tessera sync disable`. The commands `tessera sync disable` and `tessera sync status` also work without Pro.

## What Tessera syncs

- The settings of `tessera.yml`, except the local settings below. The list includes your shortcuts and your layout presets.
- Your [[context profiles|context-profiles]]. Two different lists of profiles make one conflict.
- Your [[custom JavaScript layouts|custom-layouts]].
- Your saved [[window sessions|window-sessions]].

A shortcut goes to the same place on the other system. Option is Alt. Command is the Super key or the Windows key. If a system refuses a shortcut, the **Shortcuts** page shows it.

## What Tessera does not sync

- Your license key, the logs and the backups.
- Keys that Tessera does not know, for example keys from a newer version.
- These local keys: `active-layout`, `debug-layout-info`, `disable-padding-on-builtin-display`, `hide-menu-bar-icon`, `ignore-menu-bar`, `independent-layouts-per-output`, `notify-new-version`, `restore-layouts-on-launch`, `session-shortcuts`, `tessera-output-layouts`, `tessera-workspace-layouts`, `tiling-enabled`, `ui-style`, `window-sessions-launch`, `workspace-assignments`, `sync-local-keys`, all keys that start with `screen-padding-` and all keys that start with `mcp-`.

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
- When you click **Sync now**. On Linux and Windows, you can also run `tessera sync now`.

Tessera writes the settings of this computer after you save a change to a shared setting.

A sync client can copy files in any order. Tessera applies the settings of another computer only after all its files are complete. Until then, the page shows "Waiting for the sync client to deliver" and the names of the computers. When all is done, the page shows **Up to date**.

If the folder is not there, for example on a disk that is not connected, the page shows "Tessera cannot find the folder". Your settings still apply. When the folder is back, click **Look again**.

## Different versions of Tessera

Computers exchange settings only when their versions of Tessera use the same sync format. If the formats are different, the **Sync** page tells you which computer to update. Until then, each computer keeps its settings and nothing is lost.

For a computer with an older format, the page gives the start of the name of its folder. If you do not use that computer any more, delete this folder in `<folder>/Tessera/machines/`. Do not delete the folder of a computer that is only off.

## When files are missing or old

Tessera remembers what it last synced on each computer. Thus, a lost file does not remove settings on your other computers.

- **The settings file is missing:** Tessera brings back the synced settings. A setting that you change after the loss stays.
- **All files of a synced folder are missing, and the folder had two files or more:** Tessera brings the files back. This can occur when a disk is not connected.
- **Another folder is in the place of a synced folder:** the files that the new folder does not have come back.

The **Sync** page then shows a message with the names of these files and folders.

In these cases, your other computers show a conflict and keep their files until you choose. See [[Conflicts|sync#conflicts]].

- The only file of a synced folder is missing.
- Two or more files of one folder are missing, or have an older text again. This can occur when you restore a backup.

On macOS and Windows, two files cannot have names that differ only in upper and lower case, such as `Grid.js` and `grid.js`. One of them then stays only on the other computers, and the **Sync** page tells you.

## Conflicts

If two computers change different settings, each computer gets both changes.

If two computers change the same setting before they sync, each computer keeps its own value. The **Sync** page then shows these settings. For each setting, click **Keep this one** or **Use the one from *computer***.

On the command line:

```sh
tessera sync status
tessera sync resolve window-margin-size --take local
tessera sync resolve window-margin-size --take remote
```

`tessera sync status` shows the folder, the last export, the last import, the computers and the conflicts.

## Monitors on different computers

Saved window sessions and context profiles can contain names of monitors. Another computer finds the monitor only if it has the same name there. In some cases the name is different. See [[Names of monitors|configuration#names-of-monitors]].

## Privacy

The folder holds your settings as plain files. Tessera does not encrypt them. All persons who can read the folder can read your settings. This includes your sync provider. Saved window sessions name the applications that you use. The name of a monitor can contain its serial number. Use a sync client and a folder that you trust.

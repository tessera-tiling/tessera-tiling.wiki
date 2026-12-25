# Upgrading

[[Home]] · [[Installation and channels|install]] · [[Configuration reference|configuration]] · [[FAQ|faq]]

This page tells you how to update Tessera. It also tells you which files Tessera moves during an update. Updates are the same for the free core and for [[Tessera Pro|tessera-pro]]. Your license key and your seat stay on the computer.

## Look for a new version

Tessera does not look for a new version unless you ask it to. Open the **Application** page of [[Preferences|preferences]] and go to the section **Updates**.

- Click **Check now** to look one time.
- Turn on **Tell me about new versions** to look once a day. The key is `notify-new-version`. The default is `false`.

When there is a new version, the **About and diagnostics** page shows it. Click **See what is new** to open its page in your browser. Tessera does not download or install it.

Tessera reads a public list. It sends no identifier, but the server sees your internet address. The Flatpak has no network access, so it does not look for new versions.

## All systems

1. Quit Tessera.
2. Install the new version with the method that you used before. With Homebrew, run `brew upgrade --cask tessera`. With the AUR, run `git pull` and `makepkg -si` in the folder `tessera-tiling-bin`. See [[Installation and channels|install]].
3. Start Tessera.

Your `tessera.yml` stays in its place. Tessera keeps the keys that it does not know. It never deletes them.

## Linux

Update `tessera-ui-gtk` or `tessera-ui-qt` together with `tessera`. The interface plugin must have the same version as the program.

If you use the systemd user service, restart it after the update:

```sh
systemctl --user restart tessera
```

## macOS and Windows: the configuration moved to `~/.config`

Tessera keeps the configuration in one folder on every system:

```text
~/.config/tessera/
```

When `XDG_CONFIG_HOME` holds an absolute path, the folder is `$XDG_CONFIG_HOME/tessera/`. Earlier releases used `~/Library/Application Support/Tessera` on macOS and `%APPDATA%\Tessera` on Windows.

**When Tessera moves the files.** The desktop program moves them when it starts and the new folder has no `tessera.yml`. Commands move nothing. Until the move, they read the former file.

**What Tessera moves.** Tessera moves `tessera.yml`, the `layouts` folder and its first start records. The licence, the state and the logs stay where they are. Tessera moves `tessera.yml` last, so the next start continues a move that stopped. It never replaces a file in the new folder.

**Links.** A linked file stays a link to the same file. If the former folder is a link, or is in a linked folder, its files stay in place and Tessera links them from the new folder.

**When both folders have a `tessera.yml`.** Tessera uses the file in the new folder. It changes neither file and writes a warning that names both folders.

**If the move fails.** Tessera stops and says that it could not move the configuration. It deletes nothing. Correct the cause, for example a permission. Then start Tessera again.

If Tessera asks for permission after an update, follow [[Give the permission|profile-macos#give-the-permission]].

## Windows

The Windows files have no Authenticode signature. After an update, SmartScreen can show a warning again. Check the download. Then click **More info > Run anyway**. For the portable `.zip`, quit Tessera, unblock the new `.zip` file, and replace the extracted files.

## The interface language

The default value of `language` is `auto`. Tessera then uses the language of your system. Tessera selects the language in this order:

1. The `TESSERA_LANG` environment variable.
2. The `language` key.
3. The preferred languages of your system.
4. English.

If you set a language, Tessera keeps it. To use the system language again, set `language: auto`. If the value is not known, Tessera tells you, keeps the value in the file, and uses `auto`.

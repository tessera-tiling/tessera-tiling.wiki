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

## macOS: the configuration folder moved

Old versions kept the configuration in `~/.config/tessera`. If `XDG_CONFIG_HOME` had an absolute path, they used `$XDG_CONFIG_HOME/tessera`. Now Tessera uses only this folder:

```text
~/Library/Application Support/Tessera/
```

The XDG variables now only tell Tessera which old folder to move.

**When Tessera moves the files.** Tessera does the move when it opens Preferences, runs in the background, or runs a `tessera service` or `tessera mcp` command. Other commands move nothing. Tessera moves the files when the old folder has a `tessera.yml` and the new folder has none.

**What Tessera moves.** Tessera moves all entries of the old folder, including the `layouts` folder. The moved entries replace entries with the same name in the new folder. Tessera moves `tessera.yml` last. If the move stops, the next start continues it.

**Links.** If the old folder is a link, or is in a linked folder, Tessera does not empty it. The files stay in their place. Tessera makes a link to each entry from the new folder.

**When both folders have a `tessera.yml`.** Tessera uses the new file. It does not change the old folder. Copy the settings that you need into `~/Library/Application Support/Tessera/tessera.yml`. Then delete the old folder yourself. Tessera never merges two files.

**If the move fails.** Tessera stops and shows `The configuration could not be moved to its new folder`. The entries that Tessera did not move stay in the old folder. Correct the cause, for example a permission. Then start Tessera again.

If you used version 1.0.0-beta.3 or older, give the permission again one time, because the signature changed in 1.0.0-beta.4. See [[macOS|profile-macos]].

## Windows

Tessera reads `%APPDATA%\Tessera\tessera.yml`. An old version can have a file in `%USERPROFILE%\.config\tessera\tessera.yml`.

- If only the old file exists, Tessera continues to use it.
- If both files exist, Tessera does not start. It shows the two paths. Set `XDG_CONFIG_HOME` to choose one, or delete one file.

Tessera never moves or copies these files.

The Windows files have no Authenticode signature. After an update, SmartScreen can show a warning again. Check the download. Then click **More info > Run anyway**. For the portable `.zip`, quit Tessera, unblock the new `.zip` file, and replace the extracted files.

## The interface language

The default value of `language` is `auto`. Tessera then uses the language of your system. Tessera selects the language in this order:

1. The `TESSERA_LANG` environment variable.
2. The `language` key.
3. The preferred languages of your system.
4. English.

If you set a language, Tessera keeps it. To use the system language again, set `language: auto`. If the value is not known, Tessera tells you, keeps the value in the file, and uses `auto`.

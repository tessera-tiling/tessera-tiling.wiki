# Start at login

[[Home]] · [[User guide|user-guide]] · [[Installation and channels|install]] · [[Preferences|preferences]] · [[Platform support|Support]]

Tessera can start when you log in. It then runs in the background with `tessera --autostart`. No window opens, but the welcome window can open if you did not answer it yet. Only one Tessera runs in a session.

Start at login is a free core feature. It needs no [[Tessera Pro|tessera-pro]] license.

## Turn on start at login

On a new installation, the welcome window has the check box **Open Tessera when I log in**. See [[Installation and channels|install]]. You can change the setting later:

1. Open [[Preferences|preferences]].
2. Open the **Application** page.
3. Turn on **Start at login**.

To stop the start at login, turn off **Start at login**. The **About and diagnostics** page shows the status in the **Autostart** line.

## Linux

**Start at login** sets two items:

- The XDG autostart entry `~/.config/autostart/app.tesseratiling.Tessera-autostart.desktop`. Only XFCE sessions read it (`OnlyShowIn=XFCE`).
- The systemd user unit `tessera.service`. GNOME and KDE Plasma sessions use it.

You can also control the systemd user unit with commands:

```sh
tessera service install   # writes the unit
tessera service enable    # starts Tessera at each graphical login
tessera service start     # starts Tessera now
tessera service status    # shows the status. Add --json for JSON output.
```

The other commands are `stop`, `disable`, `uninstall`, `reload` and `restart`. Tessera changes the systemd state only when you run one of these commands or change **Start at login**. `install` rewrites a unit that Tessera recognizes as its own, so it can overwrite your edits.

In the Flatpak, the **Start at login** control is not available. Preferences shows "Start at login cannot be set from inside the Flatpak sandbox."

## macOS

**Start at login** adds Tessera to the login items of macOS. At login, Tessera shows only its menu bar icon.

macOS can ask you to allow the login item. Then Tessera shows "Allow Tessera in System Settings › Login Items." Click **Allow in Login Items…** to open the system settings.

A login item does not start Tessera again after a crash. For that, use a LaunchAgent:

```sh
tessera service install
tessera service start
tessera service status
```

The LaunchAgent file is `~/Library/LaunchAgents/app.tesseratiling.Tessera.plist`. It starts Tessera again after a crash. It does not start Tessera again after you quit it from the menu bar. Use only one of the two methods.

## Windows

**Start at login** writes the value `Tessera` in the registry key `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`. The value starts `tessera-gui.exe`. When you turn off **Start at login**, Tessera removes the value.

Of the `tessera service` commands, Windows has only `tessera service restart`. The others stop with an error.

See [[Windows|profile-windows]].

## If start at login fails

Tessera shows `start at login could not be changed` and the cause. The switch goes back to its old position. See [[CLI and diagnostics|cli-and-diagnostics]].

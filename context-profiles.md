# Context profiles

[[Home]] · [[Configuration reference|configuration]] · [[Preferences|preferences]] · [[Tray and HUD|tray-and-hud]] · [[Tessera Pro|tessera-pro]]

A context profile changes some settings while its conditions are true. A condition can be the connected monitors, the time, the application in focus or the network. When the conditions stop, Tessera goes back to your base configuration. Context profiles are a [[Tessera Pro|tessera-pro]] feature on Linux, macOS and Windows.

A profile changes the settings in memory only. It does not write to `tessera.yml`. A change of profile does not close, minimize or reorder windows. Tessera arranges the windows again one time.

Without Pro, Tessera reads, checks and lists your profiles, but it applies none of them.

## Write a profile

Write your profiles in `tessera.yml`, under the key `profiles`:

```yaml
profiles:
  - name: docked
    priority: 20
    when:
      outputs: { connected-all: ["DP-1", "DP-2"] }
    set:
      layouts: [middle-wide, tall]
      output-layouts: { "DP-1": middle-wide }
      window-margin-size: 12
  - name: evening
    priority: 10
    when:
      time: { days: [mon, tue, wed, thu, fri], from: "18:00", to: "23:30" }
    set: { window-margin-size: 4 }
  - name: meeting
    when:
      focused-app: { field: app-id, pattern: "zoom*" }
    set: { layouts: [maximized] }
```

- `name`: 1 to 64 characters. Use lowercase letters, digits and `-`. Each name must be different.
- `priority`: a whole number. The default is 0.
- `when`: one or more conditions. All conditions must be true. For "this or that", write two profiles.
- `set`: the settings that the profile changes.

If a profile has an error, Tessera reports it and ignores the profile. The other profiles and the rest of the file still load. Examples of errors are an unknown key, a value out of range and a name that is used two times.

### Conditions

| Condition | It is true when |
|---|---|
| `outputs` | `connected-all`: all monitors in the list are connected. `connected-any`: one or more of them are connected. `count-at-least` and `count-at-most`: the number of connected monitors. |
| `time` | The local time is between `from` and `to` (`"HH:MM"`), on one of the `days` (`mon` to `sun`). If `to` is before `from`, the range goes past midnight. |
| `focused-app` | The window in focus matches `pattern` (a glob) in `field`. |
| `network` | `ssid`: the name of the Wi-Fi network matches the glob. `interface`: the name of the network interface matches the glob, for example `"enp*"`. |

### Settings that a profile can change

`layouts`, `output-layouts`, `window-margins`, `smart-window-margins`, `window-margin-size`, `screen-padding-top`, `screen-padding-right`, `screen-padding-bottom`, `screen-padding-left`, `window-max-count`, `rules-enabled` and `rules-disabled`.

A profile with another key is not valid. A profile cannot change shortcuts, AI agents, language or theme.

`output-layouts` sets a layout for a monitor. The value can be a layout key, a custom layout key or `preset:<name>`. When the profile stops, your own layout for the monitor comes back. If you select a layout on that monitor while the profile is active, your choice stays until the next profile change.

## Which profile is active

1. If you selected a profile yourself, it stays active until you select **Automatic** again.
2. If not, Tessera finds all valid profiles whose conditions are all true. The profile with the highest priority wins. If two profiles have the same priority, the first profile in the file wins. If no profile matches, the base configuration applies.

Tessera waits until a change is stable before it changes the profile:

| Change | Wait |
|---|---|
| Monitors | 2 seconds |
| Application in focus | 1.5 seconds |
| Network | 5 seconds |

A profile that the application in focus selects stays active for a minimum of 10 seconds.

When the profile changes, the notice shows "Profile: *name*", or "Profile: default".

## Select a profile

The **Profiles** page of [[Preferences|preferences]] has the heading **Context profiles**. It shows:

- The active profile and the reason.
- The switch **Choose the profile automatically**.
- Each profile, with its priority, the settings that it changes and **Use now**.
- **Edit in configuration file**, which opens the folder of the file.

Without Pro, the page shows **Requires Tessera Pro**.

The [[tray menu|tray-and-hud]] has a **Profile** submenu with **Automatic** and each valid profile. Without Pro, the submenu shows **Requires Pro**.

On the command line:

```sh
tessera profile list
tessera profile status
tessera profile use docked
tessera profile auto
```

Add `--json` for JSON output.

## What Tessera can know on each system

If Tessera cannot know a fact, a condition on that fact is false. `tessera profile status` lists each unknown fact and the reason.

| Fact | Linux | macOS | Windows |
|---|---|---|---|
| Connected monitors | Yes | Yes | Yes |
| Local time | Yes | Yes | Yes |
| Application in focus | Yes | Yes | Yes |
| Network interface | With NetworkManager | Yes | Unknown |
| Wi-Fi network name | With NetworkManager | Unknown | Unknown |

On macOS, the Wi-Fi network name needs Location Services permission. Tessera does not ask for this permission.

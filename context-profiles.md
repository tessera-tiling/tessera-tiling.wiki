# Context profiles

[[Home]] · [[Configuration reference|configuration]] · [[Preferences|preferences]] · [[Tray and HUD|tray-and-hud]] · [[Tessera Pro|tessera-pro]]

A context profile changes some settings while its conditions are true. A condition can be the connected monitors, the time, the application in focus or the network. When the conditions stop, Tessera goes back to your base configuration. Context profiles are a [[Tessera Pro|tessera-pro]] feature on Linux, macOS and Windows.

A profile changes the settings in memory only. It does not write to `tessera.yml`. A change of profile does not close or reorder windows. A lower `window-max-count` can minimize windows. A change that leaves too little room can also minimize windows if the overflow policy calls for it. Tessera arranges the windows again one time.

Without Pro, Tessera reads, checks and lists your profiles, but it applies none of them.

## Make a profile in Preferences

You need Tessera Pro for these steps.

1. Arrange your windows. Open the **Context profiles** page of [[Preferences|preferences]].
2. Click **New profile…**. Your connected monitors, their layouts and the present gap are already selected.
3. Type a name. The line "In the file" shows the name that the file gets. If the file cannot hold the letters of your name, for example "Дом 2", Tessera uses a name such as `profile-1`.
4. Under **When all of these are true**, select one or more conditions: monitors, network, application in focus or time of day.
5. Under **What changes**, select the layouts, the gap or the screen margin.
6. Read the line that tells you if the conditions are true now. **What goes in the file** shows the text that Tessera will write.
7. Click **Save profile**. If the button is off, the reason is next to it.

On Linux, the network condition uses the Wi-Fi name. On macOS, it uses the network interface, because macOS hides the Wi-Fi name. On Windows, the network condition is not available.

The list shows the profiles in their order. The first profile whose conditions are true is active. A new profile goes to the top. To change the order, drag a profile, or click **Move up** or **Move down**. Tessera then writes new `priority` numbers in the file.

To change a profile, click **Edit profile**. To delete it, click **Delete profile** there and confirm. The editor shows the settings that you wrote by hand and does not change them. Fields that Tessera does not know become comments in the file. If a profile has an error, click **Fix…**. After you save it, it goes to the end of the list.

## Write a profile in the file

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
- `priority`: a whole number from 0 to 100. The default is 0.
- `when`: one or more conditions. All conditions must be true. For "this or that", write two profiles.
- `set`: the settings that the profile changes.

If a profile has an error, Tessera reports it and ignores the profile. The other profiles and the rest of the file still load. Examples of errors are an unknown key, a value out of range and a name that is used two times.

### Conditions

| Condition | It is true when |
|---|---|
| `outputs` | `connected-all`: all monitors in the list are connected. `connected-any`: one or more of them are connected. `count-at-least` and `count-at-most`: the number of connected monitors. |
| `time` | The local time is between `from` and `to` (`"HH:MM"`), on one of the `days` (`mon` to `sun`). If `to` is before `from`, the range goes past midnight and belongs to the day on which it starts. |
| `focused-app` | The window in focus matches `pattern` (a glob) in `field`. |
| `network` | `ssid`: the name of the Wi-Fi network matches the glob. `interface`: the name of the network interface matches the glob, for example `"enp*"`. |

For `focused-app`, `field` is `wm_class` on X11, `app_id` on Wayland and `bundle_id` on macOS. On Windows, it is `process_name` or `app_user_model_id`. The value `any` compares all fields. The pattern is case-sensitive.

In `connected-all` and `connected-any`, you can use a port, such as `DP-1`, or the name of a monitor, such as `del-a0b1-0012ab34`. A port matches each monitor that you connect to it. A name matches the monitor on each port. See [[Names of monitors|configuration#names-of-monitors]].

### Settings that a profile can change

`layouts`, `output-layouts`, `window-margins`, `smart-window-margins`, `window-margin-size`, `screen-padding-top`, `screen-padding-right`, `screen-padding-bottom`, `screen-padding-left`, `window-max-count`, `rules-enabled` and `rules-disabled`.

A profile with another key is not valid. A profile cannot change shortcuts, AI agents, language or theme.

`layouts` replaces your layout cycle. `rules-enabled` and `rules-disabled` are lists with the `id` of each rule, for example `rules-disabled: [chat]`.

`output-layouts` sets a layout for a monitor. The value can be a layout key, a custom layout key or `preset:<name>`. When the profile stops, your own layout for the monitor comes back. If you select a layout on that monitor while the profile is active, your choice stays and becomes your own layout for the monitor.

## Which profile is active

1. If you selected a profile yourself, it stays active until you select **Automatic** again or restart Tessera.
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

The **Context profiles** page of [[Preferences|preferences]] shows:

- The active profile and the reason.
- The switch **Choose the profile automatically**.
- Each profile, with its priority, the settings that it changes and **Use now**.
- **See in the configuration file**, which shows the text of all profiles. You cannot edit the text there.

Without Pro, Preferences does not show this page. If Pro stops while the profile editor is open, the **Activate** page takes its place. Tessera drops the changes that you did not save. Your saved profiles do not change.

The [[tray menu|tray-and-hud]] has a **Profile** submenu with **Automatic** and each valid profile. Without Pro, the tray menu does not have this submenu.

On the command line:

```sh
tessera profile list
tessera profile status
tessera profile use docked
tessera profile auto
```

Add `--json` for JSON output. These commands do not work on macOS. See [[Control the running Tessera|cli-and-diagnostics#control-the-running-tessera]].

## What Tessera can know on each system

If Tessera cannot know a fact, a condition on that fact is false. `tessera profile status` shows "Known" or "Not yet observed" for each fact.

| Fact | Linux | macOS | Windows |
|---|---|---|---|
| Connected monitors | Yes | Yes | Yes |
| Local time | Yes | Yes | Yes |
| Application in focus | Yes | Yes | Yes |
| Network interface | With NetworkManager | Yes | Unknown |
| Wi-Fi network name | With NetworkManager | Unknown | Unknown |

On macOS, the Wi-Fi network name needs Location Services permission. Tessera does not ask for this permission.

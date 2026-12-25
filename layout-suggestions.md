# Layout suggestions

[[Home]] · [[Layouts|layouts]] · [[Preferences|preferences]] · [[Configuration reference|configuration]] · [[CLI and diagnostics|cli-and-diagnostics]]

Tessera can suggest a layout that fits the shape of each monitor. A suggestion changes nothing. The layout changes only when you click **Use** or run `tessera layout suggest --apply`.

This is a free core feature. It needs no [[Tessera Pro|tessera-pro]] license.

## When Tessera suggests a layout

Tessera examines a monitor in these conditions:

- The monitor connects, and Tessera has no layout for it. This includes the first start.
- The monitor changes shape, for example when you turn it to portrait.

Tessera suggests a layout only when the suggested layout is different from the current layout.

Tessera does not suggest a layout for a monitor in these conditions:

- You selected a layout for the monitor in this session.
- You applied a preset to the monitor.
- The configuration has a layout for the monitor.
- You dismissed the suggestion for this shape.

## Monitor classes

Tessera puts each monitor in a class. The class comes from the aspect ratio of the monitor. The class **Large** also uses the physical width that the system reports.

| Class | Condition | Suggested layout |
|---|---|---|
| **Portrait** | Narrower than 1:1 | `row` |
| Standard | From 1:1 to less than 2:1, and not large | None |
| **Ultrawide** | From 2:1 to less than 3:1. Example: 21:9. | `centered` |
| **Super ultrawide** | 3:1 or wider. Example: 32:9. | `adaptive-columns` |
| **Large** | From 1:1 to less than 2:1, and a reported width of 650 mm or more | `centered` |

A 16:9 or 16:10 monitor is standard, unless the system reports a width of 650 mm or more. An estimated width never makes a monitor large. See [[Layouts|layouts]] for `centered` and `adaptive-columns`.

## Measured or estimated width

The **Layouts** page of Preferences shows each monitor with its width. It also shows the class of each monitor that is not standard. The width is measured when the system reports the physical size of the monitor. If not, Tessera estimates the width at 96 pixels per inch.

Tessera does not use a reported size in these conditions:

- The size is zero.
- The size gives less than 50 or more than 600 pixels per inch.

Tessera then estimates the width. The `adaptive-columns` layout uses the same width.

| Profile | Source of the physical size |
|---|---|
| XFCE (X11) | The RandR output size in millimeters |
| GNOME (Wayland) | Mutter `DisplayConfig` `GetCurrentState`, read by the Tessera GNOME Shell extension |
| KDE Plasma (Wayland) | None. A KWin script cannot read the physical size, so Tessera always estimates the width. |
| macOS | CoreGraphics `CGDisplayScreenSize` |
| Windows | `DisplayMonitor.PhysicalSizeInInches`. Tessera estimates the width of a monitor that reports no size. |

## Apply or dismiss a suggestion

- On the **Layouts** page of Preferences, a message shows "Try *layout* on *monitor*" and gives the reason, for example "The monitor is in portrait.". Click **Use**, or click the close button (×).
- **Use** selects the layout for the monitor. Tessera then keeps the layout as your choice.
- The close button stops the suggestion for this monitor and this class. If the monitor changes class, Tessera can suggest a layout again.
- Once in each session, a notice tells you that a suggestion is waiting in Preferences. Tessera does not show this notice in presentation mode.

## Turn off suggestions

Turn off **Suggest a layout for each monitor** on the **Layouts** page of Preferences. In `tessera.yml`, set `layout-suggestions: false`. The default is `true`.

Tessera keeps dismissed suggestions in the key `tessera-layout-suggestions` of `tessera.yml`.

## Command line

```sh
tessera layout suggest
tessera layout suggest --output <key>
tessera layout suggest --apply
tessera layout suggest --output <key> --apply
```

`tessera layout suggest` prints one line for each monitor: the class, the width (measured or estimated), and the suggested layout. When there is no suggestion, the line gives the reason. For example: "no suggestion, the current layout suits this shape".

Tessera must run when you use this command. The command does not work on macOS.

For `--output`, use the [[name of the monitor|configuration#names-of-monitors]] at the start of its line, for example `del-a0b1-0012ab34` or `port-dp-1`. The port alone, such as `DP-1`, does not work. `--apply` applies the suggestion for the monitor that `--output` names. Without `--output`, it applies the suggestions for all monitors. If there is no pending suggestion to apply, `--apply` fails with "no pending layout suggestion". This command does not need Tessera Pro.

# Rules

[[Home]] · [[Preferences|preferences]] · [[User guide|user-guide]] · [[Configuration reference|configuration]] · [[CLI and diagnostics|cli-and-diagnostics]]

A rule tells Tessera what to do with a window when it opens. A rule can keep the window floating, put it in the layout, or open it on a workspace. This is a free core feature. It needs no [[Tessera Pro|tessera-pro]] license. Edit rules on the **Rules** page of [[Preferences|preferences]], or in `tessera.yml`.

![Rules page, GNOME (Wayland), light theme](images/screenshots/gnome-wayland/light/preferences-rules.png)

*The Rules page of Preferences on GNOME (Wayland), light theme.*

## Make a rule

1. On the **Rules** page, click **New rule**.
2. Under **When**, type the window class of the application. Or click **Choose an open window…** to fill it in.
3. Under **Which windows**, select **All from this application**, **Title contains** or **Title is exactly**.
4. Under **Then**, select what the rule does.
5. Click **Save rule**.

Tessera reads the title text literally. Dots and parentheses do not become expressions.

**Click a window** shows only on systems where Tessera can ask for a click, for example XFCE. On other systems, use **Choose an open window…**, or run `tessera debug apps` to see the class names.

**Save rule** stays off until the rule has an application and an effect. The text next to the buttons tells you what is missing.

A rule can keep a window floating or open it on a workspace, but not both. The last three effects work only together with **Keep floating**.

| Effect | What it does |
|---|---|
| **Keep floating** | The window stays out of the layout. |
| **Organize** | The window joins the layout, unlike the other windows. Shows in place of **Keep floating** when the default is **Leave floating**. |
| **Open on workspace** | The window opens on the workspace that you select. See [Workspace rules](#workspace-rules). |
| **Open in main area** | The window opens in the main pane of the layout. It needs `floating-is-blacklist: false`. See [Rules in tessera.yml](#rules-in-tesserayml). |
| **Pin on all areas** | The window shows on all workspaces. Works on GNOME, KDE Plasma and XFCE. |
| **Open as fullscreen** | The window opens in the fullscreen mode of the system. If the backend cannot do this, Tessera refuses it. Tessera does not maximize the window instead. |

## Existing windows

By default, a new rule applies only to windows that open after you save it. To apply the rule to the matching open windows too, select **Also apply to these windows now** before you click **Save rule**.

## The default for other windows

Under **For all other windows**, select what Tessera does with windows that no rule names:

| Choice | Meaning |
|---|---|
| **Organize** | The windows join the layout. This is the default. |
| **Leave floating** | The windows stay free. |

The list **Exceptions to default** holds the windows that do the opposite of this choice. If you change the choice, the effect of each exception changes too.

When the choice is **Leave floating**, the rule editor cannot save a new exception. Add the application to `floating` in `tessera.yml`.

In `tessera.yml`, the exceptions are the `floating` list. The key `floating-is-blacklist` sets the default:

- `floating-is-blacklist: true` (the default): all windows tile, but the windows in `floating` float.
- `floating-is-blacklist: false`: all windows float, but the windows in `floating` tile.

## Small windows

When **Float small windows** is on, a window floats if its width and its height are both smaller than the limit. Set the limit in **Width and height smaller than**. The default limit is 500. The value 0 also means 500. The keys are `float-small-windows` and `small-window-size`.

## Workspace rules

The section **Open in workspace** holds the workspace rules. Tessera reads these rules from top to bottom. The first rule that matches decides the workspace. Workspace rules work on GNOME, KDE Plasma and XFCE. On macOS and Windows, they stay in the file but do nothing.

To change the order, do one of these steps:

- Drag the rule.
- Click **Move the rule … earlier** or **Move the rule … later**.
- Put the focus on the rule and press **Alt+↑** or **Alt+↓**.

Tessera saves the new order immediately. If an earlier rule already matches the same application, the page shows "An earlier rule already matches this application."

## Test, turn off and undo

- **Test with an open window** shows the result for an open window. The result is **Stays floating** or **Joins the layout**. It also shows **Opens on** a workspace, or **Opens on the workspace you are on**. The test shows the rule that decides. It changes nothing.
- Each rule has a switch. A rule that is off stays saved as `enabled: false`. Tessera ignores it for new windows. A window that a workspace rule moved stays on its workspace.
- After you remove a rule, click **Undo**. Tessera puts the rule back with all its fields, in the same position.

## Rules in tessera.yml

Each entry in `floating` can use these keys, except `workspace`. An entry in `workspace-assignments` can use only `id`, `window-titles`, `enabled` and `workspace`.

| Key | Meaning |
|---|---|
| `id` | The application. A glob that ignores case. `*` matches any text. A `!` at the start negates the match. |
| `window-titles` | A list of regular expressions. They are case-sensitive and not anchored. `Mail` also matches `Mail - Inbox`. |
| `identity` | A platform identity. See below. |
| `role` | The window role: `normal`, `dialog`, `modal`, `desktop`, `dock` or `splash`. |
| `enabled` | `false` turns off the rule but keeps it. |
| `open-in-main` | `true` opens the window in the main pane. The window must be in the layout, so use it with `floating-is-blacklist: false`. |
| `sticky` | `true` shows the window on all workspaces. |
| `open-fullscreen` | `true` opens the window in the fullscreen mode of the system. |
| `float-placement` | The first position and size of a floating window. The values are percentages of the work area: `x_percent` and `y_percent` (0 to 100), `width_percent` and `height_percent` (10 to 100). |
| `workspace` | Only in `workspace-assignments`. The workspace number. The first workspace is `0`. |

`identity` takes one or more of these keys: `wm_class` or `wm_instance` (X11), `app_id` (Wayland), `bundle_id` (macOS), `process_name` or `app_user_model_id` (Windows). Identity values are case-sensitive. If an entry has more than one of these keys, or also an `id`, one match is enough.

Preferences writes title rules as regular expressions that match the literal text. If an old file has a `*` glob in a title, Tessera shows a warning. It does not change the title.

### Example: tile all, float some

```yaml
floating-is-blacklist: true
float-small-windows: true
small-window-size: 500

floating:
  - pavucontrol
  - gnome-calculator
  - "1Password*"
  - id: Firefox
    window-titles:
      - "^Picture-in-Picture$"
  - identity:
      bundle_id: "com.apple.systempreferences"
  - identity:
      process_name: "Taskmgr.exe"
```

### Example: float all, tile some

```yaml
floating-is-blacklist: false

floating:
  - Alacritty
  - code
  - Firefox
```

### Example: workspace rules

Put a rule for a title before the rule for all windows of the same application.

```yaml
workspace-assignments:
  - id: Firefox
    window-titles: ["Invoice", "Billing"]
    workspace: 2
  - id: Firefox
    workspace: 0
  - id: Slack
    workspace: 1
  - id: Thunderbird
    workspace: 1
    enabled: false
```

## Windows that Tessera does not move

Tessera does not arrange docks, panels, modal dialogs, windows with a fixed size, fullscreen windows and minimized windows. To see these windows, run `tessera debug windows --include-unmanaged`.

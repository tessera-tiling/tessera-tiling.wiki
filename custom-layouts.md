# Custom JavaScript layouts

[[Home]] · [[Layouts|layouts]] · [[Tessera Pro|tessera-pro]] · [[Shortcuts|shortcuts]] · [[CLI and diagnostics|cli-and-diagnostics]]

A custom layout is a JavaScript file that tells Tessera where to put windows. Tessera runs the file in a separate worker process (`tessera-layout-worker`) with the QuickJS engine.

Custom layouts are a [[Tessera Pro|tessera-pro]] feature on Linux, macOS and Windows. Without a license, Tessera keeps your files and your choice, but it arranges windows with a built-in layout. The **Layouts** page and the tray menu then do not show custom layouts.

## Add a custom layout

1. Open the **Layouts** page of [[Preferences|preferences]].
2. Go to the **Custom layouts** section.
3. Next to **Layouts folder**, click **Open folder**.
4. Put a `.js` file in this folder. The example on this page is a good start.
5. If the layout does not show, click **Restart Tessera** in the **Help** submenu of the tray menu.

The section shows **Valid** or **Error** next to each layout. For an error, it also shows the reason.

The **Layouts folder** is the folder `layouts` next to `tessera.yml`. See [[Configuration reference|configuration]] for the location of `tessera.yml` on each system.

Tessera uses a file only in these conditions:

- The file is directly in the `layouts` folder, not in a subfolder.
- The file name ends in `.js`, in lowercase.
- The file is a regular file. Tessera refuses symbolic links and FIFOs.
- The file is not larger than 1 MiB.

The file name without `.js` is the layout key. For example, `two-columns.js` has the key `two-columns`.

## Select a custom layout

- Click the layout in the **Layout** submenu of the [[tray menu|tray-and-hud]].
- Run `tessera do select-custom-<key>`. This does not work on macOS.
- On Linux, start the application action `select-custom-<key>`. For example:

```sh
gapplication action app.tesseratiling.Tessera select-custom-two-columns
```

Use only ASCII letters, digits and hyphens in the file name for the Linux application action. The tray menu and `tessera do select-custom-<key>` also accept keys with underscores where those routes are available.

The layout cycle can have only built-in layouts.

## Command line

| Command | What it does |
|---|---|
| `tessera layout new <name>` | Makes the file `<name>.js` in the layouts folder. The name can use `a-z`, `0-9`, `_` and `-`. The command never replaces a file. |
| `tessera layout check <file>` | Runs the layout with 1 to 8 windows on a 1920x1080 screen. On success, it prints "OK: *file* (8 window counts verified)". |
| `tessera layout watch <file>` | Checks the file each time it changes. If the file has no error, it tells Tessera to load the layout again. On macOS, it reports an error when it tries to reload Tessera. |

These commands need a Pro license.

## The layout object

The file defines a global function `layout()`. The function returns an object with these properties:

| Property | Required | Meaning |
|---|---|---|
| `getFrameAssignments` | Yes | A function that returns a frame for each window. |
| `name` | No | A note for you. Tessera shows the file name without `.js`. |
| `initialState` | No | The first state of the layout. Use values that JSON can store. |
| `extends` | No | The key of a built-in layout. Tessera gives its frames to `getFrameAssignments`. |
| `updateWithChange` | No | A function that gets each change and returns the new state. |
| `commands` | No | An object with command handlers. See [State and commands](#state-and-commands). |

The worker runs the file as a classic script, not as an ES module. It calls `layout()` one time for each loaded context. If `layout` is not global, or if it does not return an object, the layout fails. Without `getFrameAssignments`, the layout places no window.

## Frames

Tessera calls `getFrameAssignments(windows, screenFrame, state, extendedFrames)` with these arguments:

- `windows`: the organized windows of the monitor. Each window has a string `id`, its current `frame` and `isFocused`. Other fields are `applicationIdentity`, `appId`, `windowRole`, `role` and `coordinateSpace`. Do not make assumptions about the format of `id`.
- `screenFrame`: `{ x, y, width, height }` in global coordinates. On X11, these values are pixels of the root window. A second monitor can have an origin that is not zero, or that is negative.
- `state`: the current state.
- `extendedFrames`: an array of `{ id, frame }` from the layout that `extends` names. Without `extends`, the value is `undefined`.

Return an object. Each key is a window `id` from `windows`:

```js
{ "42": { x: 0, y: 0, width: 800, height: 600, isMain: true } }
```

Rules for each frame:

- Give all four numbers: `x`, `y`, `width` and `height`.
- `isMain` is optional. The default is `true`.
- `unconstrainedDimension` is optional: `"horizontal"` (the default) or `"vertical"`.
- Tessera does not move a window that has no frame in the result.

The worker refuses unknown ids, frames with missing or wrong values, sizes of zero or less, and frames outside the screen. It rounds the edges to whole pixels. The window manager can still change the frame because of its own limits.

## State and commands

`updateWithChange(change, state)` returns the new state. The kind of change is in `change.change`. `change.type` has the same value. The kinds are `add`, `remove`, `focus_changed`, `space_change` and `layout_change`. The kinds `add`, `remove` and `focus_changed` have `windowID`.

```js
updateWithChange: function (change, state) {
    if (change.change === "focus_changed") {
        return { lastFocused: change.windowID };
    }
    return state;
}
```

Tessera keeps a limited queue of changes. If the queue becomes full, Tessera replaces it with one `layout_change`. When you get `layout_change`, calculate the layout again from the next window list.

A command is an object with `updateState(state, focusedWindowID)`. The second argument is not present when no window has the focus. Return the new state. If the handler returns `null` or `undefined`, the state does not change. The command names are `command1` to `command4`, `expandMain`, `shrinkMain`, `increaseMain` and `decreaseMain`. Use the [[shortcuts|shortcuts]] `command1` to `command4` to start the first four commands.

Tessera keeps the state that your functions return, also when the worker starts again. Variables at the top level of the file can be lost when the worker starts again. Do not keep data in these variables.

## Complete example

This layout puts one window on the full work area. With more windows, the first window takes the left column. The other windows stack in the right column. A one-pixel gap separates the columns.

```js
function layout() {
    var GAP = 1;

    return {
        name: "Two columns",
        getFrameAssignments: function (windows, screen) {
            var frames = {};
            if (windows.length === 0) {
                return frames;
            }
            if (windows.length === 1) {
                frames[windows[0].id] = { x: screen.x, y: screen.y, width: screen.width, height: screen.height };
                return frames;
            }

            var left = Math.floor((screen.width - GAP) / 2);
            var right = screen.width - GAP - left;
            frames[windows[0].id] = { x: screen.x, y: screen.y, width: left, height: screen.height };

            var others = windows.slice(1);
            var slot = Math.floor(screen.height / others.length);
            others.forEach(function (window, i) {
                var last = i === others.length - 1;
                frames[window.id] = {
                    x: screen.x + left + GAP,
                    y: screen.y + i * slot,
                    width: right,
                    height: last ? screen.height - i * slot : slot,
                    isMain: false
                };
            });
            return frames;
        }
    };
}
```

## Limits and sandbox

| Limit | Value |
|---|---|
| File size | 1 MiB |
| JavaScript heap | 32 MiB |
| JavaScript stack | 1 MiB |
| Time for one evaluation | 250 ms |

If an evaluation takes more than 250 ms, Tessera stops the worker and starts a new worker. If the layout fails, Tessera shows the error and does not move the windows.

The worker gives JavaScript no access to modules, files, processes, the network or a shell. `require`, `import` and `export` do not work. `console.log` exists, but it discards its messages.

| System | Isolation of the script |
|---|---|
| Linux | Landlock and seccomp, applied before the worker reads the script. If the sandbox cannot start, the worker refuses to run. The worker log reports partial Landlock enforcement. |
| macOS | A Seatbelt profile that denies all access by default, applied before the worker reads the script. |
| Windows | No sandbox of the operating system. Only the limits of the engine and the time limit apply. |

See [[macOS|profile-macos]] and [[Windows|profile-windows]].

## Troubleshooting

| Problem | Check |
|---|---|
| The layout is not in the list | The folder, the lowercase `.js` extension and the file size. Then restart Tessera. |
| "the custom layout script failed" | `layout` is a global function and returns an object. |
| "the custom layout returned invalid window geometry" | Each id comes from `windows`. Each frame has four numbers, a positive size and stays on the screen. |
| "the custom layout exceeded its execution time limit" | Loops and recursion end in less than 250 ms. |
| "the custom layout operating-system sandbox is unavailable" | On Linux, the kernel supports Landlock. |
| A command does nothing | The shortcut is set, and the handler returns the new state. |

Run `tessera layout check <file>` to test a file before you use it.

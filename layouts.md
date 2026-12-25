# Built-in layouts

[[Home]] · [[Preferences|preferences]] · [[Custom JavaScript layouts|custom-layouts]] · [[Layout suggestions|layout-suggestions]] · [[Shortcuts|shortcuts]]

A layout tells Tessera where to put the windows of a workspace. Tessera has 20 built-in layouts. The built-in layouts are a free core feature. [[Custom JavaScript layouts|custom-layouts]] need [[Tessera Pro|tessera-pro]].

## The 20 layouts

The **Key** column shows the name in `tessera.yml`. The **Name** column shows the name in Preferences and in the tray menu.

| Key | Name | Arrangement | Animation |
|---|---|---|---|
| `tall` | **Main on left** | The main window is on the left. The other windows stack on the right. | ![Animation of the `tall` layout: four windows are added one at a time and the main window is highlighted](images/layouts/tall.svg) |
| `tall-right` | **Main on right** | The main window is on the right. The other windows stack on the left. | ![Animation of the `tall-right` layout: four windows are added one at a time and the main window is highlighted](images/layouts/tall-right.svg) |
| `wide` | **Main on top** | The main window is on top. The other windows are in a row below it. | ![Animation of the `wide` layout: four windows are added one at a time and the main window is highlighted](images/layouts/wide.svg) |
| `two-pane` | **Two panes** | The main window is on the left, or on top on a portrait monitor. All other windows share the other side. | ![Animation of the `two-pane` layout: four windows are added one at a time and the main window is highlighted](images/layouts/two-pane.svg) |
| `two-pane-right` | **Two panes on right** | The main window is on the right, or on top on a portrait monitor. All other windows share the other side. | ![Animation of the `two-pane-right` layout: four windows are added one at a time and the main window is highlighted](images/layouts/two-pane-right.svg) |
| `3column-left` | **Three columns on left** | The main window is in the left column. The other windows share two columns. | ![Animation of the `3column-left` layout: four windows are added one at a time and the main window is highlighted](images/layouts/three-column-left.svg) |
| `middle-wide` | **Main in center** | The main window is in the middle. The other windows are in columns on the two sides. | ![Animation of the `middle-wide` layout: four windows are added one at a time and the main window is highlighted](images/layouts/middle-wide.svg) |
| `3column-right` | **Three columns on right** | The main window is in the right column. The other windows share two columns. | ![Animation of the `3column-right` layout: four windows are added one at a time and the main window is highlighted](images/layouts/three-column-right.svg) |
| `4column-left` | **Four columns on left** | Four columns whose widths can vary. The main window is in the second one. | ![Animation of the `4column-left` layout: four windows are added one at a time and the main window is highlighted](images/layouts/four-column-left.svg) |
| `4column-right` | **Four columns on right** | Four columns whose widths can vary. The main window is in the third one. | ![Animation of the `4column-right` layout: four windows are added one at a time and the main window is highlighted](images/layouts/four-column-right.svg) |
| `maximized` | **Maximized** | One window at a time covers the whole screen. | ![Animation of the `maximized` layout: four windows are added one at a time and the main window is highlighted](images/layouts/maximized.svg) |
| `column` | **Columns** | The windows are side by side. The main pane sets the width of the first ones, and the others share the rest. | ![Animation of the `column` layout: four windows are added one at a time and the main window is highlighted](images/layouts/column.svg) |
| `row` | **Rows** | The windows are stacked. The main pane sets the height of the first ones, and the others share the rest. | ![Animation of the `row` layout: four windows are added one at a time and the main window is highlighted](images/layouts/row.svg) |
| `floating` | **Floating** | Tessera does not move or resize windows in this layout. | ![Animation of the `floating` layout: three windows are added one at a time and the first window is highlighted](images/layouts/floating.svg) |
| `widescreen-tall` | **Main on left (ultrawide)** | The main windows are full-height columns on the left. The other windows stack on the right. | ![Animation of the `widescreen-tall` layout: four windows are added one at a time and the main window is highlighted](images/layouts/widescreen-tall.svg) |
| `widescreen-tall-right` | **Main on right (ultrawide)** | The main windows are full-height columns on the right. The other windows stack on the left. | ![Animation of the `widescreen-tall-right` layout: four windows are added one at a time and the main window is highlighted](images/layouts/widescreen-tall-right.svg) |
| `bsp` | **Binary split** | Each new window divides the space of the previous window in two. | ![Animation of the `bsp` layout: four windows are added one at a time and the main window is highlighted](images/layouts/bsp.svg) |
| `grid` | **Grid** | The windows are in rows and columns. The rows can have different numbers of windows. | ![Animation of the `grid` layout: four windows are added one at a time and the main window is highlighted](images/layouts/grid.svg) |
| `centered` | **Centered** | One window is in the center. With more windows, the main area is in the middle. | ![Animation of the `centered` layout: four windows are added one at a time and the main window is highlighted](images/layouts/centered.svg) |
| `adaptive-columns` | **Adaptive columns** | The number of columns follows the physical width of the monitor. | ![Animation of the `adaptive-columns` layout: four windows are added one at a time and the main window is highlighted](images/layouts/adaptive-columns.svg) |

Each animation shows windows that open one after the other. If the layout has a main window, the animation highlights it.

## Main pane

Most layouts divide the screen into a main pane and the other windows. Five layouts have no main pane: `maximized`, `floating`, `bsp`, `grid` and `adaptive-columns`.

Use these [[shortcuts|shortcuts]] to change the main pane:

| Action | Default shortcut |
|---|---|
| Shrink main pane | mod1+H |
| Expand main pane | mod1+L |
| More windows in the main pane | mod1+, |
| Fewer windows in the main pane | mod1+. |
| Focus main window | mod1+M |
| Swap with main window | mod1+Enter |

Tessera saves the main pane count and size that you set with these shortcuts. They come back after a restart. In Preferences, **Windows in main pane** and **Main pane size** on the **Layouts** page set the same values. The four-column layouts do not use the size.

## Layouts with settings

- **`centered`**: one window uses the full height. Its width is at most `centered-max-width-percent` of the screen. The default is 60. The range is 30 to 100. With two or more windows, `centered` arranges them as `middle-wide` does.
- **`adaptive-columns`**: Tessera divides the physical width of the monitor by `adaptive-column-min-width-mm`. The default is 300 mm. The range is 150 to 800 mm. The result is the number of columns: at least 1, at most 6, and never more than the number of windows. When the system does not report the physical width, Tessera estimates it at 96 pixels per inch.
- **`floating`**: Tessera does not move windows. To float only some applications, use [[Rules|rules]].

## Select a layout

- **Your cycle**: the list of layouts that the cycle shortcuts go through. The default cycle is `tall`, `wide`, `maximized`, `column`. Press mod1+Space to go to the next layout. Press mod2+Space to go to the previous layout.
- **Direct shortcuts**: mod1+A, mod1+S, mod1+D and mod1+F select `tall`, `wide`, `maximized` and `column`. See [[Shortcuts|shortcuts]].
- **Tray menu**: open the **Layout** submenu. See [[Tray and HUD|tray-and-hud]].
- **Preferences**: open the **Layouts** page. Select a layout in **Your cycle** and click **Use on *place***. See [[Preferences|preferences]].

To add a layout to the cycle, click **+ Add layout…** on the **Layouts** page. To change the order, drag a layout or use **Move…**. To take a layout out, click **Remove *layout* from the cycle**.

The default layout is `tall`. In `tessera.yml`, the key `layouts` sets the cycle. The value `fullscreen` loads as `maximized`.

## One layout for each workspace

With `per-workspace-layouts: true`, Tessera keeps a different layout, main pane size and main pane count for each workspace. This is the default. To keep them for each monitor too, set `independent-layouts-per-output: true`. On the **Layouts** page, the section **Where to use** has both settings.

Tessera cannot see the Spaces of macOS or the virtual desktops of Windows. There, it cannot keep a layout for each workspace.

## Window limit

The key `window-max-count` (**Maximum windows**) sets the maximum number of organized windows on each monitor. Tessera minimizes the other windows. The default is 0, which sets no limit.

A window can also need more space than the layout has. On the **Layouts** page, the section **When windows do not fit** sets what Tessera does with this window (**When limit is reached**, key `overflow-policy`):

| Choice | Key value |
|---|---|
| **Move to another output** (default) | `move-to-output` |
| **Leave floating** | `float` |
| **Shrink the neighbors** | `shrink-neighbors` |
| **Minimize** | `minimize` |

Tessera shows a notice when it moves, floats or minimizes the window. To get a notice for **Shrink the neighbors** too, turn on **Notify when limit is reached** (`overflow-hud-warning`). See [[Tray and HUD|tray-and-hud]].

## Animations for developers

The animations are in `images/layouts/`. Each file name is the layout key, with these exceptions: `3column-left` and `3column-right` use `three-column-left.svg` and `three-column-right.svg`. `4column-left` and `4column-right` use `four-column-left.svg` and `four-column-right.svg`.

To make the animations again, run these commands from the root of the application checkout:

```sh
cargo run -p tessera-ui --example generate_layout_svgs
cp crates/tessera-ui/assets/layouts/*.svg ../wiki/images/layouts/
```

The test `crates/tessera-ui/tests/ui_c/layout_svgs.rs` checks the output of the generator. In the `homepage` repository, `node scripts/check-wiki.mjs` compares `wiki/images/layouts/` with `src/assets/app/layouts/`.

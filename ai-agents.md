# AI agents

[[Home]] · [[Preferences|preferences]] · [[Configuration reference|configuration]] · [[Tessera Pro|tessera-pro]] · [[CLI and diagnostics|cli-and-diagnostics]]

Tessera has a Model Context Protocol (MCP) server. An AI agent that you configure can use it to read your windows. If you allow it, the agent can also arrange the windows. The server is off by default.

The MCP server is a [[Tessera Pro|tessera-pro]] feature on Linux, macOS and Windows. Without Pro, Preferences shows no **AI Agents** page, the server does not start and `tessera mcp` refuses to connect.

On GNOME and KDE Plasma, install the Shell extension or the KWin script first. Without a backend that serves the session, the MCP server does not work.

## Turn on the server

1. Open the **AI Agents** page of [[Preferences|preferences]].
2. Turn on **Allow agents to connect**.
3. Under **What an agent may do**, select a level for each subject.
4. Select **Connect an agent…** and follow the steps for your agent.

If the server cannot start, the page shows the reason and the button **Try again**.

You can also set these keys in `tessera.yml`:

```yaml
mcp-enabled: true
mcp-mode: read-only
mcp-allowed-tools: []
```

When Pro stops, the server stops. Tessera keeps these keys in the file.

## Levels

You select one level for each subject. The levels apply to all agents.

| Level | What the agent can do |
|---|---|
| **Nothing** | The agent cannot read or change the subject. |
| **See** | The agent can read the subject. |
| **Change** | The agent can also change the subject. Use this level only with agents that you trust. |

The subjects are **Windows**, **Layouts**, **Workspaces and monitors** and **Tessera settings**. On macOS and Windows, the third subject is **Monitors**. Open a subject to turn on or off each action.

| Subject | **See** | **Change** |
|---|---|---|
| **Windows** | The open windows, without titles. | Focus, swap, float and zoom windows. Pinning windows requires workspace support. |
| **Layouts** | The current layout and the presets. | Select a layout or a preset, and change sizes. |
| **Workspaces and monitors** | The workspaces and the monitors. | Move windows between them. |
| **Tessera settings** | Your rules and preferences. | Make rules and presets that stay saved. Turn tiling and presentation mode on or off. |

When you turn on the server for the first time, each subject is on **See**. With **Change**, Tessera does not ask you before each action.

The switch **Join changes** lets an agent send a maximum of 8 allowed changes in one request. Custom layouts and undo cannot be in such a request.

You cannot turn off the last action, because an empty list allows all actions of the mode. To stop all agents, turn off the switch at the top of the page.

In `tessera.yml`, the levels are the keys `mcp-mode` and `mcp-allowed-tools`. The mode `control` is necessary for **Change**. The list has the names of the allowed tools. The empty list `[]` allows all tools of the mode. If the list is not empty, agents can read your rules and preferences only when it also has `tessera://session/rules` and `tessera://config/current`.

Tessera does not send window titles to agents. In the rules that an agent reads, Tessera replaces title patterns with `<redacted>`.

## Tools

The server has 40 tools: 8 read tools and 32 control tools.

Read tools, for the level **See**:

`get_tiling_state`, `list_windows`, `list_workspaces`, `list_outputs`, `get_active_window`, `get_capabilities`, `get_reconciliation` and `list_presets`.

Control tools, for the level **Change**:

| Group | Tools |
|---|---|
| Layouts | `select_layout`, `select_custom_layout`, `cycle_layout`, `set_main_ratio`, `adjust_main_pane`, `set_main_pane_count`, `equalize_splits`, `flip_bsp_split` |
| Focus | `focus_direction`, `focus_main`, `focus_window`, `focus_previous_window`, `focus_same_app` |
| Move | `swap_direction`, `swap_main`, `swap_windows`, `move_window_to_output`, `move_window_to_workspace`, `throw_focused_to_workspace`, `select_previous_workspace` |
| Window state | `set_window_floating`, `set_window_sticky`, `toggle_zoom_focused`, `assign_scratchpad`, `toggle_scratchpad` |
| Tessera | `set_tiling`, `toggle_presentation_mode`, `save_preset`, `apply_preset`, `save_focused_window_rule`, `restore_last_arrangement`, `apply_batch` |

`apply_batch` runs a maximum of 8 control commands in sequence.

If Tessera does not see the result of a change, the answer to the agent says so. The agent must then read the state again before it repeats the change.

On macOS and Windows, an agent cannot move a window to another Space or virtual desktop. The answer to the agent says that the system does not allow it.

The server also has 3 resources and 3 skills:

- Resources: `tessera://session/state`, `tessera://session/rules` and `tessera://config/current`.
- Skills: `tessera-layout-authoring`, `tessera-rules-and-troubleshooting` and `tessera-window-management`. An agent can read them as documentation.

## Connect an agent

Select **Connect an agent…**, then select **Claude Code**, **Codex**, **Claude Desktop** or **Another agent**. Copy the text and follow the steps. The window tells you when the agent connects.

For Claude Code and Codex, run one of these commands in a terminal. The window gives the command with the path of your computer:

```sh
claude mcp add --scope user tessera tessera mcp
codex mcp add tessera tessera mcp
```

To see if the agent has Tessera, run `claude mcp list` or `codex mcp list`.

For other agents, add Tessera as a stdio server that runs `tessera mcp`. If the file has `mcpServers`, add only the `tessera` part:

```json
{
  "mcpServers": {
    "tessera": {
      "command": "tessera",
      "args": ["mcp"]
    }
  }
}
```

On macOS, applications that you start from the Dock or Finder do not read the `PATH` of your terminal. For these applications, use the full path:

```json
{
  "mcpServers": {
    "tessera": {
      "command": "/Applications/Tessera.app/Contents/MacOS/tessera",
      "args": ["mcp"]
    }
  }
}
```

On Windows, use the full path of `tessera.exe`. The page copies this path for you. Do not use `tessera-gui.exe`. In a JSON file, write each `\` of the path as `\\`. Run the agent in the same Windows session as Tessera, because each session has its own server.

`tessera mcp` opens no window. It connects the agent to the running Tessera. Tessera must run before the agent starts.

`tessera mcp` stops with a message in these conditions:

| Condition | Message |
|---|---|
| The server is off. | "the MCP server is off. Set mcp-enabled: true in the configuration" |
| Tessera does not run, or the server did not start. | "the Tessera daemon is not running or its MCP listener did not start, so there is nothing to connect to" |
| Tessera closed the connection. For example, 4 agents are already connected. | "the Tessera daemon closed the connection without answering. It may already serve its maximum number of MCP agents" |
| The socket is not private to your user. | "the Tessera MCP socket is not trusted: …" |

## Limits

- A maximum of 4 agents can connect at the same time.
- Tessera disconnects an agent that is idle for 10 minutes, but not an agent that waits for changes. The agent connects again at its next request.
- Tessera limits the rate of reads and of changes for each agent.
- The server supports the MCP protocol versions `2024-11-05`, `2025-03-26`, `2025-06-18`, `2025-11-25` and `2026-07-28`. An agent that starts with `initialize` gets `2025-11-25` or older.
- When the number of agents changes, the notice shows "AI agents connected: *count*".
- A change to `mcp-enabled`, `mcp-mode` or `mcp-allowed-tools` applies immediately to connected agents.

## See what the agents did

The page shows the agents by the name that each agent reports. Tessera does not check this name. An agent that is not connected shows the time when Tessera last saw it.

Select **See all…** to see the last 50 actions since Tessera started. Each line has the name of the agent, the action, the result and the time. **Refused** means that Tessera did not allow the action. **Not confirmed** means that Tessera did not see the result.

Tessera keeps this list only in memory. It does not keep window titles, file paths or the text of a request.

## Undo an agent change

**Undo** restores the layout, the main pane and the tiling switch from before the last change that an agent made to them. It does not move windows back or change their floating state. It also works when the switch for agents is off. What you changed later stays as it is. Tessera keeps one arrangement for this. Agents can do the same with the tool `restore_last_arrangement`.

## Security

Read this section before you select **Change**.

- The server opens no network port. On Linux and macOS, it uses a local socket. On Linux, the socket is `$XDG_RUNTIME_DIR/tessera/mcp.sock`. On Windows, it uses the named pipe `\\.\pipe\tessera-mcp-<session id>`.
- On Linux and macOS, only your user can open the socket folder and the socket. If the folder is open to other users, the server does not start. Tessera also checks the user of each connection.
- On Windows, only your user can open the pipe. Windows refuses other accounts and other computers. If another program already holds the name of the pipe, the server does not start.
- All processes that run as your user can connect to the server. The levels control what an agent can do. They do not control who can connect.
- Tessera writes one log line for each tool call. The line does not include the arguments or window titles.

If you do not trust all processes that run as your user, keep the server off or select no **Change** level.

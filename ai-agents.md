# AI agents

[[Home]] · [[Preferences|preferences]] · [[Configuration reference|configuration]] · [[Tessera Pro|tessera-pro]] · [[CLI and diagnostics|cli-and-diagnostics]]

Tessera has a Model Context Protocol (MCP) server. An AI agent that you configure can use it to read your windows. If you allow it, the agent can also arrange the windows. The server is off by default.

The MCP server is a [[Tessera Pro|tessera-pro]] feature on Linux, macOS and Windows. Without Pro, Preferences shows no **AI agents** page, the server does not start and `tessera mcp` refuses to connect.

On GNOME and KDE Plasma, install the Shell extension or the KWin script first. Without a backend that serves the session, the MCP server does not work.

## Turn on the server

1. Open the **AI agents** page of [[Preferences|preferences]].
2. Turn on **Allow AI agents to connect**. The help text is "Off by default. Only agents you configure yourself can connect."
3. Under **What agents can do**, select **Read only** or **Control**.

The status line shows "The MCP server is running" or "The MCP server could not start".

You can also set these keys in `tessera.yml`:

```yaml
mcp-enabled: true
mcp-mode: read-only
mcp-allowed-tools: []
```

When Pro stops, the server stops. Tessera keeps these keys in the file.

## Modes and tools

| Mode | What the agent can do |
|---|---|
| **Read only** (the default) | Read the windows, workspaces, monitors and layouts. The agent changes nothing. |
| **Control** | Also move, focus, float and pin windows, and change layouts. Use this mode only with agents that you trust. |

**Allowed tools** sets which tools the agent sees:

- **Every tool the mode allows**: all tools of the mode. In `tessera.yml`, this is the empty list `[]`.
- **Only the ones I choose**: one box for each tool, in the groups **Read** and **Control**.

The list cannot turn on a tool that the mode does not allow. To stop all agents, turn off the switch. Do not clear all boxes.

Tessera does not send window titles to agents. In the rules that an agent reads, Tessera replaces title patterns with `<redacted>`.

## Tools

The server has 40 tools: 8 read tools and 32 control tools.

Read tools, in both modes:

`get_tiling_state`, `list_windows`, `list_workspaces`, `list_outputs`, `get_active_window`, `get_capabilities`, `get_reconciliation` and `list_presets`.

Control tools, only in **Control** mode:

| Group | Tools |
|---|---|
| Layouts | `select_layout`, `select_custom_layout`, `cycle_layout`, `set_main_ratio`, `adjust_main_pane`, `set_main_pane_count`, `equalize_splits`, `flip_bsp_split` |
| Focus | `focus_direction`, `focus_main`, `focus_window`, `focus_previous_window`, `focus_same_app` |
| Move | `swap_direction`, `swap_main`, `swap_windows`, `move_window_to_output`, `move_window_to_workspace`, `throw_focused_to_workspace`, `select_previous_workspace` |
| Window state | `set_window_floating`, `set_window_sticky`, `toggle_zoom_focused`, `assign_scratchpad`, `toggle_scratchpad` |
| Tessera | `set_tiling`, `toggle_presentation_mode`, `save_preset`, `apply_preset`, `save_focused_window_rule`, `restore_last_arrangement`, `apply_batch` |

`apply_batch` runs a maximum of 8 control commands in sequence.

On macOS and Windows, an agent cannot move a window to another Space or virtual desktop. The answer to the agent says that the system does not allow it.

The server also has 3 resources and 3 skills:

- Resources: `tessera://session/state`, `tessera://session/rules` and `tessera://config/current`.
- Skills: `tessera-layout-authoring`, `tessera-rules-and-troubleshooting` and `tessera-window-management`. An agent can read them as documentation.

## Connect an agent

Add Tessera to your MCP client as a stdio server that runs `tessera mcp`. Under **How to connect**, select a **Connection format**: **CLI command** or **mcpServers JSON**. Then copy the text.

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

On Windows, use the full path of `tessera.exe`. The page copies this path for you. Do not use `tessera-gui.exe`.

`tessera mcp` opens no window. It connects the agent to the running Tessera. Tessera must run before the agent starts.

`tessera mcp` stops with a message in these conditions:

| Condition | Message |
|---|---|
| The server is off. | "the MCP server is off. Set mcp-enabled: true in the configuration" |
| No backend serves the session. | "the MCP server needs a window-manager backend that serves this session" |
| Tessera does not run, or the server did not start. | "the Tessera daemon is not running or its MCP listener did not start, so there is nothing to connect to" |
| Tessera closed the connection. For example, 4 agents are already connected. | "the Tessera daemon closed the connection without answering. It may already serve its maximum number of MCP agents" |
| The socket is not private to your user. | "the Tessera MCP socket is not trusted: …" |

## Limits

- A maximum of 4 agents can connect at the same time.
- Tessera disconnects an agent that is idle for 10 minutes.
- Tessera limits the rate of reads and of changes for each agent.
- The server uses MCP protocol version `2025-06-18`.
- When the number of agents changes, the notice shows "AI agents connected: *count*".
- A change to `mcp-enabled`, `mcp-mode` or `mcp-allowed-tools` applies immediately to connected agents.

## Undo an agent change

The **Activity & undo** section of the **AI agents** page has **Revert last agent change**. It restores the window arrangement from before the last change of an agent. Tessera keeps one arrangement for this. Agents can do the same with the tool `restore_last_arrangement`.

## Security

Read this section before you select **Control**.

- The server opens no network port. On Linux and macOS, it uses a local socket. On Linux, the socket is `$XDG_RUNTIME_DIR/tessera/mcp.sock`. On Windows, it uses a named pipe.
- On Linux and macOS, only your user can open the socket folder and the socket. If the folder is open to other users, the server does not start. Tessera also checks the user of each connection.
- On Windows, only your user can open the pipe. Windows refuses other accounts and other computers. If another program already holds the name of the pipe, the server does not start.
- All processes that run as your user can connect to the server. `mcp-mode` and `mcp-allowed-tools` control what an agent can do. They do not control who can connect.
- Tessera writes one log line for each tool call. The line does not include the arguments or window titles.

If you do not trust all processes that run as your user, keep the server off or use **Read only**.

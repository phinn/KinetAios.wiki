> 🌐 Language: **English** | [中文](MCP-Server.zh-CN.md)

# MCP Server (Multi-Machine Collaboration)

KinetAios includes a built-in **MCP (Model Context Protocol) server** that exposes your local agent to remote machines. This enables multi-machine collaboration: one machine runs KinetAios as the "agent host", and other machines (or any MCP client) can call its tools remotely.

## How it works

The MCP server (`src/main/mcp-server.ts`) implements JSON-RPC 2.0 over HTTP POST + SSE (Server-Sent Events) streaming. It binds to `0.0.0.0` (reachable on your LAN) on a configurable port.

- **Protocol**: MCP JSON-RPC 2.0
- **Transport**: HTTP POST (with `Accept: text/event-stream` for SSE response) + optional SSE long-poll via GET
- **Auth**: per-request token (`settings.localMcpServer.token`)
- **Session**: single-session mode (no multi-session management, no resources/prompts — tools only)

## Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/mcp` | JSON-RPC request. If `Accept: text/event-stream`, response is SSE-streamed. |
| `GET` | `/mcp` | SSE long-connection (optional) |
| `DELETE` | `/mcp` | Close session |

## Exposed tools

The server exposes all 12 built-in tools (converted via `toolToMcp()`) plus three remote-agent-specific tools:

| Tool | Description |
|---|---|
| `run_agent` | Remote machine sends a prompt → host starts a full `AgentLoop` that executes autonomously with all tools **except `dispatch_agent`** (prevents remote recursion). 5-minute timeout. |
| `export_session` | Serialize session state (turns + directHistory + engine + cwd) for task handoff. |
| `import_session` | Deserialize and resume a previously exported session. |

### `run_agent` security

- Remote agents are forced to `workspaceWrite` sandbox level, even if the host's setting is `fullAccess`.
- 5-minute timeout per invocation.
- `dispatch_agent` is excluded to prevent recursive remote calls.

## Configuration

In ⚙ → Advanced → MCP Server:

| Setting | Default | Description |
|---|---|---|
| `enabled` | `false` | Toggle the MCP server |
| `port` | `18109` | Listen port |
| `token` | `''` | Auth token (generate via "Generate Token" button) |

Remote MCP servers (this machine as a **client** to other machines) are configured in `remoteMcpServers[]`.

## Use cases

1. **Remote agent execution**: Machine A (laptop) calls Machine B (desktop with GPU) to run heavy agent tasks.
2. **Session handoff**: Export a session from Machine A, import on Machine B to continue.
3. **Third-party MCP client**: Any MCP-compatible client can call your KinetAios tools.
4. **Status visibility**: When a remote agent is working, the host shows a status bar.

## Architecture

```
Remote Machine (MCP Client)
    │
    │ HTTP POST /mcp  (JSON-RPC, token auth)
    ▼
Host Machine (KinetAios MCP Server)
    │
    ├── run_agent → AgentLoop (full ReAct, 5min timeout, no dispatch_agent)
    ├── export_session → serialize turns + history
    └── import_session → deserialize + resume
```

See also: [[Tools-and-MCP]] (MCP client side), [[Architecture]] (IPC flow).

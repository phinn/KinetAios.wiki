> 🌐 Language: [English](MCP-Server) | **中文**

# MCP Server(多机协作)

KinetAios 内置 **MCP (Model Context Protocol) 服务端**,可将本机 agent 暴露给远程机器调用。这实现了多机协作:一台机器运行 KinetAios 作为"agent 主机",其他机器(或任意 MCP 客户端)可以远程调用其工具。

## 工作原理

MCP 服务端(`src/main/mcp-server.ts`)实现 JSON-RPC 2.0,通过 HTTP POST + SSE(Server-Sent Events)流式传输。绑定 `0.0.0.0`(局域网可达),端口可配。

- **协议**:MCP JSON-RPC 2.0
- **传输**:HTTP POST(`Accept: text/event-stream` 触发 SSE 响应)+ 可选 SSE 长连接 GET
- **认证**:每请求验 token(`settings.localMcpServer.token`)
- **会话**:单 session 模式(不做多 session 管理,不做 resources/prompts——只暴露 tools)

## 端点

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/mcp` | JSON-RPC 请求。带 `Accept: text/event-stream` 则响应走 SSE 流。 |
| `GET` | `/mcp` | SSE 长连接(可选) |
| `DELETE` | `/mcp` | 关闭 session |

## 暴露的工具

服务端暴露全部 12 个内置工具(通过 `toolToMcp()` 转换)+ 三个远程 Agent 专用工具:

| 工具 | 说明 |
|---|---|
| `run_agent` | 远程机器传入 prompt → 本机起完整 `AgentLoop` 自主执行,拥有全部工具但**排除 `dispatch_agent`**(防远程递归)。5 分钟超时。 |
| `export_session` | 序列化会话状态(turns + directHistory + engine + cwd)用于任务交接。 |
| `import_session` | 反序列化并恢复之前导出的会话。 |

### `run_agent` 安全限制

- 远程 agent 强制 `workspaceWrite` 沙箱级别,即使本机设置是 `fullAccess`。
- 每次调用 5 分钟超时。
- 排除 `dispatch_agent` 防止递归远程调用。

## 配置

在 ⚙ → 高级 → MCP Server:

| 设置 | 默认值 | 说明 |
|---|---|---|
| `enabled` | `false` | 开关 MCP 服务端 |
| `port` | `18109` | 监听端口 |
| `token` | `''` | 认证 token(点「生成 Token」按钮) |

远程 MCP 服务端列表(本机作为**客户端**连接其他机器)在 `remoteMcpServers[]` 中配置。

## 使用场景

1. **远程 agent 执行**:机器 A(笔记本)调用机器 B(带 GPU 的台式机)跑重型 agent 任务。
2. **会话交接**:从机器 A 导出会话,导入到机器 B 继续。
3. **第三方 MCP 客户端**:任何 MCP 兼容客户端都可调用你的 KinetAios 工具。
4. **状态可视化**:远程 agent 工作时,本机显示状态条。

## 架构

```
远程机器(MCP 客户端)
    │
    │ HTTP POST /mcp  (JSON-RPC, token 认证)
    ▼
主机(KinetAios MCP Server)
    │
    ├── run_agent → AgentLoop(完整 ReAct,5 分钟超时,无 dispatch_agent)
    ├── export_session → 序列化 turns + history
    └── import_session → 反序列化 + 恢复
```

另见:[[Tools-and-MCP]](MCP 客户端侧)、[[Architecture]](IPC 流程)。

---
title: "MCP (Model Context Protocol) 入门教程 - 从协议原理到动手写一个 Server"
description: "面向程序员的 MCP 实战教程：Host/Client/Server 架构、JSON-RPC 消息模型、stdio 与 Streamable HTTP 传输、官方 SDK 写 Server、客户端接入、调试与安全"
tags: [MCP, Model Context Protocol, AI-Agent, Claude, 协议, JSON-RPC]
created: 2026-11-30
---

# MCP (Model Context Protocol) 入门教程

> 本文面向**程序员**。读完后你应该能：说清 MCP 的三层架构与消息格式，用官方 SDK 写出一个可用的 MCP Server，把它接进 Claude Code / Claude Desktop / Cursor，并知道生产环境的安全边界在哪。

> 协议演进很快，本文描述的是 **2025-06-18 版规范**及之前的稳定形态。后续版本差异见文末「版本演进」。

---

## 目录

- [1. MCP 解决什么问题](#1-mcp-解决什么问题)
- [2. 核心架构：Host / Client / Server](#2-核心架构host--client--server)
- [3. 三种能力原语：Tools / Resources / Prompts](#3-三种能力原语tools--resources--prompts)
- [4. 消息模型：JSON-RPC 2.0](#4-消息模型json-rpc-20)
- [5. 生命周期与能力协商](#5-生命周期与能力协商)
- [6. 传输层：stdio 与 Streamable HTTP](#6-传输层stdio-与-streamable-http)
- [7. 动手写一个 Server](#7-动手写一个-server)
  - [7.1 Python SDK](#71-python-sdk)
  - [7.2 TypeScript SDK](#72-typescript-sdk)
- [8. 接入客户端](#8-接入客户端)
- [9. 调试：MCP Inspector](#9-调试mcp-inspector)
- [10. 安全考量](#10-安全考量)
- [11. MCP vs WebMCP vs 普通 API](#11-mcp-vs-webmcp-vs-普通-api)
- [12. 版本演进](#12-版本演进)
- [13. 相关笔记](#13-相关笔记)

---

## 1. MCP 解决什么问题

在 MCP 之前，每个 AI 应用想接入外部系统（文件系统、数据库、GitHub、浏览器），都要**为每个客户端单独写一套插件**：Claude Desktop 一套、Cursor 一套、Cherry Studio 一套……N 个客户端 × M 个数据源 = N×M 份胶水代码。

MCP 把这层胶水抽成了一个标准协议：

```
MCP 之前： Client1→A, Client1→B, Client1→C, Client2→A ...   (N×M)
MCP 之后： Client1 ─┐
          Client2 ─┼─→ MCP Server（一个）→ 数据源 A/B/C   (N+M)
          Client3 ─┘
```

**一句话定义**：MCP 是一个 JSON-RPC 2.0 基础上的开放协议，用「工具 / 资源 / 提示词」三种原语，把 AI 应用与外部系统连接起来，让接入方式从 N×M 变成 N+M。

MCP 常被类比为「AI 界的 USB-C」：接口形状统一，插上就能用。

---

## 2. 核心架构：Host / Client / Server

```mermaid
flowchart LR
    subgraph Host["Host 进程（Claude Code / Cursor / IDE）"]
        LLM["LLM"]
        C1["Client 1"]
        C2["Client 2"]
    end
    subgraph Servers["MCP Servers（各起一个进程）"]
        S1["Server: filesystem"]
        S2["Server: postgres"]
        S3["Server: github"]
    end
    LLM -->|决定调用哪个工具| C1
    LLM -->|决定调用哪个工具| C2
    C1 <-->|stdio / HTTP| S1
    C1 <-->|stdio / HTTP| S3
    C2 <-->|stdio / HTTP| S2
```

| 角色         | 是什么                                                 | 谁实现                                           |
| ---------- | --------------------------------------------------- | --------------------------------------------- |
| **Host**   | 用户实际对话的应用，内含 LLM 和多个 Client                         | Claude Code、Claude Desktop、Cursor、VS Code、Zed |
| **Client** | Host 内部的一个连接器，**一个 Client 对应一个 Server**，负责协议握手与消息收发 | Host 内部实现，开发者不用管                              |
| **Server** | 独立进程/服务，暴露 Tools / Resources / Prompts              | 你，或社区现成的                                      |

关键点：**Server 不知道 LLM 的存在**。Server 只是「暴露能力的进程」，它甚至可以被人手动调用。这意味着同一个 Server 可以同时服务于 Claude 和你自己的脚本。

---

## 3. 三种能力原语

| 原语            | 谁控制                   | 是否改变状态 | 典型用途                                      |
| ------------- | --------------------- | ------ | ----------------------------------------- |
| **Tools**     | 模型（model-controlled）  | 可读可写   | `search_files`、`run_query`、`create_issue` |
| **Resources** | 应用/用户（app-controlled） | 只读     | 文件内容、数据库 schema、日志、文档                     |
| **Prompts**   | 用户（user-controlled）   | 无      | 预置的提示词模板，如「用 XX 风格评审这段代码」                 |

### Tools 的 schema

Tool 的输入输出用 **JSON Schema** 描述，模型据此决定怎么填参数：

```json
{
  "name": "search_files",
  "description": "在目录中按正则搜索文件内容",
  "inputSchema": {
    "type": "object",
    "properties": {
      "path": { "type": "string", "description": "搜索根目录" },
      "pattern": { "type": "string", "description": "正则表达式" }
    },
    "required": ["pattern"]
  }
}
```

`description` 是给模型看的，写得越具体，模型调用越准 —— 这是 MCP 调优的第一优先级。

### Resources 的 URI

资源用 URI 标识：

- `file:///path/to/file.txt`
- `postgres://host/db/table`
- 自定义 scheme：`logs://app/2026-11-30`

### Tool 结果

`tools/call` 返回的是 `content` 数组，可以是 text、image、audio、resource（嵌入式资源）、resource_link 等。

---

## 4. 消息模型：JSON-RPC 2.0

所有 MCP 消息都是 JSON-RPC 2.0，一行一个 JSON 对象（stdio 传输时）。

**请求（Request）**：

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"add","arguments":{"a":1,"b":2}}}
```

**响应（Response）**：

```json
{"jsonrpc":"2.0","id":1,"result":{"content":[{"type":"text","text":"3"}]}}
```

**错误（Error）**：

```json
{"jsonrpc":"2.0","id":1,"error":{"code":-32601,"method":"tools/call","message":"Tool not found"}}
```

**通知（Notification）**：没有 `id`，不需要响应，如 `notifications/initialized`、`notifications/progress`、`notifications/cancelled`。

标准错误码：

| code | 含义 |
|---|---|
| -32700 | Parse error |
| -32600 | Invalid Request |
| -32601 | Method not found |
| -32602 | Invalid params（最常见：参数不合法） |
| -32603 | Internal error |

### 主要方法一览

| 方法 | 方向 | 说明 |
|---|---|---|
| `initialize` | C→S | 握手，协商协议版本与能力 |
| `notifications/initialized` | C→S | 握手完成通知 |
| `ping` | C→S | 心跳 |
| `tools/list` | C→S | 列出工具（含分页 `cursor`） |
| `tools/call` | C→S | 调用工具 |
| `resources/list` / `resources/templates/list` | C→S | 列出资源与资源模板 |
| `resources/read` | C→S | 读取资源 |
| `prompts/list` / `prompts/get` | C→S | 列出/获取提示词 |
| `notifications/progress` | S→C | 长任务进度 |
| `notifications/cancelled` | C→S | 取消请求 |
| `sampling/createMessage` | S→C | 请求 Host 侧 LLM 采样（服务端反向调用模型） |
| `elicitation/create` | S→C | 服务端向用户索要额外信息（2025-06-18 引入） |
| `roots/list` | C→S | Host 暴露文件系统边界 |

`sampling` 和 `elicitation` 是 **Server 反向调用 Host** 的能力，是 MCP 从「单向工具调用」走向「双向 Agent 协作」的关键。

---

## 5. 生命周期与能力协商

```mermaid
sequenceDiagram
    participant H as Host/Client
    participant S as Server
    H->>S: initialize (protocolVersion, capabilities, clientInfo)
    S-->>H: result (protocolVersion, capabilities, serverInfo)
    H->>S: notifications/initialized
    H->>S: tools/list
    S-->>H: 工具清单
    H->>S: tools/call
    S-->>H: 结果 / 错误
```

要点：

1. **必须先 initialize**，Server 未初始化前收到其他请求应返回错误。
2. **能力（capabilities）是双向协商**的：Host 声明自己支持 `sampling` / `roots` / `elicitation`，Server 声明自己支持 `tools` / `resources` / `prompts` / `logging`。Server 只有在 Host 声明支持时才能反向发起 sampling。
3. **版本协商**：Client 在 `initialize` 里带 `protocolVersion`，Server 若不支持则返回一个它支持的版本；双方取 Client 请求的版本与 Server 支持版本的交集。实践中 Server 一般同时兼容最近几个修订版。

---

## 6. 传输层：stdio 与 Streamable HTTP

| 传输 | 形态 | 典型场景 |
|---|---|---|
| **stdio** | Server 作为子进程，stdin/stdout 传 JSON-RPC，stderr 写日志 | 本地工具：文件、Git、SQLite |
| **Streamable HTTP** | 单个 HTTP 端点，POST 发消息、GET 接 SSE 流、可选会话 ID | 远程/共享服务、多客户端 |

**Streamable HTTP 要点**（取代了早期的 HTTP+SSE 双端点方案）：

- 客户端 `POST /mcp` 发送 JSON-RPC 消息；Server 返回 `application/json` 或 `text/event-stream`。
- Server 可以通过 SSE 主动推送通知/请求（服务端 → 客户端）。
- 客户端 `GET /mcp` 建立服务端 → 客户端的 SSE 流。
- 可选 `Mcp-Session-Id` 头标识会话；无状态服务器可不实现会话。
- Origin 校验必需（防 DNS rebinding），认证用标准 HTTP 机制（OAuth / Bearer）。

**stdio 关键坑**：stdout 只能输出协议消息。任何 `print()`、进度条、日志都会污染协议流，必须写到 **stderr**。这是新手最常见的报错原因。

---

## 7. 动手写一个 Server

### 7.1 Python SDK

安装：

```bash
pip install "mcp[cli]"
```

官方 Python SDK 提供 `FastMCP` 高层封装，声明式定义能力：

```python
# server.py
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("demo-server", version="0.1.0")


@mcp.tool()
def add(a: int, b: int) -> int:
    """两数相加"""
    return a + b


@mcp.tool()
def read_note(name: str) -> str:
    """按文件名读取笔记内容"""
    with open(f"notes/{name}", encoding="utf-8") as f:
        return f.read()


@mcp.resource("config://app/settings")
def settings() -> str:
    """应用配置（只读资源）"""
    return '{"theme":"dark"}'


@mcp.prompt()
def review(code: str) -> str:
    """生成代码评审提示词"""
    return f"请以资深工程师视角评审以下代码：\n\n{code}"


if __name__ == "__main__":
    mcp.run()  # 默认 stdio 传输
```

运行：`python server.py`

底层（不想用 FastMCP 封装时）直接用 `mcp.server.Server` + `list_tools` / `call_tool` 装饰器，同理可注册 `list_resources` / `read_resource` / `list_prompts` / `get_prompt`。

HTTP 传输：

```python
if __name__ == "__main__":
    mcp.run(transport="streamable-http")  # 默认监听 :8000/mcp
```

### 7.2 TypeScript SDK

安装：

```bash
npm install @modelcontextprotocol/sdk zod
npm install -D @types/node tsx typescript
```

```ts
// server.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({ name: "demo-server", version: "0.1.0" });

server.tool(
  "add",
  { a: z.number().describe("第一个数"), b: z.number().describe("第二个数") },
  async ({ a, b }) => ({
    content: [{ type: "text" as const, text: String(a + b) }],
  })
);

server.resource("settings", "config://app/settings", async (uri) => ({
  contents: [{ uri: uri.href, text: '{"theme":"dark"}' }],
}));

await server.connect(new StdioServerTransport());
```

运行：`npx tsx server.ts`

> 注意：Node 里用 `console.log` 同样会污染 stdout，SDK 文档建议用 `console.error`。

---

## 8. 接入客户端

### Claude Code（本机 CLI）

```bash
# 项目级（写入 .mcp.json）
claude mcp add demo -- python server.py

# 用户级（写入 ~/.claude.json）
claude mcp add --scope user demo -- python server.py

# 查看
claude mcp list
claude mcp get demo
```

HTTP 型：

```bash
claude mcp add --transport http demo https://example.com/mcp
```

### Claude Desktop / Cursor / 其他客户端

编辑配置文件，字段名基本一致：

```json
{
  "mcpServers": {
    "demo": {
      "command": "python",
      "args": ["/abs/path/server.py"],
      "env": { "API_KEY": "xxx" }
    },
    "remote": {
      "type": "http",
      "url": "https://example.com/mcp"
    }
  }
}
```

- Claude Desktop：`~/Library/Application Support/Claude/claude_desktop_config.json`（macOS）
- Cursor：`~/.cursor/mcp.json`

调试时先跑 `claude mcp list` 看是否 `✓ Connected`，再看日志。

---

## 9. 调试：MCP Inspector

官方 Inspector 可以在浏览器里逐条查看/调用协议消息，是排查「模型不调工具」「参数老是不对」的最快手段：

```bash
npx @modelcontextprotocol/inspector python server.py
```

它提供：消息日志、工具列表浏览、手动调用工具、请求日志导出。

---

## 10. 安全考量

MCP Server 通常能读写文件、执行命令 —— 权限很大。必须遵守的几条：

1. **最小权限**：只暴露真正需要的目录/表/接口；工具描述里写清边界。
2. **路径逃逸**：所有路径参数先规范化（`os.path.realpath`）再校验前缀，拒绝 `..`。
3. **确认机制**：写操作（删除、发布、执行 shell）在 Server 侧做二次确认，或通过 `elicitation` 让用户确认。
4. **stdio 传输只信本地父进程**：不要把 stdio Server 暴露到网络。
5. **HTTP Server 必须**：校验 `Origin`（防 DNS rebinding）、鉴权、不要 `localhost` 无认证裸跑。
6. **输出体积上限**：工具返回内容过大既烧 token 又可能撑爆上下文，做截断/分页。
7. **密钥不硬编码**：走环境变量或密钥管理，别写进代码或资源里。
8. **提示注入**：工具返回的网页/文件内容可能包含恶意指令，Server 端只做数据处理，不要拼接成新的 system prompt。

---

## 11. MCP vs WebMCP vs 普通 API

| 维度 | MCP | WebMCP | 普通 REST API |
|---|---|---|---|
| 消费者 | 本地 AI 应用（Host） | 浏览器内的 AI Agent | 任意程序 |
| 传输 | stdio / Streamable HTTP | HTTPS + JS API | HTTP |
| 工具发现 | `tools/list` | 页面内声明 | 无标准，靠文档 |
| 部署 | 独立进程或远程服务 | 随网站发布 | 独立服务 |
| 典型场景 | Claude Code 接数据库 | 网页内 Agent 填表单 | 业务后端 |

详细对比见仓库内 [[WebMCP 入门教程 - 让网站为 AI Agent 暴露结构化工具]]。

选型经验：

- **工具需要进程外隔离、跨客户端复用、要碰本地文件/凭据** → MCP。
- **工具必须嵌在网页里、由页面自身上下文驱动** → WebMCP。
- **不需要模型自主选择调用，只是固定流程** → 直接写代码调 REST API，别引入 MCP。

---

## 12. 版本演进

| 规范修订 | 主要变化 |
|---|---|
| 2024-11-05 | 首个正式版本：tools/resources/prompts、stdio + HTTP+SSE |
| 2025-03-26 | Streamable HTTP 取代 HTTP+SSE；工具输入输出 schema 分离（结构化输出）；支持工具注解（readOnly 等）；移除 JSON-RPC 批处理 |
| 2025-06-18 | `elicitation`（服务端向用户索取信息）；`structuredContent` 与 `outputSchema`；OAuth 授权强化；移除 `resources/subscribe` |

工程建议：**同时兼容最近 2～3 个修订版**，客户端版本碎片化在企业内部很常见。

---

## 13. 相关笔记

- [[Google Search MCP 配置教程]] —— 现成 MCP Server 的安装配置示例
- [[WebMCP 入门教程 - 让网站为 AI Agent 暴露结构化工具]] —— 浏览器内的 MCP 变体
- [[Pi Coding Agent 入门教程]] —— 无 MCP 的 Agent 如何用 Skills 扩展
- [[claude-code/Claude Code SubAgent]] —— Claude Code 的多 Agent 协作

---

## 参考资料

- MCP 官方规范：https://modelcontextprotocol.io/specification
- 官方 SDK：https://github.com/modelcontextprotocol/typescript-sdk 、 https://github.com/modelcontextprotocol/python-sdk
- Inspector：https://github.com/modelcontextprotocol/inspector

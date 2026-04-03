# Claude Code 深度分析：MCP 协议与 LSP 集成

> 基于 Claude Code CLI v2.1.88 源码分析（从 npm 包 source map 还原的 TypeScript 源码）

## 目录

- [1. MCP（Model Context Protocol）集成概述](#1-mcpmodel-context-protocol集成概述)
- [2. MCP 客户端实现](#2-mcp-客户端实现)
- [3. 三种传输协议](#3-三种传输协议)
- [4. 工具发现与标准化](#4-工具发现与标准化)
- [5. MCP 工具代理](#5-mcp-工具代理)
- [6. MCP 连接管理器](#6-mcp-连接管理器)
- [7. MCP 认证体系](#7-mcp-认证体系)
- [8. Elicitation 处理](#8-elicitation-处理)
- [9. 通道权限系统](#9-通道权限系统)
- [10. 进程内传输](#10-进程内传输)
- [11. SDK 控制传输](#11-sdk-控制传输)
- [12. MCP 服务器入口](#12-mcp-服务器入口)
- [13. LSP（Language Server Protocol）集成](#13-lsplanguage-server-protocol集成)
- [14. LSP 管理器](#14-lsp-管理器)
- [15. LSP 客户端](#15-lsp-客户端)
- [16. LSP 服务器实例](#16-lsp-服务器实例)
- [17. 诊断注册表](#17-诊断注册表)
- [18. 被动反馈系统](#18-被动反馈系统)
- [19. 架构总结](#19-架构总结)

---

## 1. MCP（Model Context Protocol）集成概述

MCP（Model Context Protocol）是 Anthropic 推出的开放协议，用于 AI 模型与外部工具/数据源的标准化通信。Claude Code 作为 MCP 的参考客户端实现，构建了一套完整的集成框架，支持多种传输协议、认证方式、权限管理和工具桥接。

MCP 集成的核心设计理念是**透明桥接**：MCP 服务器提供的工具被自动转换为 Claude Code 内置的 `Tool` 接口，对上层查询逻辑完全透明。这意味着 Claude 在调用 MCP 工具时，与调用内置的 Bash、Write、Read 等工具使用完全相同的代码路径。

### MCP 集成的核心能力

| 能力 | 说明 |
|------|------|
| 多传输协议 | stdio、SSE、StreamableHTTP、WebSocket、SDK |
| 工具发现 | 自动发现并注册 MCP 服务器提供的工具 |
| 资源访问 | 读取 MCP 服务器暴露的资源 |
| 命令注册 | 注册 MCP 服务器提供的斜杠命令 |
| OAuth 认证 | 完整的 OAuth 2.0 流程支持 |
| Elicitation | MCP 服务器向用户请求输入 |
| 通道权限 | 通过 Telegram/iMessage 等通道审批权限 |
| 企业策略 | 白名单/黑名单/策略过滤 |

---

## 2. MCP 客户端实现

MCP 客户端的核心实现在 `src/services/mcp/client.ts` 中，这是一个超过 2000 行的大型模块，封装了 MCP 协议的完整客户端生命周期。

### 2.1 客户端架构

客户端基于 `@modelcontextprotocol/sdk` 官方 SDK 构建，通过 `Client` 类与 MCP 服务器通信。Claude Code 在此基础上添加了：

- **连接生命周期管理**：启动、重连、关闭
- **工具发现与注册**：自动将 MCP 工具映射为内置 Tool 接口
- **资源获取**：通过 `ListMcpResourcesTool` 和 `ReadMcpResourceTool` 暴露
- **命令发现**：将 MCP 命令注册到 Claude Code 的命令系统
- **认证流程**：OAuth 2.0 + Claude Auth Provider + XAA
- **Elicitation 处理**：将 MCP 服务器的输入请求转发给用户
- **内容验证与截断**：防止超大输出消耗上下文窗口

### 2.2 连接状态机

每个 MCP 服务器连接经历以下状态转换：

```
pending → connected / failed / needs-auth / disabled
         ↓
    connected → (reconnect) → pending
    needs-auth → (auth success) → connected
    failed → (retry) → pending
```

对应 `MCPServerConnection` 类型定义（`types.ts`）：

```typescript
export type MCPServerConnection =
  | ConnectedMCPServer    // 已连接，包含 Client 实例
  | FailedMCPServer       // 连接失败，包含错误信息
  | NeedsAuthMCPServer    // 需要认证
  | PendingMCPServer      // 等待重连
  | DisabledMCPServer     // 已禁用
```

### 2.3 连接管理 Hook

`useManageMCPConnections`（React Hook）负责：
- 启动时加载所有 MCP 配置并建立连接
- 监听配置变更（`pluginReconnectKey`）触发重连
- 监听工具/资源/命令列表变更通知
- 处理通道消息（`notifications/claude/channel/message`）
- 处理通道权限回复（`notifications/claude/channel/permission`）
- 将连接状态同步到 `AppState.mcp`

---

## 3. 三种传输协议

Claude Code 支持多种 MCP 传输协议，每种协议适用于不同的部署场景。

### 3.1 传输协议对比

| 传输协议 | 配置类型 | 适用场景 | 连接方式 |
|----------|----------|----------|----------|
| **stdio** | `stdio` | 本地命令行工具 | 子进程 stdin/stdout |
| **SSE** | `sse` | 远程 HTTP 服务器 | Server-Sent Events |
| **StreamableHTTP** | `http` | 现代 HTTP 服务器 | HTTP POST + SSE |
| **WebSocket** | `ws` | 实时双向通信 | WebSocket 连接 |
| **SDK** | `sdk` | IDE 扩展内嵌 | 进程间控制消息 |
| **SSE-IDE** | `sse-ide` | IDE 扩展 | 通过 IDE 桥接 |
| **WS-IDE** | `ws-ide` | IDE 扩展 | 通过 IDE 桥接 |
| **Claude.ai Proxy** | `claudeai-proxy` | Claude.ai 连接器 | 通过 CCR 代理 |

### 3.2 Stdio 传输

Stdio 是最常用的传输方式，用于本地 MCP 服务器。配置示例：

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path"],
  "env": { "NODE_ENV": "production" }
}
```

实现要点：
- 使用 `StdioClientTransport`（来自 MCP SDK）
- 子进程通过 `subprocessEnv()` 继承环境变量
- 支持环境变量展开（`$HOME`、`${PROJECT_DIR}` 等）
- Windows 平台需要 `cmd /c` 包装 `npx` 命令

### 3.3 SSE 传输

SSE（Server-Sent Events）用于远程 MCP 服务器：

```json
{
  "type": "sse",
  "url": "https://mcp.example.com/sse",
  "headers": { "Authorization": "Bearer token" },
  "oauth": { "clientId": "...", "callbackPort": 4567 }
}
```

实现要点：
- 使用 `SSEClientTransport`（来自 MCP SDK）
- 支持 OAuth 2.0 认证流程
- 支持 `headersHelper` 动态获取请求头
- 支持 mTLS（双向 TLS）证书

### 3.4 StreamableHTTP 传输

StreamableHTTP 是 MCP 协议的最新传输方式，基于 HTTP POST + SSE：

```json
{
  "type": "http",
  "url": "https://mcp.example.com/mcp",
  "headers": { "X-API-Key": "..." }
}
```

实现要点：
- 使用 `StreamableHTTPClientTransport`（来自 MCP SDK）
- 支持会话恢复（session ID）
- 支持 OAuth 2.0 认证
- 支持代理配置（HTTP/HTTPS/SOCKS）

### 3.5 传输协议配置 Schema

所有传输协议的配置通过 Zod schema 严格验证（`config.ts`）：

```typescript
export const McpServerConfigSchema = z.union([
  McpStdioServerConfigSchema,      // stdio
  McpSSEServerConfigSchema,        // sse
  McpSSEIDEServerConfigSchema,     // sse-ide（内部）
  McpWebSocketIDEServerConfigSchema, // ws-ide（内部）
  McpHTTPServerConfigSchema,       // http
  McpWebSocketServerConfigSchema,  // ws
  McpSdkServerConfigSchema,        // sdk
  McpClaudeAIProxyServerConfigSchema, // claudeai-proxy
])
```

---

## 4. 工具发现与标准化

### 4.1 名称标准化

MCP 工具名称需要标准化以兼容 API 模式 `^[a-zA-Z0-9_-]{1,64}$`。`normalization.ts` 提供了 `normalizeNameForMCP` 函数：

```typescript
export function normalizeNameForMCP(name: string): string {
  let normalized = name.replace(/[^a-zA-Z0-9_-]/g, '_')
  if (name.startsWith('claude.ai ')) {
    normalized = normalized.replace(/_+/g, '_').replace(/^_|_$/g, '')
  }
  return normalized
}
```

### 4.2 工具名称格式

MCP 工具在 Claude Code 中使用完全限定名：`mcp__{serverName}__{toolName}`

```typescript
// mcpStringUtils.ts
export function buildMcpToolName(serverName: string, toolName: string): string {
  return `${getMcpPrefix(serverName)}${normalizeNameForMCP(toolName)}`
}
```

例如，GitHub MCP 服务器的 `create_issue` 工具会被命名为 `mcp__github__create_issue`。

### 4.3 名称解析

反向解析从完全限定名提取服务器和工具名：

```typescript
export function mcpInfoFromString(toolString: string): {
  serverName: string
  toolName: string | undefined
} | null {
  const parts = toolString.split('__')
  const [mcpPart, serverName, ...toolNameParts] = parts
  if (mcpPart !== 'mcp' || !serverName) return null
  return { serverName, toolName: toolNameParts.join('__') }
}
```

### 4.4 配置作用域

MCP 服务器配置支持多个作用域，按优先级排列：

| 作用域 | 配置位置 | 说明 |
|--------|----------|------|
| `enterprise` | `managed-mcp.json` | 企业策略，独占控制 |
| `local` | `.claude/settings.local.json` | 项目本地配置 |
| `project` | `.mcp.json` | 项目级配置（支持父目录遍历） |
| `user` | `~/.claude/settings.json` | 用户全局配置 |
| `dynamic` | 运行时添加 | 动态添加（不可持久化） |
| `claudeai` | Claude.ai 连接器 | Web UI 配置 |
| `managed` | 企业管理 | 策略管理 |

企业级 MCP 配置具有**独占控制权**：当 `managed-mcp.json` 存在时，所有其他作用域的配置被忽略。

---

## 5. MCP 工具代理

### 5.1 MCPTool 桥接

`MCPTool` 类将 MCP 服务器提供的工具桥接到 Claude Code 内置的 `Tool` 接口。这是整个 MCP 集成的关键抽象层。

核心转换逻辑：
1. **工具发现**：调用 `client.listTools()` 获取服务器工具列表
2. **名称映射**：`serverTool.name` → `mcp__{server}__{tool}`
3. **Schema 转换**：MCP JSON Schema → Claude Tool inputSchema
4. **执行代理**：`tool.execute()` → `client.callTool()`
5. **结果转换**：MCP Content → Claude ToolResult

### 5.2 进度报告

MCP 工具支持进度报告（`MCPProgress`），通过 `tools/progress` 通知传递：

```typescript
export type MCPProgress = {
  progressToken: string | number
  progress: number
  total?: number
  message?: string
}
```

### 5.3 内容处理

MCP 工具返回的内容需要特殊处理：
- **文本内容**：直接传递
- **图片内容**：Base64 编码，可能需要缩放/降采样
- **二进制内容**：持久化到磁盘，返回文件路径
- **超大内容**：截断并附加使用说明
- **嵌入式资源**：递归读取资源内容

### 5.4 工具折叠

`classifyMcpToolForCollapse` 函数决定 MCP 工具的输出是否应该在 UI 中折叠显示，减少视觉噪音。

---

## 6. MCP 连接管理器

### 6.1 配置加载

`getClaudeCodeMcpConfigs()` 函数负责加载所有 MCP 配置：

```mermaid
flowchart TD
    A[getClaudeCodeMcpConfigs] --> B{企业配置存在?}
    B -->|是| C[仅加载企业配置]
    B -->|否| D[并行加载多源]
    D --> E[用户配置 user]
    D --> F[项目配置 project]
    D --> G[本地配置 local]
    D --> H[插件 MCP 服务器]
    D --> I[动态服务器]
    D --> J[Claude.ai 连接器]
    E --> K[合并去重]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    K --> L[策略过滤]
    L --> M[返回最终配置]
```

### 6.2 去重机制

系统实现了多层去重：

1. **插件去重**（`dedupPluginMcpServers`）：基于命令签名或 URL 签名，手动配置优先于插件
2. **Claude.ai 去重**（`dedupClaudeAiMcpServers`）：Claude.ai 连接器与手动配置去重
3. **签名计算**（`getMcpServerSignature`）：
   - stdio 服务器：`stdio:${JSON.stringify([command, ...args])}`
   - 远程服务器：`url:${unwrappedUrl}`

### 6.3 策略过滤

企业策略通过白名单/黑名单控制 MCP 服务器访问：

```typescript
// 名称匹配
{ "serverName": "github" }

// 命令匹配（stdio 服务器）
{ "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-github"] }

// URL 匹配（远程服务器，支持通配符）
{ "serverUrl": "https://mcp.example.com/*" }
```

### 6.4 环境变量展开

MCP 配置支持环境变量引用：

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-filesystem", "$HOME/projects"]
}
```

`expandEnvVars()` 函数递归展开所有字符串字段中的 `${VAR}` 和 `$VAR` 引用，缺失的变量会生成警告。

---

## 7. MCP 认证体系

### 7.1 认证架构

Claude Code 实现了完整的 MCP OAuth 2.0 认证流程，核心组件在 `auth.ts` 中：

```mermaid
flowchart LR
    A[Claude Code] -->|OAuth Discovery| B[Auth Server]
    B -->|Metadata| A
    A -->|Authorization Request| C[User Browser]
    C -->|User Approves| B
    B -->|Authorization Code| A
    A -->|Token Exchange| B
    B -->|Access/Refresh Token| A
    A -->|API Call + Token| D[MCP Server]
    D -->|401 Expired| A
    A -->|Token Refresh| B
    B -->|New Token| A
```

### 7.2 Claude Auth Provider

`ClaudeAuthProvider` 实现了 MCP SDK 的 `OAuthClientProvider` 接口，负责：
- OAuth 元数据发现（`discoverOAuthServerInfo`）
- 客户端信息管理（`OAuthClientInformation`）
- Token 存储（使用系统 Keychain）
- Token 刷新（自动检测过期并刷新）
- Step-up 检测（`wrapFetchWithStepUpDetection`）

### 7.3 XAA（Cross-App Access）

XAA（SEP-990）是一种跨应用访问机制，允许 MCP 服务器通过企业 IdP 认证：

```typescript
// XAA 配置标志
const McpXaaConfigSchema = z.boolean()
```

XAA 流程：
1. MCP 服务器配置 `xaa: true`
2. Claude Code 通过企业 IdP 获取 ID Token
3. 使用 ID Token 与 MCP 服务器的 Authorization Server 交换 Token
4. 支持 IdP 登录（`xaaIdpLogin.ts`）和 Token 交换（`xaa.ts`）

### 7.4 Token 存储

Token 使用平台原生安全存储：
- **macOS**：Keychain
- **Linux**：Secret Service API / libsecret
- **Windows**：Windows Credential Manager

Token 刷新策略：
- 请求超时：30 秒
- 瞬态错误重试：指数退避
- `invalid_grant` 错误：标记为 `needs-auth`，提示用户重新授权

---

## 8. Elicitation 处理

### 8.1 概述

Elicitation 是 MCP 协议的扩展功能，允许 MCP 服务器在工具执行过程中向用户请求输入。Claude Code 通过 `elicitationHandler.ts` 实现了完整的 Elicitation 处理流程。

### 8.2 Elicitation 模式

| 模式 | 说明 | 触发方式 |
|------|------|----------|
| **form** | 表单输入 | MCP 服务器发送 `elicitation/create` 请求 |
| **url** | URL 跳转 | 用户在浏览器中完成操作后确认 |

### 8.3 处理流程

```mermaid
sequenceDiagram
    participant MCP as MCP Server
    participant Client as MCP Client
    participant Hooks as Elicitation Hooks
    participant UI as Claude Code UI
    participant User as User

    MCP->>Client: elicitation/create (form/url)
    Client->>Hooks: runElicitationHooks()
    alt Hook 处理
        Hooks-->>Client: ElicitResult
    else 需要 UI 交互
        Client->>UI: setAppState(elicitation.queue)
        UI->>User: 显示 Elicitation 对话框
        User->>UI: 用户响应
        UI->>Hooks: runElicitationResultHooks()
        Hooks-->>Client: 最终 ElicitResult
    end
    Client-->>MCP: ElicitResult
    Note over MCP: URL 模式
    MCP->>Client: notifications/elicitation/complete
    Client->>UI: 标记 completed=true
```

### 8.4 等待状态

URL 模式支持等待状态（`ElicitationWaitingState`），在用户打开浏览器后显示：
- 操作按钮（如 "Skip confirmation"）
- 可选的取消按钮
- 完成通知（通过 `ElicitationCompleteNotificationSchema`）

---

## 9. 通道权限系统

### 9.1 概述

通道权限系统（`channelPermissions.ts`）允许 Claude Code 通过外部通道（Telegram、iMessage、Discord 等）审批工具权限请求。这是对本地终端权限对话框的补充。

### 9.2 工作原理

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant UI as Terminal UI
    participant Ch as Channel Server
    participant User as User (Phone)

    CC->>UI: 权限请求对话框
    CC->>Ch: 权限提示 (shortRequestId)
    Ch->>User: "yes tbxkq" 提示
    par 竞争响应
        User->>Ch: "yes tbxkq"
        Ch->>CC: channel/permission {request_id, behavior: allow}
    and
        User->>UI: 本地审批
    end
    Note over CC: 先到先得 (claim())
```

### 9.3 请求 ID 生成

`shortRequestId()` 函数生成 5 字母的短 ID，用于手机端快速回复：

```typescript
// 25 字母字母表（排除 'l'，避免与 '1'/'I' 混淆）
const ID_ALPHABET = 'abcdefghijkmnopqrstuvwxyz'
// 25^5 ≈ 980 万种组合
```

关键设计：
- FNV-1a 哈希 → Base-25 编码
- 子串黑名单过滤（防止生成不当词汇）
- 最多 10 次重试（碰撞率约 1/700）

### 9.4 服务器过滤

只有满足以下**全部**条件的 MCP 客户端才能中继权限提示：

1. 连接状态为 `connected`
2. 在会话的 `--channels` 白名单中
3. 声明了 `claude/channel` 能力
4. 声明了 `claude/channel/permission` 能力

### 9.5 GrowthBook 开关

通道权限中继通过 GrowthBook 特性标志 `tengu_harbor_permissions` 控制，默认关闭。检查在 `useManageMCPConnections` 挂载时执行一次，会话中途的标志变更需要重启才能生效。

---

## 10. 进程内传输

### 10.1 设计动机

`InProcessTransport`（`InProcessTransport.ts`）允许 MCP 服务器和客户端在同一进程内运行，无需启动子进程。这主要用于：
- 测试场景
- 内嵌 MCP 服务器
- 性能敏感场景

### 10.2 实现原理

```typescript
class InProcessTransport implements Transport {
  private peer: InProcessTransport | undefined

  async send(message: JSONRPCMessage): Promise<void> {
    // 通过 queueMicrotask 异步投递，避免栈深度问题
    queueMicrotask(() => {
      this.peer?.onmessage?.(message)
    })
  }
}
```

核心设计：
- **双向链接**：`createLinkedTransportPair()` 创建一对互相连接的传输实例
- **异步投递**：使用 `queueMicrotask` 避免同步请求/响应循环的栈溢出
- **关闭传播**：一端关闭会触发另一端的 `onclose`

### 10.3 使用方式

```typescript
const [clientTransport, serverTransport] = createLinkedTransportPair()
// clientTransport → MCP Client
// serverTransport → MCP Server
```

---

## 11. SDK 控制传输

### 11.1 设计动机

`SdkControlTransport`（`SdkControlTransport.ts`）解决了 SDK MCP 服务器的特殊通信需求：SDK MCP 服务器运行在 SDK 进程中，而 MCP 客户端运行在 CLI 进程中，需要通过控制消息桥接通信。

### 11.2 架构

```mermaid
flowchart LR
    subgraph CLI Process
        A[MCP Client] --> B[SdkControlClientTransport]
        B -->|stdout| C[Control Messages]
    end

    subgraph SDK Process
        D[Control Messages] --> E[SdkControlServerTransport]
        E --> F[MCP Server]
    end

    C -->|stdin/stdout| D
```

### 11.3 两个传输类

**SdkControlClientTransport**（CLI 端）：
- 将 MCP 消息包装为控制请求（包含 `server_name` 和 `request_id`）
- 通过 stdout 发送到 SDK 进程
- 等待 SDK 进程返回响应

**SdkControlServerTransport**（SDK 端）：
- 接收控制请求，解包 MCP 消息
- 转发给 MCP 服务器
- 将响应通过回调返回

### 11.4 关键设计点

- StructuredIO 在 CLI 端跟踪待处理请求
- Query 在 SDK 端跟踪待处理请求
- 控制请求包装包含 `server_name` 用于路由到正确的 SDK 服务器
- 支持多个 SDK MCP 服务器同时运行
- 消息 ID 在整个流程中保持不变，确保正确的关联

---

## 12. MCP 服务器入口

Claude Code 也可以作为 MCP 服务器运行，将内置工具暴露为 MCP 工具。这通过 `mcp.ts` 入口实现。

### 12.1 暴露的工具

当 Claude Code 作为 MCP 服务器运行时，可以暴露以下工具：
- 文件操作工具（Read、Write、Edit）
- Bash 执行工具
- 搜索工具（Grep、Glob）
- 其他内置工具

### 12.2 配置方式

```json
{
  "mcpServers": {
    "claude-code": {
      "type": "stdio",
      "command": "claude",
      "args": ["mcp"]
    }
  }
}
```

---

## 13. LSP（Language Server Protocol）集成

### 13.1 概述

LSP 集成让 Claude Code 能够利用语言服务器的代码分析能力，获取实时的诊断信息（错误、警告、提示），提升代码编辑质量。

### 13.2 LSP 模块结构

| 文件 | 职责 |
|------|------|
| `manager.ts` | 全局单例管理器，负责初始化和生命周期 |
| `LSPClient.ts` | LSP 客户端封装，基于 vscode-jsonrpc |
| `LSPServerInstance.ts` | 单个 LSP 服务器实例管理 |
| `LSPServerManager.ts` | 多服务器管理，配置加载和路由 |
| `LSPDiagnosticRegistry.ts` | 诊断注册表，存储和去重 |
| `passiveFeedback.ts` | 被动反馈，将诊断转换为附件 |
| `config.ts` | LSP 配置 |

---

## 14. LSP 管理器

### 14.1 单例模式

`manager.ts` 实现了全局单例的 LSP 管理器：

```typescript
let lspManagerInstance: LSPServerManager | undefined
let initializationState: InitializationState = 'not-started'
let initializationGeneration = 0
```

初始化状态机：
```
not-started → pending → success
                       → failed
```

### 14.2 API

| 函数 | 说明 |
|------|------|
| `getLspServerManager()` | 获取单例实例（可能为 undefined） |
| `getInitializationStatus()` | 获取初始化状态 |
| `isLspConnected()` | 检查是否有健康的语言服务器连接 |
| `reinitializeLspServerManager()` | 重新初始化 |
| `shutdownLspServerManager()` | 关闭所有连接 |

---

## 15. LSP 客户端

### 15.1 接口设计

`LSPClient` 类型定义了与 LSP 服务器通信的完整接口：

```typescript
export type LSPClient = {
  readonly capabilities: ServerCapabilities | undefined
  readonly isInitialized: boolean
  start(command: string, args: string[], options?): Promise<void>
  initialize(params: InitializeParams): Promise<InitializeResult>
  sendRequest<TResult>(method: string, params: unknown): Promise<TResult>
  sendNotification(method: string, params: unknown): Promise<void>
  onNotification(method: string, handler: (params: unknown) => void): void
  onRequest<TParams, TResult>(method: string, handler): void
  stop(): Promise<void>
}
```

### 15.2 通信方式

基于 `vscode-jsonrpc` 库，通过子进程 stdio 通信：
- `StreamMessageReader`：从子进程 stdout 读取
- `StreamMessageWriter`：向子进程 stdin 写入
- `Trace`：可选的消息追踪

### 15.3 崩溃处理

`createLSPClient` 接受 `onCrash` 回调，当服务器进程异常退出时通知调用方，以便触发重启逻辑。

---

## 16. LSP 服务器实例

### 16.1 状态机

每个 LSP 服务器实例维护独立的状态机：

```
stopped → starting → running
running → stopping → stopped
any → error
error → starting (retry)
```

### 16.2 健康检查

`isHealthy()` 方法检查服务器是否处于 `running` 状态且已初始化。

### 16.3 瞬态错误重试

对于 `ContentModified` 错误（错误码 `-32801`，如 rust-analyzer 索引中），实现了指数退避重试：

```typescript
const LSP_ERROR_CONTENT_MODIFIED = -32801
const MAX_RETRIES_FOR_TRANSIENT_ERRORS = 3
const RETRY_BASE_DELAY_MS = 500  // 500ms, 1000ms, 2000ms
```

---

## 17. 诊断注册表

### 17.1 设计

`LSPDiagnosticRegistry` 使用与 `AsyncHookRegistry` 相似的模式，存储 LSP 服务器异步发送的诊断通知。

### 17.2 流程

```
1. LSP 服务器发送 publishDiagnostics 通知
2. registerPendingLSPDiagnostic() 存储诊断
3. checkForLSPDiagnostics() 检索待处理诊断
4. getLSPDiagnosticAttachments() 转换为 Attachment[]
5. getAttachments() 自动投递到对话
```

### 17.3 去重机制

使用 LRU Cache 进行跨轮次去重：
- 最大追踪文件数：500
- 每文件最大诊断数：10
- 总最大诊断数：30
- 去重键：`hash(message + severity + range)`

---

## 18. 被动反馈系统

### 18.1 诊断转换

`passiveFeedback.ts` 将 LSP 诊断转换为 Claude 的附件格式：

```typescript
function mapLSPSeverity(lspSeverity: number): 'Error' | 'Warning' | 'Info' | 'Hint' {
  switch (lspSeverity) {
    case 1: return 'Error'
    case 2: return 'Warning'
    case 3: return 'Info'
    case 4: return 'Hint'
    default: return 'Error'
  }
}
```

### 18.2 URI 处理

支持 `file://` URI 和纯路径两种格式，使用 `fileURLToPath` 转换。对于格式错误的 URI，优雅降级使用原始 URI。

---

## 19. 架构总结

### 19.1 MCP 整体架构

```mermaid
graph TB
    subgraph Claude Code
        A[查询引擎] --> B[Tool 接口]
        B --> C[MCPTool]
        B --> D[内置工具]
        C --> E[MCP Client]
        E --> F[Transport Layer]
        F --> G[StdioTransport]
        F --> H[SSETransport]
        F --> I[StreamableHTTPTransport]
        F --> J[WebSocketTransport]
        F --> K[SdkControlTransport]
        F --> L[InProcessTransport]
    end

    subgraph External
        M[本地 MCP 服务器]
        N[远程 MCP 服务器]
        O[SDK MCP 服务器]
        P[IDE MCP 服务器]
    end

    G --> M
    H --> N
    I --> N
    J --> N
    K --> O
    L -->|进程内| Q[内嵌 MCP 服务器]

    subgraph 认证
        R[Claude Auth Provider]
        S[OAuth 2.0]
        T[XAA IdP]
    end

    E --> R
    R --> S
    R --> T

    subgraph 扩展功能
        U[Elicitation Handler]
        V[Channel Permissions]
        W[Config Manager]
    end

    E --> U
    E --> V
    E --> W
```

### 19.2 LSP 集成流程

```mermaid
flowchart TD
    A[启动] --> B[reinitializeLspServerManager]
    B --> C[加载 LSP 配置]
    C --> D[创建 LSPServerManager]
    D --> E[为每个语言创建 LSPServerInstance]
    E --> F[spawn 语言服务器进程]
    F --> G[LSP initialize 握手]
    G --> H[注册通知处理器]
    H --> I[等待 publishDiagnostics]

    I --> J[passiveFeedback: 转换诊断格式]
    J --> K[LSPDiagnosticRegistry: 存储诊断]
    K --> L[去重检查 LRU Cache]
    L --> M[投递为对话附件]

    N[工具调用: textDocument/*] --> O[LSPServerInstance.sendRequest]
    O --> P[瞬态错误重试]
    P --> Q[返回结果]
```

### 19.3 关键设计原则

1. **透明桥接**：MCP 工具与内置工具使用相同的 `Tool` 接口
2. **多传输支持**：覆盖本地、远程、IDE、SDK 等所有场景
3. **安全优先**：OAuth 认证、企业策略、通道权限多层防护
4. **渐进增强**：Elicitation、通道权限等特性可选启用
5. **容错设计**：重连机制、瞬态错误重试、优雅降级
6. **可扩展性**：插件 MCP 服务器、Claude.ai 连接器、SDK 服务器

# Claude Code Bridge 远程控制架构深度分析

> 基于 Claude Code CLI v2.1.88 源码还原分析

## 目录

1. [Bridge 系统概述](#1-bridge-系统概述)
2. [架构分层](#2-架构分层)
3. [传输抽象](#3-传输抽象)
4. [会话管理](#4-会话管理)
5. [JWT 认证与刷新](#5-jwt-认证与刷新)
6. [权限桥接](#6-权限桥接)
7. [崩溃恢复](#7-崩溃恢复)
8. [入站消息处理](#8-入站消息处理)
9. [Work Poll 机制](#9-work-poll-机制)
10. [受信设备 Token](#10-受信设备-token)
11. [Bridge 架构图](#11-bridge-架构图)

---

## 1. Bridge 系统概述

Bridge 是 Claude Code 的远程控制基础设施，允许用户通过 claude.ai 网页端或移动端远程操控本地 CLI 会话。整个 Bridge 系统位于 `src/bridge/` 目录，包含 30+ 个模块文件。

### 1.1 设计目标

- **远程控制**：从 claude.ai 网页端向本地 CLI 发送消息和命令
- **权限桥接**：将本地工具调用的权限确认请求转发到网页端
- **会话持久化**：支持会话创建、恢复和超时管理
- **多会话支持**：单个 Bridge 进程可同时管理多个 CLI 会话
- **崩溃恢复**：进程崩溃后可恢复未完成的远程会话

### 1.2 两种运行模式

| 模式 | 入口 | 说明 |
|------|------|------|
| **Standalone Bridge** | `bridgeMain.ts` | 独立进程，多会话管理，用于 `claude remote-control` |
| **REPL Bridge** | `replBridge.ts` → `remoteBridgeCore.ts` | 嵌入 REPL 进程，单会话，用于 `/bridge` 命令 |

### 1.3 模块总览

| 模块 | 文件 | 职责 |
|------|------|------|
| 主循环 | `bridgeMain.ts` | Standalone Bridge 轮询主循环 |
| REPL 桥接 | `replBridge.ts` | REPL 内嵌 Bridge 逻辑 |
| 远程核心 | `remoteBridgeCore.ts` | Env-less 直接连接核心 |
| 传输层 | `replBridgeTransport.ts` | v1/v2 传输抽象 |
| API 客户端 | `bridgeApi.ts` | HTTP API 调用封装 |
| 配置 | `bridgeConfig.ts` | Bridge 配置管理 |
| 消息处理 | `bridgeMessaging.ts` | 入站消息解析和路由 |
| 入站消息 | `inboundMessages.ts` | 消息字段提取和规范化 |
| 入站附件 | `inboundAttachments.ts` | 附件下载和处理 |
| JWT 工具 | `jwtUtils.ts` | Token 解码和刷新调度 |
| 会话创建 | `createSession.ts` | 会话创建 API 调用 |
| 会话运行 | `sessionRunner.ts` | CLI 子进程管理 |
| 会话指针 | `bridgePointer.ts` | 崩溃恢复指针文件 |
| 受信设备 | `trustedDevice.ts` | 设备注册和 Token 管理 |
| 权限回调 | `bridgePermissionCallbacks.ts` | 远程权限确认 |
| 状态工具 | `bridgeStatusUtil.ts` | 状态格式化 |
| UI 日志 | `bridgeUI.ts` | Bridge 日志 UI |
| 容量唤醒 | `capacityWake.ts` | 满载唤醒机制 |
| 轮询配置 | `pollConfig.ts` | 轮询间隔配置 |
| 调试工具 | `debugUtils.ts` | 错误描述和调试日志 |
| 类型定义 | `types.ts` | 共享类型定义 |
| 工作密钥 | `workSecret.ts` | Worker 注册和密钥管理 |

---

## 2. 架构分层

### 2.1 Standalone Bridge（bridgeMain.ts）

Standalone Bridge 是一个独立的长运行进程，核心函数 `runBridgeLoop` 实现了完整的会话生命周期管理：

```typescript
async function runBridgeLoop(
  config: BridgeConfig,
  environmentId: string,
  environmentSecret: string,
  api: BridgeApiClient,
  spawner: SessionSpawner,
  logger: BridgeLogger,
  signal: AbortSignal,
  backoffConfig: BackoffConfig = DEFAULT_BACKOFF,
  initialSessionId?: string,
  getAccessToken?: () => string | undefined,
): Promise<void>
```

**核心状态管理：**

```typescript
const activeSessions = new Map<string, SessionHandle>()
const sessionStartTimes = new Map<string, number>()
const sessionWorkIds = new Map<string, string>()
const sessionCompatIds = new Map<string, string>()
const sessionIngressTokens = new Map<string, string>()
const sessionTimers = new Map<string, ReturnType<typeof setTimeout>>()
const completedWorkIds = new Set<string>()
const sessionWorktrees = new Map<string, WorktreeInfo>()
const timedOutSessions = new Set<string>()
const titledSessions = new Set<string>()
const capacityWake = createCapacityWake(loopSignal)
```

### 2.2 REPL Bridge（replBridge.ts → remoteBridgeCore.ts）

REPL Bridge 嵌入在 REPL 进程中，提供两种连接路径：

#### Env-Based 路径（replBridge.ts）

传统的基于 Environments API 的路径，通过轮询获取工作分配：

```
REPL → replBridge → Environments API → poll/dispatch → session
```

#### Env-Less 路径（remoteBridgeCore.ts）

直接连接路径，跳过 Environments API 层：

```
REPL → remoteBridgeCore → POST /v1/code/sessions → POST /bridge → SSE/CCR v2
```

Env-Less 路径的步骤：

1. `POST /v1/code/sessions`（OAuth）→ 获取 `session.id`
2. `POST /v1/code/sessions/{id}/bridge`（OAuth）→ 获取 `{worker_jwt, expires_in, api_base_url, worker_epoch}`
3. `createV2ReplTransport(worker_jwt, worker_epoch)` → 建立 SSE + CCRClient 连接
4. `createTokenRefreshScheduler` → 主动刷新 JWT
5. SSE 401 → 使用新凭据重建传输

### 2.3 退避策略

Bridge 使用指数退避策略处理网络故障：

```typescript
type BackoffConfig = {
  connInitialMs: number     // 连接退避初始值（默认 2s）
  connCapMs: number         // 连接退避上限（默认 120s）
  connGiveUpMs: number      // 连接退避放弃时间（默认 600s）
  generalInitialMs: number  // 一般退避初始值（默认 500ms）
  generalCapMs: number      // 一般退避上限（默认 30s）
  generalGiveUpMs: number   // 一般退避放弃时间（默认 600s）
  shutdownGraceMs?: number  // 关闭宽限期（默认 30s）
  stopWorkBaseDelayMs?: number  // stopWork 重试基础延迟（默认 1s）
}
```

---

## 3. 传输抽象

### 3.1 ReplBridgeTransport 接口

`src/bridge/replBridgeTransport.ts` 定义了统一的传输接口，屏蔽 v1/v2 传输差异：

```typescript
type ReplBridgeTransport = {
  write(message: StdoutMessage): Promise<void>
  writeBatch(messages: StdoutMessage[]): Promise<void>
  close(): void
  isConnectedStatus(): boolean
  getStateLabel(): string
  setOnData(callback: (data: string) => void): void
  setOnClose(callback: (closeCode?: number) => void): void
  setOnConnect(callback: () => void): void
  connect(): void
  getLastSequenceNum(): number
  readonly droppedBatchCount: number
  reportState(state: SessionState): void
  reportMetadata(metadata: Record<string, unknown>): void
  reportDelivery(eventId: string, status: 'processing' | 'processed'): void
  flush(): Promise<void>
}
```

### 3.2 v1: HybridTransport

v1 传输基于 `HybridTransport`，使用 WebSocket 读取 + POST 写入：

```
读取：WebSocket ← Session-Ingress
写入：POST → Session-Ingress
```

v1 特点：
- `getLastSequenceNum()` 返回 0（不使用 SSE 序列号）
- 重连由服务端消息游标管理
- `droppedBatchCount` 来自 HybridTransport 内部计数

### 3.3 v2: SSETransport + CCRClient

v2 传输使用 SSE 读取 + CCRClient 写入：

```
读取：SSE ← /worker/events/stream
写入：CCRClient → POST /worker/events
心跳：CCRClient → PUT /worker/heartbeat
状态：CCRClient → PUT /worker/state
投递：CCRClient → POST /worker/events/{id}/delivery
```

v2 特性：
- SSE 序列号支持（`Last-Event-ID` / `from_sequence_num`）
- Worker Epoch 机制（409 冲突检测和恢复）
- 事件投递追踪（`received` → `processing` → `processed`）
- 批量写入优化（`SerialBatchEventUploader`，最大 100 条/批）
- 心跳机制（默认 20s 间隔）
- Outbound-only 模式（仅写入，不读取）

### 3.4 v2 Worker Epoch

Worker Epoch 是 v2 传输的核心机制，用于检测和恢复会话冲突：

```typescript
// Epoch 冲突处理
onEpochMismatch: () => {
  // 1. 关闭 CCRClient 和 SSE 连接
  ccr.close()
  sse.close()
  // 2. 通知 onClose 回调（code 4090）
  onCloseCb?.(4090)
  // 3. 抛出异常，触发上层重连
  throw new Error('epoch superseded')
}
```

### 3.5 传输版本对比

| 特性 | v1 (HybridTransport) | v2 (SSETransport + CCRClient) |
|------|---------------------|-------------------------------|
| 读取协议 | WebSocket | SSE (Server-Sent Events) |
| 写入协议 | HTTP POST | HTTP POST (CCRClient) |
| 序列号 | 无 | SSE Event ID |
| Worker 注册 | Environments API | POST /bridge |
| 心跳 | 无 | PUT /worker/heartbeat |
| 状态报告 | 无 | PUT /worker/state |
| 投递追踪 | 无 | POST /worker/events/{id}/delivery |
| Epoch 冲突 | 无 | 409 检测和恢复 |
| 批量写入 | 是 | 是（最大 100 条） |
| Outbound-only | 不支持 | 支持 |

---

## 4. 会话管理

### 4.1 会话创建

Standalone Bridge 通过 `createCodeSession` 创建会话：

```typescript
// POST /v1/code/sessions
async function createCodeSession(
  baseUrl: string,
  accessToken: string,
  title: string,
  timeoutMs: number,
  tags?: string[],
): Promise<string | null>
```

Env-Less REPL Bridge 直接创建：

```typescript
// POST /v1/code/sessions (no env_id)
const createdSessionId = await createCodeSession(baseUrl, accessToken, title, cfg.http_timeout_ms, tags)
```

### 4.2 会话恢复

Bridge 支持通过 `--session-id` 或 `--continue` 恢复中断的会话：

- `--session-id`：直接指定会话 ID
- `--continue`：通过 `bridgePointer` 文件自动发现最近的会话

### 4.3 心跳机制

活跃会话通过心跳保持在线状态：

```typescript
// Standalone Bridge: 定期 heartbeat 所有活跃会话
async function heartbeatAllActiveWork() {
  for (const [sessionId, handle] of activeSessions) {
    await api.heartbeat(sessionId, environmentSecret)
  }
}
```

v2 传输的心跳由 CCRClient 自动管理（默认 20s 间隔）。

### 4.4 超时管理

```typescript
const DEFAULT_SESSION_TIMEOUT_MS = 4 * 60 * 60 * 1000  // 4 小时
```

超时的会话会被终止并清理：

```typescript
// 超时看门狗
const timedOutSessions = new Set<string>()
// 定期检查并终止超时会话
```

### 4.5 会话兼容 ID

Bridge 维护会话的兼容 ID 映射，确保在 `tengu_bridge_repl_v2_cse_shim_enabled` 门控切换期间 ID 一致性：

```typescript
const sessionCompatIds = new Map<string, string>()
```

---

## 5. JWT 认证与刷新

### 5.1 JWT 解码

`src/bridge/jwtUtils.ts` 提供了不验证签名的 JWT 解码：

```typescript
function decodeJwtPayload(token: string): unknown | null {
  const jwt = token.startsWith('sk-ant-si-')
    ? token.slice('sk-ant-si-'.length) : token
  const parts = jwt.split('.')
  if (parts.length !== 3 || !parts[1]) return null
  try {
    return jsonParse(Buffer.from(parts[1], 'base64url').toString('utf8'))
  } catch { return null }
}

function decodeJwtExpiry(token: string): number | null {
  const payload = decodeJwtPayload(token)
  return payload?.exp ?? null
}
```

### 5.2 Token 刷新调度器

`createTokenRefreshScheduler` 创建主动刷新调度器：

```typescript
function createTokenRefreshScheduler({
  getAccessToken,    // OAuth Token 获取函数
  onRefresh,         // 刷新回调
  label,             // 日志标签
  refreshBufferMs = 5 * 60 * 1000,  // 提前 5 分钟刷新
}): {
  schedule(sessionId, token)           // 基于 JWT exp 调度
  scheduleFromExpiresIn(sessionId, expiresInSeconds)  // 基于 TTL 调度
  cancel(sessionId)                    // 取消单个会话
  cancelAll()                          // 取消所有
}
```

**刷新策略：**

| 参数 | 值 | 说明 |
|------|------|------|
| `TOKEN_REFRESH_BUFFER_MS` | 5 分钟 | 提前刷新缓冲 |
| `FALLBACK_REFRESH_INTERVAL_MS` | 30 分钟 | 后备刷新间隔 |
| `MAX_REFRESH_FAILURES` | 3 | 最大连续失败次数 |
| `REFRESH_RETRY_DELAY_MS` | 60 秒 | 失败重试延迟 |

### 5.3 Generation 计数器

刷新调度器使用 Generation 计数器处理异步竞态：

```typescript
const generations = new Map<string, number>()

function nextGeneration(sessionId): number {
  const gen = (generations.get(sessionId) ?? 0) + 1
  generations.set(sessionId, gen)
  return gen
}

// 在 doRefresh 中检查 generation 是否过期
if (generations.get(sessionId) !== gen) {
  // 跳过过期的刷新
  return
}
```

---

## 6. 权限桥接

### 6.1 远程权限确认

当 Bridge 模式启用时，本地的工具权限确认可以转发到 claude.ai 网页端：

```typescript
// src/hooks/useCanUseTool.tsx
bridgeCallbacks: feature('BRIDGE_MODE')
  ? appState.replBridgePermissionCallbacks
  : undefined
```

### 6.2 权限回调接口

`src/bridge/bridgePermissionCallbacks.ts` 定义了远程权限回调接口，将本地的权限请求序列化为 SDK 控制消息发送到网页端，等待用户在网页上确认或拒绝。

### 6.3 安全限制

Bridge 模式对命令执行有严格限制（见文档 05 的 2.8 节）：

- `local-jsx` 命令被完全阻止
- `prompt` 命令默认允许
- `local` 命令需要显式白名单

---

## 7. 崩溃恢复

### 7.1 Bridge Pointer

`src/bridge/bridgePointer.ts` 实现了崩溃恢复机制，通过指针文件记录活跃会话：

```typescript
type BridgePointer = {
  sessionId: string
  environmentId: string
  source: 'standalone' | 'repl'
}
```

### 7.2 指针文件位置

```typescript
function getBridgePointerPath(dir: string): string {
  return join(getProjectsDir(), sanitizePath(dir), 'bridge-pointer.json')
}
```

### 7.3 生命周期

```mermaid
flowchart LR
    A["会话创建"] --> B["writeBridgePointer"]
    B --> C["会话活跃"]
    C --> D["定期刷新 mtime"]
    D --> C
    C --> E["正常关闭"]
    E --> F["clearBridgePointer"]
    C --> G["进程崩溃"]
    G --> H["指针文件残留"]
    H --> I["下次启动检测"]
    I --> J["--continue 恢复"]
```

### 7.4 TTL 检查

指针文件的有效期为 4 小时：

```typescript
const BRIDGE_POINTER_TTL_MS = 4 * 60 * 60 * 1000  // 4 小时

async function readBridgePointer(dir) {
  const mtimeMs = (await stat(path)).mtimeMs
  const ageMs = Date.now() - mtimeMs
  if (ageMs > BRIDGE_POINTER_TTL_MS) {
    await clearBridgePointer(dir)  // 过期则删除
    return null
  }
  return { ...parsed.data, ageMs }
}
```

### 7.5 Worktree 感知恢复

`readBridgePointerAcrossWorktrees` 支持跨 Git Worktree 恢复：

```typescript
async function readBridgePointerAcrossWorktrees(dir) {
  // 1. 快速路径：检查当前目录
  const here = await readBridgePointer(dir)
  if (here) return { pointer: here, dir }

  // 2. 扇出：扫描 worktree 兄弟目录
  const worktrees = await getWorktreePathsPortable(dir)
  // 3. 并行读取所有 worktree 的指针
  const results = await Promise.all(
    candidates.map(wt => readBridgePointer(wt))
  )
  // 4. 选择最新的指针
  return freshest
}
```

---

## 8. 入站消息处理

### 8.1 消息解析

`src/bridge/inboundMessages.ts` 负责从 Bridge SDK 消息中提取内容：

```typescript
function extractInboundMessageFields(msg: SDKMessage):
  | { content: string | ContentBlockParam[]; uuid: UUID | undefined }
  | undefined
{
  if (msg.type !== 'user') return undefined
  const content = msg.message?.content
  if (!content) return undefined
  if (Array.isArray(content) && content.length === 0) return undefined

  const uuid = 'uuid' in msg && typeof msg.uuid === 'string'
    ? msg.uuid : undefined

  return {
    content: Array.isArray(content) ? normalizeImageBlocks(content) : content,
    uuid,
  }
}
```

### 8.2 图片规范化

Bridge 客户端（iOS/Web）可能发送格式不正确的图片块：

```typescript
function normalizeImageBlocks(blocks): ContentBlockParam[] {
  // 快速路径：无畸形块则零分配返回
  if (!blocks.some(isMalformedBase64Image)) return blocks

  return blocks.map(block => {
    if (!isMalformedBase64Image(block)) return block
    // 修复 camelCase mediaType → snake_case media_type
    const mediaType = src.mediaType
      ? src.mediaType
      : detectImageFormatFromBase64(block.source.data)
    return { ...block, source: { type: 'base64', media_type: mediaType, data: block.source.data } }
  })
}
```

### 8.3 UUID 去重

每条入站消息携带 UUID，用于去重和消息追踪。Bridge 使用 `BoundedUUIDSet` 限制内存使用：

```typescript
// bridgeMessaging.ts
class BoundedUUIDSet {
  // 有界 UUID 集合，防止内存泄漏
  // 自动清理旧条目
}
```

### 8.4 附件下载

`src/bridge/inboundAttachments.ts` 处理入站附件的下载和本地存储。

---

## 9. Work Poll 机制

### 9.1 轮询配置

`src/bridge/pollConfig.ts` 从 GrowthBook 获取轮询间隔配置：

```typescript
type PollIntervalConfig = {
  poll_interval_ms_not_at_capacity: number          // 非满载轮询间隔
  poll_interval_ms_at_capacity: number              // 满载轮询间隔（0=禁用）
  non_exclusive_heartbeat_interval_ms: number       // 非独占心跳间隔
  multisession_poll_interval_ms_not_at_capacity: number  // 多会话非满载
  multisession_poll_interval_ms_partial_capacity: number  // 多会话半满载
  multisession_poll_interval_ms_at_capacity: number      // 多会话满载
  reclaim_older_than_ms: number                      // 回收超时
  session_keepalive_interval_v2_ms: number          // v2 保活间隔
}
```

**默认值：**

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `poll_interval_ms_not_at_capacity` | 1000ms | 非满载轮询间隔 |
| `poll_interval_ms_at_capacity` | 0 | 满载时禁用轮询 |
| `non_exclusive_heartbeat_interval_ms` | 0 | 默认禁用心跳 |
| `multisession_poll_interval_ms_not_at_capacity` | 1000ms | 多会话非满载 |
| `multisession_poll_interval_ms_partial_capacity` | 3000ms | 多会话半满载 |
| `multisession_poll_interval_ms_at_capacity` | 0 | 多会话满载 |
| `reclaim_older_than_ms` | 5000ms | 回收超时 |
| `session_keepalive_interval_v2_ms` | 120000ms | v2 保活间隔 |

### 9.2 配置验证

轮询配置通过 Zod schema 严格验证：

```typescript
const pollIntervalConfigSchema = lazySchema(() =>
  z.object({
    poll_interval_ms_not_at_capacity: z.number().int().min(100),
    poll_interval_ms_at_capacity: z.number().int().refine(
      v => v === 0 || v >= 100
    ),
    non_exclusive_heartbeat_interval_ms: z.number().int().min(0).default(0),
    // ...
  }).refine(cfg =>
    cfg.non_exclusive_heartbeat_interval_ms > 0 ||
    cfg.poll_interval_ms_at_capacity > 0,
    { message: 'at-capacity liveness requires heartbeat or poll' }
  )
)
```

### 9.3 容量唤醒

`src/bridge/capacityWake.ts` 实现了满载时的快速唤醒机制：

```typescript
function createCapacityWake(signal: AbortSignal) {
  // 当一个会话完成时，立即唤醒轮询循环
  // 避免满载状态下等待下一个轮询周期
}
```

### 9.4 睡眠检测

Bridge 通过时间差检测系统睡眠/唤醒：

```typescript
function pollSleepDetectionThresholdMs(backoff: BackoffConfig): number {
  return backoff.connCapMs * 2  // 2x 连接退避上限
}
```

---

## 10. 受信设备 Token

### 10.1 概述

`src/bridge/trustedDevice.ts` 实现了受信设备 Token 机制，为 Bridge 会话提供设备级别的认证。

### 10.2 Gate 控制

受信设备功能通过 GrowthBook 门控：

```typescript
const TRUSTED_DEVICE_GATE = 'tengu_sessions_elevated_auth_enforcement'

function isGateEnabled(): boolean {
  return getFeatureValue_CACHED_MAY_BE_STALE(TRUSTED_DEVICE_GATE, false)
}
```

两阶段门控：CLI 端和服务器端分别控制，允许渐进式推出。

### 10.3 Token 存储

Token 持久化到系统 Keychain：

```typescript
// 读取（memoized，避免每次 API 调用都 spawn security 子进程）
const readStoredToken = memoize((): string | undefined => {
  const envToken = process.env.CLAUDE_TRUSTED_DEVICE_TOKEN
  if (envToken) return envToken
  return getSecureStorage().read()?.trustedDeviceToken
})
```

### 10.4 设备注册

设备注册通过 `POST /auth/trusted_devices` 完成：

```typescript
async function enrollTrustedDevice(): Promise<void> {
  // 1. 检查门控
  if (!(await checkGate_CACHED_OR_BLOCKING(TRUSTED_DEVICE_GATE))) return
  // 2. 获取 OAuth Token
  const accessToken = getClaudeAIOAuthTokens()?.accessToken
  // 3. POST 注册请求
  const response = await axios.post(`${baseUrl}/api/auth/trusted_devices`, {
    display_name: `Claude Code on ${hostname()} · ${process.platform}`
  }, { headers: { Authorization: `Bearer ${accessToken}` } })
  // 4. 持久化 Token
  secureStorage.update({ ...data, trustedDeviceToken: token })
}
```

**注册约束：**
- 必须在 `/login` 后 10 分钟内完成（服务端 `account_session.created_at < 10min` 检查）
- 每次登录重新注册（防止账户切换后使用旧 Token）
- `CLAUDE_TRUSTED_DEVICE_TOKEN` 环境变量优先级最高

### 10.5 Token 生命周期

| 阶段 | 说明 |
|------|------|
| 注册 | `/login` 后立即调用 `enrollTrustedDevice()` |
| 存储 | Keychain 持久化，90 天滚动过期 |
| 使用 | 每次 Bridge API 调用附带 `X-Trusted-Device-Token` 头 |
| 清除 | `/logout` 时调用 `clearTrustedDeviceToken()` |
| 缓存 | `memoize` 缓存 Keychain 读取，注册/登出时清除 |

---

## 11. Bridge 架构图

```mermaid
flowchart TB
    subgraph Web["claude.ai 网页端"]
        WEB_USER["用户界面"]
        WEB_API["claude.ai API"]
    end

    subgraph Transport["传输层"]
        SSE["SSE 事件流<br/>/worker/events/stream"]
        CCR["CCRClient<br/>POST /worker/events"]
        HB["心跳<br/>PUT /worker/heartbeat"]
        STATE["状态报告<br/>PUT /worker/state"]
    end

    subgraph Bridge["Bridge 进程"]
        subgraph Main["bridgeMain.ts"]
            POLL["轮询循环"]
            SPAWN["会话生成器"]
            TIMER["超时看门狗"]
            PTR["Bridge Pointer"]
        end

        subgraph Core["remoteBridgeCore.ts"]
            CREATE["创建会话"]
            CRED["获取凭据"]
            REFRESH["Token 刷新"]
            MSG["消息处理"]
        end

        subgraph REPL["replBridge.ts"]
            REPL_POLL["REPL 轮询"]
            REPL_MSG["REPL 消息路由"]
        end
    end

    subgraph CLI["CLI 子进程"]
        SESSION["Claude Code 会话"]
        PERM["权限确认"]
        TOOL["工具执行"]
    end

    subgraph Security["安全层"]
        JWT["JWT 认证"]
        DEVICE["受信设备 Token"]
        ENROLL["设备注册"]
    end

    WEB_USER --> WEB_API
    WEB_API <-->|"HTTP"| SSE
    CCR -->|"HTTP"| WEB_API
    HB -->|"HTTP"| WEB_API
    STATE -->|"HTTP"| WEB_API

    SSE --> MSG
    CCR --> MSG
    MSG --> SESSION
    SESSION --> PERM
    PERM -->|"权限回调"| WEB_API

    POLL --> SPAWN
    SPAWN --> SESSION
    TIMER --> POLL
    PTR --> POLL

    CREATE --> CRED
    CRED --> REFRESH
    REFRESH --> JWT
    JWT --> SSE
    JWT --> CCR

    DEVICE --> SSE
    DEVICE --> CCR
    ENROLL --> DEVICE

    REPL_POLL --> REPL_MSG
    REPL_MSG --> SESSION

    style Web fill:#e3f2fd
    style Transport fill:#fff3e0
    style Bridge fill:#e8f5e9
    style CLI fill:#fce4ec
    style Security fill:#f3e5f5
```

---

## 总结

Claude Code 的 Bridge 系统是一个精心设计的远程控制基础设施，实现了从 claude.ai 网页端到本地 CLI 的完整控制链路。架构上分为 Standalone Bridge（多会话管理）和 REPL Bridge（单会话嵌入）两种模式，通过统一的传输抽象（`ReplBridgeTransport`）屏蔽了 v1（WebSocket+POST）和 v2（SSE+CCRClient）的传输差异。

系统的可靠性通过多层机制保障：JWT 主动刷新调度器确保认证连续性；Bridge Pointer 文件支持崩溃后的会话恢复；指数退避策略处理网络瞬断；容量唤醒机制避免满载时的轮询延迟。安全层面，受信设备 Token 提供了设备级别的认证，权限桥接确保了远程工具调用的用户审批。整个系统通过 GrowthBook 门控实现了渐进式功能推出，两阶段门控（CLI + Server）降低了发布风险。

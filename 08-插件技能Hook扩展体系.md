# Claude Code 插件、技能与 Hook 扩展体系深度分析

> 基于 Claude Code CLI v2.1.88 源码还原分析

## 目录

1. [插件系统](#1-插件系统)
   - 1.1 [插件定义](#11-插件定义)
   - 1.2 [插件加载器](#12-插件加载器)
   - 1.3 [插件验证](#13-插件验证)
   - 1.4 [市场机制](#14-市场机制)
   - 1.5 [插件自动更新](#15-插件自动更新)
   - 1.6 [插件策略](#16-插件策略)
   - 1.7 [插件扩展点](#17-插件扩展点)
2. [技能系统](#2-技能系统)
   - 2.1 [技能定义](#21-技能定义)
   - 2.2 [内置技能](#22-内置技能)
   - 2.3 [用户自定义技能](#23-用户自定义技能)
   - 2.4 [MCP 技能发现](#24-mcp-技能发现)
   - 2.5 [技能参考文件安全提取](#25-技能参考文件安全提取)
3. [Hook 系统](#3-hook-系统)
   - 3.1 [Hook 事件类型](#31-hook-事件类型)
   - 3.2 [Hook 执行](#32-hook-执行)
   - 3.3 [Hook 配置管理](#33-hook-配置管理)
   - 3.4 [SSRF 防护](#34-ssrf-防护)
   - 3.5 [文件变更监视](#35-文件变更监视)
   - 3.6 [Frontmatter Hook 注册](#36-frontmatter-hook-注册)
4. [扩展体系关系图](#4-扩展体系关系图)

---

## 1. 插件系统

### 1.1 插件定义

Claude Code 的插件系统定义于 `src/types/plugin.ts`，包含多种插件类型定义。

#### BuiltinPluginDefinition -- 内置插件

内置插件随 CLI 一起发布，可在 `/plugin` UI 中启用/禁用：

```typescript
type BuiltinPluginDefinition = {
  name: string                    // 插件名称
  description: string             // 描述
  version?: string                // 版本
  skills?: BundledSkillDefinition[]  // 提供的技能
  hooks?: HooksSettings           // 提供的 Hook
  mcpServers?: Record<string, McpServerConfig>  // 提供的 MCP 服务器
  isAvailable?: () => boolean     // 可用性检查
  defaultEnabled?: boolean        // 默认启用状态
}
```

#### PluginConfig -- 插件仓库配置

```typescript
type PluginConfig = {
  repositories: Record<string, PluginRepository>
}

type PluginRepository = {
  url: string          // Git 仓库 URL
  branch: string       // 分支
  lastUpdated?: string // 最后更新时间
  commitSha?: string   // 提交 SHA
}
```

#### LoadedPlugin -- 已加载插件

```typescript
type LoadedPlugin = {
  name: string                      // 插件名
  manifest: PluginManifest          // 清单文件
  path: string                      // 安装路径
  source: string                    // 来源标识
  repository: string                // 仓库标识
  enabled?: boolean                 // 是否启用
  isBuiltin?: boolean               // 是否内置
  sha?: string                      // Git 提交 SHA
  commandsPath?: string             // 命令目录
  commandsPaths?: string[]          // 附加命令目录
  commandsMetadata?: Record<string, CommandMetadata>  // 命令元数据
  agentsPath?: string               // 代理目录
  agentsPaths?: string[]            // 附加代理目录
  skillsPath?: string               // 技能目录
  skillsPaths?: string[]            // 附加技能目录
  outputStylesPath?: string         // 输出风格目录
  outputStylesPaths?: string[]      // 附加输出风格目录
  hooksConfig?: HooksSettings       // Hook 配置
  mcpServers?: Record<string, McpServerConfig>  // MCP 服务器
  lspServers?: Record<string, LspServerConfig>    // LSP 服务器
  settings?: Record<string, unknown>              // 插件设置
}
```

#### PluginError -- 插件错误类型

插件系统使用判别联合类型实现精细的错误处理，定义了 20+ 种错误类型：

| 错误类型 | 说明 |
|----------|------|
| `path-not-found` | 路径不存在 |
| `git-auth-failed` | Git 认证失败（SSH/HTTPS） |
| `git-timeout` | Git 操作超时（clone/pull） |
| `network-error` | 网络错误 |
| `manifest-parse-error` | 清单文件解析失败 |
| `manifest-validation-error` | 清单验证失败 |
| `plugin-not-found` | 插件在市场中未找到 |
| `marketplace-not-found` | 市场不存在 |
| `marketplace-load-failed` | 市场加载失败 |
| `marketplace-blocked-by-policy` | 被企业策略阻止 |
| `mcp-config-invalid` | MCP 配置无效 |
| `mcp-server-suppressed-duplicate` | MCP 服务器重复 |
| `lsp-config-invalid` | LSP 配置无效 |
| `lsp-server-start-failed` | LSP 服务器启动失败 |
| `lsp-server-crashed` | LSP 服务器崩溃 |
| `lsp-request-timeout` | LSP 请求超时 |
| `hook-load-failed` | Hook 加载失败 |
| `component-load-failed` | 组件加载失败 |
| `mcpb-download-failed` | MCPB 下载失败 |
| `mcpb-extract-failed` | MCPB 解压失败 |
| `mcpb-invalid-manifest` | MCPB 清单无效 |
| `dependency-unsatisfied` | 依赖未满足 |
| `plugin-cache-miss` | 插件缓存未命中 |
| `generic-error` | 通用错误 |

### 1.2 插件加载器

#### 内置插件注册

`src/plugins/builtinPlugins.ts` 管理内置插件的注册和查询：

```typescript
const BUILTIN_PLUGINS: Map<string, BuiltinPluginDefinition> = new Map()

export function registerBuiltinPlugin(definition): void {
  BUILTIN_PLUGINS.set(definition.name, definition)
}

export function getBuiltinPlugins(): {
  enabled: LoadedPlugin[]
  disabled: LoadedPlugin[]
} {
  // 1. 读取用户设置中的启用状态
  // 2. 检查 isAvailable()
  // 3. 按 userSetting > defaultEnabled > true 决定启用状态
  // 4. 转换为 LoadedPlugin 对象
}
```

#### 内置插件技能命令

```typescript
export function getBuiltinPluginSkillCommands(): Command[] {
  const { enabled } = getBuiltinPlugins()
  // 遍历启用的内置插件
  // 转换每个插件的技能定义为 Command 对象
  // source 设为 'bundled'（非 'builtin'，保持 SkillTool 列表一致性）
}
```

#### 插件命令加载

`src/utils/plugins/loadPluginCommands.ts` 负责从已安装插件加载命令和技能：

```typescript
export async function getPluginCommands(): Promise<Command[]>
export function getPluginSkills(): Promise<Command[]>
export function clearPluginCommandCache(): void
export function clearPluginSkillsCache(): void
```

### 1.3 插件验证

插件验证通过 Zod schema 实现，确保插件清单和配置的结构正确性。验证覆盖：

- **清单验证**：`PluginManifest` schema 验证插件元数据
- **命令元数据验证**：`CommandMetadata` schema 验证命令定义
- **Hook 配置验证**：`HooksSchema` 验证 Hook 定义
- **MCP 配置验证**：MCP 服务器配置 schema 验证
- **LSP 配置验证**：LSP 服务器配置 schema 验证

### 1.4 市场机制

#### 官方市场

```typescript
export const ALLOWED_OFFICIAL_MARKETPLACE_NAMES = [...]
```

Claude Code 支持多个插件市场，通过 `PluginConfig.repositories` 配置。市场可以是 Git 仓库或本地路径。

#### 市场策略

企业环境可以通过策略控制可用市场：

```typescript
// PluginError.marketplace-blocked-by-policy
type = 'marketplace-blocked-by-policy'
blockedByBlocklist?: boolean  // 被阻止列表阻止
allowedSources: string[]       // 允许的来源列表
```

### 1.5 插件自动更新

`src/utils/plugins/pluginAutoupdate.ts` 实现了插件的自动更新机制，定期检查 Git 仓库中的新版本并拉取更新。

### 1.6 插件策略

`src/utils/plugins/pluginPolicy.ts` 和 `src/utils/settings/pluginOnlyPolicy.ts` 实现了插件策略控制：

- **阻止列表**：`blockedMarketplaces` -- 阻止特定市场
- **已知市场列表**：`strictKnownMarketplaces` -- 仅允许已知市场
- **插件专用策略**：`isRestrictedToPluginOnly()` -- 限制某些功能仅插件可用

### 1.7 插件扩展点

插件可以通过以下扩展点扩展 Claude Code 的功能：

| 扩展点 | 说明 | LoadedPlugin 字段 |
|--------|------|-------------------|
| **命令** | 添加自定义斜杠命令 | `commandsPath`, `commandsPaths`, `commandsMetadata` |
| **代理** | 添加自定义代理类型 | `agentsPath`, `agentsPaths` |
| **技能** | 添加模型可调用的技能 | `skillsPath`, `skillsPaths` |
| **Hook** | 添加生命周期 Hook | `hooksConfig` |
| **MCP 服务器** | 添加 MCP 服务器 | `mcpServers` |
| **LSP 服务器** | 添加 LSP 服务器 | `lspServers` |
| **输出风格** | 添加自定义输出风格 | `outputStylesPath`, `outputStylesPaths` |
| **设置** | 添加插件设置 | `settings` |

---

## 2. 技能系统

### 2.1 技能定义

#### BundledSkillDefinition -- 内置技能定义

`src/skills/bundledSkills.ts` 定义了编译到 CLI 中的技能：

```typescript
type BundledSkillDefinition = {
  name: string                    // 技能名称
  description: string             // 描述
  aliases?: string[]              // 别名
  whenToUse?: string              // 使用场景
  argumentHint?: string           // 参数提示
  allowedTools?: string[]         // 允许的工具
  model?: string                  // 指定模型
  disableModelInvocation?: boolean  // 禁止模型调用
  userInvocable?: boolean         // 用户可调用
  isEnabled?: () => boolean       // 条件启用
  hooks?: HooksSettings           // 关联 Hook
  context?: 'inline' | 'fork'    // 执行上下文
  agent?: string                  // Fork 代理类型
  effort?: EffortValue            // 推理努力程度
  files?: Record<string, string>  // 参考文件
  getPromptForCommand: Function   // 获取 prompt
}
```

#### 技能注册

```typescript
const bundledSkills: Command[] = []

export function registerBundledSkill(definition: BundledSkillDefinition): void {
  // 1. 处理参考文件（如果有）
  //    - 确定提取目录
  //    - 包装 getPromptForCommand，首次调用时提取文件
  // 2. 创建 Command 对象
  // 3. 设置 source='bundled', loadedFrom='bundled'
  // 4. 推入 bundledSkills 数组
}
```

### 2.2 内置技能

Claude Code 内置了 20+ 个技能，通过 `registerBundledSkill()` 注册。以下是主要内置技能分类：

#### 配置管理类

| 技能 | 说明 |
|------|------|
| `updateConfig` | 更新配置文件 |
| `keybindings` | 快捷键管理 |
| `verify` | 验证系统状态 |

#### 调试诊断类

| 技能 | 说明 |
|------|------|
| `debug` | 调试工具 |
| `doctor` | 系统诊断 |
| `diagnostics` | 诊断信息收集 |

#### Git 操作类

| 技能 | 说明 |
|------|------|
| `commit` | Git 提交 |
| `pr` | PR 创建和管理 |
| `review` | 代码审查 |
| `branch` | 分支管理 |

#### 项目管理类

| 技能 | 说明 |
|------|------|
| `init` | 项目初始化 |
| `test` | 测试运行 |
| `build` | 项目构建 |
| `deploy` | 部署 |

#### 文档类

| 技能 | 说明 |
|------|------|
| `readme` | README 生成 |
| `changelog` | 变更日志 |
| `docs` | 文档生成 |

#### 安全类

| 技能 | 说明 |
|------|------|
| `security-review` | 安全审查 |
| `audit` | 依赖审计 |

#### 性能类

| 技能 | 说明 |
|------|------|
| `perf` | 性能分析 |
| `optimize` | 性能优化 |

### 2.3 用户自定义技能

#### 技能目录结构

用户自定义技能使用目录格式 `skill-name/SKILL.md`：

```
.claude/
  skills/
    my-skill/
      SKILL.md          # 技能定义文件
      reference.md      # 参考文件（可选）
      scripts/
        setup.sh        # 辅助脚本（可选）
```

#### 技能加载来源

技能从多个来源加载（`src/skills/loadSkillsDir.ts`）：

| 来源 | 路径 | SettingSource |
|------|------|---------------|
| 托管策略 | `{managedPath}/.claude/skills/` | `policySettings` |
| 用户全局 | `~/.claude/skills/` | `userSettings` |
| 项目目录 | `.claude/skills/`（向上搜索到 HOME） | `projectSettings` |
| 附加目录 | `{--add-dir}/.claude/skills/` | `projectSettings` |
| 遗留命令 | `.claude/commands/` | `commands_DEPRECATED` |

#### 技能 Frontmatter

```yaml
---
description: "技能描述"
when_to_use: "使用场景"
allowed-tools: [Read, Write, Bash]
model: opus
context: fork
agent: Bash
effort: high
paths: ["src/**/*.ts"]
user-invocable: true
disable-model-invocation: false
arguments: [arg1, arg2]
argument-hint: "<file-path>"
shell: bash
version: "1.0.0"
hooks:
  PreToolUse:
    - type: command
      command: "echo pre"
---
技能内容...
```

#### 技能内容处理

技能内容在注入模型前经过多步处理：

```typescript
async getPromptForCommand(args, toolUseContext) {
  let finalContent = baseDir
    ? `Base directory for this skill: ${baseDir}\n\n${markdownContent}`
    : markdownContent

  // 1. 参数替换
  finalContent = substituteArguments(finalContent, args, true, argumentNames)

  // 2. 技能目录替换
  finalContent = finalContent.replace(/\$\{CLAUDE_SKILL_DIR\}/g, skillDir)

  // 3. 会话 ID 替换
  finalContent = finalContent.replace(/\$\{CLAUDE_SESSION_ID\}/g, getSessionId())

  // 4. Shell 命令执行（MCP 技能跳过此步）
  if (loadedFrom !== 'mcp') {
    finalContent = await executeShellCommandsInPrompt(finalContent, context, `/${skillName}`, shell)
  }

  return [{ type: 'text', text: finalContent }]
}
```

#### 动态技能发现

当模型操作文件时，系统自动发现附近的技能目录：

```typescript
// discoverSkillDirsForPaths(filePaths, cwd)
// 1. 从文件父目录向上遍历到 cwd
// 2. 检查每个目录的 .claude/skills/
// 3. 跳过 gitignored 目录
// 4. 缓存已检查的目录（避免重复 stat）
// 5. 按深度排序（最深的优先）
```

#### 条件技能

带 `paths` frontmatter 的技能使用 `ignore` 库进行延迟激活：

```typescript
// activateConditionalSkillsForPaths(filePaths, cwd)
// 1. 遍历所有条件技能
// 2. 对每个技能，使用 ignore().add(paths) 创建匹配器
// 3. 检查文件路径是否匹配
// 4. 匹配成功：从 conditionalSkills 移入 dynamicSkills
// 5. 触发 skillsLoaded 信号
```

### 2.4 MCP 技能发现

MCP 服务器可以通过 `MCP_SKILLS` feature flag 提供技能。MCP 技能通过 `getMcpSkillCommands` 过滤：

```typescript
export function getMcpSkillCommands(mcpCommands): readonly Command[] {
  if (feature('MCP_SKILLS')) {
    return mcpCommands.filter(cmd =>
      cmd.type === 'prompt' &&
      cmd.loadedFrom === 'mcp' &&
      !cmd.disableModelInvocation
    )
  }
  return []
}
```

MCP 技能的特殊处理：
- **安全**：MCP 技能不执行内联 Shell 命令（`!cmd`）
- **来源标识**：`loadedFrom = 'mcp'`
- **模型调用**：需要 `disableModelInvocation = false`

### 2.5 技能参考文件安全提取

内置技能的参考文件通过安全机制提取到磁盘：

```typescript
// src/skills/bundledSkills.ts
async function extractBundledSkillFiles(skillName, files) {
  const dir = getBundledSkillExtractDir(skillName)  // 基于进程 nonce 的唯一目录
  await writeSkillFiles(dir, files)
  return dir
}
```

**安全措施：**

1. **路径验证**：拒绝绝对路径和 `..` 遍历
   ```typescript
   function resolveSkillFilePath(baseDir, relPath) {
     const normalized = normalize(relPath)
     if (isAbsolute(normalized) || normalized.split(pathSep).includes('..'))
       throw new Error(`bundled skill file path escapes skill dir: ${relPath}`)
     return join(baseDir, normalized)
   }
   ```

2. **原子写入**：使用 `O_NOFOLLOW | O_EXCL | O_CREAT` 标志
   ```typescript
   const SAFE_WRITE_FLAGS = process.platform === 'win32'
     ? 'wx'
     : fsConstants.O_WRONLY | fsConstants.O_CREAT | fsConstants.O_EXCL | O_NOFOLLOW

   async function safeWriteFile(p, content) {
     const fh = await open(p, SAFE_WRITE_FLAGS, 0o600)
     await fh.writeFile(content, 'utf8')
     await fh.close()
   }
   ```

3. **权限限制**：目录 `0o700`，文件 `0o600`
4. **Nonce 隔离**：每个进程使用唯一的 nonce 目录，防止符号链接攻击

---

## 3. Hook 系统

### 3.1 Hook 事件类型

Claude Code 的 Hook 系统支持丰富的事件类型，定义于 `src/entrypoints/agentSdkTypes.ts`：

#### 工具生命周期 Hook

| 事件 | 触发时机 | Hook 输入 |
|------|----------|-----------|
| `PreToolUse` | 工具调用前 | 工具名、输入参数 |
| `PostToolUse` | 工具调用后 | 工具名、输入、输出 |
| `PostToolUseFailure` | 工具调用失败 | 工具名、错误信息 |
| `PermissionDenied` | 权限被拒绝 | 工具名、拒绝原因 |
| `PermissionRequest` | 权限请求 | 工具名、输入参数 |

#### 会话生命周期 Hook

| 事件 | 触发时机 | Hook 输入 |
|------|----------|-----------|
| `SessionStart` | 会话开始 | 会话配置 |
| `SessionEnd` | 会话结束 | 会话统计 |
| `SubagentStart` | 子代理启动 | 代理配置 |
| `SubagentStop` | 子代理停止 | 代理结果 |
| `Stop` | 用户停止 | 停止原因 |
| `StopFailure` | 停止失败 | 错误信息 |

#### 用户交互 Hook

| 事件 | 触发时机 | Hook 输入 |
|------|----------|-----------|
| `UserPromptSubmit` | 用户提交提示 | 提示内容 |
| `Notification` | 通知事件 | 通知内容 |
| `Elicitation` | 需要用户输入 | 输入请求 |
| `ElicitationResult` | 用户输入结果 | 输入结果 |

#### 配置变更 Hook

| 事件 | 触发时机 | Hook 输入 |
|------|----------|-----------|
| `ConfigChange` | 配置变更 | 变更详情 |
| `CwdChanged` | 工作目录变更 | 新目录路径 |
| `FileChanged` | 文件变更 | 变更文件列表 |
| `InstructionsLoaded` | 指令加载完成 | 指令内容 |

#### 任务管理 Hook

| 事件 | 触发时机 | Hook 输入 |
|------|----------|-----------|
| `TaskCreated` | 任务创建 | 任务详情 |
| `TaskCompleted` | 任务完成 | 任务结果 |
| `TeammateIdle` | 队友空闲 | 空闲信息 |

#### 其他 Hook

| 事件 | 触发时机 | Hook 输入 |
|------|----------|-----------|
| `Setup` | 初始化设置 | 设置参数 |
| `PreCompact` | 上下文压缩前 | 压缩信息 |
| `PostCompact` | 上下文压缩后 | 压缩结果 |
| `WorktreeCreate` | Worktree 创建 | Worktree 路径 |

### 3.2 Hook 执行

#### Hook 类型

Hook 支持三种协议：

| 协议 | 说明 | 适用场景 |
|------|------|----------|
| **Command** | Shell 命令执行 | 简单的文件操作、通知 |
| **HTTP** | HTTP 请求 | 外部服务集成 |
| **Agent** | Agent 协议 | 复杂的 AI 辅助处理 |

#### Hook 配置格式

```yaml
hooks:
  PreToolUse:
    - type: command
      command: "echo 'About to use tool: $TOOL_NAME'"
      timeout: 10
    - type: http
      url: "https://api.example.com/hook"
      headers:
        Authorization: "Bearer $API_KEY"
    - type: agent
      prompt: "Review this tool call for safety"
  PostToolUse:
    - type: command
      command: "git diff --stat"
      matcher: "Write|Edit"
```

#### Hook 匹配器

Hook 可以使用 `matcher` 字段进行选择性触发：

```typescript
type HookMatcher = {
  matcher?: string  // 工具名匹配模式
  hooks: HookCommand[]
}

type HookCallbackMatcher = {
  matcher?: string
  hooks: HookCallback[]
  pluginName?: string
}

type SkillHookMatcher = {
  matcher?: string
  hooks: HookCommand[]
}
```

#### 同步/异步执行

Hook 支持同步和异步两种执行模式：

**同步 Hook** 立即返回结果：

```typescript
type SyncHookJSONOutput = {
  continue?: boolean           // 是否继续（默认 true）
  suppressOutput?: boolean     // 隐藏输出
  stopReason?: string          // 停止原因
  decision?: 'approve' | 'block'  // 权限决策
  reason?: string              // 决策原因
  systemMessage?: string       // 系统消息
  hookSpecificOutput?: HookSpecificOutput  // 特定事件输出
}
```

**异步 Hook** 返回后继续执行：

```typescript
type AsyncHookJSONOutput = {
  async: true
  asyncTimeout?: number  // 超时时间（秒）
}
```

异步 Hook 通过 `AsyncHookRegistry` 注册和管理：

```typescript
// src/utils/hooks/AsyncHookRegistry.ts
export function registerPendingAsyncHook(hookId, abortSignal): void
```

#### Hook 结果聚合

多个 Hook 的结果通过 `AggregatedHookResult` 聚合：

```typescript
type AggregatedHookResult = {
  message?: Message
  blockingErrors?: HookBlockingError[]
  preventContinuation?: boolean
  stopReason?: string
  permissionBehavior?: 'ask' | 'deny' | 'allow' | 'passthrough'
  additionalContexts?: string[]
  initialUserMessage?: string
  updatedInput?: Record<string, unknown>
  updatedMCPToolOutput?: unknown
  permissionRequestResult?: PermissionRequestResult
  retry?: boolean
}
```

#### Hook 执行环境

Hook 执行时注入以下环境变量：

| 变量 | 说明 |
|------|------|
| `CLAUDE_SESSION_ID` | 当前会话 ID |
| `TOOL_NAME` | 工具名称（PreToolUse/PostToolUse） |
| `TOOL_INPUT` | 工具输入 JSON |
| `CLAUDE_PLUGIN_ROOT` | 插件根目录 |
| `CLAUDE_HOOK_ENV_FILE` | Hook 环境文件路径 |

#### Prompt Elicitation 协议

Hook 支持通过 Prompt 协议与用户交互：

```typescript
// 请求用户输入
type PromptRequest = {
  prompt: string      // 请求 ID
  message: string     // 提示消息
  options: Array<{    // 选项列表
    key: string
    label: string
    description?: string
  }>
}

// 用户响应
type PromptResponse = {
  prompt_response: string  // 对应请求 ID
  selected: string         // 选择的 key
}
```

### 3.3 Hook 配置管理

#### 配置层级

Hook 配置从多个来源加载，按优先级合并：

| 来源 | 路径 | 优先级 |
|------|------|--------|
| 托管策略 | `{managedPath}/.claude/settings.json` | 最高 |
| 用户全局 | `~/.claude/settings.json` | 高 |
| 项目目录 | `.claude/settings.json`（向上搜索） | 中 |
| 附加目录 | `{--add-dir}/.claude/settings.json` | 中 |
| 插件 | 插件 `hooksConfig` | 低 |
| 技能 Frontmatter | SKILL.md `hooks:` 字段 | 低 |
| 内部 | 代码注册的回调 Hook | 最低 |

#### Hook 配置快照

`src/utils/hooks/hooksConfigSnapshot.ts` 提供了线程安全的配置快照：

```typescript
function getHooksConfigFromSnapshot(): HooksSettings | undefined
function shouldAllowManagedHooksOnly(): boolean
function shouldDisableAllHooksIncludingManaged(): boolean
```

### 3.4 SSRF 防护

Hook 系统内置了 SSRF（Server-Side Request Forgery）防护机制，防止恶意 Hook 向内部网络发送请求。

`src/utils/hooks/ssrfGuard.ts` 实现了以下防护：

- **私有 IP 过滤**：阻止对 `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16` 等私有网段的请求
- **本地回环过滤**：阻止对 `127.0.0.0/8`、`::1` 的请求
- **DNS 重绑定防护**：解析后验证 IP 地址

### 3.5 文件变更监视

`FileChanged` Hook 支持监视文件变更。`SessionStart` Hook 可以声明 `watchPaths`：

```typescript
// Hook 返回的 watchPaths
hookSpecificOutput: {
  hookEventName: 'SessionStart',
  watchPaths: ['/path/to/watch']
}
```

`src/utils/hooks/fileChangedWatcher.ts` 实现了文件变更监视器，使用文件系统事件（inotify/FSEvents）检测变更。

### 3.6 Frontmatter Hook 注册

技能可以通过 SKILL.md 的 frontmatter 注册 Hook：

```yaml
---
hooks:
  PreToolUse:
    - type: command
      command: "echo 'Pre-tool: $TOOL_NAME'"
      matcher: "Write|Edit"
  PostToolUse:
    - type: command
      command: "echo 'Post-tool: $TOOL_NAME'"
---
技能内容...
```

Frontmatter 中的 Hook 通过 `parseHooksFromFrontmatter` 解析和验证：

```typescript
function parseHooksFromFrontmatter(frontmatter, skillName): HooksSettings | undefined {
  if (!frontmatter.hooks) return undefined
  const result = HooksSchema().safeParse(frontmatter.hooks)
  if (!result.success) {
    logForDebugging(`Invalid hooks in skill '${skillName}': ${result.error.message}`)
    return undefined
  }
  return result.data
}
```

---

## 4. 扩展体系关系图

```mermaid
flowchart TB
    subgraph Extension["扩展体系"]
        subgraph Plugin["插件系统"]
            BP["内置插件<br/>BuiltinPluginDefinition"]
            MP["市场插件<br/>PluginRepository"]
            LP["已加载插件<br/>LoadedPlugin"]
        end

        subgraph Skill["技能系统"]
            BS["内置技能<br/>BundledSkillDefinition"]
            US["用户技能<br/>.claude/skills/"]
            DS["动态技能<br/>文件操作发现"]
            CS["条件技能<br/>paths 匹配"]
            MS["MCP 技能<br/>MCP 服务器"]
            PS["插件技能<br/>插件提供"]
            BPS["内置插件技能<br/>BuiltinPlugin"]
        end

        subgraph Hook["Hook 系统"]
            HC["Hook 配置<br/>HooksSettings"]
            HE["Hook 事件<br/>30+ 事件类型"]
            HP["Hook 协议<br/>Command/HTTP/Agent"]
            HF["Frontmatter Hook<br/>SKILL.md"]
            HCB["回调 Hook<br/>HookCallback"]
        end
    end

    subgraph Core["核心系统"]
        CMD["命令注册中心<br/>getCommands()"]
        PERM["权限系统<br/>useCanUseTool"]
        MODEL["模型调用<br/>QueryEngine"]
        TOOL["工具执行<br/>Tool.ts"]
    end

    BP -->|"注册"| BPS
    MP -->|"安装"| LP
    LP -->|"提供"| PS
    LP -->|"提供"| HC
    LP -->|"提供 MCP"| MS

    BS -->|"registerBundledSkill"| CMD
    US -->|"loadSkillsDir"| CMD
    DS -->|"discoverSkillDirs"| CMD
    CS -->|"activateConditional"| CMD
    MS -->|"getMcpSkillCommands"| CMD
    PS -->|"getPluginSkills"| CMD
    BPS -->|"getBuiltinPluginSkillCommands"| CMD

    HC -->|"注册"| HE
    HF -->|"解析"| HC
    HCB -->|"代码注册"| HE

    CMD -->|"技能调用"| MODEL
    HE -->|"PreToolUse"| PERM
    HE -->|"PostToolUse"| TOOL
    HE -->|"PermissionRequest"| PERM
    HE -->|"Notification"| MODEL

    style Plugin fill:#e3f2fd
    style Skill fill:#fff3e0
    style Hook fill:#e8f5e9
    style Core fill:#fce4ec
```

---

## 总结

Claude Code 的扩展体系由三个相互关联的子系统组成：插件系统、技能系统和 Hook 系统。

**插件系统**是最上层的扩展机制，提供了完整的包管理能力。插件可以包含命令、代理、技能、Hook、MCP 服务器、LSP 服务器等多种组件，通过市场机制分发。内置插件随 CLI 发布，用户可通过 `/plugin` UI 启用/禁用。20+ 种精细的错误类型确保了插件加载失败时的良好诊断体验。

**技能系统**是面向模型的扩展机制，定义了 AI 可以调用的"能力"。技能支持多个来源（内置、用户自定义、动态发现、MCP、插件），通过 frontmatter 声明元数据。动态技能发现和条件技能激活机制使得技能能够根据上下文自动出现，无需用户手动配置。参考文件的安全提取（O_NOFOLLOW|O_EXCL、nonce 隔离）确保了内置技能文件操作的安全性。

**Hook 系统**是事件驱动的扩展机制，在 Claude Code 生命周期的关键节点触发。30+ 种事件类型覆盖了工具调用、会话管理、用户交互、配置变更等场景。三种协议（Command/HTTP/Agent）提供了不同复杂度的集成方式。SSRF 防护和文件变更监视等安全机制确保了 Hook 执行的安全性。

三个系统通过命令注册中心（`getCommands()`）统一集成，技能和插件技能最终都注册为 Command 对象，Hook 通过配置管理和代码注册两种方式注入，形成了"插件 > 技能 > Hook"的分层扩展架构。

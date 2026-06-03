# 第一章：軟體架構與程式入口

[返回總目錄](../README.md)

---

## 1. 導讀與結論

本章回答兩個問題：

1. 這個專案從哪裡啟動，主鏈路如何流轉。
2. 它的整體架構是如何分層，各層分別負責哪些職責。

**先講結論**：這個專案並不是單純的命令列聊天程式，而是一套本地 Agent 平台。它採用：

> 「CLI 引導層 → TUI／REPL 互動層 → Query／Agent 執行核心 → Tool／Permission 層 → Memory／Persistence 層 → MCP／Remote／Swarm 擴充層」

的六層式架構。

---

## 2. 整體架構圖

### 2.1 分層架構圖

```text
+------------------------------+
| CLI 引導層                   |
| entrypoints/cli.tsx          |
| main.tsx                     |
+------------------------------+
               |
               v
+------------------------------+
| 初始化層                     |
| entrypoints/init.ts          |
| setup.ts                     |
+------------------------------+
      |                  |
      v                  v
+------------------+   +------------------------------+
| 控制面／命令層   |   | TUI／REPL 層                 |
| commands.ts      |-->| replLauncher.tsx / REPL.tsx |
| slash/menu       |   +------------------------------+
+------------------+                  |
                                      v
                         +------------------------------+
                         | 執行核心                     |
                         | query.ts / QueryEngine.ts    |
                         +------------------------------+
                           |            |            |
                           v            v            v
                 +---------------+ +-----------------+ +------------------+
                 | Tool/Perm 層  | | Memory/Persist  | | 擴充層           |
                 | Tool.ts       | | sessionStorage  | | MCP/Plugin/      |
                 | orchestration | | memdir/SM       | | Remote/Swarm     |
                 +---------------+ +-----------------+ +------------------+
```

### 2.2 預設互動主鏈路

```text
entrypoints/cli.tsx
  -> main.tsx
  -> init.ts + setup.ts
  -> launchRepl()
  -> App + REPL
  -> PromptInput / slash command / footer 選單
  -> query()
     -> services/api/claude.ts
     -> runTools() / StreamingToolExecutor
     -> sessionStorage / SessionMemory / compact / hooks
     -> 回到 query 主迴圈
```

---

## 3. 程式入口

### 3.1 輕量入口：`cli.tsx` 負責早期分流

**檔案**：[`src/entrypoints/cli.tsx`](../src/entrypoints/cli.tsx)

這一層是「入口分流器」，不是完整應用程式。它的職責是：

> 辨識快速路徑並提前結束流程，避免啟動整個應用程式。

**偽程式碼（依據原始碼結構）**：

```typescript
// src/entrypoints/cli.tsx 結構偽程式碼
async function main() {
  const argv = parseArgs(process.argv)

  // 快速路徑分流 —— 命中後直接執行並結束，不進入 main.tsx
  if (argv['--version']) {
    console.log(version); process.exit(0)
  }

  if (argv['--dump-system-prompt']) {
    await dumpSystemPrompt(); process.exit(0)
  }

  if (argv['remote-control']) {
    return runRemoteControl(argv)
  }

  if (argv['daemon'] || argv['bg'] || argv['runner']) {
    return runDaemonOrBackground(argv)
  }

  // 最終進入完整主啟動器
  await import('./main.tsx').then(m => m.main(argv))
}
```

這種設計的好處是：

* 一般快速命令不需要載入整套應用
* 不必初始化 React、Ink、MCP 等重量級模組
* 啟動速度更快
* 副作用更少

---

### 3.2 主啟動器：`main.tsx` 是系統編排中心

**檔案**：[`src/main.tsx`](../src/main.tsx)

`main.tsx` 實際上是整個系統的總控入口，負責所有主要路徑的初始化。

從 import 清單就能直接看出其職責範圍（以下為精簡版）：

```typescript
// src/main.tsx —— 關鍵 import 顯示其職責範圍
import { init, initializeTelemetryAfterTrust } from './entrypoints/init.js'
import { launchRepl } from './replLauncher.js'
import { fetchBootstrapData } from './services/api/bootstrap.js'
import { getMcpToolsCommandsAndResources } from './services/mcp/client.js'
import { getTools } from './tools.js'
import { getAgentDefinitionsWithOverrides } from './tools/AgentTool/loadAgentsDir.js'
import { initBundledSkills } from './skills/bundled/index.js'
import { showSetupScreens, exitWithError } from './interactiveHelpers.js'
import { settingsChangeDetector } from './utils/settings/changeDetector.js'
// ... 還有約 80 個 import
```

**主流程偽程式碼**：

```typescript
// src/main.tsx 主流程（偽程式碼）
export async function main(argv: ParsedArgs) {

  // 1. 前期初始化（不依賴 trust）
  await init(argv)

  // 2. 解析 CLI 參數 -> 決定 permission mode、模型、工具等
  const permissionMode = initialPermissionModeFromCLI(argv)
  const model = resolveModel(argv)

  // 3. 條件分支：選擇執行路徑
  if (argv['--print'] || argv['--sdk']) {
    return runHeadless(argv, model, permissionMode)
  }

  if (argv['bridge']) {
    return runBridge(argv)
  }

  if (argv['remote']) {
    return runRemote(argv)
  }

  // 4. 預設路徑：初始化完整 runtime 後進入 REPL
  const bootstrap = await fetchBootstrapData()
  const mcpTools  = await getMcpToolsCommandsAndResources()
  const tools     = getTools(permissionContext)
  const skills    = initBundledSkills()
  const agents    = getAgentDefinitionsWithOverrides()

  await initializeTelemetryAfterTrust()

  settingsChangeDetector.start()

  // 5. 進入 REPL
  await launchRepl(root, appProps, replProps, renderAndRun)
}
```

---

### 3.3 初始化層：`init.ts` 與 `setup.ts` 的職責分離

專案將初始化拆分成兩個邏輯獨立的部分：

---

### `init.ts`

**檔案**：[`src/entrypoints/init.ts`](../src/entrypoints/init.ts)

負責：

> 「邏輯初始化」

```typescript
// src/entrypoints/init.ts 結構偽程式碼
export async function init(argv) {

  applySafeEnvironmentVariables()
  initializeCertificates()
  initializeHttpAgent()
  initTelemetrySkeleton()

  // Note:
  // initializeTelemetryAfterTrust()
  // 會在 trust 建立後由 main.tsx 呼叫
}

export async function initializeTelemetryAfterTrust() {

  applyFullEnvironmentVariables()
  attachAnalyticsSink()
}
```

---

### `setup.ts`

**檔案**：[`src/setup.ts`](../src/setup.ts)

負責：

> 「執行環境初始化」

```typescript
// src/setup.ts 結構偽程式碼
export async function setup(argv, permissionContext) {

  setCwd(resolvedWorkingDir)
  startHooksWatcher()
  initWorktreeSnapshot()
  initSessionMemory()
  startTeamMemoryWatcher()
}
```

---

### 設計意圖

在 trust 建立之前：

* 只允許安全的環境變數生效
* 避免設定檔／includes 本身成為攻擊面

（詳見 `06-extra-findings.md` 第 2 節）

---

## 4. 執行型態

系統支援多種執行型態，並共用同一套執行核心。

---

### 4.1 預設 REPL／TUI 型態

關鍵函式：

```typescript
// src/replLauncher.tsx
export async function launchRepl(
  root: Root,
  appProps: AppWrapperProps,
  replProps: REPLProps,
  renderAndRun: (root: Root, element: React.ReactNode) => Promise<void>
): Promise<void>
```

此函式會：

1. 動態載入 `App + REPL`
2. 啟動 Ink 渲染迴圈

而 `REPL.tsx` 維護完整的 `AppState`：

* 訊息
* 輸入框
* 權限彈窗
* 任務
* 遠端狀態

使用者輸入最終會透過 `query()` 進入執行核心。

---

### 4.2 Headless／SDK 型態

關鍵檔案：

* [`src/QueryEngine.ts`](../src/QueryEngine.ts)
* [`src/query.ts`](../src/query.ts)

其中：

* `QueryEngine.ts` 負責跨多輪會話狀態
* `query.ts` 負責單次 Query 主迴圈

`QueryEngine` 是：

> 不依賴 UI 的執行引擎

因此可以被 SDK 直接實例化，而不需要 Ink／React。

```typescript
// src/QueryEngine.ts 結構偽程式碼
export class QueryEngine {

  async query(userInput: string): AsyncGenerator<StreamEvent> {

    // 1. 組裝 messages + system prompt
    // 2. 呼叫 claude.ts API
    // 3. 處理 tool_use / tool_result
    // 4. yield 事件給呼叫方
  }
}
```

---

### 4.3 MCP Server 型態

**檔案**：[`src/entrypoints/mcp.ts`](../src/entrypoints/mcp.ts)

```typescript
// src/entrypoints/mcp.ts 結構偽程式碼
async function startMcpServer() {

  const server = new McpServer({
    name: 'claude-code',
    version
  })

  // 將內部 Tool 重新包裝為 MCP Tool Schema
  for (const tool of getInternalTools()) {

    server.registerTool(
      tool.name,
      tool.inputSchema,
      wrapToolAsMcpHandler(tool)
    )
  }

  await server.connect(new StdioServerTransport())
}
```

這條路徑代表：

> Claude Code 不只是 MCP Client，
> 也能作為 MCP Server 對外提供能力。

---

### 4.4 Remote／Bridge 型態

**檔案**：[`src/bridge/bridgeMain.ts`](../src/bridge/bridgeMain.ts)

```typescript
// src/bridge/bridgeMain.ts 結構偽程式碼
async function runBridge(config: BridgeConfig) {

  const ws = connectToRemoteOrchestrator(config.orchestratorUrl)

  ws.on('session-start', (session) => {
    spawnLocalAgent(session)
  })

  ws.on('heartbeat', () => {
    sendHeartbeat()
  })

  ws.on('disconnect', () => {
    scheduleReconnect()
  })
}
```

這讓 Claude Code：

> 從「本地終端工具」
> 擴展成「本地＋遠端混合 Agent 平台」。

---

## 5. 架構分層詳解

### 5.1 命令與模式分發層

**檔案**：[`src/commands.ts`](../src/commands.ts)

```typescript
// src/commands.ts 結構偽程式碼

const INTERNAL_ONLY_COMMANDS = [
  'backfillSessions',
  'bughunter',
  'commit',
  'teleport',
  'antTrace',
]

export function getCommands(options: CommandOptions): Command[] {

  const baseCommands = [

    compactCommand,
    configCommand,
    doctorCommand,
    helpCommand,

    ...(feature('VOICE_MODE') ? [voiceCommand] : []),
    ...(feature('BUDDY') ? [buddyCommand] : []),

    ...(process.env.USER_TYPE === 'ant'
      ? INTERNAL_ONLY_COMMANDS.map(loadCmd)
      : []),
  ]

  return baseCommands.filter(cmd => cmd.isEnabled(options))
}
```

---

### 5.2 TUI 與狀態層

**檔案**：

* [`src/screens/REPL.tsx`](../src/screens/REPL.tsx)
* [`src/state/AppStateStore.ts`](../src/state/AppStateStore.ts)

`AppState` 不只是單純 UI state，而是：

> 整個系統的共享狀態匯流排。

```typescript
// src/state/AppState.ts 型別結構（簡化）

type AppState = {

  messages: Message[]

  toolPermissionContext: ToolPermissionContext

  mainLoopModel: string

  mcpClients: McpClient[]

  plugins: Plugin[]

  agentRegistry: AgentDefinition[]

  notifications: NotificationQueue

  remoteBridgeState: BridgeState | null

  // ... 還有約 20 個欄位
}
```

---

### 5.3 Query／Agent 執行核心

**檔案**：

* [`src/query.ts`](../src/query.ts)
* [`src/QueryEngine.ts`](../src/QueryEngine.ts)

`query.ts` 是整個系統的核心主迴圈。

它包含完整的 Tool 呼叫閉環：

```typescript
// src/query.ts —— 主迴圈骨架（偽程式碼）

export async function* query(
  userMessages: Message[],
  systemPrompt: SystemPrompt,
  toolUseContext: ToolUseContext,
  deps: QueryDeps,
): AsyncGenerator<StreamEvent> {

  let messages = userMessages

  while (true) {

    // 1. 組裝 context（memory 注入發生在這裡）
    const apiMessages =
      normalizeMessagesForAPI(messages)

    // 2. 呼叫 Claude API，串流接收
    for await (const event of deps.claudeApi.stream(
      apiMessages,
      systemPrompt
    )) {
      yield event
    }

    // 3. 擷取模型輸出的 tool_use 清單
    const toolUseBlocks =
      extractToolUseBlocks(messages)

    if (toolUseBlocks.length === 0) break

    // 4. 執行工具
    const toolResults = []

    for await (const update of runTools(toolUseBlocks, ...)) {

      yield update

      toolResults.push(update.message)
    }

    // 5. 將工具結果追加回 messages
    messages = [...messages, ...toolResults]

    // 6. compact 檢查、hook 執行
    await executePostSamplingHooks(messages, toolUseContext)

    if (shouldCompact(messages)) {
      await compact(messages, toolUseContext)
    }
  }
}
```

---

### 5.4 Tool 與 Permission 層

**檔案**：

* [`src/Tool.ts`](../src/Tool.ts)
* [`src/services/tools/toolOrchestration.ts`](../src/services/tools/toolOrchestration.ts)

`runTools()` 是工具調度核心。

其中：

`partitionToolCalls()` 負責決定：

* 哪些工具可並行
* 哪些工具必須序列化執行

```typescript
// src/services/tools/toolOrchestration.ts

export async function* runTools(
  toolUseMessages: ToolUseBlock[],
  assistantMessages: AssistantMessage[],
  canUseTool: CanUseToolFn,
  toolUseContext: ToolUseContext,
): AsyncGenerator<MessageUpdate, void> {

  let currentContext = toolUseContext

  for (const {
    isConcurrencySafe,
    blocks
  } of partitionToolCalls(toolUseMessages, currentContext)) {

    if (isConcurrencySafe) {

      for await (const update of runToolsConcurrently(blocks, ...)) {
        yield update
      }

    } else {

      for await (const update of runToolsSerially(blocks, ...)) {
        yield update
      }
    }
  }
}
```

---

### 5.5 Persistence／Memory 層

**檔案**：

* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)
* [`src/memdir/memdir.ts`](../src/memdir/memdir.ts)
* [`src/services/SessionMemory/sessionMemory.ts`](../src/services/SessionMemory/sessionMemory.ts)

Memory 系統核心：

```typescript
// src/memdir/memdir.ts

export const ENTRYPOINT_NAME = 'MEMORY.md'

export const MAX_ENTRYPOINT_LINES = 200

export const MAX_ENTRYPOINT_BYTES = 25_000

export function buildMemoryPrompt(params: {
  displayName: string
  memoryDir: string
  extraGuidelines?: string[]
}): string {

  const entrypoint =
    params.memoryDir + ENTRYPOINT_NAME

  const raw = fs.readFileSync(entrypoint, {
    encoding: 'utf-8'
  })

  const t = truncateEntrypointContent(raw)

  const lines = buildMemoryLines(
    params.displayName,
    params.memoryDir,
    ...
  )

  lines.push(
    `## ${ENTRYPOINT_NAME}`,
    '',
    t.content
  )

  return lines.join('\n')
}
```

---

### 5.6 MCP／Plugin／Remote／Swarm 擴充層

**檔案**：

* [`src/services/mcp/client.ts`](../src/services/mcp/client.ts)
* [`src/utils/swarm/backends/registry.ts`](../src/utils/swarm/backends/registry.ts)

MCP Tool 命名規則：

```typescript
// src/services/mcp/mcpStringUtils.ts

export function buildMcpToolName(
  serverName: string,
  toolName: string
): string {

  return `mcp__${serverName}__${toolName}`

  // 例如：
  // mcp__filesystem__read_file
  // mcp__puppeteer__screenshot
}
```

Swarm（多 Agent）Backend Registry：

```typescript
// src/utils/swarm/backends/registry.ts

const BACKEND_REGISTRY: Record<string, TeammateBackend> = {

  'in-process': InProcessBackend,

  'tmux': TmuxBackend,

  'iterm2': ITerm2PaneBackend,
}

export function spawnTeammate(
  config: TeammateConfig
): TeammateHandle {

  const Backend =
    BACKEND_REGISTRY[config.backendType]

  return new Backend(config).spawn()
}
```

---

## 6. 典型完整鏈路

把所有模組串接起來後，完整流程如下：

```text
1. 程序啟動
   entrypoints/cli.tsx
   -> 快速路徑分流
   OR
   -> main.tsx

2. 初始化
   init.ts
   -> trust 前初始化

   setup.ts
   -> 環境、CWD、hooks、memory 啟動

3. 能力裝配
   getCommands()
   -> 命令系統

   getTools()
   -> 內建工具池

   getMcpToolsAndResources()
   -> MCP 工具

   getAgentDefinitions()
   -> 自訂 Agent

   initBundledSkills()
   -> 技能系統

4. 啟動 REPL
   launchRepl()
   -> App + REPL.tsx
   -> PromptInput

5. 使用者輸入
   query.ts
   -> normalizeMessagesForAPI()
   -> claude.ts API

6. 工具執行
   runTools()
   -> partitionToolCalls()
   -> runToolsConcurrently()
   -> runToolsSerially()
   -> toolExecution.ts
   -> schema 驗證
   -> 權限檢查
   -> tool.call()

7. 結果回流
   tool_result
   -> messages
   -> 下一輪 query
   ->（循環）

8. Session 管理
   sessionStorage
   -> transcript 落盤

   shouldExtractMemory()
   -> runForkedAgent()
   -> Session Memory 更新

   compact()
   -> context 壓縮
```

---

## 7. 本章總結

從架構角度來看，這個專案有三個明顯特徵：

### 1. 多入口系統

* `cli.tsx` 負責早期分流
* `main.tsx` 是真正的系統編排中心

兩者職責劃分非常清楚。

---

### 2. 分層解耦

UI、執行核心、工具層、Memory 層、擴充層彼此獨立。

而：

> `query.ts`

則是串接各層的核心協調者。

---

### 3. 平台化設計

這不只是：

> 「聊天工具外面包一層 UI」

而是：

* 擁有獨立執行核心
* 權限系統
* Memory 架構
* 多 Agent Runtime

的一整套本地 Agent 平台。

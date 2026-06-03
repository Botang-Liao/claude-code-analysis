# 第十章：Multi-Agent 機制與實作細節

[返回總目錄](../README.md)

## 1. 本章導讀

這一章直接回答一個問題：

**Claude Code 原始碼裡不只支援 multi-agent，而且是三套並存的多 agent 執行模型。**

它不是只有「可以開一個背景子任務」這麼簡單，而是同時存在：

1. 一般 `subagent`
2. `coordinator -> workers` 協調器模式
3. `swarm teammates` 團隊協作模式

本章重點說清楚：

1. 多 agent 在原始碼中分成哪幾種
2. `AgentTool` 如何判斷「這是一般 subagent 還是 teammate」
3. coordinator 模式到底做了哪些強化
4. swarm 模式如何串起 team、mailbox、permission、task list 這幾條協作鏈路
5. 這套實作相比「單一 agent + background task」到底多了什麼

本章主要依據以下實作：

* [`src/tools/AgentTool/AgentTool.tsx`](../src/tools/AgentTool/AgentTool.tsx)
* [`src/tools/AgentTool/runAgent.ts`](../src/tools/AgentTool/runAgent.ts)
* [`src/tools/AgentTool/forkSubagent.ts`](../src/tools/AgentTool/forkSubagent.ts)
* [`src/coordinator/coordinatorMode.ts`](../src/coordinator/coordinatorMode.ts)
* [`src/tools/shared/spawnMultiAgent.ts`](../src/tools/shared/spawnMultiAgent.ts)
* [`src/utils/swarm/spawnInProcess.ts`](../src/utils/swarm/spawnInProcess.ts)
* [`src/utils/swarm/inProcessRunner.ts`](../src/utils/swarm/inProcessRunner.ts)
* [`src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx`](../src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx)
* [`src/utils/teammateMailbox.ts`](../src/utils/teammateMailbox.ts)
* [`src/hooks/useInboxPoller.ts`](../src/hooks/useInboxPoller.ts)
* [`src/tools/SendMessageTool/SendMessageTool.ts`](../src/tools/SendMessageTool/SendMessageTool.ts)
* [`src/tools/TeamCreateTool/TeamCreateTool.ts`](../src/tools/TeamCreateTool/TeamCreateTool.ts)
* [`src/tools/TaskCreateTool/TaskCreateTool.ts`](../src/tools/TaskCreateTool/TaskCreateTool.ts)
* [`src/tools/TaskStopTool/TaskStopTool.ts`](../src/tools/TaskStopTool.ts)
* [`src/utils/swarm/leaderPermissionBridge.ts`](../src/utils/swarm/leaderPermissionBridge.ts)

先講結論：

Claude Code 的 multi-agent 不是單一實作，而是一個分層體系：

```text
一、一般 AgentTool 子代理
   - 單一主 agent 派出一個 subagent
   - 可同步、可背景執行、可 fork

二、Coordinator Mode
   - 主執行緒變成 coordinator
   - 透過 AgentTool 持續派出多個 worker
   - worker 結果透過 task-notification 回流

三、Swarm / Teammates
   - 建立 team
   - 產生 lead + teammates
   - 支援 in-process / tmux / iTerm2 後端
   - 支援 mailbox、權限回流、task list 協作
```

因此，Claude Code 的 multi-agent 不是「加了一個 AgentTool」。

更準確地說，它做的是一個小型 agent runtime：

* 有 agent 身份模型
* 有 agent 生成與調度
* 有 agent 間通訊
* 有 leader / worker 權限橋接
* 有共享任務平面
* 有 UI 層 task / teammate 視覺化

## 2. 整體結構：三種 multi-agent 不是同一回事

相關實作：

* [`src/tools/AgentTool/AgentTool.tsx`](../src/tools/AgentTool/AgentTool.tsx)
* [`src/coordinator/coordinatorMode.ts`](../src/coordinator/coordinatorMode.ts)
* [`src/tools/shared/spawnMultiAgent.ts`](../src/tools/shared/spawnMultiAgent.ts)

很多人看到 `AgentTool` 會先得到一個過於簡化的結論：

「Claude Code 只是支援開 subagent。」

這不對。

原始碼裡至少有以下三種不同層級的多 agent：

### 2.1 一般 subagent

這是最基礎的一層：

* 主 agent 呼叫 `AgentTool`
* 建立一個新的 agent 會話
* 子 agent 繼承部分上下文與工具池
* 完成後把結果回傳給主執行緒

這一層更像「背景 worker」。

### 2.2 coordinator mode

這一層不是「多開幾個 subagent」那麼簡單，而是把主執行緒角色改寫成 coordinator。

在 [`src/coordinator/coordinatorMode.ts`](../src/coordinator/coordinatorMode.ts) 中，`getCoordinatorSystemPrompt()` 直接把主執行緒定義為：

```typescript
You are Claude Code, an AI assistant that orchestrates software engineering tasks across multiple workers.
```

也就是說：

* 主執行緒不再主要負責自己寫程式
* 主執行緒負責調度多個 worker
* worker 負責 research / implementation / verification
* 主執行緒負責彙整結果、繼續派工、向使用者回報

這是一個真正的 orchestrator 模式。

### 2.3 swarm teammates

swarm 則更進一步。

它不是「臨時啟動幾個 worker」，而是明確建立一個 team：

* 有 `team_name`
* 有 lead agent
* 有 teammate roster
* 有 inbox / mailbox
* 有共享 task list
* 有面向 teammate 的權限回流機制

這一層已經接近一個輕量級「agent 組織系統」。

## 3. `AgentTool` 是多 agent 的統一入口

相關實作：

* [`src/tools/AgentTool/AgentTool.tsx`](../src/tools/AgentTool/AgentTool.tsx)

### 3.1 輸入 schema 直接揭露了多 agent 能力

`AgentTool` 的 schema 裡有一組非常關鍵的欄位：

```typescript
const baseInputSchema = z.object({
  description: z.string(),
  prompt: z.string(),
  subagent_type: z.string().optional(),
  model: z.enum(['sonnet', 'opus', 'haiku']).optional(),
  run_in_background: z.boolean().optional(),
})

const multiAgentInputSchema = z.object({
  name: z.string().optional(),
  team_name: z.string().optional(),
  mode: permissionModeSchema().optional(),
})
```

這組欄位已經說明它不是單純「開一個任務」：

* `subagent_type` 決定 agent 類型
* `run_in_background` 決定同步或背景執行
* `name` 讓 agent 後續可以被定址
* `team_name` 讓 agent 進入 swarm / teammate 路徑
* `mode` 讓 spawned teammate 繼承 plan 等權限模式

### 3.2 `AgentTool` 如何判斷是不是 teammate

`call()` 裡的核心分支非常關鍵：

```typescript
if (teamName && name) {
  const result = await spawnTeammate({
    name,
    prompt,
    description,
    team_name: teamName,
    use_splitpane: true,
    plan_mode_required: spawnMode === 'plan',
    model: model ?? agentDef?.model,
    agent_type: subagent_type,
    invokingRequestId: assistantMessage?.requestId
  }, toolUseContext);
}
```

這段邏輯表示：

* 只有 `subagent_type` / `prompt` 時，走一般子代理路徑
* 同時帶 `teamName + name` 時，走 `spawnTeammate()` 路徑

也就是說，**同一個 AgentTool 同時承擔了一般 subagent 與 teammate spawn 的入口角色。**

### 3.3 對 teammate 的限制也寫在這裡

同一個函式裡還有幾條非常工程化的限制：

```typescript
if (isTeammate() && teamName && name) {
  throw new Error('Teammates cannot spawn other teammates ...')
}

if (isInProcessTeammate() && teamName && run_in_background === true) {
  throw new Error('In-process teammates cannot spawn background agents ...')
}
```

這代表作者不是單純堆功能，而是在限制多 agent 拓撲：

* teammate 不能無限制巢狀產生 teammate
* in-process teammate 不能再啟動自己的 background agent

否則 agent graph 很容易失控。

## 4. 一般 subagent：本質是「主會話的側鏈」

相關實作：

* [`src/tools/AgentTool/runAgent.ts`](../src/tools/AgentTool/runAgent.ts)
* [`src/tools/AgentTool/forkSubagent.ts`](../src/tools/AgentTool/forkSubagent.ts)

### 4.1 `runAgent()` 才是真正的 agent 執行器

`AgentTool` 比較像入口與路由層，真正執行 agent 的是 `runAgent()`。

從實作可以看到幾個關鍵點：

* 它會初始化 agent-specific MCP servers
* 會建構子 agent 的 `ToolUseContext`
* 會執行 `executeSubagentStartHooks()`
* 會把 transcript 寫到 sidechain
* 最後呼叫 `query()`

從原始碼可以看出這條鏈路：

```typescript
for await (const hookResult of executeSubagentStartHooks(...)) { ... }

const agentToolUseContext = createSubagentContext(toolUseContext, { ... })

void recordSidechainTranscript(initialMessages, agentId)
void writeAgentMetadata(agentId, { ... })

for await (const message of query({ ... })) { ... }
```

這表示一般 subagent 不是「主執行緒裡跑一個函式」，而是完整重用 query runtime。

### 4.2 fork subagent 是特殊變體

[`src/tools/AgentTool/forkSubagent.ts`](../src/tools/AgentTool/forkSubagent.ts) 明確寫了 fork 模式規則：

* 省略 `subagent_type` 時觸發 implicit fork
* child 繼承 parent 的完整 conversation context
* child 繼承 parent 的 rendered system prompt
* 所有 fork child 預設背景執行

核心註解已經把設計目的說得很清楚：

```typescript
When enabled:
- Omitting `subagent_type` triggers an implicit fork
- the child inherits the parent's full conversation context and system prompt
- All agent spawns run in the background
```

### 4.3 為什麼 fork 要保留父 prompt 的原始位元組

這是一個很重要的技術點。

`FORK_AGENT` 的註解寫到：

```typescript
The getSystemPrompt here is unused: the fork path passes
`override.systemPrompt` with the parent's already-rendered system prompt bytes ...
Reconstructing by re-calling getSystemPrompt() can diverge ... and bust the prompt cache
```

也就是說，fork child 不是重新生成 system prompt，而是直接拿父會話已經渲染好的 prompt 位元組。

這樣做的目的不只是邏輯正確性，更是為了**穩定命中 prompt cache**。

這代表 multi-agent 實作與 prompt / caching 基礎設施是深度耦合的。

## 5. Coordinator Mode：把主執行緒變成調度器

相關實作：

* [`src/coordinator/coordinatorMode.ts`](../src/coordinator/coordinatorMode.ts)

### 5.1 coordinator 模式不是工具，而是模式切換

`isCoordinatorMode()` 的判斷來自環境變數：

```typescript
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}
```

這表示它不是一般 slash command，而是一種執行模式。

### 5.2 coordinator system prompt 直接重寫主執行緒身份

它最關鍵的部分不是函式邏輯，而是 system prompt：

```typescript
You are Claude Code, an AI assistant that orchestrates software engineering tasks across multiple workers.
```

接著又給出一套明確操作規範：

* 用 `Agent` spawn worker
* 用 `SendMessage` 繼續已有 worker
* 用 `TaskStop` 停止 worker
* 不要讓一個 worker 去檢查另一個 worker
* 要平行啟動獨立 worker
* 寫入操作按檔案集合序列執行，研究任務可平行

這表示 coordinator 不是「主 agent 自己決定多派幾個 subagent」，而是在 prompt 層就已經把角色切成 dispatcher。

### 5.3 worker 結果不是 assistant 訊息，而是 task notification

同一個檔案裡定義了 worker 結果回流格式：

```xml
<task-notification>
<task-id>{agentId}</task-id>
<status>completed|failed|killed</status>
<summary>...</summary>
<result>...</result>
<usage>...</usage>
</task-notification>
```

這點很關鍵：

* worker 結果被包裝成 user-role message
* coordinator 必須識別 `<task-notification>`
* coordinator 不能把它當成「一般使用者訊息」

所以 coordinator-worker 模式本質上是事件驅動的。

### 5.4 coordinator 的工作流是明確分相的

原始碼直接把工作流定義成：

| 階段             | 執行者         | 目的            |
| -------------- | ----------- | ------------- |
| Research       | Workers     | 找檔案、理解問題      |
| Synthesis      | Coordinator | 彙整研究結果、設計實作方案 |
| Implementation | Workers     | 依 spec 實作修改   |
| Verification   | Workers     | 執行驗證          |

這表示它不是完全自由分工，而是明確鼓勵「研究平行、彙整集中、實作分派、驗證獨立」。

## 6. Swarm 模式：真正的 team-based multi-agent

相關實作：

* [`src/tools/TeamCreateTool/TeamCreateTool.ts`](../src/tools/TeamCreateTool/TeamCreateTool.ts)
* [`src/tools/shared/spawnMultiAgent.ts`](../src/tools/shared/spawnMultiAgent.ts)

### 6.1 team 是一個明確實體

`TeamCreateTool` 會建立真正的 team file：

```typescript
const teamFile: TeamFile = {
  name: finalTeamName,
  description: _description,
  createdAt: Date.now(),
  leadAgentId,
  leadSessionId: getSessionId(),
  members: [
    {
      agentId: leadAgentId,
      name: TEAM_LEAD_NAME,
      agentType: leadAgentType,
      model: leadModel,
      ...
    },
  ],
}

await writeTeamFileAsync(finalTeamName, teamFile)
```

同時它還會：

* 重設並建立 task list 目錄
* 設定 leader team name
* 更新 AppState 中的 `teamContext`

因此 swarm 不是「暫存在記憶體裡的狀態」。

它至少有三份狀態：

1. `team file`
2. `task list`
3. `AppState.teamContext`

### 6.2 `spawnTeammate()` 是 teammate 生成主入口

[`src/tools/shared/spawnMultiAgent.ts`](../src/tools/shared/spawnMultiAgent.ts) 暴露了：

```typescript
export async function spawnTeammate(
  config: SpawnTeammateConfig,
  context: ToolUseContext,
): Promise<{ data: SpawnOutput }> {
  return handleSpawn(config, context)
}
```

這代表 teammate spawn 已經被抽成共享模組，既能被專門的 team 工具呼叫，也能被 `AgentTool` 重用。

從工程上看，這是把「spawn multi-agent」升級成平台能力，而不是局部邏輯。

## 7. in-process teammate：同進程多 agent

相關實作：

* [`src/utils/swarm/spawnInProcess.ts`](../src/utils/swarm/spawnInProcess.ts)
* [`src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx`](../src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx)
* [`src/utils/swarm/inProcessRunner.ts`](../src/utils/swarm/inProcessRunner.ts)

### 7.1 它不是開新進程，而是用 `AsyncLocalStorage` 隔離上下文

`spawnInProcess.ts` 檔案開頭就寫得很清楚：

```typescript
Creates and registers an in-process teammate task.
Unlike process-based teammates (tmux/iTerm2), in-process teammates
run in the same Node.js process using AsyncLocalStorage for context isolation.
```

這是 Claude Code multi-agent 實作裡非常有特色的一點。

不是所有 teammate 都要 tmux pane，也不是都要啟動子進程。

系統支援：

* 在同一進程裡並行多個 teammate
* 每個 teammate 有獨立 identity / context / abortController
* UI 層把它們視為獨立 task 展示

### 7.2 spawn 時註冊的是一個獨立 task state

`spawnInProcessTeammate()` 的核心邏輯可以概括為：

```text
生成 agentId / taskId
  -> 建立 abortController
  -> 建立 teammate identity
  -> 建立 teammateContext
  -> 建構 InProcessTeammateTaskState
  -> registerTask(taskState)
```

原始碼片段：

```typescript
const agentId = formatAgentId(name, teamName)
const taskId = generateTaskId('in_process_teammate')

const teammateContext = createTeammateContext({ ... })

const taskState: InProcessTeammateTaskState = {
  type: 'in_process_teammate',
  status: 'running',
  identity,
  prompt,
  model,
  abortController,
  pendingUserMessages: [],
  messages: [],
}

registerTask(taskState, setAppState)
```

這表示它在調度系統裡的地位，和 shell task、local agent task 是同級的。

### 7.3 teammate 自己也有生命週期與訊息佇列

`InProcessTeammateTask.tsx` 提供了幾類關鍵操作：

* `requestTeammateShutdown()`
* `appendTeammateMessage()`
* `injectUserMessageToTeammate()`
* `findTeammateTaskByAgentId()`

這代表 teammate 不只是一次性執行器，而是一個可持續互動物件：

* 可以繼續發訊息
* 可以切換到 transcript view
* 可以 shutdown
* 可以從 `agentId` 反查 task

## 8. 通訊機制：mailbox + direct resume 雙軌制

相關實作：

* [`src/utils/teammateMailbox.ts`](../src/utils/teammateMailbox.ts)
* [`src/tools/SendMessageTool/SendMessageTool.ts`](../src/tools/SendMessageTool/SendMessageTool.ts)
* [`src/hooks/useInboxPoller.ts`](../src/hooks/useInboxPoller.ts)

Claude Code 裡的 agent 間通訊不是單一路徑，而是至少有兩條：

1. mailbox 檔案通訊
2. 本地 task / transcript resume

### 8.1 mailbox：swarm 的檔案式 inbox

`teammateMailbox.ts` 檔案開頭直接寫明：

```typescript
Teammate Mailbox - File-based messaging system for agent swarms
Each teammate has an inbox file at .claude/teams/{team_name}/inboxes/{agent_name}.json
```

它提供的核心能力是：

* `readMailbox()`
* `readUnreadMessages()`
* `writeToMailbox()`
* `markMessageAsReadByIndex()`

其中 `writeToMailbox()` 還帶鎖檔：

```typescript
release = await lockfile.lock(inboxPath, {
  lockfilePath: lockFilePath,
  ...LOCK_OPTIONS,
})
```

這代表 mailbox 不是玩具實作，而是考慮了多 agent 並發寫入。

### 8.2 `SendMessageTool` 既能發給 teammate，也能繼續既有 subagent

`SendMessageTool` 有兩種重要路由。

第一種，繼續既有 subagent：

```typescript
const registered = appState.agentNameRegistry.get(input.to)
const agentId = registered ?? toAgentId(input.to)
...
if (task.status === 'running') {
  queuePendingMessage(agentId, input.message, ...)
}
...
const result = await resumeAgentBackground({
  agentId,
  prompt: input.message,
  ...
})
```

第二種，發到 swarm mailbox：

```typescript
await writeToMailbox(
  recipientName,
  {
    from: senderName,
    text: content,
    summary,
    timestamp: new Date().toISOString(),
    color: senderColor,
  },
  teamName,
)
```

這說明 `SendMessage` 並不是「統一訊息 API」那麼單純，而是一個**訊息路由器**：

* 如果目標是本地 agentId，就走本地佇列或 resume
* 如果目標是 teammate，就走 mailbox
* 如果目標是 `*`，還支援 broadcast

### 8.3 `useInboxPoller()` 負責把 unread mailbox 訊息回灌到執行流

`useInboxPoller()` 會週期性執行：

```typescript
const unread = await readUnreadMessages(agentName, teamName)
```

然後依訊息類型拆分：

* permission request
* permission response
* shutdown request / approval
* plan approval request / response
* regular teammate messages

這代表 mailbox 傳的不是純文字，而是 agent 協作協議訊息。

## 9. 權限機制：leader 替 teammate 把關

相關實作：

* [`src/utils/swarm/leaderPermissionBridge.ts`](../src/utils/swarm/leaderPermissionBridge.ts)
* [`src/utils/swarm/inProcessRunner.ts`](../src/utils/swarm/inProcessRunner.ts)
* [`src/hooks/useInboxPoller.ts`](../src/hooks/useInboxPoller.ts)

### 9.1 in-process teammate 不是自己彈權限視窗

這點很關鍵。

`leaderPermissionBridge.ts` 提供了 module-level bridge：

```typescript
let registeredSetter: SetToolUseConfirmQueueFn | null = null
let registeredPermissionContextSetter: SetToolPermissionContextFn | null = null
```

它允許 REPL 把 leader 的權限 UI setter 暴露出來，供 teammate 使用。

### 9.2 teammate 權限請求會優先借用 leader 的標準權限彈窗

`inProcessRunner.ts` 裡 `createInProcessCanUseTool()` 的邏輯很清楚：

```typescript
const setToolUseConfirmQueue = getLeaderToolUseConfirmQueue()

if (setToolUseConfirmQueue) {
  return new Promise<PermissionDecision>(resolve => {
    setToolUseConfirmQueue(queue => [
      ...queue,
      {
        ...,
        workerBadge: identity.color
          ? { name: identity.agentName, color: identity.color }
          : undefined,
      },
    ])
  })
}
```

也就是說：

* teammate 自己不擁有獨立權限 UI
* teammate 的 ask 權限會回到 leader 的 ToolUseConfirmQueue
* UI 上會帶 `workerBadge`

這是一種非常務實的實作：

* 避免多份權限 UI
* 保持使用者對整個 swarm 的統一控制
* 同時又能看出是誰在請求權限

### 9.3 leader bridge 不可用時，退回 mailbox 權限同步

同一個函式註解也說明，如果 bridge 不可用，會退回 mailbox 路徑：

* 發 permission request 到 leader inbox
* 等 leader response
* 再套用回 teammate 上下文

這代表權限機制也做了雙軌容錯。

## 10. 任務協作平面：不是聊天協作，而是 task list 協作

相關實作：

* [`src/tools/TaskCreateTool/TaskCreateTool.ts`](../src/tools/TaskCreateTool/TaskCreateTool.ts)
* [`src/utils/swarm/inProcessRunner.ts`](../src/utils/swarm/inProcessRunner.ts)
* [`src/tools/TaskStopTool/TaskStopTool.ts`](../src/tools/TaskStopTool/TaskStopTool.ts)

### 10.1 team 建立時就會綁定 task list

`TeamCreateTool` 裡很關鍵的一段：

```typescript
const taskListId = sanitizeName(finalTeamName)
await resetTaskList(taskListId)
await ensureTasksDir(taskListId)
setLeaderTeamName(sanitizeName(finalTeamName))
```

也就是說 team 一建立，就會自動綁定一套共享 task list。

### 10.2 teammate 會主動 claim task

`inProcessRunner.ts` 中有一個關鍵函式 `tryClaimNextTask()`：

```typescript
const tasks = await listTasks(taskListId)
const availableTask = findAvailableTask(tasks)
...
const result = await claimTask(taskListId, availableTask.id, agentName)
...
await updateTask(taskListId, availableTask.id, { status: 'in_progress' })
```

這意味著 teammate 協作不只是「互相發訊息」，而是：

* 有共享任務池
* agent 可以 claim 尚未分配的任務
* claim 後立刻更新任務狀態

這是一個真正的 work queue 設計。

### 10.3 teammate 的工具池會被強制注入任務協作工具

`inProcessRunner.ts` 還會把協作必需工具強行塞進 teammate 工具池：

```typescript
tools: agentDefinition?.tools
  ? [
      ...new Set([
        ...agentDefinition.tools,
        SEND_MESSAGE_TOOL_NAME,
        TEAM_CREATE_TOOL_NAME,
        TEAM_DELETE_TOOL_NAME,
        TASK_CREATE_TOOL_NAME,
        TASK_GET_TOOL_NAME,
        TASK_LIST_TOOL_NAME,
        TASK_UPDATE_TOOL_NAME,
      ]),
    ]
  : ['*']
```

這表示即使是自訂 teammate agent，也會被注入一組 swarm-essential tools。

換句話說，swarm 協作能力屬於 runtime contract，不完全由 agent frontmatter 自由決定。

### 10.4 停止任務也是統一平面

`TaskStopTool` 則提供了統一停止入口：

* 輸入 `task_id`
* 確認 task 存在且仍在 running
* 呼叫 `stopTask()`

這保證多 agent 並發跑起來後，系統還有統一的 kill switch。

## 11. Multi-Agent 主鏈路流程圖

下面給出一個更接近原始碼實作的主流程圖。

```text
使用者 / 主執行緒
   |
   | AgentTool(description, prompt, subagent_type, name?, team_name?)
   v
AgentTool.call()
   |
   +-- if team_name && name ------------------------------+
   |                                                     |
   |                                                     v
   |                                           spawnTeammate()
   |                                                     |
   |                          +--------------------------+-----------------------+
   |                          |                                                  |
   |                          v                                                  v
   |                 in-process teammate                                 tmux / iTerm2 teammate
   |                          |                                                  |
   |                          v                                                  v
   |              spawnInProcessTeammate()                              pane/backend spawn
   |                          |                                                  |
   |                          v                                                  v
   |                InProcessTeammateTask                             inbox / backend / team file
   |                          |
   |                          v
   |                 inProcessRunner -> runAgent()
   |
   +-- else ----------------------------------------------------------+
                                                                      |
                                                                      v
                                                             runAgent()
                                                                      |
                                                                      v
                                                                    query()
                                                                      |
                                                                      v
                                                        task-notification / transcript
```

再看 swarm 內部協作流程：

```text
TeamCreate
  -> 建立 team file
  -> 建立 task list
  -> 建立 leader teamContext

teammate 執行
  -> claimTask()
  -> 執行任務
  -> SendMessage / writeToMailbox
  -> leader inbox poller 收到訊息
  -> leader 決策 / 權限批准 / 繼續派工
```

## 12. 偽程式碼：核心調度邏輯可以怎麼理解

### 12.1 `AgentTool` 分流邏輯

```text
function agentToolCall(input):
    resolve permission mode
    resolve teamName

    if current process is teammate and input also wants to spawn teammate:
        reject

    if current process is in-process teammate and asks for background spawn:
        reject

    if input has teamName and name:
        return spawnTeammate(input)

    else:
        return runAgent(input)
```

### 12.2 in-process teammate 權限橋接邏輯

```text
function canUseToolAsTeammate(toolRequest):
    result = hasPermissionsToUseTool(toolRequest)

    if result is allow/deny:
        return result

    if leader permission UI bridge exists:
        enqueue request into leader ToolUseConfirmQueue
        wait for decision
        return decision

    else:
        send permission request via mailbox
        wait for mailbox response
        apply response
        return decision
```

### 12.3 swarm 任務協作邏輯

```text
function teammateLoop():
    while alive:
        msg = nextPendingUserMessage() or tryClaimNextTask()
        if no msg:
            go idle
            wait
        else:
            runAgent(msg)
            update progress
            if done:
                notify leader
```

## 13. 這套 multi-agent 實作的優點與代價

### 13.1 優點

1. **層級清楚**
   一般 subagent、coordinator、swarm teammate 三層能力沒有混在一起，而是各有職責。

2. **重用主執行核心**
   大多數 agent 最終仍走 `runAgent()` / `query()`，不會出現多套推理引擎。

3. **通訊機制務實**
   透過 mailbox、resume、task notification、task list，把協作做成可落地的工程系統。

4. **權限有統一入口**
   teammate 不會偷偷繞過權限體系，而是回流到 leader。

5. **任務視角明確**
   team 不是純聊天機器人群，而是帶 task list 的工作佇列。

### 13.2 代價

1. **系統複雜度很高**
   多 agent 已經橫跨工具層、任務層、UI 層、權限層、上下文層。

2. **狀態面很多**
   transcript、task state、team file、mailbox、AppState、permission queue 都可能參與同一條鏈路。

3. **除錯成本高**
   問題可能出在 spawn、resume、mailbox、inbox poller、permission bridge 任一層。

4. **模式很多**
   同樣叫「agent」，但 subagent、worker、teammate、fork child、coordinator 的語義並不相同。

## 14. 本章總結

Claude Code 原始碼中的 multi-agent 不是邊緣功能，而是一套完整的系統能力。

從原始碼可以看出：

* `AgentTool` 是統一入口
* `runAgent()` 是統一執行器
* `coordinatorMode` 把主執行緒改造成調度器
* `spawnTeammate()` 和 swarm 目錄把 team 協作做成明確實體
* `teammateMailbox`、`useInboxPoller`、`leaderPermissionBridge`、task list 則補齊了 agent 間通訊、權限與協作平面

因此更準確的結論是：

**Claude Code 並不是「支援多 agent」，而是已經實作了一套分層的 multi-agent runtime。**

它最重要的工程特點有三點：

1. subagent 與 swarm teammate 並存
2. coordinator 透過 prompt 明確把自己變成 orchestrator
3. 團隊協作不只靠訊息，也靠任務、權限與持久狀態

這也是為什麼它的 multi-agent 實作，明顯超出了「背景啟動幾個子任務」的層級。

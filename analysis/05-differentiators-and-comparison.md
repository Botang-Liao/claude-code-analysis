# 第十二章：程式架構與亮點

[返回總目錄](../README.md)

---

## 1. 導讀

本章只討論 Claude Code 自身的程式架構亮點，不進行同類產品比較（比較內容請見 [`analysis/08-competitive-comparison.md`](./08-competitive-comparison.md)）。

先說結論：這個專案和一般「模型 API 套殼工具」最大的差異，在於以下三點同時成立：

1. **統一的執行核心**：多種執行型態共用同一套 query/tool/permission 閉環
2. **檔案化、分層式的 Memory 系統**：可稽核、可分發、可治理
3. **Local-first，但可無縫擴充**：從本機獨立執行，平滑延伸到 remote／bridge／swarm

---

## 2. 亮點一：統一執行核心

**檔案**：[`src/query.ts`](../src/query.ts)、[`src/QueryEngine.ts`](../src/QueryEngine.ts)

這個專案最突出的工程設計之一，就是使用同一套 `query()` 主迴圈，同時支援所有執行型態：

```text
REPL（含 UI）       ──┐
headless / SDK      ──┤
subagent（子任務）   ──┤──> query.ts / QueryEngine.ts ──> tool / memory / permission
background agent    ──┤
bridge / remote     ──┘
```

也就是說，「本機 REPL 中 Claude 如何呼叫工具」與「背景自動化任務中的 Claude 如何呼叫工具」，走的是**完全相同的程式碼路徑**。

這可以避免雙實作導致的行為差異問題。

`query.ts` 的輸出型態是 `AsyncGenerator<StreamEvent>`，呼叫端（UI 層或 SDK 層）只需要消費這個事件流即可：

```typescript
// src/query.ts（偽代碼骨架）
export async function* query(
  userMessages: Message[],
  systemPrompt: SystemPrompt,
  toolUseContext: ToolUseContext,
  deps: QueryDeps,
): AsyncGenerator<StreamEvent> {
  let messages = userMessages

  while (true) {
    // 1. 呼叫模型 API，串流輸出
    for await (const event of deps.claudeApi.stream(messages, systemPrompt)) {
      yield event
    }

    // 2. 檢查是否有 tool_use 需要執行
    const toolUseBlocks = extractToolUseBlocks(messages)
    if (toolUseBlocks.length === 0) break

    // 3. 執行工具，依並行安全性分批
    for await (const update of runTools(toolUseBlocks, ...)) {
      yield update
    }

    // 4. 將工具結果追加回 messages，進入下一輪迴圈
    messages = appendToolResults(messages, toolResults)

    // 5. Session 管理：compact 檢查、hook 執行、memory 更新
    await executePostSamplingHooks(messages, toolUseContext)
    if (shouldAutoCompact(messages)) await compactConversation(messages, ...)
  }
}
```

---

## 3. 亮點二：Memory 不是黑盒

**檔案**：[`src/memdir/memdir.ts`](../src/memdir/memdir.ts)、[`src/services/SessionMemory/sessionMemory.ts`](../src/services/SessionMemory/sessionMemory.ts)、[`src/tools/AgentTool/agentMemory.ts`](../src/tools/AgentTool/agentMemory.ts)

這套 Memory 系統最大的特色，在於它把所有記憶都做成**檔案系統上的 Markdown 檔案**，而不是封閉式資料庫。

`isAutoMemoryEnabled()` 的實際原始碼（[`src/memdir/paths.ts:30`](../src/memdir/paths.ts)）展示了它的控制優先順序：

```typescript
// src/memdir/paths.ts
/**
 * 優先順序由高到低：
 * 1. CLAUDE_CODE_DISABLE_AUTO_MEMORY 環境變數
 * 2. CLAUDE_CODE_SIMPLE（--bare 模式）→ 關閉
 * 3. 遠端模式沒有持久化儲存時 → 關閉
 * 4. settings.json 中的 autoMemoryEnabled 欄位
 * 5. 預設：啟用
 */
export function isAutoMemoryEnabled(): boolean {
  const envVal = process.env.CLAUDE_CODE_DISABLE_AUTO_MEMORY
  if (isEnvTruthy(envVal))          return false   // 明確關閉
  if (isEnvDefinedFalsy(envVal))    return true    // 明確啟用
  if (isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)) return false  // --bare 模式
  if (isEnvTruthy(process.env.CLAUDE_CODE_REMOTE) &&
      !process.env.CLAUDE_CODE_REMOTE_MEMORY_DIR)   return false  // 無持久化儲存的遠端模式
  const settings = getInitialSettings()
  if (settings.autoMemoryEnabled !== undefined) return settings.autoMemoryEnabled
  return true  // 預設啟用
}
```

`MEMORY.md` 的索引截斷保護機制（避免內容無限膨脹）：

```typescript
// src/memdir/memdir.ts
export const MAX_ENTRYPOINT_LINES = 200    // 最多 200 行
export const MAX_ENTRYPOINT_BYTES = 25_000 // 最多 25KB

export function truncateEntrypointContent(raw: string): EntrypointTruncation {
  const lines = raw.trim().split('\n')
  let truncated = lines.length > MAX_ENTRYPOINT_LINES
    ? lines.slice(0, MAX_ENTRYPOINT_LINES).join('\n')
    : raw.trim()
  if (truncated.length > MAX_ENTRYPOINT_BYTES) {
    const cutAt = truncated.lastIndexOf('\n', MAX_ENTRYPOINT_BYTES)
    truncated = truncated.slice(0, cutAt > 0 ? cutAt : MAX_ENTRYPOINT_BYTES)
  }
  return { content: truncated + '\n\n> WARNING: MEMORY.md is truncated...', ... }
}
```

這讓整個 Memory 系統具備三個關鍵特性：

| 特性   | 實作方式                                             |
| ---- | ------------------------------------------------ |
| 透明化  | 所有記憶都是磁碟上的 `.md` 檔案，使用者可直接 `cat` 查看              |
| 可治理  | 四層 Memory（Auto／Session／Agent／Team）都有獨立開關         |
| 防止失控 | `truncateEntrypointContent()` 進行硬截斷，避免 Prompt 爆炸 |

---

## 4. 亮點三：權限系統是主幹，不是補丁

**檔案**：[`src/Tool.ts`](../src/Tool.ts)、[`src/utils/permissions/permissionSetup.ts`](../src/utils/permissions/permissionSetup.ts)

這套權限系統從 `Tool` 介面設計之初，就是核心架構的一部分，而不是後期才加上的過濾層：

```typescript
// src/Tool.ts —— Tool 介面的安全相關欄位（節錄）
interface Tool {
  isConcurrencySafe(input: unknown): boolean  // 宣告是否支援並行
  isReadOnly(): boolean                       // 宣告是否唯讀
  isDestructive(): boolean                   // 宣告是否具破壞性
  checkPermissions(input: unknown, context: ToolUseContext): PermissionResult
  preparePermissionMatcher(input: unknown): PermissionMatcher
  requiresUserInteraction(): boolean         // 是否需要使用者互動（例如 ask）
}
```

`buildTool()` 的預設值策略，體現了**保守安全原則（fail-closed）**：

```typescript
// src/Tool.ts
export function buildTool<T>(spec: ToolSpec<T>): Tool {
  return {
    isConcurrencySafe:  spec.isConcurrencySafe  ?? (() => false),  // 預設不可並行
    isReadOnly:         spec.isReadOnly          ?? (() => false),  // 預設非唯讀
    isDestructive:      spec.isDestructive       ?? (() => false),  // 預設非破壞性
    checkPermissions:   spec.checkPermissions    ?? defaultAllow,   // 預設允許（由外層權限系統控管）
    // ...
  }
}
```

進入 Auto mode 時，系統也會自動移除高風險權限規則：

```typescript
// src/utils/permissions/permissionSetup.ts
export function stripDangerousPermissionsForAutoMode(
  context: ToolPermissionContext,
): ToolPermissionContext {
  const dangerousPermissions = findDangerousClassifierPermissions(rules, [])
  // 從 context 中移除危險規則，但保存在 strippedDangerousRules 中
  return {
    ...removeDangerousPermissions(context, dangerousPermissions),
    strippedDangerousRules: stripped,  // 離開 auto mode 時可恢復
  }
}

export function restoreDangerousPermissions(
  context: ToolPermissionContext,
): ToolPermissionContext {
  // 離開 auto mode 時，恢復先前移除的危險規則
  const stash = context.strippedDangerousRules
  for (const [source, ruleStrings] of Object.entries(stash)) {
    result = applyPermissionUpdate(result, {
      type: 'addRules',
      rules: ...,
      destination: source
    })
  }
  return { ...result, strippedDangerousRules: undefined }
}
```

---

## 5. 亮點四：多 Agent 協作成熟度高

**檔案**：[`src/tools/AgentTool/runAgent.ts`](../src/tools/AgentTool/runAgent.ts)、[`src/utils/swarm/backends/registry.ts`](../src/utils/swarm/backends/registry.ts)

後端選擇會由 `detectAndGetBackend()` 自動偵測（[`src/utils/swarm/backends/registry.ts:131`](../src/utils/swarm/backends/registry.ts)）：

```typescript
// src/utils/swarm/backends/registry.ts
export async function detectAndGetBackend(): Promise<BackendDetectionResult> {
  await ensureBackendsRegistered()
  if (cachedDetectionResult) return cachedDetectionResult  // 使用快取結果

  const insideTmux = await isInsideTmux()
  const inITerm2 = isInITerm2()

  // 優先順序：tmux > iTerm2 原生 pane > in-process
  if (insideTmux) {
    return {
      backend: createTmuxBackend(),
      isNative: true,
      needsIt2Setup: false
    }
  }

  if (inITerm2) {
    if (!check_it2_installed()) {
      return {
        backend: null,
        isNative: false,
        needsIt2Setup: true
      }  // 需要安裝 iTerm2
    }

    return {
      backend: createITermBackend(),
      isNative: true,
      needsIt2Setup: false
    }
  }

  // 回退至 in-process（不需要額外依賴）
  return {
    backend: createInProcessBackend(),
    isNative: false,
    needsIt2Setup: false
  }
}
```

這個架構允許：

* **in-process**：輕量模式，子 Agent 與父 Agent 共用同一個程序
* **tmux pane**：每位 teammate 在獨立 tmux pane 中執行，可視化並行協作
* **iTerm2 pane**：利用 iTerm2 原生 API 建立分頁與窗格

---

## 6. 亮點五：長 Session 治理已經體系化

**檔案**：[`src/services/compact/compact.ts`](../src/services/compact/compact.ts)

`compactConversation()` 並不只是單純的「裁切歷史紀錄」，而是一整套完整的 Session 壓縮流程：

```typescript
// src/services/compact/compact.ts:387
export async function compactConversation(
  messages: Message[],
  context: ToolUseContext,
  cacheSafeParams: CacheSafeParams,
  suppressFollowUpQuestions: boolean,
  customInstructions?: string,
  isAutoCompact: boolean = false,
): Promise<CompactionResult> {

  // 1. 前處理：移除圖片與大型附件，避免摘要請求本身超出 Token 上限
  const strippedMessages = stripImagesFromMessages(
    stripReinjectedAttachments(messages)
  )

  // 2. 執行 PreCompact hooks（可自訂壓縮策略）
  const hookResult = await executePreCompactHooks({
    trigger: isAutoCompact ? 'auto' : 'manual',
    customInstructions: customInstructions ?? null,
  }, context.abortController.signal)

  // 3. 嘗試使用 Session Memory 直接作為摘要（避免額外 API 呼叫）
  const smResult = await trySessionMemoryCompaction(messages, context)
  if (smResult) return smResult

  // 4. 呼叫模型產生摘要
  // ...（呼叫 claude.ts 產生 summary message）

  // 5. PTL（Prompt Too Long）重試保護
  // 若摘要請求本身也超限，truncateHeadForPTLRetry() 會從前段裁切歷史
}
```

compact 完成後，系統還會重新注入工具能力與附件上下文：

```typescript
// src/services/compact/compact.ts —— compact 後能力回灌
export function buildPostCompactMessages(result: CompactionResult): Message[] {

  // compact 後，模型的 tool schema 與 MCP 工具描述都會被清空
  // 這個函式負責重新建立：
  // 檔案附件 + Plans 清單 + 工具能力宣告

  return [
    ...createPostCompactFileAttachments(result),  // 恢復檔案上下文
    getDeferredToolsDeltaAttachment(result),      // 重新宣告所有工具能力
  ]
}
```

整套 compact 架構包含四種策略：

| 策略                     | 觸發條件                  | 核心檔案                      |
| ---------------------- | --------------------- | ------------------------- |
| 手動 compact             | 使用者執行 `/compact`      | `compact.ts`              |
| 自動 compact             | Token 超過閾值            | `autoCompact.ts`          |
| Session Memory compact | 存在 Session Memory 檔案時 | `sessionMemoryCompact.ts` |
| Micro compact          | 輕量縮減（實驗性）             | `reactiveCompact.ts`      |

---

## 7. 整體架構判斷

| 特徵              | 實作證據                                                                         |
| --------------- | ---------------------------------------------------------------------------- |
| 統一執行核心          | `query()` 非同步產生器，所有執行型態共用                                                    |
| 檔案化 Memory      | Markdown 檔案 + `MEMORY.md` 索引，`truncateEntrypointContent()` 防止越界              |
| 權限系統主幹化         | `Tool.ts` 內建 `checkPermissions`，`buildTool()` 採 fail-closed 預設策略             |
| 多 Agent Runtime | `detectAndGetBackend()` 自動選擇 tmux／iTerm2／in-process 後端                       |
| 長 Session 體系化   | `compactConversation()` + Session Memory + `buildPostCompactMessages()` 能力回灌 |

如果只能用一句話總結：

> **Claude Code 並不是「幫 Claude API 套上一層 CLI 外殼」，而是一套具備獨立 query 核心、檔案化 Memory、主幹式權限系統，以及多 Agent Runtime 的本地 Agent 平台。**

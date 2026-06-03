# 第四章補充：Tool Call 機制實作細節

[返回總目錄](../README.md)

---

## 導讀

第三部分如果只講 memory，其實還不夠完整。

這個專案另一個核心能力，是把「模型發起 tool_use」轉變成一條在工程上可控、可並行、可審計、可回流到下一輪對話的執行鏈。

本章會重點說明：

1. tool 在程式碼中是如何定義的
2. 工具池是如何組裝出來的
3. tool_use 究竟如何執行
4. 權限、Hook、並行調度、tool_result 如何串接
5. query 主迴圈如何把工具結果回流到下一輪模型呼叫

**主要相關原始碼：**

* [`src/Tool.ts`](../src/Tool.ts)
* [`src/tools.ts`](../src/tools.ts)
* [`src/services/tools/toolOrchestration.ts`](../src/services/tools/toolOrchestration.ts)
* [`src/services/tools/StreamingToolExecutor.ts`](../src/services/tools/StreamingToolExecutor.ts)
* [`src/services/tools/toolExecution.ts`](../src/services/tools/toolExecution.ts)
* [`src/query.ts`](../src/query.ts)

> **給新手的提示：**
> 本章會深入 Claude Code 這套 Agent 平台的執行引擎。我們會把原本黑盒化的「大型語言模型工具呼叫」拆解成清楚的流水線，並搭配實際原始碼帶你理解，它是如何被設計成一套嚴謹的系統架構。

---

# 第一節：總鏈路：從 `tool_use` 到 `tool_result`

**相關原始碼：**

* [`src/query.ts`](../src/query.ts)
* [`src/services/tools/toolExecution.ts`](../src/services/tools/toolExecution.ts)

先看完整流程：

```text
模型輸出 assistant message
  │
  ▼ 包含一個或多個 tool_use blocks
  │
query.ts 收集這些 tool_use
  │
  ▼ 選擇 streaming executor 或一般 runTools()
  │
toolOrchestration.ts 依照並行安全性分批
  │
  ▼
toolExecution.ts 對每個 tool_use 逐一執行
     ├─ 1. schema 驗證
     ├─ 2. validateInput
     ├─ 3. pre-tool hooks
     ├─ 4. permission / ask / deny
     ├─ 5. tool.call()
     └─ 6. 產生 tool_result / attachment / progress
  │
  ▼ 將結果標準化為 user-side tool_result messages
  │
下一輪 API 呼叫時把這些結果帶回去（回流 transcript）
```

**最關鍵的一點是：**

tool call 並不是「模型直接呼叫函式」，而是被拆解成多層 Runtime Pipeline。

---

# 第二節：`Tool` 抽象：工具統一協定

**相關原始碼：**

* [`src/Tool.ts`](../src/Tool.ts)

## 2.1 `Tool` 介面包含哪些內容

**真實原始碼**（[`src/Tool.ts:362`](../src/Tool.ts)）：

```typescript
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  aliases?: string[]
  searchHint?: string
  call(
    args: z.infer<Input>,
    context: ToolUseContext,
    canUseTool: CanUseToolFn,
    parentMessage: AssistantMessage,
    onProgress?: ToolCallProgress<P>,
  ): Promise<ToolResult<Output>>
  // ... 其他屬性與方法 ...
}
```

在 `src/Tool.ts` 中，`Tool` 介面遠遠不只有 `call()` 一個函式。

它至少涵蓋以下幾種執行時協定：

* **能力描述**
  `name`、`description()`、`prompt()`、`searchHint`

* **輸入輸出**
  `inputSchema`、`outputSchema`、`mapToolResultToToolResultBlockParam()`

* **安全屬性**
  `isConcurrencySafe()`、`isReadOnly()`、`isDestructive()`、`checkPermissions()`、`preparePermissionMatcher()`

* **語意驗證**
  `validateInput()`

* **UI 呈現**
  `renderToolUseMessage()`、`renderToolResultMessage()`、`renderToolUseRejectedMessage()`、`renderToolUseErrorMessage()`

* **執行控制**
  `interruptBehavior()`、`requiresUserInteraction()`、`backfillObservableInput()`

### 新手解讀

這代表在這套系統中的 Tool 並不是單純的「函式對應表」，而是一種標準化的**執行時協定物件（Runtime Protocol Object）**。

它從程式架構層面強制每個工具開發者思考：

* 並行安全
* 權限控制
* UI 呈現
* 中斷補償
* 使用者互動

---

## 2.2 `buildTool()` 的預設值策略

**真實原始碼**（[`src/Tool.ts:757`](../src/Tool.ts)）：

```typescript
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: (_input?: unknown) => false,
  isReadOnly: (_input?: unknown) => false,
  isDestructive: (_input?: unknown) => false,
  checkPermissions: (
    input: { [key: string]: unknown },
    _ctx?: ToolUseContext,
  ): Promise<PermissionResult> =>
    Promise.resolve({ behavior: 'allow', updatedInput: input }),
  toAutoClassifierInput: (_input?: unknown) => '',
  userFacingName: (_input?: unknown) => '',
}

export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  } as BuiltTool<D>
}
```

所有工具都必須透過 `buildTool()` 建立。

這套預設值策略體現了一種**系統級保守原則（Fail-Closed）**：

* 預設不允許並行（`isConcurrencySafe: false`）
* 預設不是唯讀（`isReadOnly: false`）
* 安全能力必須顯式聲明

### 白話解釋

框架寧可誤擋，也不願放過。

所有新建立的工具都會被預設視為：

* 有風險
* 不可並行
* 可能修改狀態

除非開發者主動聲明安全性。

這能有效避免後續擴充工具時出現安全漏洞。

---

## 2.3 `ToolUseContext` 是執行時上下文總線

`ToolUseContext` 內部掛載了大量執行時狀態：

* 當前工具池與權限上下文
* app state 與 MCP clients / resources
* 檔案快取
* abortController
* 當前 message transcript

這代表工具執行並不只是單純參數傳遞，而是深度依賴整個會話執行環境。

---

# 第三節：工具池是如何組裝的

**相關原始碼：**

* [`src/tools.ts`](../src/tools.ts)

## 3.1 `getAllBaseTools()` 是內建工具總表

**真實原始碼**（[`src/tools.ts:193`](../src/tools.ts)）：

```typescript
export function getAllBaseTools(): Tools {
  return [
    AgentTool,
    TaskOutputTool,
    BashTool,
    ...
    FileEditTool,
    WebFetchTool,
    ...(isEnvTruthy(process.env.ENABLE_LSP_TOOL) ? [LSPTool] : []),
    ...(isWorktreeModeEnabled() ? [EnterWorktreeTool, ExitWorktreeTool] : []),
    ...(isToolSearchEnabledOptimistic() ? [ToolSearchTool] : []),
  ]
}
```

這份列表中可以看到幾種類型：

* 永遠存在的基礎工具
  例如：`BashTool`、`FileEditTool`

* Feature Flag 或環境變數控制的工具
  例如：`LSPTool`、`WorkflowTool`

* Anthropic 內部專用工具
  例如：`ConfigTool`

### 結論

整個系統的工具是透過條件式動態載入組裝出來的。

---

## 3.2 `assembleToolPool()`：原生工具與 MCP 的融合點

**真實原始碼**（[`src/tools.ts:345`](../src/tools.ts)）：

```typescript
export function assembleToolPool(
  permissionContext: ToolPermissionContext,
  mcpTools: Tools,
): Tools {
  const builtInTools = getTools(permissionContext)

  const allowedMcpTools = filterToolsByDenyRules(
    mcpTools,
    permissionContext,
  )

  const byName = (a: Tool, b: Tool) => a.name.localeCompare(b.name)

  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

### 新手解讀

MCP 工具在這裡是被當成「同級公民」直接注入系統。

系統透過：

* `uniqBy`
* 內建工具優先排序

來保證：

即使外部 MCP Server 提供了一個與 `BashTool` 同名的惡意工具，也會被內建工具覆蓋與攔截。

---

# 第四節：調度層：並行不是預設開啟

**相關原始碼：**

* [`src/services/tools/toolOrchestration.ts`](../src/services/tools/toolOrchestration.ts)

## 4.1 `partitionToolCalls()` 如何分組

`runTools()` 執行多個 `tool_use` 時，不是一次全部丟出去執行。

而是依照工具宣告的安全性分批。

```typescript
function partitionToolCalls(
  toolUses: ToolUseBlock[],
  context: ToolUseContext,
): ToolUseBatch[] {

  const batches: ToolUseBatch[] = [];
  let currentConcurrentBatch: ToolUseBlock[] = [];

  for (const toolUse of toolUses) {

    const tool = findToolByName(context.tools, toolUse.name);

    const isSafe = tool?.isConcurrencySafe(toolUse.input);

    if (isSafe) {

      currentConcurrentBatch.push(toolUse);

    } else {

      if (currentConcurrentBatch.length > 0) {
        batches.push({
          type: 'concurrent',
          tools: currentConcurrentBatch
        });

        currentConcurrentBatch = [];
      }

      batches.push({
        type: 'sequential',
        tools: [toolUse]
      });
    }
  }

  if (currentConcurrentBatch.length > 0) {
    batches.push({
      type: 'concurrent',
      tools: currentConcurrentBatch
    });
  }

  return batches;
}
```

### 範例

如果 LLM 回傳：

```text
[A(Read), B(Read), C(Write), D(Read)]
```

由於 Write 會修改狀態，因此會被切成：

1. `[A, B]` 並行
2. `[C]` 串行
3. `[D]` 獨占執行

---

## 4.2 延後套用 `contextModifier`

對於並行批次，工具回傳的 `contextModifier` 不會立刻生效。

而是等整批執行完成後再依序套用。

這能避免：

* 並行讀取
* 共享狀態覆寫
* race condition

造成上下文污染。

---

# 第五節：Streaming Tool Executor：邊收邊執行

**相關原始碼：**

* [`src/services/tools/StreamingToolExecutor.ts`](../src/services/tools/StreamingToolExecutor.ts)

在高速串流場景中，系統不會等 Assistant 回覆完整輸出後才開始執行工具。

相反地，它會透過狀態機追蹤工具生命週期：

```text
queued
  ↓
executing
  ↓
completed
  ↓
yielded
```

### 執行特性

1. 並行安全工具一旦通過 Zod schema 驗證，立即啟動
2. 不安全工具進入等待佇列
3. 若某工具發生錯誤，可中止其他兄弟任務並提早回報模型

---

# 第六節：`runToolUse()`：真正的執行主幹

**相關原始碼：**

* [`src/services/tools/toolExecution.ts`](../src/services/tools/toolExecution.ts)
* [`src/services/tools/toolHooks.ts`](../src/services/tools/toolHooks.ts)

## 6.1 執行流程拆解

工具執行過程相當嚴格。

### 第一步：Zod schema 驗證

```typescript
tool.inputSchema.safeParse(...)
```

用來強制驗證輸入格式。

若失敗，不會直接終止系統，而是把錯誤回傳給 LLM 修正後重試。

---

### 第二步：語意驗證

```typescript
validateInput()
```

即使 Schema 正確，也要驗證語意是否合法。

例如：

* 新舊內容是否相同
* 是否觸碰黑名單路徑
* 是否修改敏感檔案

---

### 第三步：Backfill 隱式依賴

系統會自動補入：

* `expandPath()`
* 其他執行時依賴

供後續安全審查使用。

---

## 6.2 PreToolUse Hooks 與權限系統

**真實原始碼**（[`src/services/tools/toolHooks.ts:435`](../src/services/tools/toolHooks.ts)）：

```typescript
export async function* runPreToolUseHooks(
  tool: Tool,
  toolUseID: string,
  input: { [key: string]: unknown },
): AsyncGenerator<
  HookProgress |
  MessageUpdateLazy |
  StopHookInfo,
  void
> {

}
```

PreToolUse Hooks 大幅提升了框架的動態能力。

系統的權限判定：

```text
allow | deny | ask
```

都會在這裡完成。

若被攔截：

* 不會真的執行 tool.call()
* 會直接生成錯誤 UI 卡片回傳

---

## 6.3 最終呼叫 `tool.call()`

```typescript
try {

  const result = await tool.call(
    callInput,
    enrichedToolUseContext,
    canUseTool,
    assistantMessage,
    onProgress
  );

  processToolResultBlock(result);

} catch (error) {

  yield generateErrorResult(
    error,
    toolUse.id
  );
}
```

只有通過：

* schema 驗證
* semantic validation
* hooks
* permission

之後，才會真正執行 `tool.call()`。

---

# 第七節：Query 主迴圈如何接住工具結果

**相關原始碼：**

* [`src/query.ts`](../src/query.ts)

工具結果回流有兩個方向：

## 面向 UI

使用者立即看到：

* progress
* result
* reject
* error

---

## 面向模型

下一輪模型請求會收到：

```text
tool_result
```

這整個流程依賴：

```typescript
normalizeMessagesForAPI()
```

它會把：

* 富文本
* 本地圖片
* 除錯 metadata

整理成標準 API 可接受格式，再回傳給模型。

---

# 第八節：案例解析：`FileEditTool`

**相關原始碼：**

* [`src/tools/FileEditTool/FileEditTool.ts`](../src/tools/FileEditTool/FileEditTool.ts)

`FileEditTool` 幾乎涵蓋了整套工具系統所有能力。

其內部包含：

* UNC 檔案鎖驗證
* 超大檔案保護
* Secret Key 偵測
* did you mean...? 錯誤修正提示

### 分析結論

「編輯檔案」並不是簡單的字串取代。

它本質上是一套具備：

* 安全治理
* 防抖控制
* 智能補償

能力的自治系統。

---

# 第九節：案例解析：`AskUserQuestionTool`

**相關原始碼：**

* [`src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx`](../src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx)

這個工具揭示了一件很重要的事：

## Tool 不一定是後端程式操作

它設定了：

```typescript
shouldDefer = true
requiresUserInteraction = true
isReadOnly = true
```

### 白話解釋

當模型想向人類提問時：

那並不是什麼特殊內建能力。

而是：

* 被包裝成 Tool
* 透過 Tool Pipeline 執行
* 再把使用者輸入回流給模型

也就是說：

Tool Pipeline 本質上是一條「雙向互動隧道」。

---

# 第十節：機制設計特點總結

透過前面的原始碼分析，可以整理出三個核心特點：

---

## 1. Pipeline 代理模式

工具呼叫被多層 Pipeline 包裝。

因此具備：

* 前置攔截
* 權限驗證
* 語意補償
* 錯誤容災

等非功能性能力。

---

## 2. Transcript 是唯一真相

所有：

* JS 執行狀態
* Tool Result
* Hook 資訊

最終都會被轉換成 Transcript 對話流。

模型只相信 Transcript。

---

## 3. 安全性從底層內建

從 `buildTool()` 開始：

* 並行限制
* 權限控制
* 只讀約束

就已經被內建進系統。

而不是事後補強。

---

# 本章總結

如果要用兩句話總結 Claude Code 的本地能力架構：

* **Memory** 負責長期記憶與跨會話角色一致性（靜態知識庫）
* **Tool Pipeline** 則負責具備安全邊界、錯誤容災與執行控制的動態行為（動態四肢）

正是這兩者，再加上 `query.ts` 的主迴圈調度機制，才讓這套 CLI 真正演化成完整成熟的 AI Agent 平台。

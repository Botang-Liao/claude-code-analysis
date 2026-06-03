# 第四章：Agent Memory 機制是怎麼做的

[返回總目錄](../README.md)

## 1. 本章導讀

這一章不再只談「memory 有哪些種類」，而是把實作鏈路拆開講清楚：

1. memory 到底存在哪裡
2. 什麼時候寫入
3. 什麼時候被召回
4. Agent Memory 和 Auto / Session / Team Memory 的邊界是什麼
5. agent 真正執行時，是怎麼把 memory 接到 prompt、tools、snapshot 和 UI 上的

本章主要依據這些實作：

* [`src/memdir/memdir.ts`](../src/memdir/memdir.ts)
* [`src/memdir/paths.ts`](../src/memdir/paths.ts)
* [`src/memdir/findRelevantMemories.ts`](../src/memdir/findRelevantMemories.ts)
* [`src/services/SessionMemory/sessionMemory.ts`](../src/services/SessionMemory/sessionMemory.ts)
* [`src/services/SessionMemory/sessionMemoryUtils.ts`](../src/services/SessionMemory/sessionMemoryUtils.ts)
* [`src/tools/AgentTool/agentMemory.ts`](../src/tools/AgentTool/agentMemory.ts)
* [`src/tools/AgentTool/loadAgentsDir.ts`](../src/tools/AgentTool/loadAgentsDir.ts)
* [`src/tools/AgentTool/agentMemorySnapshot.ts`](../src/tools/AgentTool/agentMemorySnapshot.ts)
* [`src/components/memory/MemoryFileSelector.tsx`](../src/components/memory/MemoryFileSelector.tsx)

先講結論：

這個專案沒有把 memory 做成單一資料庫，也沒有做成隱藏的內部 KV 儲存，而是做成「多層檔案化記憶系統」。其中 Agent Memory 只是其中一層，但它和 agent 定義、agent prompt、agent 工具權限、snapshot 初始化、UI 檔案選擇器都耦合在一起，所以它不是一個附屬功能，而是 agent runtime 的組成部分。

總圖如下：

```text
會話 transcript / 當前 query
  ├─> Auto Memory 擷取
  │     ├─> MEMORY.md 索引
  │     ├─> topic memories/*.md
  │     └─> relevant recall 選出少量檔案回灌本輪上下文
  │
  ├─> Session Memory
  │     └─> 當前會話摘要 markdown
  │
  ├─> Agent Memory
  │     ├─> user scope
  │     ├─> project scope
  │     └─> local scope
  │          └─> 在 agent system prompt 中直接注入
  │
  └─> Team Memory
        └─> 團隊同步的共享記憶

另外還有：
  └─> Agent Memory Snapshot
        ├─> 初始化本地 agent memory
        └─> 提示本地記憶有新版 snapshot 可同步
```

## 2. 整體設計：為什麼它不是單一資料庫

相關實作：

* [`src/memdir/memdir.ts`](../src/memdir/memdir.ts)
* [`src/memdir/paths.ts`](../src/memdir/paths.ts)

這套 memory 設計，核心不是「把內容記住」，而是「把不同生命週期、不同作用域、不同可見性的內容分開保存」。

從實作上看，至少分成四層：

1. `Auto Memory`
   面向整個使用者和專案協作過程的長期記憶，存放在統一 memory 目錄中。
2. `Session Memory`
   面向當前會話的摘要檔案，目標是輔助 compact 和長會話持續執行。
3. `Agent Memory`
   面向某個 agent 類型的持久記憶，和 agent 定義直接綁定。
4. `Team Memory`
   面向團隊共享的 repo 層級知識同步。

它們沒有被硬塞進同一套 schema，而是各自有獨立目錄、獨立 prompt、獨立更新策略。

這帶來三個直接好處：

* 透明：使用者可以直接打開目錄看 markdown 檔案
* 可治理：不同 memory 可以單獨開關、單獨同步、單獨約束
* 可組合：Auto / Session / Agent / Team Memory 可以同時存在，但職責不同

## 3. 底層儲存模型：資料夾 + `MEMORY.md` 索引

相關實作：

* [`src/memdir/memdir.ts`](../src/memdir/memdir.ts)

### 3.1 基本約定

memory 的最底層是目錄，不是資料庫。

在 [`src/memdir/memdir.ts`](../src/memdir/memdir.ts) 裡可以看到幾個關鍵常數：

* `ENTRYPOINT_NAME = 'MEMORY.md'`
* `MAX_ENTRYPOINT_LINES = 200`
* `MAX_ENTRYPOINT_BYTES = 25_000`

這說明系統把 `MEMORY.md` 當成入口索引檔，而不是正文儲存檔。

設計意圖很明確：

* 每條 memory 應該單獨寫成一個 markdown 檔案
* `MEMORY.md` 只維護索引連結和一行描述
* agent / model 在 prompt 裡預設只保證看到 `MEMORY.md`
* 需要更細節時，再去讀具體 memory 檔案

這比「把所有記憶堆在一個大檔案裡」更穩，因為大檔案很容易造成：

* prompt 爆炸
* 更新衝突
* 歷史垃圾無法治理
* 單條錯誤記憶污染整份上下文

### 3.2 `buildMemoryLines()` 給模型的真實約束

**真實原始碼**（[`src/memdir/memdir.ts:199`](../src/memdir/memdir.ts)）：

```typescript
export function buildMemoryLines(
  displayName: string,
  memoryDir: string,
  extraGuidelines?: string[],
  skipIndex = false,
): string[] {
  const lines: string[] = [
    `# ${displayName}`,
    '',
    // DIR_EXISTS_GUIDANCE = "This directory already exists - write to it directly..."
    // 避免模型浪費一輪對話去 ls/mkdir 確認目錄
    `You have a persistent, file-based memory system at ${"`"}${memoryDir}${"`"}. ${DIR_EXISTS_GUIDANCE}`,
    '',
    ...TYPES_SECTION_INDIVIDUAL,    // 記憶類型分類
    ...WHAT_NOT_TO_SAVE_SECTION,    // 禁止保存的內容（可從程式碼推導的、重複的）
    '',
    ...howToSave,   // 雙步驟：先寫 topic 檔案，再在 MEMORY.md 新增索引行
    '',
    ...(extraGuidelines ?? []),     // agent 專屬額外規則（scope 說明等）
  ]
  lines.push(...buildSearchingPastContextSection(memoryDir))
  return lines
}
```

模型被要求像維護小型知識庫一樣操作 memory 目錄：獨立檔案儲存每條記憶、維護索引、更新過時記憶、避免重複。

### 3.3 `buildMemoryPrompt()` 如何組裝上下文

**真實原始碼**（[`src/memdir/memdir.ts:272`](../src/memdir/memdir.ts)）：

```typescript
export function buildMemoryPrompt(params: {
  displayName: string
  memoryDir:   string
  extraGuidelines?: string[]
}): string {
  const entrypoint = params.memoryDir + ENTRYPOINT_NAME  // <dir>/MEMORY.md

  // 同步讀取（某些呼叫來自 React render 路徑，不能 await）
  let entrypointContent = ''
  try {
    entrypointContent = fs.readFileSync(entrypoint, { encoding: 'utf-8' })
  } catch { /* 檔案不存在時靜默忽略 */ }

  const lines = buildMemoryLines(params.displayName, params.memoryDir, params.extraGuidelines)

  if (entrypointContent.trim()) {
    const t = truncateEntrypointContent(entrypointContent)  // 硬截斷保護
    logMemoryDirCounts(params.memoryDir, {
      content_length: t.byteCount, line_count: t.lineCount,
      was_truncated:  t.wasLineTruncated,
      // 類型標註，防止 PII 誤上報
      memory_type: memoryType as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS,
    })
    lines.push(`## ${ENTRYPOINT_NAME}`, '', t.content)
  } else {
    lines.push(
      `## ${ENTRYPOINT_NAME}`, '',
      `Your ${ENTRYPOINT_NAME} is currently empty. When you save new memories, they will appear here.`,
    )
  }
  return lines.join('\n')
}
```

**兩個關鍵實作細節**：

1. **同步讀取**：`getSystemPrompt()` 存在於同步呼叫路徑，不能使用 `await`
2. **硬截斷保護**：`truncateEntrypointContent()` 將 MEMORY.md 限制在 200 行 / 25KB，防止 prompt 爆炸

## 4. Auto Memory：通用持久記憶層

相關實作：

* [`src/memdir/paths.ts`](../src/memdir/paths.ts)
* [`src/memdir/memdir.ts`](../src/memdir/memdir.ts)
* [`src/services/extractMemories/extractMemories.ts`](../src/services/extractMemories/extractMemories.ts)

### 4.1 儲存位置

Auto Memory 的目錄不是寫死的，而是透過 [`src/memdir/paths.ts`](../src/memdir/paths.ts) 計算出來。

大致規則如下：

```text
優先順序從高到低：

1. CLAUDE_COWORK_MEMORY_PATH_OVERRIDE
2. settings.json 中可信來源的 autoMemoryDirectory
3. <memoryBase>/projects/<sanitized-git-root>/memory/

其中 memoryBase =
  - CLAUDE_CODE_REMOTE_MEMORY_DIR
  - 否則 ~/.claude
```

這說明 Auto Memory 從一開始就相容三類部署型態：

* 本地預設安裝
* 設定檔自訂目錄
* remote / cowork 這類帶掛載磁碟的環境

### 4.2 開關控制

`isAutoMemoryEnabled()` 的優先順序也很工程化：

1. `CLAUDE_CODE_DISABLE_AUTO_MEMORY`
2. `CLAUDE_CODE_SIMPLE`
3. remote 模式但沒有持久目錄時關閉
4. `settings.autoMemoryEnabled`
5. 預設開啟

所以 Agent Memory 雖然是單獨目錄，但是否啟用，其實複用了 Auto Memory 的總開關邏輯。

### 4.3 寫入方式

Auto Memory 的更新不是靠當前主執行緒 agent 每次都手動完成，而是可以由背景擷取流程補齊。

它的目標是把長期有效的資訊沉澱成 durable memories，例如：

* 使用者長期偏好
* 專案外部上下文
* 非程式碼內生知識
* 需要跨會話延續的協作約束

這一層是「全域持久記憶基座」，而 Agent Memory 更像「某個 agent 的專屬長期記憶」。

## 5. Relevant Memory Recall：不是全塞 prompt，而是做選擇

相關實作：

* [`src/memdir/findRelevantMemories.ts`](../src/memdir/findRelevantMemories.ts)

很多系統一旦有 memory，就會把所有歷史記憶都塞進 prompt。這個專案不是這樣做的。

`findRelevantMemories()` 的工作方式是：

```text
memoryDir
  -> scanMemoryFiles() 掃描檔案標頭
  -> 過濾掉 alreadySurfaced 的檔案
  -> formatMemoryManifest() 產生「檔名 + 描述」清單
  -> sideQuery(...) 呼叫一個輕量模型做選擇
  -> 最多選 5 個 memory 檔案
  -> 回傳絕對路徑和 mtimeMs
```

實作上有幾個細節很值得注意：

* 被選的是檔名，不是整段正文
* 選擇器只看 header / manifest，不先把所有正文塞進去
* `MEMORY.md` 本身不在這裡選，因為它已經單獨注入 system prompt
* `recentTools` 會影響選擇，避免當前正活躍使用的工具文件被重複召回
* `alreadySurfaced` 會過濾之前已展示過的 memory，避免每輪都選同一批檔案

所以這一層其實是「輕量檢索器」，而不是「全文向量資料庫」。

## 6. Session Memory：當前會話摘要層

相關實作：

* [`src/services/SessionMemory/sessionMemory.ts`](../src/services/SessionMemory/sessionMemory.ts)
* [`src/services/SessionMemory/sessionMemoryUtils.ts`](../src/services/SessionMemory/sessionMemoryUtils.ts)

Session Memory 不是 Agent Memory，但它非常重要，因為它說明作者把「當前會話摘要」和「長期 agent 記憶」分開了。

### 6.1 觸發門檻

預設門檻在 [`src/services/SessionMemory/sessionMemoryUtils.ts`](../src/services/SessionMemory/sessionMemoryUtils.ts) 中寫得很明確：

* `minimumMessageTokensToInit = 10000`
* `minimumTokensBetweenUpdate = 5000`
* `toolCallsBetweenUpdates = 3`

含義是：

* 會話沒長到一定程度，不啟用 Session Memory
* 即便已經啟用，也不會每輪都更新
* 工具呼叫次數和 token 增長都要參與判斷

### 6.2 何時認為「值得擷取」

**真實原始碼**（[`src/services/SessionMemory/sessionMemory.ts:134`](../src/services/SessionMemory/sessionMemory.ts)）：

```typescript
export function shouldExtractMemory(messages: Message[]): boolean {
  const currentTokenCount = tokenCountWithEstimation(messages)

  if (!isSessionMemoryInitialized()) {
    if (!hasMetInitializationThreshold(currentTokenCount)) return false
    markSessionMemoryInitialized()
  }

  const hasMetTokenThreshold    = hasMetUpdateThreshold(currentTokenCount)
  const hasMetToolCallThreshold =
    countToolCallsSince(messages, lastMemoryMessageUuid) >= getToolCallsBetweenUpdates()
  const hasToolCallsInLastTurn  = hasToolCallsInLastAssistantTurn(messages)

  // token 門檻始終必要；在自然斷點（無 tool_use）或雙門檻都滿足時才觸發
  const shouldExtract =
    (hasMetTokenThreshold && hasMetToolCallThreshold) ||
    (hasMetTokenThreshold && !hasToolCallsInLastTurn)

  if (shouldExtract) {
    lastMemoryMessageUuid = messages[messages.length - 1]?.uuid
    return true
  }
  return false
}
```

`!hasToolCallsInLastTurn` 尋找自然斷點，防止在 tool_use 鏈中間截斷，產生孤立摘要。

### 6.3 儲存與權限

Session Memory 檔案以嚴格權限建立（[`src/services/SessionMemory/sessionMemory.ts:183`](../src/services/SessionMemory/sessionMemory.ts)）：

```typescript
async function setupSessionMemoryFile(ctx) {
  const sessionMemoryDir = getSessionMemoryDir()
  await fs.mkdir(sessionMemoryDir, { mode: 0o700 })  // 目錄：只有擁有者可讀寫執行

  const memoryPath = getSessionMemoryPath()
  await writeFile(memoryPath, '', {
    mode: 0o600,   // 檔案：只有擁有者可讀寫
    flag: 'wx',    // O_CREAT|O_EXCL：檔案不存在時才建立，防止覆蓋既有記憶
  })
}
```

`0o700` + `0o600` 說明 Session Memory 被視為敏感本地狀態，而不是普通快取檔案。

### 6.4 更新方式：背景 forked subagent

排程鏈路：

```text
主會話 shouldExtractMemory() == true
  -> registerPostSamplingHook 觸發
  -> setupSessionMemoryFile()            // 建立 0o600 檔案，目錄 0o700
  -> buildSessionMemoryUpdatePrompt()    // 建構摘要指令
  -> runForkedAgent({ canUseTool: createMemoryFileCanUseTool(memoryPath) })
```

**`createMemoryFileCanUseTool()` 真實原始碼**（[`src/services/SessionMemory/sessionMemory.ts:460`](../src/services/SessionMemory/sessionMemory.ts)）：

```typescript
export function createMemoryFileCanUseTool(memoryPath: string): CanUseToolFn {
  return async (tool: Tool, input: unknown) => {
    if (
      tool.name === FILE_EDIT_TOOL_NAME &&
      typeof input === 'object' && input !== null &&
      'file_path' in input &&
      typeof input.file_path === 'string' &&
      input.file_path === memoryPath    // 精確路徑比對，不允許路徑穿越
    ) {
      return { behavior: 'allow' as const, updatedInput: input }
    }
    return {
      behavior: 'deny' as const,
      message: `only ${FILE_EDIT_TOOL_NAME} on ${memoryPath} is allowed`,
      decisionReason: { type: 'other', reason: `only ${FILE_EDIT_TOOL_NAME} on ${memoryPath} is allowed` },
    }
  }
}
```

Session Memory 擷取 subagent 是嚴格沙箱化的摘要代理：只有 `FileEditTool`，且只能操作精確路徑，連 `FileReadTool` 和 `FileWriteTool` 都被 deny。

## 7. Agent Memory：真正和 agent 綁定的持久記憶

相關實作：

* [`src/tools/AgentTool/agentMemory.ts`](../src/tools/AgentTool/agentMemory.ts)
* [`src/tools/AgentTool/loadAgentsDir.ts`](../src/tools/AgentTool/loadAgentsDir.ts)
* [`src/tools/AgentTool/agentMemorySnapshot.ts`](../src/tools/AgentTool/agentMemorySnapshot.ts)
* [`src/components/memory/MemoryFileSelector.tsx`](../src/components/memory/MemoryFileSelector.tsx)

這一節是本章重點。

### 7.1 Agent Memory 的定位

Agent Memory 和 Auto Memory 的差別在於：

* Auto Memory 是「使用者 / 專案維度」的長期記憶
* Agent Memory 是「某種 agent 類型」的長期記憶

也就是說，它不是「當前會話記住什麼」，而是「這個 agent 以後應該長期知道什麼」。

這使得 agent 不再只是靜態 prompt 範本，而是：

```text
agent =
  靜態角色 prompt
  + memory scope
  + memory 目錄
  + 可寫 memory tools
  + snapshot 初始化能力
```

### 7.2 三種 scope

在 [`src/tools/AgentTool/agentMemory.ts`](../src/tools/AgentTool/agentMemory.ts) 中，`AgentMemoryScope` 明確只有三種：

* `user`
* `project`
* `local`

含義分別是：

* `user`
  跨專案複用的 agent 長期記憶
* `project`
  當前專案內共享的 agent 記憶
* `local`
  當前專案、當前機器或當前掛載環境的本地 agent 記憶

### 7.3 真實目錄配置

`getAgentMemoryDir(agentType, scope)` 的目錄解析規則很清楚：

```text
user:
  <memoryBase>/agent-memory/<agentType>/

project:
  <cwd>/.claude/agent-memory/<agentType>/

local:
  預設:
    <cwd>/.claude/agent-memory-local/<agentType>/
  若設定 CLAUDE_CODE_REMOTE_MEMORY_DIR:
    <remoteMemoryDir>/projects/<sanitized-git-root>/agent-memory-local/<agentType>/
```

其中還有兩個實作細節：

1. `agentType` 會先做路徑清洗
   `:` 會被替換成 `-`，因為外掛命名空間可能長成 `my-plugin:my-agent`，但這在某些平台上不是安全檔名。
2. `local` scope 在 remote 環境下並不是真的「只在本地磁碟」
   它會重定位到遠端 memory mount 的 project namespace 中。

### 7.4 為什麼要做 `isAgentMemoryPath()`

`isAgentMemoryPath()` 會把候選路徑 normalize 後，再判斷它是否屬於三類 agent memory 目錄之一。

這不是一個普通 util，它背後的意義是：

* 防止 `..` 這類路徑穿越繞過 memory 邊界判斷
* 讓權限系統知道「這是 agent memory 檔案」
* 讓 UI 或工具層能做特殊處理

也就是說，Agent Memory 在系統裡不是「普通資料夾」，而是被識別為一種特殊儲存邊界。

### 7.5 Agent Memory 的入口檔案

`getAgentMemoryEntrypoint()` 直接回傳：

```text
<agent-memory-dir>/MEMORY.md
```

這說明 Agent Memory 沒有獨立於 memdir 體系的新協議，它是直接複用整個 memory 檔案系統設計的。

也就是說，Agent Memory 不是另起爐灶，而是：

* 目錄結構沿用 memdir
* prompt 建構沿用 `buildMemoryPrompt()`
* 記憶治理規則也沿用 typed memory instructions

### 7.6 agent 定義裡如何宣告 memory

agent 定義載入邏輯在 [`src/tools/AgentTool/loadAgentsDir.ts`](../src/tools/AgentTool/loadAgentsDir.ts)。

無論是 JSON agent 還是 Markdown agent，只要定義裡帶了 `memory` 欄位，系統都會做兩件事：

1. 自動把 memory prompt 接到 agent system prompt 後面
2. 自動把 `Write / Edit / Read` 三個檔案工具注入到 agent 的工具列表裡

這兩步缺一不可。

如果只注入 prompt，不注入檔案工具，agent 看得到規則卻沒辦法落盤。
如果只注入檔案工具，不注入 prompt，agent 有寫入權限卻不知道 memory 的目錄和治理方式。

### 7.7 `getSystemPrompt()` 如何接上 Agent Memory

在 `parseAgentFromJson()` 和 `parseAgentFromMarkdown()` 兩條路徑裡，都有這樣的邏輯：

```text
if (isAutoMemoryEnabled() && parsed.memory) {
  return systemPrompt + '\n\n' + loadAgentMemoryPrompt(agentType, parsed.memory)
}
```

所以 Agent Memory 的注入時機很早：

* 不是 agent 執行中動態附加
* 不是工具呼叫後再補
* 而是在建構 agent system prompt 時直接固定進去

這意味著 agent 從第一輪開始就知道：

* 自己的 memory 目錄在哪裡
* 該怎麼寫 memory
* `MEMORY.md` 當前有哪些索引

### 7.8 `loadAgentMemoryPrompt()` 做了什麼

`loadAgentMemoryPrompt(agentType, scope)` 這一層又做了幾件非常關鍵的事：

```text
loadAgentMemoryPrompt()
  -> 根據 scope 產生 scopeNote
  -> 算出 memoryDir
  -> fire-and-forget ensureMemoryDirExists(memoryDir)
  -> buildMemoryPrompt({
       displayName: 'Persistent Agent Memory',
       memoryDir,
       extraGuidelines: [scopeNote, ...可能的環境附加規則]
     })
```

這幾點分別對應不同意圖：

* `scopeNote`
  告訴 agent：user scope 要寫得更通用，project scope 要面向專案，local scope 要面向當前機器 / 工作區。
* `ensureMemoryDirExists(memoryDir)`
  prompt 建構時就提前 mkdir，但不阻塞主路徑。
* `buildMemoryPrompt(...)`
  讓 Agent Memory 複用整套 memdir 規則，而不是另寫一套 prompt。
* `CLAUDE_COWORK_MEMORY_EXTRA_GUIDELINES`
  允許在 cowork 場景額外附加記憶規則。

### 7.9 為什麼目錄建立是 fire-and-forget

註解裡明確解釋了原因：

* 這段邏輯執行在同步 `getSystemPrompt()` callback 中
* 某些呼叫場景來自 React render 路徑
* 因此這裡不能非同步阻塞

於是作者採取了很務實的做法：

* 先非同步建立目錄
* 即便目錄還沒建好，後面的 `FileWriteTool` 自己也會補 mkdir

這就是典型的工程取捨：不為了「理論上更完美」而破壞 prompt 建構路徑的同步性。

### 7.10 Agent Memory 的寫入能力是怎麼給到 agent 的

`loadAgentsDir.ts` 中有一條非常關鍵的自動注入邏輯：

```text
如果 memory 開啟，且 auto memory 開啟：
  強制把以下工具加入 agent tools：
    - FileWriteTool
    - FileEditTool
    - FileReadTool
```

這意味著宣告了 memory 的 agent，天然獲得一套最小閉環：

```text
讀索引      -> FileReadTool
新建記憶    -> FileWriteTool
更新記憶    -> FileEditTool
```

從這裡也能看出作者的設計立場：

* Agent Memory 不是給「系統背景」偷偷維護的
* 而是讓 agent 自己顯式讀寫 markdown 檔案

### 7.11 Agent Memory 的典型使用流程

把上面這些機制串起來，實際執行鏈路大概是：

```text
載入 agent 定義
  -> agent.memory = user / project / local
  -> 自動補 FileRead / FileWrite / FileEdit
  -> getSystemPrompt() 追加 Agent Memory prompt

spawn agent
  -> prompt 中已經包含:
       1. memory 使用規則
       2. memory 目錄位置
       3. 當前 MEMORY.md 索引內容

agent 工作中發現需要記住的資訊
  -> 先讀 MEMORY.md 或既有 memory 檔案
  -> 新增或更新某條 memory
  -> 再維護 MEMORY.md 索引

後續再次呼叫同一 agent
  -> 再次讀取同一目錄的 MEMORY.md
  -> 取得上次沉澱下來的長期記憶
```

這說明 Agent Memory 的「應用」不是檢索外掛，而是直接改變 agent 下一次的 system prompt 起點。

### 7.12 Agent Memory Snapshot：把記憶當成可分發資產

這一塊是本章裡最有意思的實作之一。

在 [`src/tools/AgentTool/agentMemorySnapshot.ts`](../src/tools/AgentTool/agentMemorySnapshot.ts) 中，snapshot 目錄固定在：

```text
<cwd>/.claude/agent-memory-snapshots/<agentType>/
```

其中關鍵檔案有兩個：

* `snapshot.json`
  記錄 snapshot 的 `updatedAt`
* `.snapshot-synced.json`
  記錄本地當前是從哪個 snapshot 時間點同步過來的

### 7.13 snapshot 的三種狀態

`checkAgentMemorySnapshot()` 只會回傳三種動作：

* `none`
* `initialize`
* `prompt-update`

判定邏輯可以概括成：

```text
如果專案裡沒有 snapshot.json:
  -> none

如果本地 agent memory 目錄裡沒有任何 .md 檔案:
  -> initialize

如果本地已有 memory，但：
  - 沒有 .snapshot-synced.json
  - 或 snapshot.updatedAt > syncedFrom
  -> prompt-update

否則:
  -> none
```

這說明 snapshot 不是每次無腦覆蓋，而是區分：

* 首次初始化
* 有新版可提示更新
* 已同步無須處理

### 7.14 snapshot 如何初始化本地記憶

`initializeFromSnapshot()` 的邏輯很直接：

```text
snapshot 目錄
  -> 複製除 snapshot.json 之外的檔案
  -> 寫入本地 agent memory 目錄
  -> 保存 .snapshot-synced.json
```

而 `replaceFromSnapshot()` 會更激進：

```text
本地 agent memory 目錄
  -> 先刪除既有 .md 檔案
  -> 再複製 snapshot
  -> 再寫 synced metadata
```

還提供了 `markSnapshotSynced()`：

* 不改正文
* 只更新同步 metadata

這通常用於「我知道有新版，但我現在接受當前版本狀態」的場景。

### 7.15 snapshot 何時被檢查

snapshot 檢查邏輯在 [`src/tools/AgentTool/loadAgentsDir.ts`](../src/tools/AgentTool/loadAgentsDir.ts)。

要滿足幾個條件才會觸發：

* `feature('AGENT_MEMORY_SNAPSHOT')`
* `isAutoMemoryEnabled()`
* agent 是 custom agent
* 並且當前實作裡只對 `memory === 'user'` 的 agent 執行初始化檢查

最後這一點很關鍵：目前 snapshot 機制主要是給 user-scope 的 agent memory 做初始化和升級提示，不是對所有 scope 一視同仁。

### 7.16 為什麼 snapshot 很重要

因為它把 agent memory 從「執行時副產物」提升成了「可分發的角色資產」。

也就是說，一個專案可以不只定義 agent 的 prompt，還能一起下發：

* 這個 agent 的初始記憶結構
* 這個 agent 已經累積好的協作經驗
* 這個 agent 的更新版本

這比單純 shipping 一個 `prompt.md` 更強，因為它允許專案把 agent 逐步養成熟。

### 7.17 Agent Memory 在 UI 裡是可見的

[`src/components/memory/MemoryFileSelector.tsx`](../src/components/memory/MemoryFileSelector.tsx) 會把 agent memory 目錄暴露給 UI。

這說明 Agent Memory 不是只給內部邏輯用的隱式儲存，而是使用者側可瀏覽、可打開的檔案系統物件。

這和很多「模型有記憶，但使用者看不見」產品的思路完全不同。

## 8. Team Memory：共享而不是個人私有

相關實作：

* [`src/services/teamMemorySync/index.ts`](../src/services/teamMemorySync/index.ts)
* [`src/services/teamMemorySync/watcher.ts`](../src/services/teamMemorySync/watcher.ts)
* [`src/memdir/teamMemPaths.ts`](../src/memdir/teamMemPaths.ts)

Team Memory 是另一個維度：它不圍繞單一 agent，而是圍繞團隊共享知識。

從實作看，它不是簡單共享目錄，而是帶有：

* pull / push
* watcher
* checksum
* optimistic locking
* path validation
* secret scanning

所以 Team Memory 的目標不是「幫一個 agent 記住事」，而是「把 repo 層級知識做成一套受控同步的團隊知識層」。

## 9. Agent Memory 與其他 memory 的分工

把幾層 memory 放在一起看，職責邊界就更清楚了：

```text
Auto Memory
  解決：使用者 / 專案長期協作資訊沉澱

Relevant Recall
  解決：本輪只召回少量相關 memory，避免 prompt 污染

Session Memory
  解決：長會話摘要與 compact 穩定性

Agent Memory
  解決：某個 agent 類型的長期專屬記憶

Agent Memory Snapshot
  解決：agent 記憶的初始化、分發、升級

Team Memory
  解決：團隊共享知識同步
```

所以第四章如果只盯著「Agent Memory 目錄在哪裡」，其實是不夠的。真正的工程設計在於：它被放進了一個分層 memory 體系裡，每層負責不同問題。

## 10. 與 agent runtime 的耦合點

相關實作：

* [`src/tools/AgentTool/loadAgentsDir.ts`](../src/tools/AgentTool/loadAgentsDir.ts)
* [`src/tools/AgentTool/runAgent.ts`](../src/tools/AgentTool/runAgent.ts)

Agent Memory 之所以重要，是因為它不在 runtime 之外，而在 runtime 之內。

主要耦合點有四個：

1. `agent 定義階段`
   `memory` 欄位直接影響 agent 解析結果。
2. `system prompt 建構階段`
   memory prompt 直接接到 agent 的 system prompt 後面。
3. `tool 能力階段`
   memory agent 自動取得讀寫編輯 memory 檔案的能力。
4. `snapshot 生命週期階段`
   agent 定義載入時就會檢查 snapshot 初始化或更新狀態。

因此，所謂「agent 有記憶」，在這個專案裡不是抽象概念，而是：

```text
agent runtime
  = agent definition
  + system prompt
  + tool set
  + permission context
  + memory directory
  + snapshot state
```

## 11. Memory Compaction：大上下文的自動壓縮打薄機制

相關實作：

* [`src/services/compact/compact.ts`](../src/services/compact/compact.ts)
* [`src/services/compact/sessionMemoryCompact.ts`](../src/services/compact/sessionMemoryCompact.ts)

不管引入了多少層記憶，由於 Agent 對話中伴隨大量讀寫結果（特別是檔案與程式碼輸出），模型的 Context Token 很容易到達上限。系統為此設計了底層的 `compact`（上下文壓縮打薄）邏輯，分為手動 `/compact` 與自動門檻觸發。為了不在打薄時丟失 Agent 功能與關鍵連貫性，它做了嚴密的技術處理：

### 11.1 前處理與 Token 止損保護

在發起總結摘要請求給模型前，[`stripImagesFromMessages`](../src/services/compact/compact.ts) 和 [`stripReinjectedAttachments`](../src/services/compact/compact.ts) 會被呼叫，用來剔除所有圖像輸入以及冗長的靜態技能清單附件。這是為了防止總結請求本身體積過大，撞到模型 Token 上限導致請求卡死（PTL 異常）。萬一觸發 PTL，[`truncateHeadForPTLRetry`](../src/services/compact/compact.ts) 會回退削減最前面的幾次 API Round，確保程式本身可以順利運作。

### 11.2 Session Memory（SM）直掛與工具鏈斷點保護

這是本專案 Compaction 中最有亮點的工程設計。若系統已開啟並處於一段長會話中，它**不會再呼叫額外 API 浪費 Token 讓模型重新總結大意**，而是直接呼叫 [`trySessionMemoryCompaction`](../src/services/compact/sessionMemoryCompact.ts)，讀取背景擷取記憶的子 Agent 最新沉澱的 Session Memory 檔案，直接充當上下文斷點（SummaryMessage）。

更重要的是，在尋找哪部分 Message 該不該丟棄時，由 [`calculateMessagesToKeepIndex`](../src/services/compact/sessionMemoryCompact.ts) 執行精確裁切：

* 必須優先從後往前保留足夠的原文 token 下限（預設保留設定約 10K–40K tokens），配置透過 [`getSessionMemoryCompactConfig`](../src/services/compact/sessionMemoryCompact.ts) 讀取。
* 它內建高度防禦的程式邏輯，用來解決**工具鏈交錯與並發問題**：截斷時，如果切斷位置落在 `tool_use / tool_result` 執行鏈中間，或者碰到和 Assistant 共享相同 `message.id` 的 Thinking 流，[`adjustIndexToPreserveAPIInvariants`](../src/services/compact/sessionMemoryCompact.ts) 會強制向前平移 Index，把這些記錄合包保留下來，絕對避免切出非法的孤立 `tool_result`，從而規避 Anthropic 嚴格的 API 校驗錯誤。

### 11.3 狀態與能力復灌（Reinjection）

被丟棄打薄的訊息會轉成帶有 [`SystemCompactBoundaryMessage`](../src/types/message.ts) 且指向 Summary 的短訊息，由 [`createCompactBoundaryMessage`](../src/utils/messages.ts) 產生。但這有一個致命副作用：過去拋給大模型、且較早註冊的可用能力描述（例如 Tool Schemas 和 MCP 遠端工具列表等）會被連帶裁掉。於是 Compact 完成後，[`createPostCompactFileAttachments`](../src/services/compact/compact.ts) 會自動重建 FileAttachments（工作區讀取保留）以及啟用中的 Plans 清單，並透過 [`getDeferredToolsDeltaAttachment`](../src/utils/attachments.ts) 重新完整宣告目前已載入的外部能力，追加回新的佇列中。從模型醒來後的第一回合看，雖然前面的細節已經被壓縮，但目前的技能藍圖仍然完整可用。

## 12. 這套實作的優點與代價

### 12.1 優點

1. 透明
   所有 memory 都是檔案，使用者可以檢查、編輯、刪除。
2. 作用域清楚
   user / project / local 三層 scope 很實用。
3. 檢索成本可控
   不是每輪都灌全部記憶，而是做 relevant recall。
4. agent 能真正「成長」
   因為記憶和 agent 類型綁定，而不是只綁定單次會話。
5. 可分發
   snapshot 機制讓 agent memory 可以隨專案一起發布和升級。

### 12.2 代價

1. 需要治理
   錯誤記憶、過時記憶、重複記憶都會持續污染後續 agent 行為。
2. 路徑和權限邏輯變複雜
   user / project / local / remote mount 都要分別處理。
3. prompt 建構更重
   `MEMORY.md` 每次都要參與 prompt 生成，雖然有截斷保護，但仍有成本。
4. 需要模型遵守寫入規範
   系統已經做了不少規則約束，但最終仍依賴 agent 正確維護索引和檔案。

## 13. 本章小結

如果只用一句話總結本專案的 Agent Memory：

它不是「給 agent 加一塊隱藏快取」，而是把 agent 的長期記憶做成檔案化、分 scope、可寫入、可初始化、可升級、可在 UI 中查看的 runtime 基礎設施。

如果再進一步總結整個 memory 體系：

```text
Auto Memory 管長期協作記憶
Session Memory 管當前會話摘要
Agent Memory 管某類 agent 的專屬長期記憶
Team Memory 管團隊共享知識
Relevant Recall 負責按需召回
Snapshot 負責 agent 記憶資產化
Compaction 管底層 Token 會話流打薄攔截
```

# 第九章：Prompt 管理機制與實作細節

[返回總目錄](../README.md)

## 1. 本章導讀

這一章直接回答一個核心問題：

**Claude Code 的 prompt 並不是一段固定字串，而是一套分層組裝、可快取、可覆寫、可觀測的 prompt 管理系統。**

本章主要分析四件事：

1. 預設 system prompt 到底從哪裡來
2. 自訂 prompt、agent prompt、append prompt 是如何覆寫與疊加的
3. 哪些上下文其實不在 `prompts.ts`，而是執行期單獨注入
4. compact、session memory、memory extraction 這些「專項 prompt」如何與主 prompt 系統並存

本章主要依據以下實作：

* [`src/constants/prompts.ts`](../src/constants/prompts.ts)
* [`src/utils/systemPrompt.ts`](../src/utils/systemPrompt.ts)
* [`src/screens/REPL.tsx`](../src/screens/REPL.tsx)
* [`src/utils/queryContext.ts`](../src/utils/queryContext.ts)
* [`src/context.ts`](../src/context.ts)
* [`src/constants/systemPromptSections.ts`](../src/constants/systemPromptSections.ts)
* [`src/main.tsx`](../src/main.tsx)
* [`src/services/compact/prompt.ts`](../src/services/compact/prompt.ts)
* [`src/services/SessionMemory/prompts.ts`](../src/services/SessionMemory/prompts.ts)
* [`src/services/extractMemories/prompts.ts`](../src/services/extractMemories/prompts.ts)
* [`src/services/api/dumpPrompts.ts`](../src/services/api/dumpPrompts.ts)

先講結論：

這個專案並沒有把 prompt 管理做成「一個 system prompt 檔案 + 幾個 if else」，而是拆成了 6 層：

```text
1. 預設主系統提示
   src/constants/prompts.ts

2. 有效 system prompt 組裝器
   src/utils/systemPrompt.ts
   - override
   - coordinator
   - agent
   - custom
   - append

3. 執行期上下文注入
   src/context.ts
   - CLAUDE.md
   - currentDate
   - git status
   - cache breaker

4. 啟動期附加指令入口
   src/main.tsx
   - --system-prompt
   - --append-system-prompt
   - systemPromptFile / appendSystemPromptFile
   - proactive / chrome / teammate addendum

5. Prompt 快取與失效管理
   src/constants/systemPromptSections.ts
   - section cache
   - dynamic boundary
   - cache break

6. 專項 prompt 家族
   compact / session memory / extract memories / hooks / insights 等
```

所以這裡真正管理的並不是「prompt 文字」，而是：

* 哪些 prompt 屬於主循環
* 哪些 prompt 屬於子任務
* 哪些內容要長期快取
* 哪些內容必須逐輪重新計算
* 哪些內容允許外部覆寫
* 哪些內容可以被匯出與審計

---

## 2. 整體設計：這不是單一 prompt，而是 prompt runtime

相關實作：

* [`src/constants/prompts.ts`](../src/constants/prompts.ts)
* [`src/utils/systemPrompt.ts`](../src/utils/systemPrompt.ts)
* [`src/context.ts`](../src/context.ts)

如果只看檔名，很容易以為 `src/constants/prompts.ts` 就是「完整 prompt」。

但實際上並不是。

真正送進模型之前，大致流程如下：

```text
啟動參數 / mode / agent / mcp / settings
                |
                v
getSystemPrompt() 生成預設 system prompt 陣列
                |
                v
buildEffectiveSystemPrompt() 處理優先級覆寫
                |
                +---- userContext
                |       - CLAUDE.md
                |       - currentDate
                |
                +---- systemContext
                        - git status
                        - cacheBreaker
                |
                v
Query / REPL / Compact / Subagent 呼叫 API
```

也就是說，這個專案中的「prompt」至少分成三類：

1. `system prompt`
   定義 agent 的身份、規則、工具使用方式與會話級策略。

2. `userContext / systemContext`
   屬於額外上下文，不會直接寫死在 `prompts.ts` 主模板中。

3. `task-specific prompts`
   專門用於 compact、memory extraction、session memory 更新等背景任務。

這種拆分非常重要，因為它代表 Claude Code 並不是把所有規則都塞進一個超長 system prompt，而是把：

* 常駐規則
* 會話上下文
* 專項任務說明

分開治理。

---

## 3. 預設 system prompt 的來源：`getSystemPrompt()`

相關實作：

* [`src/constants/prompts.ts`](../src/constants/prompts.ts)

### 3.1 它回傳的不是字串，而是字串陣列

`getSystemPrompt()` 的簽名如下：

```typescript
export async function getSystemPrompt(
  tools: Tools,
  model: string,
  additionalWorkingDirectories?: string[],
  mcpClients?: MCPServerConnection[],
): Promise<string[]>
```

光是這點就已經透露了設計意圖：

* system prompt 被拆成多個 section
* 每個 section 可以獨立快取、獨立插拔、獨立統計 token
* 後續還能在 section 層級做 cache boundary 與動態失效

### 3.2 主體結構：靜態段 + 動態段

`getSystemPrompt()` 最重要的回傳結構如下：

```typescript
return [
  getSimpleIntroSection(outputStyleConfig),
  getSimpleSystemSection(),
  outputStyleConfig === null ||
  outputStyleConfig.keepCodingInstructions === true
    ? getSimpleDoingTasksSection()
    : null,
  getActionsSection(),
  getUsingYourToolsSection(enabledTools),
  getSimpleToneAndStyleSection(),
  getOutputEfficiencySection(),
  ...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
  ...resolvedDynamicSections,
].filter(s => s !== null)
```

這段程式碼非常關鍵，因為它揭露了主 prompt 的工程策略：

* 前半段是「靜態主幹」
* 中間插入 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`
* 後半段則是「動態 section」

換句話說，Claude Code 不只是從內容角度設計 prompt，而是從「快取層」來設計 prompt。

### 3.3 預設 prompt 的靜態主幹長什麼樣子

例如開頭的身份段 `getSimpleIntroSection()` 會回傳：

```typescript
return `
You are an interactive agent that helps users ...

${CYBER_RISK_INSTRUCTION}
IMPORTANT: You must NEVER generate or guess URLs for the user unless ...
`
```

`getSimpleSystemSection()` 則會補上一組基礎規則，例如：

* 如何對使用者輸出內容
* 工具呼叫被拒絕後不能原樣重試
* 外部 tool result 可能帶有 prompt injection
* hooks 回饋應視為使用者輸入
* 上下文會被自動壓縮

`getSimpleDoingTasksSection()` 則偏向 coding agent 的工作規範，例如：

* 不要過度設計
* 不要額外增加註解與型別
* 修改程式前先讀檔
* 遇到失敗先診斷再換策略
* 避免引入安全漏洞

也就是說，預設 system prompt 並不是一小段身份描述，而是一整套完整的「執行政策包」。

### 3.4 動態段是什麼

`resolvedDynamicSections` 來自以下 section：

```typescript
const dynamicSections = [
  systemPromptSection('session_guidance', ...),
  systemPromptSection('memory', ...),
  systemPromptSection('ant_model_override', ...),
  systemPromptSection('env_info_simple', ...),
  systemPromptSection('language', ...),
  systemPromptSection('output_style', ...),
  DANGEROUS_uncachedSystemPromptSection('mcp_instructions', ...),
  systemPromptSection('scratchpad', ...),
  systemPromptSection('frc', ...),
  systemPromptSection('summarize_tool_results', ...),
]
```

這些 section 與靜態主幹不同，它們高度依賴執行期狀態，例如：

* 目前啟用的 tools
* settings 中的語言偏好
* 目前使用的模型
* 當前 mcp server 的 instructions
* 當前 memory / scratchpad / output style

這代表 prompt 系統不是「讀取模板後替換變數」，而是「執行期組裝一系列 section」。

---

## 4. 有效 system prompt 的組裝器：`buildEffectiveSystemPrompt()`

相關實作：

* [`src/utils/systemPrompt.ts`](../src/utils/systemPrompt.ts)

真正決定「最後送進模型的 system prompt 長什麼樣子」的，不是 `getSystemPrompt()`，而是 `buildEffectiveSystemPrompt()`。

它的註解已經明確寫出優先級：

```typescript
/**
 * 0. Override system prompt
 * 1. Coordinator system prompt
 * 2. Agent system prompt
 * 3. Custom system prompt
 * 4. Default system prompt
 * Plus appendSystemPrompt is always added at the end
 */
```

### 4.1 覆寫優先級

可以翻譯成以下偽程式碼：

```text
if overrideSystemPrompt:
    final = [overrideSystemPrompt]
else if coordinator mode:
    final = [coordinatorPrompt] + [appendPrompt?]
else:
    base =
      agentPrompt
      or customSystemPrompt
      or defaultSystemPrompt

    if proactive mode and agentPrompt exists:
        final = defaultSystemPrompt + ["# Custom Agent Instructions" + agentPrompt]
    else:
        final = [base]

    if appendSystemPrompt:
        final += [appendSystemPrompt]
```

這裡最值得注意的有兩點：

1. `customSystemPrompt` 並不是 append 到預設 prompt 後面，而是直接取代預設 prompt。
2. `appendSystemPrompt` 幾乎無論前面來源是什麼，都會被掛到最後面。

這兩條規則代表 Claude Code 在工程上對「覆寫」與「尾部追加」有非常明確的區分。

### 4.2 真實函式

以下是核心邏輯原始片段：

```typescript
export function buildEffectiveSystemPrompt({
  mainThreadAgentDefinition,
  toolUseContext,
  customSystemPrompt,
  defaultSystemPrompt,
  appendSystemPrompt,
  overrideSystemPrompt,
}): SystemPrompt {
  if (overrideSystemPrompt) {
    return asSystemPrompt([overrideSystemPrompt])
  }

  if (feature('COORDINATOR_MODE') &&
      isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE) &&
      !mainThreadAgentDefinition) {
    return asSystemPrompt([
      getCoordinatorSystemPrompt(),
      ...(appendSystemPrompt ? [appendSystemPrompt] : []),
    ])
  }

  const agentSystemPrompt = mainThreadAgentDefinition
    ? mainThreadAgentDefinition.getSystemPrompt(...)
    : undefined

  if (agentSystemPrompt && proactiveActive) {
    return asSystemPrompt([
      ...defaultSystemPrompt,
      `\n# Custom Agent Instructions\n${agentSystemPrompt}`,
      ...(appendSystemPrompt ? [appendSystemPrompt] : []),
    ])
  }

  return asSystemPrompt([
    ...(agentSystemPrompt
      ? [agentSystemPrompt]
      : customSystemPrompt
        ? [customSystemPrompt]
        : defaultSystemPrompt),
    ...(appendSystemPrompt ? [appendSystemPrompt] : []),
  ])
}
```

這表示 agent prompt 在一般模式下甚至可能直接「取代」預設 prompt，而不是只在預設 prompt 上附加一點角色設定。這是一種非常強烈的角色切換。

---

## 5. 主 prompt 之外的上下文注入：`getUserContext()` 與 `getSystemContext()`

相關實作：

* [`src/context.ts`](../src/context.ts)
* [`src/utils/queryContext.ts`](../src/utils/queryContext.ts)

Prompt 管理中一個非常容易被忽略的點是：

**有些內容並不是 system prompt section，而是獨立 context。**

### 5.1 `getUserContext()`：使用者級上下文

`getUserContext()` 主要回傳兩項內容：

1. `claudeMd`
2. `currentDate`

原始邏輯大致如下：

```typescript
const claudeMd = shouldDisableClaudeMd
  ? null
  : getClaudeMds(filterInjectedMemoryFiles(await getMemoryFiles()))

return {
  ...(claudeMd && { claudeMd }),
  currentDate: `Today's date is ${getLocalISODate()}.`,
}
```

這代表：

* `CLAUDE.md` 並不是 `prompts.ts` 中寫死的一段模板
* 它是在執行期掃描、讀取、拼接後，以 user context 方式注入
* 日期也不是主 prompt 文字的一部分，而是獨立欄位

因此研究 Claude Code 的 prompt，不能只看 `constants/prompts.ts`，還必須把 `context.ts` 一起納入。

### 5.2 `getSystemContext()`：系統級上下文

`getSystemContext()` 主要會追加：

* git status 快照
* cache breaker 注入項

核心邏輯如下：

```typescript
return {
  ...(gitStatus && { gitStatus }),
  ...(feature('BREAK_CACHE_COMMAND') && injection
    ? { cacheBreaker: `[CACHE_BREAKER: ${injection}]` }
    : {}),
}
```

這表示 system context 的職責並不是「身份描述」，而是提供本輪推理必須知道的系統狀態。

尤其 `gitStatus` 非常像是「提供給 coding agent 的環境摘要」。

---

## 6. 執行期入口：外部 prompt 如何進入系統

相關實作：

* [`src/main.tsx`](../src/main.tsx)

這部分決定了 Claude Code 為什麼不只是「內建 prompt」，而是一套「可外部編排的 prompt runtime」。

### 6.1 CLI 明確入口

`main.tsx` 會讀取：

* `--system-prompt`
* `--system-prompt-file`
* `--append-system-prompt`
* `--append-system-prompt-file`

例如：

```typescript
let appendSystemPrompt = options.appendSystemPrompt;
if (options.appendSystemPromptFile) {
  if (options.appendSystemPrompt) {
    process.stderr.write(chalk.red('Error: Cannot use both ...'));
    process.exit(1);
  }
  const filePath = resolve(options.appendSystemPromptFile);
  appendSystemPrompt = readFileSync(filePath, 'utf8');
}
```

這代表上層產品或使用者可以：

* 完全取代預設 system prompt
* 或只在尾端追加策略

這兩種方式的控制力度完全不同。

### 6.2 啟動期自動 addendum

除了 CLI 參數外，系統還會在啟動過程中持續往 `appendSystemPrompt` 追加內容，例如：

* tmux teammate addendum
* Claude in Chrome system prompt
* Claude in Chrome skill hint
* proactive mode prompt
* assistant addendum
* teammate custom agent instructions

例如 proactive mode：

```typescript
const proactivePrompt = `
# Proactive Mode

You are in proactive mode. Take initiative — explore, act, and make progress without waiting for instructions.

Start by briefly greeting the user.
...`
appendSystemPrompt = appendSystemPrompt
  ? `${appendSystemPrompt}\n\n${proactivePrompt}`
  : proactivePrompt
```

所以 `appendSystemPrompt` 在工程上並不只是「偶爾手動補一句話」，而是一條正式的「追加指令匯流排」。

---

## 7. Prompt 快取工程：為什麼要拆 section、為什麼需要 boundary

相關實作：

* [`src/constants/systemPromptSections.ts`](../src/constants/systemPromptSections.ts)
* [`src/constants/prompts.ts`](../src/constants/prompts.ts)

這套實作最有工程味的地方，在於它把 prompt 當成「可快取物件」來治理。

### 7.1 `systemPromptSection()`：可快取 section

```typescript
export function systemPromptSection(
  name: string,
  compute: ComputeFn,
): SystemPromptSection {
  return { name, compute, cacheBreak: false }
}
```

### 7.2 `DANGEROUS_uncachedSystemPromptSection()`：明確宣告打斷快取

```typescript
export function DANGEROUS_uncachedSystemPromptSection(
  name: string,
  compute: ComputeFn,
  _reason: string,
): SystemPromptSection {
  return { name, compute, cacheBreak: true }
}
```

這種介面設計的意義非常直接：

* 預設 section 都應該可快取
* 若某段 prompt 每輪都要重算，必須明確宣告「這是危險操作」

這是一種非常清楚的 prompt cache discipline。

### 7.3 解析邏輯

```typescript
export async function resolveSystemPromptSections(
  sections: SystemPromptSection[],
): Promise<(string | null)[]> {
  const cache = getSystemPromptSectionCache()

  return Promise.all(
    sections.map(async s => {
      if (!s.cacheBreak && cache.has(s.name)) {
        return cache.get(s.name) ?? null
      }
      const value = await s.compute()
      setSystemPromptSectionCacheEntry(s.name, value)
      return value
    }),
  )
}
```

也就是說，這裡快取的是「section 結果」，而不是整個大型 prompt 字串。

### 7.4 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`

`prompts.ts` 中還特別定義：

```typescript
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY =
  '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```

它的作用不是給模型看的，而是給快取系統看的：

* boundary 前儘量保持穩定
* boundary 後允許更多 session 級變化

這代表 Claude Code 已經把 prompt prefix cache 當成一級工程問題在處理。

### 7.5 何時失效

`clearSystemPromptSections()` 會在：

* `/clear`
* `/compact`
* worktree 切換

等流程被呼叫。

這代表 prompt cache 並不是永久快取，而是與「會話生命週期事件」綁定：

* 清空對話
* 壓縮對話
* 進入 / 離開 worktree
* resume / restore session

---

## 8. 主會話中的 prompt 如何實際組裝

相關實作：

* [`src/screens/REPL.tsx`](../src/screens/REPL.tsx)
* [`src/commands/compact/compact.ts`](../src/commands/compact/compact.ts)
* [`src/utils/queryContext.ts`](../src/utils/queryContext.ts)

### 8.1 REPL 主流程

在 REPL 中可以看到以下關鍵鏈路：

```typescript
const [defaultSystemPrompt, userContext, systemContext] = await Promise.all([
  getSystemPrompt(...),
  getUserContext(),
  getSystemContext(),
])
const systemPrompt = buildEffectiveSystemPrompt({
  mainThreadAgentDefinition,
  toolUseContext,
  customSystemPrompt,
  defaultSystemPrompt,
  appendSystemPrompt
})
toolUseContext.renderedSystemPrompt = systemPrompt;
```

這裡非常重要：

* 預設 prompt 與 user/system context 是平行取得
* 最終 system prompt 會被掛到 `toolUseContext.renderedSystemPrompt`
* 後續 fork / subagent / resume 邏輯都能重用

也就是說，prompt 不只是「送出前臨時拼接」，而是 runtime 中會被持續引用的一份狀態。

### 8.2 compact 路徑會重新取得 cache-safe prompt

`/compact` 並不是直接拿目前 UI 的 prompt 去做摘要，而是重新計算：

```typescript
const defaultSysPrompt = await getSystemPrompt(...)
const systemPrompt = buildEffectiveSystemPrompt({
  mainThreadAgentDefinition: undefined,
  toolUseContext: context,
  customSystemPrompt: context.options.customSystemPrompt,
  defaultSystemPrompt: defaultSysPrompt,
  appendSystemPrompt: context.options.appendSystemPrompt,
})
```

這代表 compact 本身也依賴 prompt 系統，而且它取得的是一份「適合共享 cache key 的 prompt 前綴」。

### 8.3 非互動 / side question 也能重建 prompt

[`src/utils/queryContext.ts`](../src/utils/queryContext.ts) 還提供：

* `fetchSystemPromptParts()`
* `buildSideQuestionFallbackParams()`

這代表：

* prompt 建構邏輯已被抽成共享 helper
* 即使是 side question / print / SDK resume，也能盡可能重建與主會話一致的 prompt 前綴

因此這裡的 prompt 管理已經不只是 UI 層邏輯，而是 query infrastructure 的一部分。

---

## 9. 專項 prompt 家族：主 prompt 之外還有哪些 prompt

相關實作：

* [`src/services/compact/prompt.ts`](../src/services/compact/prompt.ts)
* [`src/services/SessionMemory/prompts.ts`](../src/services/SessionMemory/prompts.ts)
* [`src/services/extractMemories/prompts.ts`](../src/services/extractMemories/prompts.ts)

除了主會話 prompt 之外，這個專案還有大量「專項 prompt」。

### 9.1 compact prompt：強限制、無工具、只輸出摘要

compact prompt 一開始就直接下死命令：

```typescript
const NO_TOOLS_PREAMBLE = `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.

- Do NOT use Read, Bash, Grep, Glob, Edit, Write, or ANY other tool.
- You already have all the context you need in the conversation above.
- Tool calls will be REJECTED and will waste your only turn — you will fail the task.
- Your entire response must be plain text: an <analysis> block followed by a <summary> block.
`
```

這類 prompt 與主 system prompt 的風格完全不同。

它不是定義長期身份，而是在單次任務中強力限制輸出協議：

* 禁止工具
* 限制格式
* 限制輪次
* 強化摘要結構

也就是說，Claude Code 中的 prompt engineering 並不只服務主 agent，也服務背景操作協議。

### 9.2 session memory prompt：要求只能用 Edit 工具更新 notes

`SessionMemory/prompts.ts` 的 update prompt 也很典型：

```typescript
Your ONLY task is to use the Edit tool to update the notes file, then stop.
Do not call any other tools.
...
- NEVER modify, delete, or add section headers
- NEVER modify or delete the italic _section description_ lines
- ONLY update the actual content that appears BELOW ...
```

這代表 session memory 更新並不是「自由摘要」，而是「帶有模板限制的結構化文件維護任務」。

### 9.3 memory extraction prompt：限制工具集合與回合策略

`extractMemories/prompts.ts` 也不是單純地說「幫我提取記憶」，而是明確限制：

* 可用工具只有 Read / Grep / Glob / 唯讀 Bash / Edit / Write
* 不允許 MCP、Agent、可寫 Bash
* 必須先平行讀取，再平行寫入
* 只能使用最近若干訊息
* 禁止重新讀原始碼驗證

這代表背景 memory agent 的行為不是模型自由發揮，而是透過 prompt 寫成一套輕量協議。

---

## 10. 可觀測性：這個專案可以把 prompt 匯出檢查

相關實作：

* [`src/services/api/dumpPrompts.ts`](../src/services/api/dumpPrompts.ts)
* [`src/commands/context/context-noninteractive.ts`](../src/commands/context/context-noninteractive.ts)
* [`src/utils/analyzeContext.ts`](../src/utils/analyzeContext.ts)

### 10.1 `dump-prompts`：把 API 請求寫入 JSONL

`createDumpPromptsFetch()` 會攔截請求，並將：

* init data
* system update
* user messages
* responses

寫入：

```text
~/.claude/dump-prompts/<session-or-agent-id>.jsonl
```

這代表 prompt 不只是內部隱式狀態，還能被除錯、回放與審計。

### 10.2 `/context` 可以統計 system prompt sections token

`analyzeContext.ts` 會將 effective system prompt 拆成 named entries：

```typescript
const namedEntries = [
  ...effectiveSystemPrompt
    .filter(content => content.length > 0 &&
      content !== SYSTEM_PROMPT_DYNAMIC_BOUNDARY)
    .map(content => ({ name: extractSectionName(content), content })),
  ...Object.entries(systemContext)
    .filter(([, content]) => content.length > 0)
    .map(([name, content]) => ({ name, content })),
]
```

然後逐段計算 token。

這代表 Claude Code 的 prompt 系統具備成熟的「營運視角」：

* 不只在意 prompt 是否正確
* 也關注 prompt 消耗多少 token
* 哪個 section 最昂貴
* 哪些 section 應該繼續快取

---

## 11. 這套 prompt 管理實作的優點與代價

### 11.1 優點

1. **可組合**
   預設 prompt、agent prompt、append prompt、userContext、systemContext、專項 prompt 可以獨立演進。

2. **可快取**
   section 化設計 + boundary 讓 prompt prefix cache 有明確工程抓手。

3. **可擴充**
   新功能不需要修改超長字串，只需新增 section 或 addendum。

4. **可除錯**
   透過 `dump-prompts`、`/context`、token 分析，可以看到 prompt 的真實成本。

5. **可協議化**
   compact、memory update、memory extraction 都被做成單任務協議，較不容易失控。

### 11.2 代價

1. **理解門檻高**
   只看 `prompts.ts` 很容易得到錯誤結論，必須把 `systemPrompt.ts`、`context.ts`、`main.tsx` 一起閱讀。

2. **覆寫關係複雜**
   `override`、`custom`、`agent`、`append`、`proactive`、`coordinator` 的組合已經相當繞。

3. **除錯難點前移**
   prompt 問題不一定是模板問題，也可能是 context 注入、section cache、append addendum 或 mode 切換問題。

4. **行為依賴 mode**
   同一套系統在 REPL、compact、subagent、SDK side-question 下，實際取得的 prompt 形態並不完全相同。

---

## 12. 本章總結

如果把 Claude Code 的 prompt 管理理解成「`prompts.ts` 裡的一大段 system prompt」，那會錯過最核心的工程部分。

更準確的說法應該是：

* `src/constants/prompts.ts` 負責定義預設主系統提示的 section 集合
* `src/utils/systemPrompt.ts` 負責最終優先級合成
* `src/context.ts` 負責注入執行期上下文
* `src/main.tsx` 負責接入 CLI 與 feature addendum
* `src/constants/systemPromptSections.ts` 負責快取與失效
* 多個 `services/*/prompts.ts` 負責背景專項任務的 prompt 協議

因此，Claude Code 的 prompt 並不是一個檔案，而是一套 runtime。

這也是為什麼它能同時做到：

* 主會話可持續執行
* 子任務可切換 prompt 協議
* 上下文成本可控
* prompt 可匯出、可快取、可審計

從工程角度來看，這套實作已經不是單純「寫 prompt」，而是在做 **prompt orchestration**。

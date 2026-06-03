# 第十三章：深度發現與邊界案例分析

[返回總目錄](../README.md)

---

## 1. 導讀

本章記錄三類在一般文件中容易被忽略的深層機制：

1. **Trust 邊界的程式化處理**：設定檔如何被分級信任，以及如何避免「設定檔本身成為攻擊面」
2. **Swarm 全域狀態橋接**：多 agent 架構中的上下文同步問題
3. **隱私耦合的主動切斷設計**：分析系統如何從架構層面避免 PII 意外外洩

---

## 2. Trust 邊界的程式化處理

### 2.1 CLAUDE.md 的分級信任模型

**檔案**：[`src/utils/claudemd.ts`](../src/utils/claudemd.ts)

CLAUDE.md 並不是一個扁平化系統——它有四個信任層級，各自擁有不同的 scope 與 mount 優先順序：

| 類型        | 路徑                                           | 信任等級      |
| --------- | -------------------------------------------- | --------- |
| `Managed` | `/etc/claude-code/CLAUDE.md`                 | 最高（系統管理員） |
| `User`    | `~/.claude/CLAUDE.md`                        | 高（使用者全域）  |
| `Project` | `{cwd}/CLAUDE.md`, `{cwd}/.claude/CLAUDE.md` | 中（專案慣例）   |
| `Local`   | `.claude/rules/*.md`                         | 最低（本機慣例）  |

這個分級機制由 `getClaudeMds()` 平行載入所有層級後進行合併，優先順序體現在 system prompt 的拼接順序上（高信任優先）。

### 2.2 `@include` 的深度限制

`CLAUDE.md` 支援 `@include <path>` 引入外部檔案，但有硬性上限保護：

```typescript
// src/utils/claudemd.ts:537
const MAX_INCLUDE_DEPTH = 5

// src/utils/claudemd.ts:620
export async function processMemoryFile(
  filePath: string,
  type: MemoryType,
  processedPaths: Set<string>,
  includeExternal: boolean,
  depth: number = 0,
): Promise<MemoryFileInfo[]> {
  // 去重：跳過已處理過的路徑（避免循環引用）
  // 深度限制：超過 5 層即截斷
  const normalizedPath = normalizePathForComparison(filePath)
  if (processedPaths.has(normalizedPath) || depth >= MAX_INCLUDE_DEPTH) {
    return []  // 靜默截斷，不拋出錯誤
  }

  // 排除清單：claudeMdExcludes 設定可明確排除特定路徑
  if (isClaudeMdExcluded(filePath, type)) {
    return []
  }

  // 解析 symlink（用於路徑去重，避免 /tmp -> /private/tmp 的重複載入）
  const { resolvedPath, isSymlink } = safeResolvePath(getFsImplementation(), filePath)
  processedPaths.add(normalizedPath)
  if (isSymlink) {
    processedPaths.add(normalizePathForComparison(resolvedPath))
  }
  // ...
}
```

`MAX_INCLUDE_DEPTH = 5` 是典型的防禦性設計：阻止惡意 CLAUDE.md 透過巢狀 `@include` 建立無限遞迴，進而導致程序崩潰（屬於原始 DoS 緩解措施）。

### 2.3 Trust 建立時序：為什麼 Telemetry 初始化發生在 Trust 之後

**檔案**：[`src/entrypoints/init.ts`](../src/entrypoints/init.ts)，[`src/main.tsx`](../src/main.tsx)

這是一個很容易被忽略的安全細節：

```typescript
// src/main.tsx（偽代碼骨架）
export async function main(argv) {
  await init(argv)   // ① Trust 前：只套用安全 env var，不送出 telemetry 事件

  // ... 建立 trust（使用者確認、檢查設定檔 includes）...

  await initializeTelemetryAfterTrust()  // ② Trust 後：才允許完整 env var 與 telemetry
}
```

```typescript
// src/entrypoints/init.ts
export async function init(argv) {
  applySafeEnvironmentVariables()    // 只套用白名單中的 env var
  initTelemetrySkeleton()            // 只註冊 sink，不送出事件
  // 不呼叫 attachAnalyticsSink()
}

export async function initializeTelemetryAfterTrust() {
  applyFullEnvironmentVariables()    // Trust 通過後才套用完整 env var
  attachAnalyticsSink()              // 開始處理佇列中的 telemetry 事件
}
```

**設計邏輯**：如果 CLAUDE.md 本身（或其引用的外部檔案）就是攻擊面，那麼在 trust 建立之前套用 env var，就可能遭到惡意注入。透過將完整 env var 的套用延後到 trust 建立之後，系統大幅縮小了「設定檔成為攻擊面」的風險窗口。

---

## 3. Unicode 隱寫攻擊防禦

### 3.1 攻擊模型

**檔案**：[`src/utils/sanitization.ts`](../src/utils/sanitization.ts)

檔案頂部註解直接記錄了攻擊向量（這在正式產品程式碼中相當少見，直接引用了 CVE／HackerOne 報告）：

```typescript
// src/utils/sanitization.ts
/**
 * Unicode Sanitization for Hidden Character Attack Mitigation
 *
 * This module implements security measures against Unicode-based hidden character attacks,
 * specifically targeting ASCII Smuggling and Hidden Prompt Injection vulnerabilities.
 *
 * The vulnerability was demonstrated in HackerOne report #3086545 targeting Claude Desktop's
 * MCP implementation, where attackers could inject hidden instructions using Unicode Tag
 * characters that would remain invisible to users but would be processed by Claude.
 *
 * Reference: https://embracethered.com/blog/posts/2024/hiding-and-finding-text-with-unicode-tags/
 */
```

### 3.2 防禦實作：`partiallySanitizeUnicode()`

```typescript
// src/utils/sanitization.ts:25
export function partiallySanitizeUnicode(prompt: string): string {
  let current = prompt
  let previous = ''
  let iterations = 0
  const MAX_ITERATIONS = 10  // 避免無限正規化循環

  while (current !== previous && iterations < MAX_ITERATIONS) {
    previous = current

    // Step 1: NFKC 正規化（處理組合字元序列）
    current = current.normalize('NFKC')

    // Step 2: 移除危險 Unicode 屬性類別（主要防線）
    current = current.replace(/[\p{Cf}\p{Co}\p{Cn}]/gu, '')
    //   \p{Cf} = Format characters（零寬字元、方向控制符等）
    //   \p{Co} = Private use area（E000-F8FF 等）
    //   \p{Cn} = Unassigned code points

    // Step 3: 額外字元範圍（兜底方案，避免環境不支援 Unicode property class regex）
    current = current
      .replace(/[\u200B-\u200F]/g, '')  // 零寬空白、LTR/RTL 標記
      .replace(/[\u202A-\u202E]/g, '')  // 方向格式化字元
      .replace(/[\u2066-\u2069]/g, '')  // 方向隔離字元
      .replace(/[\uFEFF]/g, '')         // UTF-8 BOM
      .replace(/[\uE000-\uF8FF]/g, '') // 私有使用區（BMP）

    iterations++
  }

  if (iterations >= MAX_ITERATIONS) {
    throw new Error(
      `Unicode sanitization reached maximum iterations (${MAX_ITERATIONS}) for input: ${prompt.slice(0, 100)}`
    )
  }
  return current
}
```

### 3.3 遞迴結構脫敏：`recursivelySanitizeUnicode()`

```typescript
// src/utils/sanitization.ts:71
export function recursivelySanitizeUnicode(value: unknown): unknown {
  if (typeof value === 'string') return partiallySanitizeUnicode(value)
  if (Array.isArray(value)) return value.map(recursivelySanitizeUnicode)
  if (value !== null && typeof value === 'object') {
    const sanitized: Record<string, unknown> = {}
    for (const [key, val] of Object.entries(value)) {
      // 注意：key 本身也必須脫敏（避免 Unicode 汙染 key 名稱）
      sanitized[recursivelySanitizeUnicode(key) as string] =
        recursivelySanitizeUnicode(val)
    }
    return sanitized
  }
  return value  // 數字、布林、null、undefined 原樣返回
}
```

這個遞迴脫敏函式會套用在所有 MCP 工具呼叫的 `input` 欄位上，是避免 MCP 工具傳遞隱寫資料的最後一道防線。

---

## 4. Swarm 全域狀態橋接

### 4.1 問題背景

在多 agent（Swarm）模式下，父 agent 與子 agent 各自維護獨立的 `ToolUseContext`。當其中一個 agent 修改了權限或狀態時，需要有機制讓其他 agent 感知這些變更。

### 4.2 父 → 子的上下文傳播

```typescript
// src/tools/AgentTool/runAgent.ts（偽代碼）
export async function runAgent(config: AgentConfig): Promise<void> {
  // 1. 子 agent 繼承父 agent 的 context 快照（值拷貝，而非引用）
  const childContext = deepCopy(config.parentContext, {
    // 子 agent 擁有獨立的 abort controller（父 abort 會級聯至子）
    abortController: new AbortController(),
    // 子 agent 的權限是父 agent 權限的子集合（不可升權）
    toolPermissionContext: restrictToSubset(config.parentContext.toolPermissionContext),
  })

  await query(config.messages, config.systemPrompt, childContext, ...)
}
```

### 4.3 子 → 父的反向回流

子 agent 執行完成後，需要將狀態變更同步回父 context。這透過 `contextModifier` 機制完成：

```typescript
// src/services/tools/toolOrchestration.ts（真實原始碼節錄）
for await (const update of runToolsConcurrently(blocks, ...)) {
  if (update.contextModifier) {
    // 並行批次：先收集 contextModifier，等批次結束後依序套用（確保順序一致）
    const { toolUseID, modifyContext } = update.contextModifier
    queuedContextModifiers[toolUseID] = modifyContext
  }
  yield { message: update.message, newContext: currentContext }
}

// 批次結束後統一套用（原子化）
for (const block of blocks) {
  const modifier = queuedContextModifiers[block.id]
  if (modifier) {
    currentContext = modifier(currentContext)
  }
}
```

這種「收集 → 批次結束後統一套用」的模式，可避免並行 agent 修改 context 時發生競爭條件（race condition）。

---

## 5. 隱私耦合的主動切斷設計

### 5.1 `AnalyticsMetadata` 型別標註系統

**檔案**：[`src/services/analytics/index.ts`](../src/services/analytics/index.ts)，[`src/memdir/memdir.ts`](../src/memdir/memdir.ts)

這是整個專案中最特殊的隱私工程設計之一。在 TypeScript 中，普通字串很容易被誤傳到不該傳遞的位置。專案因此引入了一個極長命名的型別別名，用來**強制開發者停下來思考**：

```typescript
// 型別定義（節錄自原始碼）
type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = string
```

這個型別本質上仍然是 `string`，但它有三個重要作用：

1. **強制提醒**：函式簽名中出現這個型別時，開發者會被迫意識到「這裡的資料將會被上報」
2. **TypeScript 靜態檢查**：無法直接將普通 `string` 指派給此型別（需要使用 `as` 斷言），而 `as` 本身就是顯式的「我已確認」標記
3. **Code Review 鉤子**：PR 中只要出現這個型別名稱，reviewer 就知道需要特別檢查是否存在敏感資料

**真實使用案例**（來自 `buildMemoryPrompt()` 的 telemetry 紀錄）：

```typescript
// src/memdir/memdir.ts（真實原始碼節錄）
logMemoryDirCounts(memoryDir, {
  content_length: t.byteCount,
  line_count:     t.lineCount,
  was_truncated:  t.wasLineTruncated,
  // 以下欄位需要顯式 as 斷言——這是「我已確認這不是程式碼或檔案路徑」的標記
  memory_type: memoryType as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS,
})
```

如果開發者試圖直接上報 `memoryDir`（其中包含真實檔案路徑）或 `entrypointContent`（其中包含使用者記憶內容），TypeScript 就會報錯，因為它們只是普通 `string`。只有經過驗證的中繼資料欄位（例如 `'auto'`、`'agent'` 這類列舉值）才能順利通過型別檢查。

### 5.2 日誌層的脫敏

```typescript
// src/utils/sanitization.ts
// MCP 工具回傳值在寫入 transcript 前，會先經過遞迴脫敏
const sanitizedResult = recursivelySanitizeUnicode(toolResult.input)
```

### 5.3 使用 Session ID 而非 User ID

Telemetry 事件只攜帶 `sessionId`（UUID），不攜帶任何使用者身分資訊：

```typescript
// src/bootstrap/state.ts
let sessionId: string | null = null

export function getSessionId(): string {
  if (!sessionId) sessionId = randomUUID()
  return sessionId
}
// 注意：每次程序重啟都會產生新的 UUID，不持久化，也不關聯使用者身分
```

---

## 6. 發現總結

| 發現             | 關鍵檔案                   | 核心機制                                      |
| -------------- | ---------------------- | ----------------------------------------- |
| CLAUDE.md 分級信任 | `claudemd.ts`          | 四層優先順序，`@include` 深度上限 5                  |
| Trust 時序保護     | `init.ts`, `main.tsx`  | Telemetry 在 trust 建立後才完整啟用                |
| Unicode 隱寫防禦   | `sanitization.ts`      | NFKC + 範圍正則 + 迭代上限 10                     |
| Swarm 狀態原子化回流  | `toolOrchestration.ts` | contextModifier 批次收集後統一套用                 |
| PII 型別屏障       | `analytics/index.ts`   | `AnalyticsMetadata_I_VERIFIED_...` 強制確認標註 |
| 無持久化 User ID   | `bootstrap/state.ts`   | `sessionId = randomUUID()` 每次重啟重置         |

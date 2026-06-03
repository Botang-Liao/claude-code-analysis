# 第八章：Context 上下文管理機制

[返回總目錄](../README.md)

---

## 1. 導讀

在長生命週期的對話與自動化任務中，LLM 的上下文視窗（Context Window）始終是稀缺資源。Claude Code 並不是單純採用「超過截斷點就直接丟棄歷史」的粗暴做法，而是建構了一整套複雜的監控、預測與自動壓縮（Auto-Compact）機制。

本章將深入解析系統如何動態計算 Context 消耗、如何在適當時機觸發自動壓縮，以及在壓縮過程中如何保留關鍵狀態，並於極端情況（例如 Prompt Too Long 死鎖）下進行自我熔斷與降級處理。

---

## 2. 上下文額度的配置與基準

### 2.1 動態 Context 視窗邊界

系統並不會將模型完整的 Context Window 全部開放給 Agent 任意使用，而是會先進行嚴格的預留與扣減。

**實際原始碼**（[`src/utils/context.ts:18`](../src/utils/context.ts) 與 [`src/services/compact/autoCompact.ts:33`](../src/services/compact/autoCompact.ts)）：

```typescript
// 預設上下文視窗設定為 200k（Claude 3 系列預設值）
export const MODEL_CONTEXT_WINDOW_DEFAULT = 200_000

// 針對 [1m] 或啟用特性的模型使用百萬級上下文
export function has1mContext(model: string): boolean {
  return /\[1m\]/i.test(model)
}

// src/services/compact/autoCompact.ts
// 預留給 Summary API 的最大輸出 Token 數
const MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000

// 計算實際可用視窗：總視窗 - 為 Summary 預留的 Token
export function getEffectiveContextWindowSize(model: string): number {
  const reservedTokensForSummary = Math.min(
    getMaxOutputTokensForModel(model),
    MAX_OUTPUT_TOKENS_FOR_SUMMARY,
  )
  let contextWindow = getContextWindowForModel(model)

  // 支援環境變數強制覆寫
  const autoCompactWindow = process.env.CLAUDE_CODE_AUTO_COMPACT_WINDOW
  // ...
  return contextWindow - reservedTokensForSummary
}
```

### 設計重點

為了確保模型需要觸發壓縮（Auto Compact）時，API 端仍然有足夠空間容納原始歷史對話，以及用於生成 Summary 的提示詞，系統會從總上下文（例如 200k）中預先劃出最高 20k 的預算空間（`MAX_OUTPUT_TOKENS_FOR_SUMMARY`）。

---

### 2.2 最大輸出 Token（Max Output Tokens）的效率最佳化

系統在向 API 發送請求時，為了提升服務叢集的利用率與優化排程速度（Slot Reservation），特別針對 `max_tokens` 做了限制設計。

```typescript
// src/utils/context.ts:18
// Capped default for slot-reservation optimization. BQ p99 output = 4,911
// tokens, so 32k/64k defaults over-reserve 8-16× slot capacity. With the cap
// enabled, <1% of requests hit the limit; those get one clean retry at 64k
export const CAPPED_DEFAULT_MAX_TOKENS = 8_000
export const ESCALATED_MAX_TOKENS = 64_000
```

這裡揭露了一個非常工程導向的細節：雖然 Claude 3.5 Sonnet 原生支援 8k 甚至更高的輸出能力，但實際分析顯示，業務場景中 99 百分位數的輸出大約只有 4,911 Tokens。

因此，即使模型本身能支援更長輸出，系統預設仍限制在 `8_000`。這樣做能大幅降低 API 層的 Slot 預約成本；若真的遇到輸出被截斷，再觸發一次 64k 的完整重試即可。

---

## 3. Auto-Compact 觸發策略

系統會透過每輪 API 呼叫回傳的 Token 消耗統計，持續維護並監控一套「接近閾值即觸發精簡」的循環機制。

**實際原始碼**（[`src/services/compact/autoCompact.ts:241`](../src/services/compact/autoCompact.ts)）：

```typescript
export async function autoCompactIfNeeded(
  messages: Message[],
  toolUseContext: ToolUseContext,
  cacheSafeParams: CacheSafeParams,
  querySource?: QuerySource,
  tracking?: AutoCompactTrackingState,
  snipTokensFreed?: number,
): Promise<{ wasCompacted: boolean; compactionResult?: CompactionResult }> {
  
  // 熔斷器：如果連續 compaction 失敗達到 3 次，就停止該會話的 autocompact 請求。
  // 避免不可恢復的超限請求反覆浪費大量 API 額度
  if (tracking?.consecutiveFailures !== undefined &&
      tracking.consecutiveFailures >= MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES) {
    return { wasCompacted: false }
  }

  const model = toolUseContext.options.mainLoopModel
  const shouldCompact = await shouldAutoCompact(messages, model, querySource, snipTokensFreed)

  if (!shouldCompact) {
    return { wasCompacted: false }
  }

  try {
    const compactionResult = await compactConversation(
      messages,
      toolUseContext,
      cacheSafeParams,
      true, // suppressFollowUpQuestions
    )
    return { wasCompacted: true, compactionResult, consecutiveFailures: 0 }
  } catch (error) {
    // 捕捉失敗並更新連續失敗計數，觸發 Circuit Breaker
    const nextFailures = (tracking?.consecutiveFailures ?? 0) + 1
    return { wasCompacted: false, consecutiveFailures: nextFailures }
  }
}
```

系統設計了雙重保護：

1. **緩衝邊界**：在上下文接近滿載前，預留 `13_000` Tokens（`AUTOCOMPACT_BUFFER_TOKENS`）提前觸發精簡。
2. **熔斷機制**：`MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` 用於避免極端情況（例如單張超大型圖片本身就超出上下文）造成無限壓縮與錯誤循環。

根據內部統計，這個小小的保護判斷每天可避免約 250K 次無效 API 死鎖呼叫。

---

## 4. 壓縮與上下文重建機制

當系統壓縮掉前面的 Messages 後，Agent 最害怕的並不是忘記早期閒聊，而是：

* 遺失已載入的外部資源檔案
* 中斷目前正在執行的工具狀態
* 遺失進行中的 Plan 與 Skill 狀態

因此，`compactConversation` 額外處理了大量「上下文重建（Context Reconstruction）」工作。

---

### 4.1 清理多媒體與低價值負載

在交給 Forked Agent 進行摘要之前，系統會先將非關鍵素材脫水，以避免 Summary API 本身因輸入過大而 OOM。

```typescript
// src/services/compact/compact.ts:145
export function stripImagesFromMessages(messages: Message[]): Message[] {
  // 移除使用者上傳的介面圖片、Tool 回傳的檔案等
  // 將所有 { type: 'image' } / { type: 'document' }
  // 替換成等效文字提示 [image]
}

// 移除後續 post-compact 會重新補回的內容
// 避免二次摘要造成幻覺
export function stripReinjectedAttachments(messages: Message[]): Message[] {
  // 例如移除 skill_discovery 等 attachment
}
```

---

### 4.2 API Prompt 快取共用

這是一個非常巧妙的工程細節。

雖然 Summary 是由 Forked Agent 執行（與主流程不同），但官方仍然選擇共享 Prompt Cache。

```typescript
// src/services/compact/compact.ts:435
// Forked Agent 共用主對話的 Prompt Cache。
// 測試（2026 年 1 月）顯示，這能大幅減少每次壓縮所需的頭部填充 Token 成本
const promptCacheSharingEnabled = getFeatureValue_CACHED_MAY_BE_STALE(
  'tengu_compact_cache_prefix',
  true,
)
```

這種做法能有效降低每次 Summary 時重複灌入 System Prompt 與工具定義所帶來的 Token 消耗。

---

### 4.3 PTL 防禦（Prompt Too Long Fallback）

如果上述所有措施仍然導致 Summary API 回傳 `Prompt Too Long`：

```typescript
// src/services/compact/compact.ts:462
// CC-1180: 若 compact request 本身也超限，就開始「剝洋蔥」。
// 每次移除 20% 的舊分組後重試。
// 這是最後的救命機制，雖然會有資訊損失，但能解救被鎖死的會話。
const truncated = ptlAttempts <= MAX_PTL_RETRIES
  ? truncateHeadForPTLRetry(messagesToSummarize, summaryResponse)
  : null
```

系統會開始逐步裁切更舊的歷史內容，直到 Summary Request 能夠成功送出為止。

雖然這種方式具有一定資訊損耗，但至少能避免整個對話永久卡死。

---

### 4.4 狀態重啟補償（State Re-injection）

當 Summary 完成後，原本龐大的訊息列表會被濃縮成一條簡短的 `Summary Message`。

但 Agent 對目前工作的理解不能因此中斷，因此系統會重新注入關鍵狀態。

```typescript
// src/services/compact/compact.ts:517
// ===== 狀態重建補償區 =====

// 1. 重新加入剛剛透過 FileReadTool 查看且仍保有快取的檔案（含截斷上限）
const fileAttachments = createPostCompactFileAttachments(preCompactReadFileState, ...)

// 2. 重新加入進行中的 Plan / Skill
const planAttachment = createPlanAttachmentIfNeeded(context.agentId)
const skillAttachment = createSkillAttachmentIfNeeded(context.agentId)

// 3. 將 Deferred Delta 工具協議重新發送給模型
for (const att of getDeferredToolsDeltaAttachment(...)) {
  postCompactFileAttachments.push(createAttachmentMessage(att))
}
```

---

## 5. 真正的「上下文壓縮」實際長相

綜合上述流程，Claude Code 在完成一次 Context 壓縮後，實際保留下來的內容大致如下：

```text
[System 邊界宣告]
+ [精簡後的文字摘要]
+ [目前正在查看的檔案內容截取]
+ [正在執行中的 Plan]
+ [仍然啟用中的 MCP Server 與 Tools 定義]
```

這套機制讓大模型即使釋放了龐大的歷史訊息，仍然能維持：

* 正在工作的上下文感知
* 工具鏈狀態
* 外部資源理解
* 長時程任務延續性

換句話說，即使歷史對話已被大量壓縮，Agent 依然像是：

> 坐在同一張工作桌前，手上仍拿著剛才使用中的工具與文件。

因此，後續任務可以幾乎無縫地銜接執行。

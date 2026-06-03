# 第十一章：Session Storage / Transcript / Resume 持久化機制

[返回總目錄](../README.md)

## 1. 本章導讀

這一章直接回答一個核心問題：

**Claude Code 的會話不是「記憶體裡聊完就算了」，而是被實作成一套 append-only transcript 日誌系統。`/resume` 也不是單純把舊訊息陣列重新塞回 REPL，而是必須經過「日誌載入 → metadata 恢復 → 鏈路修復 → UI 重新接管」這整條恢復流程。**

本章重點說明：

1. transcript 實際存在哪裡
2. 為什麼寫入採用 append-only JSONL
3. 哪些內容會進入 transcript，哪些不會
4. title / tag / agent / mode / worktree / PR 等 metadata 如何持久化
5. 本地 transcript、遠端 ingress、subagent sidechain 之間的關係
6. `/resume` 時如何從日誌重建出一條可繼續執行的會話鏈

本章主要依據以下實作：

* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)
* [`src/utils/sessionStoragePortable.ts`](../src/utils/sessionStoragePortable.ts)
* [`src/utils/conversationRecovery.ts`](../src/utils/conversationRecovery.ts)
* [`src/screens/ResumeConversation.tsx`](../src/screens/ResumeConversation.tsx)
* [`src/services/api/sessionIngress.ts`](../src/services/api/sessionIngress.ts)

先講結論：

Claude Code 的會話持久化並不是資料庫 snapshot 模型，而是以下這套分層架構：

```text
一、主 transcript
   - 每個 session 一個 .jsonl
   - user / assistant / attachment / system 以 append-only 方式寫入

二、附加 metadata 條目
   - summary / custom-title / tag / agent-setting / mode / worktree-state / pr-link
   - 與正文一起寫入 transcript，但恢復時會依 type 分開處理

三、subagent sidechain transcript
   - 每個 agent 各自獨立 .jsonl
   - 用於 fork / teammate / subagent 的恢復

四、遠端 ingress 副本
   - 主 transcript 的遠端 append 鏈
   - 用於 hydrate 與跨程序恢復

五、resume 恢復流程
   - 讀取 JSONL
   - 修復 compact / snip / progress / parallel tool result 造成的鏈路問題
   - 恢復 metadata / fileHistory / contextCollapse / worktree / agent 狀態
   - 最後再交還給 REPL
```

換句話說，這個專案把「會話狀態」拆成兩層：

* **寫入層盡量保持簡單**：只追加、不原地修改
* **恢復層負責處理複雜性**：讀取時補齊、修復、重建

---

# 2. 儲存模型：核心不是訊息陣列，而是 append-only JSONL 事件流

相關實作：

* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)

`sessionStorage.ts` 最關鍵的設計，不是「把訊息寫進檔案」，而是**把 transcript 視為事件流日誌，而不是可變 snapshot。**

## 2.1 哪些東西算 transcript

原始碼對「哪些算 transcript message」定義得非常清楚：

**真實原始碼** ([`src/utils/sessionStorage.ts:139`](../src/utils/sessionStorage.ts#L139))

```typescript
export function isTranscriptMessage(entry: Entry): entry is TranscriptMessage {
  return (
    entry.type === 'user' ||
    entry.type === 'assistant' ||
    entry.type === 'attachment' ||
    entry.type === 'system'
  )
}
```

對應註解也明確說明：

* `progress` 不屬於 transcript message
* `progress` 不能進入 `parentUuid` 主鏈
* 舊版本若把 progress 混進 transcript，恢復時會把真正的對話鏈截斷

這代表 Claude Code 的 transcript 設計目標非常明確：

* **保留真正影響上下文重建的訊息**
* **將高頻 UI 狀態排除在持久化層之外**

## 2.2 transcript 路徑不是固定的，而是會隨 session 切換

**真實原始碼** ([`src/utils/sessionStorage.ts:202`](../src/utils/sessionStorage.ts#L202))

```typescript
export function getTranscriptPath(): string {
  const projectDir = getSessionProjectDir() ?? getProjectDir(getOriginalCwd())
  return join(projectDir, `${getSessionId()}.jsonl`)
}
```

**真實原始碼** ([`src/utils/sessionStorage.ts:247`](../src/utils/sessionStorage.ts#L247))

```typescript
export function getAgentTranscriptPath(agentId: AgentId): string {
  const projectDir = getSessionProjectDir() ?? getProjectDir(getOriginalCwd())
  const sessionId = getSessionId()
  const subdir = agentTranscriptSubdirs.get(agentId)
  const base = subdir
    ? join(projectDir, sessionId, 'subagents', subdir)
    : join(projectDir, sessionId, 'subagents')
  return join(base, `agent-${agentId}.jsonl`)
}
```

這裡至少有三個重點：

1. **主 transcript 是 `sessionId.jsonl`**
2. **subagent transcript 不會和主鏈混寫，而是獨立 sidechain 檔案**
3. **路徑解析依賴 `sessionProjectDir` 與目前 sessionId，同一場會話在 resume / branch / switch 後仍能對應到正確目錄**

因此它不是「目前目錄下寫一份聊天記錄」，而是一個具備 session routing 能力的日誌儲存層。

---

# 3. 寫入路徑：先做非同步批次追加，再依 type 分流

相關實作：

* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)

## 3.1 底層寫盤器會先做批次 flush

**真實原始碼** ([`src/utils/sessionStorage.ts:634`](../src/utils/sessionStorage.ts#L634))

```typescript
private async appendToFile(filePath: string, data: string): Promise<void> {
  try {
    await fsAppendFile(filePath, data, { mode: 0o600 })
  } catch {
    await mkdir(dirname(filePath), { recursive: true, mode: 0o700 })
    await fsAppendFile(filePath, data, { mode: 0o600 })
  }
}
```

**真實原始碼** ([`src/utils/sessionStorage.ts:645`](../src/utils/sessionStorage.ts#L645))

```typescript
private async drainWriteQueue(): Promise<void> {
  for (const [filePath, queue] of this.writeQueues) {
    const batch = queue.splice(0)
    let content = ''
    for (const { entry } of batch) {
      const line = jsonStringify(entry) + '\n'
      ...
      content += line
    }
    await this.appendToFile(filePath, content)
  }
}
```

這段程式碼代表：

* session storage 並不是每來一筆就同步 `writeFile`
* 資料會先進入記憶體 queue，再由 `drainWriteQueue()` 批次 flush
* 檔案與目錄權限也固定為 `0600 / 0700`

這是一種典型的日誌系統設計：

* append 簡單
* crash recovery 容易
* 不需要每次都重寫整份 transcript

## 3.2 `appendEntry()` 才是真正的「分流器」

`appendEntry()` 是整個持久化系統的主入口。它決定一條 entry 應該：

* 寫入主 transcript
* 寫入 sidechain transcript
* 僅更新 metadata
* 是否同步送往遠端 ingress

可以把它整理成以下偽程式碼：

```typescript
async function appendEntry(entry, sessionId) {
  if (目前 session 檔案尚未 materialize) {
    pendingEntries.push(entry)
    return
  }

  if (entry 是 summary/title/tag/mode/worktree/pr-link 等 metadata) {
    enqueueWrite(mainSessionFile, entry)
    return
  }

  if (entry.type === 'content-replacement') {
    target = entry.agentId ? agentSidechainFile : mainSessionFile
    enqueueWrite(target, entry)
    return
  }

  // 剩下的是 transcript message
  target = entry.isSidechain ? agentSidechainFile : mainSessionFile

  if (target 是 sidechain 本地檔案) {
    // 允許與主鏈重複 UUID，確保 fork 後上下文完整
    enqueueWrite(target, entry)
    return
  }

  if (uuid 尚未寫入過) {
    enqueueWrite(mainSessionFile, entry)
    messageSet.add(entry.uuid)
    persistToRemote(sessionId, entry)
  }
}
```

這個設計非常重要，因為它解決了兩個互相衝突的需求：

1. **主 transcript 不能重複寫入同一 UUID**
   否則 resume 時會出現重複鏈路與遠端 409 衝突

2. **sidechain 又必須允許繼承訊息重複出現**
   否則 fork / subagent 恢復時會遺失父上下文

原始碼對此寫得非常直白：

**真實原始碼** ([`src/utils/sessionStorage.ts:1212`](../src/utils/sessionStorage.ts#L1212))

```typescript
const isAgentSidechain =
  entry.isSidechain && entry.agentId !== undefined
const targetFile = isAgentSidechain
  ? getAgentTranscriptPath(asAgentId(entry.agentId!))
  : sessionFile

const isNewUuid = !messageSet.has(entry.uuid)
if (isAgentSidechain || isNewUuid) {
  void this.enqueueWrite(targetFile, entry)

  if (!isAgentSidechain) {
    messageSet.add(entry.uuid)
    if (isTranscriptMessage(entry)) {
      await this.persistToRemote(sessionId, entry)
    }
  }
}
```

結論非常清楚：

**主鏈去重、sidechain 保真、遠端只跟主鏈同步。**

---

# 4. metadata 持久化：不是獨立資料庫，而是「同日誌寫入 + 尾端重掛」

相關實作：

* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)

許多專案會把 title、tag、mode、PR 關聯等 metadata 獨立放進 SQLite 或 JSON sidecar。Claude Code 沒這麼做，而是依然寫回 transcript，但多了一個很重要的機制：

**metadata 會週期性重新掛到 transcript 尾端。**

## 4.1 為什麼要重掛到尾端

原始碼註解說得非常清楚：

**真實原始碼** ([`src/utils/sessionStorage.ts:686`](../src/utils/sessionStorage.ts#L686))

```typescript
/**
 * Re-append cached session metadata to the end of the transcript file.
 * This ensures metadata stays within the tail window that readLiteMetadata
 * reads during progressive loading.
 */
```

也就是說，系統有兩種讀取模式：

1. **完整恢復**
   讀取 transcript 全量內容

2. **lite 列表讀取**
   只讀頭尾 window，用來快速顯示 session 列表、title、tag、firstPrompt

如果 title / tag 太早寫進 transcript，後續對話越來越長時，它們就會被「擠出 tail window」，列表頁便無法讀到。因此必須反覆重掛到 EOF。

## 4.2 `reAppendSessionMetadata()` 的實際邏輯

它不是盲目把 cache 重寫一次，而是先吸收 tail 中較新的值，再重新掛回：

```typescript
function reAppendSessionMetadata(skipTitleRefresh = false) {
  tail = readFileTailSync(sessionFile)

  // 先從 tail 吸收外部 SDK 修改過的新 title/tag
  // 避免本地 cache 又覆蓋回舊值
  refreshTitleAndTagFromTail(tail)

  append(last-prompt)
  append(custom-title)
  append(tag)
  append(agent-name)
  append(agent-color)
  append(agent-setting)
  append(mode)
  append(worktree-state)
  append(pr-link)
}
```

這個機制有三層意義：

1. **讓漸進式 session 列表能快速從 tail 讀到 metadata**
2. **讓 resume 後尚未送出新訊息的 session，也能在退出時落盤 metadata**
3. **兼容外部 SDK / 其他程序對 title、tag 的修改**

## 4.3 resume 時為什麼還需要 `adoptResumedSessionFile()`

**真實原始碼** ([`src/utils/sessionStorage.ts:1511`](../src/utils/sessionStorage.ts#L1511))

```typescript
export function adoptResumedSessionFile(): void {
  const project = getProject()
  project.sessionFile = getTranscriptPath()
  project.reAppendSessionMetadata(true)
}
```

這一步專門解決一個實際問題：

* 使用者 resume 舊 session
* 修改了 title 或其他 metadata
* 但尚未送出新訊息就離開

如果此時 `sessionFile` 仍是 `null`，退出清理邏輯雖然有 cache，但實際上不會寫入磁碟。

`adoptResumedSessionFile()` 的作用，就是在 resume 後立刻把「目前持久化目標」重新綁定到舊 transcript，讓後續 metadata 重掛有真正的寫入位置。

## 4.4 metadata 恢復不是重建 UI，而是恢復記憶體 cache

**真實原始碼** ([`src/utils/sessionStorage.ts:2758`](../src/utils/sessionStorage.ts#L2758))

```typescript
export function restoreSessionMetadata(meta: {
  customTitle?: string
  tag?: string
  agentName?: string
  agentColor?: string
  agentSetting?: string
  mode?: 'coordinator' | 'normal'
  worktreeSession?: PersistedWorktreeSession | null
  prNumber?: number
  prUrl?: string
  prRepository?: string
}): void
```

它恢復的不是「畫面狀態」，而是 `Project` 裡的 session cache。

後續：

* agent banner
* mode
* worktree
* 結束時 metadata 重掛

都依賴這份 cache。

---

# 5. transcript 不只有本地檔案，還有遠端 ingress 副本

相關實作：

* [`src/services/api/sessionIngress.ts`](../src/services/api/sessionIngress.ts)
* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)

Claude Code 的 session persistence 並不是純本地行為。主 transcript message 在本地 append 的同時，也可能增量同步到遠端 ingress。

## 5.1 遠端不是上傳整份檔案，而是 append 鏈

**真實原始碼** ([`src/services/api/sessionIngress.ts:57`](../src/services/api/sessionIngress.ts#L57))

```typescript
async function appendSessionLogImpl(sessionId, entry, url, headers) {
  const lastUuid = lastUuidMap.get(sessionId)
  if (lastUuid) {
    requestHeaders['Last-Uuid'] = lastUuid
  }

  const response = await axios.put(url, entry, { ... })
}
```

這代表遠端協議不是「整份 transcript 上傳」，而是：

* 每次 PUT 一條 entry
* 透過 `Last-Uuid` 做 optimistic concurrency control
* 服務端若回傳 409，client 會先吸收 server 最新 UUID，再重新重試

## 5.2 同一個 session 的遠端 append 必須序列化

**真實原始碼** ([`src/services/api/sessionIngress.ts:24`](../src/services/api/sessionIngress.ts#L24))

```typescript
const sequentialAppendBySession = new Map(...)
```

對應的 `getOrCreateSequentialAppend()` 會為每個 session 建立一條順序執行 queue，避免同一 session 並發寫入遠端時發生鏈頭競爭。

這與本地 append-only 設計是互補的：

* 本地允許高頻非同步批次 append
* 遠端則要求單 session 順序寫入

## 5.3 resume/hydrate 時可以反向把遠端 transcript 拉回本地

**真實原始碼** ([`src/utils/sessionStorage.ts:1587`](../src/utils/sessionStorage.ts#L1587))

```typescript
export async function hydrateRemoteSession(sessionId: string, ingressUrl: string) {
  const remoteLogs = (await sessionIngress.getSessionLogs(sessionId, ingressUrl)) || []
  const sessionFile = getTranscriptPathForSession(sessionId)
  const content = remoteLogs.map(e => jsonStringify(e) + '\n').join('')
  await writeFile(sessionFile, content, ...)
}
```

也就是說，遠端 ingress 不只是備份，還能作為 hydrate source。

另一個變體 `hydrateFromCCRv2InternalEvents()`，甚至會把 foreground transcript 與 subagent transcript 分別寫回本地。

結論：

**本地 transcript 是執行時主副本，遠端 ingress 是可回灌的增量副本。**

---

# 6. 快速列表與大型檔案載入：讀取層不是全量 parse，而是分層最佳化

相關實作：

* [`src/utils/sessionStoragePortable.ts`](../src/utils/sessionStoragePortable.ts)
* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)

## 6.1 session 列表不是每次都全量 parse transcript

`sessionStoragePortable.ts` 提供了一套 lite reader：

**真實原始碼** ([`src/utils/sessionStoragePortable.ts:17`](../src/utils/sessionStoragePortable.ts#L17))

```typescript
export const LITE_READ_BUF_SIZE = 65536
```

它只讀檔案頭尾 64KB，並提取：

* first prompt
* custom title
* tag
* 其他列表展示用的輕量 metadata

`extractFirstPromptFromHead()` 的實作也相當務實：

* 跳過 `tool_result`
* 跳過 `isMeta`
* 跳過 compact summary
* 跳過 `<command-name>` 包裝與系統自動注入片段

因此 session 列表頁不是透過「反序列化整段對話」完成，而是依賴：

**頭尾 window + 欄位提取。**

## 6.2 大型 transcript 的完整恢復也不是直接整檔讀入

**真實原始碼** ([`src/utils/sessionStorage.ts:3511`](../src/utils/sessionStorage.ts#L3511))

```typescript
if (size > SKIP_PRECOMPACT_THRESHOLD) {
  const scan = await readTranscriptForLoad(filePath, size)
  buf = scan.postBoundaryBuf
  hasPreservedSegment = scan.hasPreservedSegment
  if (scan.boundaryStartOffset > 0) {
    metadataLines = await scanPreBoundaryMetadata(filePath, scan.boundaryStartOffset)
  }
}
```

意思是：

* transcript 太大時，不直接整份丟給 JSON parser
* 先掃描 compact boundary
* boundary 前的廢棄歷史盡量裁掉
* 但 boundary 前的 metadata 行仍會另外保留，避免 title / mode / agent-setting 遺失

`readTranscriptForLoad()` 本身就是專門處理這件事：

**真實原始碼** ([`src/utils/sessionStoragePortable.ts:717`](../src/utils/sessionStoragePortable.ts#L717))

```typescript
export async function readTranscriptForLoad(filePath, fileSize): Promise<{
  boundaryStartOffset: number
  postBoundaryBuf: Buffer
  hasPreservedSegment: boolean
}>
```

因此恢復層其實不是單純：

```typescript
readFile -> parseJSONL
```

而是：

```typescript
if (檔案很大) {
  buf = 僅讀取 compact boundary 後仍有效的部分
  metadata = 從 boundary 前額外補掃 session-scoped metadata
} else {
  buf = readFile(filePath)
}
```

---

# 7. 完整恢復：`loadTranscriptFile()` 不是讀日誌，而是在重建會話圖

相關實作：

* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)

`loadTranscriptFile()` 是本章最核心的函式。它不是單純「把 JSONL parse 成陣列」，而是在做以下事情：

1. 依 entry type 分流到不同 Map
2. 橋接舊版 progress 鏈
3. 套用 compact / preserved segment / snip 修復
4. 收集 file history、attribution、content replacement、context collapse
5. 重新計算 leaf UUID

可以整理成以下偽程式碼：

```typescript
async function loadTranscriptFile(filePath) {
  messages = new Map()
  summaries = new Map()
  titles = new Map()
  tags = new Map()
  agentSettings = new Map()
  contentReplacements = new Map()
  contextCollapseCommits = []

  buf = maybeReadPostCompactRegionOnly(filePath)
  metadataLines = maybeScanPreBoundaryMetadata(filePath)

  for (line of metadataLines) {
    restoreSessionScopedMaps(line)
  }

  progressBridge = new Map()
  for (entry of parseJSONL(buf)) {
    if (entry is legacy progress) {
      progressBridge[entry.uuid] = resolvedParent
      continue
    }

    if (entry is transcript message) {
      if (entry.parentUuid 指向 legacy progress) {
        entry.parentUuid = progressBridge[parent]
      }
      messages.set(entry.uuid, entry)
      continue
    }

    switch (entry.type) {
      case 'summary': ...
      case 'custom-title': ...
      case 'tag': ...
      case 'agent-setting': ...
      case 'content-replacement': ...
      case 'marble-origami-commit': ...
    }
  }

  applyPreservedSegmentRelinks(messages)
  applySnipRemovals(messages)
  leafUuids = recomputeLeaves(messages)

  return allMapsAndLeafs
}
```

這代表 Claude Code 的 transcript loader 實際上是在重建一張「會話圖」，而不是單純還原聊天記錄。

---

# 8. resume 修復：為什麼讀取後還需要鏈路補救

相關實作：

* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)
* [`src/utils/conversationRecovery.ts`](../src/utils/conversationRecovery.ts)

append-only 日誌的優點是寫入簡單，但代價是讀取端必須更強健。因此 Claude Code 額外加入了多層恢復修復邏輯。

## 8.1 `applySnipRemovals()` 不只刪訊息，還會重新接 parentUuid

**真實原始碼** ([`src/utils/sessionStorage.ts:1982`](../src/utils/sessionStorage.ts#L1982))

它處理的是：

* 某段訊息被 snip
* 但倖存訊息的 `parentUuid` 仍指向已刪除區段中的訊息

如果只是刪除、不重接，整條恢復鏈就會直接中斷。

這個函式會沿著被刪訊息自己的 `parentUuid` 持續往前追，直到找到仍存在的祖先，再把倖存訊息重新接回去。

這已經不是一般聊天產品會做的事，而代表 transcript 在這裡其實是：

**可修復的圖結構，而不是靜態陣列。**

## 8.2 `buildConversationChain()` 不只是回溯，還會補 parallel tool result

**真實原始碼** ([`src/utils/sessionStorage.ts:2069`](../src/utils/sessionStorage.ts#L2069))

```typescript
export function buildConversationChain(messages, leafMessage) {
  ...
  transcript.reverse()
  return recoverOrphanedParallelToolResults(messages, transcript, seen)
}
```

後面的 `recoverOrphanedParallelToolResults()` 專門處理一種很棘手的情況：

* assistant 一次輸出多個平行 tool_use
* streaming 過程中被拆成多個 assistant message
* tool_result 分別掛在不同 assistant block
* 若只靠單 parent 鏈逆推，只會保留其中一支

因此恢復時必須額外：

* 補兄弟節點
* 補孤立 tool_result

這也是為什麼 resume 不能只依賴 `parentUuid` 單鏈遍歷。

## 8.3 `checkResumeConsistency()` 還會做恢復一致性檢查

**真實原始碼** ([`src/utils/sessionStorage.ts:2224`](../src/utils/sessionStorage.ts#L2224))

它會把最新 checkpoint 中記錄的 `messageCount`，與目前恢復出的 chain 長度比較，專門監控：

* 執行時看到的會話
* resume 後實際恢復出的會話

是否產生 drift。

這表示作者已經把 resume drift 視為正式線上風險，而不是理論問題。

---

# 9. `/resume` 主鏈：conversationRecovery 負責把「日誌」重新變成「可繼續執行的訊息流」

相關實作：

* [`src/utils/conversationRecovery.ts`](../src/utils/conversationRecovery.ts)

`loadConversationForResume()` 是 resume 入口，不論來源是：

* 最近一次會話
* 指定 sessionId
* 指定 `.jsonl` 路徑
* 已載入的 `LogOption`

最後都會匯聚到同一套恢復邏輯。

## 9.1 它做的不是單步讀取，而是完整恢復編排

可以整理成以下偽程式碼：

```typescript
async function loadConversationForResume(source) {
  log = resolveSourceToLogOrJsonl(source)

  if (log is lite log) {
    log = loadFullLog(log)
  }

  sessionId = resolveSessionId(log)
  copyPlanForResume(log, sessionId)
  copyFileHistoryForResume(log)

  messages = log.messages
  checkResumeConsistency(messages)

  restoreSkillStateFromMessages(messages)

  deserialized = deserializeMessagesWithInterruptDetection(messages)
  messages = deserialized.messages

  hookMessages = processSessionStartHooks('resume', { sessionId })
  messages.push(...hookMessages)

  return {
    messages,
    turnInterruptionState,
    fileHistorySnapshots,
    attributionSnapshots,
    contentReplacements,
    contextCollapseCommits,
    session metadata...
  }
}
```

其中幾個容易忽略但很重要的點：

1. **resume 前會恢復 invoked skills 狀態**
   否則再次 compact 時可能遺失 skill 狀態

2. **會過濾 unresolved tool uses、orphaned thinking-only messages、純空白 assistant**
   確保恢復後 transcript 對 API 仍合法

3. **會檢測 interrupted turn，必要時注入 `Continue from where you left off.`**
   將「中斷的舊會話」重新變成「可繼續執行的目前會話」

4. **會重新執行 session start hooks**
   表示 resume 不是靜態回放，而是一次新的 runtime takeover

---

# 10. UI Resume：真正把恢復結果接回 REPL 的是 `ResumeConversation`

相關實作：

* [`src/screens/ResumeConversation.tsx`](../src/screens/ResumeConversation.tsx)

`ResumeConversation.tsx` 並不只是呼叫 `loadConversationForResume()`，而是負責把「恢復出的 runtime state」重新接回目前程序。

核心流程可整理成：

```typescript
result = await loadConversationForResume(log)

if (result.sessionId && !forkSession) {
  switchSession(result.sessionId)
  renameRecordingForSession()
  resetSessionFilePointer()
  restoreCostStateForSession(result.sessionId)
}

restoreAgentFromSession(...)
restoreSessionMetadata(result)
restoreWorktreeForResume(result.worktreeSession)

if (result.sessionId) {
  adoptResumedSessionFile()
}

restoreContextCollapse(...)

render(<REPL initialMessages={result.messages} ... />)
```

這段邏輯說明：

resume 真正恢復的不只是訊息，而是：

* sessionId
* asciicast 錄製檔名
* cost tracker
* agent identity
* session metadata cache
* worktree 狀態
* context collapse 持久化狀態
* 最後才是 REPL 初始訊息集

因此 `/resume` 本質上是一次：

**runtime state takeover**

而不是單純「把舊 transcript 打開看看」。

---

# 11. 技術結論：寫入路徑刻意保持簡單，複雜性全部壓到恢復路徑

這整套實作的技術取向非常明確。

## 11.1 優點

* 寫入簡單、append-only，crash 後更容易保留證據
* transcript、metadata、subagent、remote ingress 可增量同步
* 大型檔案有 lite reader 與 pre-compact skip，不需每次全量 parse
* resume 具備強韌兼容能力，可修復舊版 progress、snip、parallel tool result、interrupted turn

## 11.2 代價

* 讀取路徑明顯比寫入路徑複雜許多
* transcript 已不是線性訊息陣列，而是具修復規則的圖結構
* compact / preserved segment / sidechain / content replacement / context collapse 都提高了恢復鏈維護難度

## 11.3 最關鍵的判斷

Claude Code 的 Session Storage 並不是「本地聊天記錄檔」，而是：

**一套以 JSONL 為底層媒介、支援 metadata 尾端重掛、支援 sidechain、支援 remote ingress、支援恢復修復與 runtime takeover 的會話日誌系統。**

這也是為什麼 `sessionStorage.ts` 會如此龐大。

因為它承擔的並不是單純 IO 功能，而是整個 agent runtime 的長期狀態基礎設施。

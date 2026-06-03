# 元件體系詳解（五）：核心元件函式級實作拆解

[返回總目錄](../../README.md)

[上一章：元件索引、長尾元件與目錄映射](./04-component-index.md)

[下一章：平台控制面函式級實作導覽](./06-function-level-platform-walkthrough.md)

## 1. 本章導讀

本章會把分析粒度進一步下壓到「函式級」。這裡不再只是描述某個檔案負責什麼，而是明確拆到：

* 哪個函式負責狀態建立
* 哪個函式負責過濾、折疊、分發
* 哪個函式負責效能最佳化
* 哪個函式負責輸入與渲染之間的銜接

核心範圍包括：

* `AppStateProvider` 與狀態切片 hooks
* `Messages` 裡的 transcript 預處理函式
* `VirtualMessageList` 裡的虛擬滾動／搜尋函式
* `MessageRow` 與 `Message` 的分發函式
* `PromptInput` 裡的輸入協調輔助函式

---

## 2. 根狀態層函式

### 2.1 `AppStateProvider(...)`

位置：

* [`src/state/AppState.tsx`](../../src/state/AppState.tsx)

實作職責：

* 先檢查 `HasAppStateContext`，禁止巢狀 provider
* 透過 `createStore(initialState ?? getDefaultAppState(), onChangeAppState)` 延遲初始化 store
* 在 `useEffect` 中檢查 `toolPermissionContext.isBypassPermissionsModeAvailable`
* 若遠端設定要求停用 bypass，則呼叫內部 `_temp(prev)` 把 `toolPermissionContext` 替換成停用版本
* 使用 `useSettingsChange(onSettingsChange)` 將 settings 變更同步回 store
* 最後把 `MailboxProvider`、`VoiceProvider`、`AppStoreContext.Provider` 一起掛載

這代表 `AppStateProvider` 並不是純容器，而是「狀態來源 + 設定同步 + 權限模式修正」的複合入口。

### 2.2 `useAppState(selector)`

實作職責：

* 透過 `useAppStore()` 取得 store
* 建立 `get()`，每次從 `store.getState()` 取得最新狀態後執行 selector
* 再使用 `useSyncExternalStore(store.subscribe, get, get)` 訂閱狀態切片

關鍵點：

* 它不是回傳整棵狀態樹，而是強制呼叫端只取需要的切片
* 搭配 `Object.is` 語義，避免不相關元件重新渲染

這也是為什麼上層元件大量使用 `useAppState(s => s.xxx)`，而不是把整包狀態物件一路往下傳。

### 2.3 `useSetAppState()` / `useAppStateStore()`

實作職責：

* `useSetAppState()` 直接回傳 `store.setState`
* `useAppStateStore()` 直接回傳 store 本體

它們的意義在於把「訂閱」與「寫入」拆開。只寫不讀的元件，不會因為狀態更新而重新渲染。

### 2.4 `useAppStateMaybeOutsideOfProvider(selector)`

實作職責：

* 當外層不存在 `AppStateProvider` 時回傳 `undefined`
* 仍然走 `useSyncExternalStore`

這讓少數可脫離主工作台重複使用的元件，能在測試或工具場景中安全執行。

---

## 3. Messages 裡的函式級設計

位置：

* [`src/components/Messages.tsx`](../../src/components/Messages.tsx)

### 3.1 `filterForBriefTool(messages, briefToolNames)`

實作職責：

* 建立 `nameSet` 與 `briefToolUseIDs`
* 第一輪透過 assistant `tool_use` 找出 Brief 工具呼叫，並記錄其 `id`
* 保留：

  * 非 `api_metrics` 的 system message
  * API error assistant message
  * Brief tool_use message
  * 對應的 user tool_result
  * 非 meta 的真實 user 輸入
  * `queued_command` 且 `commandMode === 'prompt'` 的 attachment
* 捨棄其他一般 assistant text

這個函式的本質，是把 Brief 模式重新定義成「只顯示 Brief 相關訊息與真實使用者輸入」的專用視圖。

### 3.2 `dropTextInBriefTurns(messages, briefToolNames)`

實作職責：

* 先依照「非 meta user message」切分 turn
* 為每個 assistant text block 標記所屬 turn
* 若某個 turn 內出現 Brief `tool_use`，則移除同 turn 的 assistant text

與 `filterForBriefTool` 的差異：

* 前者是嚴格的視圖過濾
* 後者是 transcript 模式中的「去重清洗」

### 3.3 `computeSliceStart(collapsed, anchorRef, cap, step)`

實作職責：

* 根據 `anchorRef.current.uuid` 在 `collapsed` 中尋找目前錨點
* 若 uuid 遺失，則退回歷史 index
* 當 `collapsed.length - start > cap + step` 時推進視窗
* 再使用目前 `start` 對應的 message 反向刷新 anchor

這個函式專門服務於「非虛擬化路徑」的訊息截斷，其核心不是單純 `slice(-N)`，而是透過 uuid + idx 組合錨點避免：

* 訊息群組重排時視窗抖動
* compaction 後突然跳回 0
* 終端 scrollback 因前段裁切不斷重置

### 3.4 `shouldRenderStatically(message, streamingToolUseIDs, inProgressToolUseIDs, siblingToolUseIDs, screen, lookups)`

實作職責：

* transcript 模式下一律回傳 `true`
* 一般 user／assistant／attachment message：

  * 沒有 `toolUseID` 就可靜態
  * 若存在於 `streamingToolUseIDs` 或 `inProgressToolUseIDs` 中則維持動態
  * 有未解決 `PostToolUse` hook 時維持動態
  * 否則要求 sibling tool use 全部 resolved
* system `api_error` 維持動態
* `grouped_tool_use` 需組內全部 resolved
* `collapsed_read_search` 在 prompt 模式永遠動態

這個函式是訊息穩定渲染策略的核心。它決定哪些列可以凍結，哪些列必須持續隨工具狀態更新。

---

## 4. VirtualMessageList 裡的函式級設計

位置：

* [`src/components/VirtualMessageList.tsx`](../../src/components/VirtualMessageList.tsx)

### 4.1 `defaultExtractSearchText(msg)`

實作職責：

* 透過 `WeakMap` 快取 `renderableSearchText(msg)` 的 lower 結果

這是 transcript 搜尋的預設文字提取器。沒有它，輸入搜尋關鍵字時，每次都要重新進行文字下沉與 lower。

### 4.2 `stickyPromptText(msg)` / `computeStickyPromptText(msg)`

實作職責：

* `stickyPromptText` 使用 `WeakMap` 做快取
* `computeStickyPromptText` 只辨識兩類「真實使用者輸入」：

  * `user` message 中的 text block
  * `attachment.type === 'queued_command'` 的 mid-turn 使用者輸入
* 會先呼叫 `stripSystemReminders(raw)`
* 若文字以 `<` 開頭或為空，則視為不是真實使用者輸入

這兩個函式直接支撐 sticky prompt header。重點不在格式化，而在於「過濾掉 system reminder、XML 包裝內容與偽輸入」。

### 4.3 `VirtualMessageList(...)`

實作職責：

* 維護 `keysRef`，對 append-only 訊息流做增量 key 追加
* 呼叫 `useVirtualScroll(scrollRef, keys, columns)` 取得：

  * `range`
  * `measureRef`
  * `offsets`
  * `getItemTop`
  * `getItemElement`
  * `scrollToIndex`
* 透過 `useImperativeHandle(cursorNavRef, ...)` 暴露游標導航介面：

  * `enterCursor`
  * `navigatePrev`
  * `navigateNext`
  * `navigatePrevUser`
  * `navigateNextUser`
  * `navigateTop`
  * `navigateBottom`
* 透過 `jumpState` 與 `scanRequestRef` 組織跳轉、搜尋與高亮

這不只是單純的列表元件，而是「虛擬滾動 + 導航控制器 + 搜尋高亮控制器」的複合體。

### 4.4 `VirtualItem(...)`

實作職責：

* 為每條訊息包裝一層穩定事件容器
* 降低 per-item 閉包分配
* 把 `measureRef(k)`、hover／click 等與虛擬列表相關的行為綁定到單項上

這個函式存在的主要理由是效能，而不是業務語義。

### 4.5 `StickyTracker(...)`

實作職責：

* 使用 `useSyncExternalStore(subscribe, snapshot)` 訂閱滾動狀態
* 根據 `scrollTop + pendingDelta` 算出目前可見視窗頂部
* 從 mounted range 中反向找出 `firstVisible`
* 再往前尋找最近一個可作為 sticky prompt 的真實使用者輸入
* 過濾「提示文字其實仍在畫面頂部可見」的重複情況

它把「頂部應該顯示哪條歷史 prompt」從滾動行為中即時推導出來，是 transcript 可讀性設計的重要一部分。

---

## 5. MessageRow 裡的函式級設計

位置：

* [`src/components/MessageRow.tsx`](../../src/components/MessageRow.tsx)

### 5.1 `hasContentAfterIndex(messages, index, tools, streamingToolUseIDs)`

實作職責：

* 向後掃描訊息陣列
* 跳過：

  * assistant thinking / redacted thinking
  * 可折疊的 read/search tool_use
  * streaming 中的非折疊 tool_use
  * system / attachment
  * user tool_result
  * 臨時 grouped collapsible tool_use
* 一旦遇到真正內容則回傳 `true`

它的目標是判斷 collapsed read/search 群組後方是否已經出現真實內容，以決定該群組是否還需要維持「進行中」狀態。

### 5.2 `MessageRowImpl(...)`

實作職責：

* 判斷目前訊息是否為 grouped / collapsed 類型
* 計算 `isActiveCollapsedGroup`
* 抽取 `displayMsg`
* 取得 `progressMessagesForMessage`
* 呼叫 `shouldRenderStatically(...)`
* 根據 `inProgressToolUseIDs` 計算 `shouldAnimate`

因此 `MessageRowImpl` 更像是「單條訊息渲染前的狀態預計算層」。

### 5.3 `isMessageStreaming(...)` / `allToolsResolved(...)`

這兩個函式是列級狀態判斷輔助：

* `isMessageStreaming` 判斷某條訊息是否仍位於 streaming 集合中
* `allToolsResolved` 判斷相關 tool use 是否已全部 resolved

它們服務於 `areMessageRowPropsEqual(...)` 與渲染凍結策略。

### 5.4 `areMessageRowPropsEqual(prev, next)`

實作職責：

* 只有真正影響目前列顯示時才回傳 `false`
* 避免每次全域訊息變化都導致整個 transcript 列級重新渲染

這是 `MessageRow` 效能設計的重要核心之一。

---

## 6. Message 裡的函式級設計

位置：

* [`src/components/Message.tsx`](../../src/components/Message.tsx)

### 6.1 `MessageImpl(...)`

實作職責：

* 根據 `message.type` 分發給不同渲染分支
* attachment 走 `AttachmentMessage`
* assistant 走 `AssistantMessageBlock` 逐 block 渲染
* user 走 `UserMessage(...)`
* system / grouped / collapsed 走對應專用元件

它是訊息類型分發器，不負責複雜業務判斷，只負責把「標準訊息結構」交給正確葉節點元件。

### 6.2 `UserMessage(...)`

實作職責：

* 根據使用者訊息中的 block／附件類型，決定是文字、圖片還是工具結果訊息
* 對 bash output、memory input、teammate/channel message 等走不同 UI

這一層把所有「使用者側產物」統一成一套可見語義。

### 6.3 `AssistantMessageBlock(...)`

實作職責：

* `CONNECTOR_TEXT` 開啟時，可把 connector_text 偽裝成一般 text block
* `tool_use` 走 `AssistantToolUseMessage`
* `text` 走 `AssistantTextMessage`
* `redacted_thinking` 與 `thinking` 在非 transcript 且非 verbose 時直接隱藏
* `thinking` 還會比較 `thinkingBlockId === lastThinkingBlockId`，在 transcript 中隱藏舊 thinking
* `server_tool_use` / `advisor_tool_result` 則轉交 `AdvisorMessage`
* 未知 block 直接記錄錯誤日誌

它是 assistant content block 的正式分發器，也是 thinking 可見性策略的落點。

### 6.4 `hasThinkingContent(m)`

實作職責：

* 僅對 assistant message 檢查其 content 中是否包含 `thinking` 或 `redacted_thinking`

這個函式雖然很短，但直接被 `areMessagePropsEqual(...)` 使用，用來避免「lastThinkingBlockId 變化時重新渲染所有無 thinking 的訊息」。

### 6.5 `areMessagePropsEqual(prev, next)`

實作職責：

* 比較 `message.uuid`
* 只有目前訊息真的包含 thinking 內容時，才關心 `lastThinkingBlockId` 變化
* 僅當該訊息是否為 `latestBashOutputUUID` 發生變化時才重新渲染
* 對 transcript mode、containerWidth、verbose 等關鍵顯示項做細粒度比較

這個函式充分體現了該專案對終端長會話效能的高度敏感。

---

## 7. PromptInput 裡的函式級設計

位置：

* [`src/components/PromptInput/PromptInput.tsx`](../../src/components/PromptInput/PromptInput.tsx)

### 7.1 `PromptInput(...)`

實作職責：

* 建立輸入相關狀態：

  * `isAutoUpdating`
  * `exitMessage`
  * `cursorOffset`
* 使用 `lastInternalInputRef` 區分「外部注入輸入」與「內部編輯輸入」
* 暴露 `insertTextRef.current`，提供：

  * `insert(text)`
  * `setInputWithCursor(value, cursor)`
* 從 `AppState` 讀取大量工作台狀態：

  * tasks
  * bridge 狀態
  * team context
  * prompt suggestion / speculation
  * teammate view / expandedView
* 持續聯動 queued commands、history、typeahead、overlay、voice、dialogs 等行為

這個函式本質上是輸入行為協調器。它不只是繪製輸入框，而是統一協調「文字、佇列、建議、浮層、bridge、team、history」。

### 7.2 `getInitialPasteId(messages)`

實作職責：

* 遍歷歷史 user messages
* 從 `imagePasteIds` 與 text block 中的 `parseReferences(block.text)` 找出最大 paste id
* 回傳 `maxId + 1`

它解決的是「新貼上的內容引用編號不能與歷史衝突」的問題。

### 7.3 `buildBorderText(showFastIcon, showFastIconHint, fastModeCooldown)`

實作職責：

* 若不顯示 fast icon，回傳 `undefined`
* 否則組合頂部邊框提示內容：

  * 僅 icon
  * 或 `icon + /fast` 提示

這是純展示函式，但把 fast mode 的視覺提示統一成固定邊框文字結構。

---

## 8. 本章小結

完成函式級拆解後，可以更清楚看到：

* `AppStateProvider` 與 `useAppState` 負責建立「切片訂閱式」全域狀態基座。
* `Messages` 的核心函式負責 Brief 過濾、視窗錨定與靜態／動態渲染判定。
* `VirtualMessageList` 的核心函式負責虛擬滾動、搜尋、高亮與 sticky prompt。
* `MessageRow`、`MessageImpl`、`AssistantMessageBlock` 組成訊息語義到顯示語義的三級函式鏈。
* `PromptInput` 則是輸入協調器，其輔助函式負責游標插入、貼上編號與邊框提示。

也就是說，這套核心互動元件真正的複雜度，已經明確下沉到函式級策略，而不只是停留在目錄結構層面。

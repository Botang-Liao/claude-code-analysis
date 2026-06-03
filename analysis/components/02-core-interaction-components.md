# 元件體系詳解（二）：核心互動元件與訊息／輸入主鏈路

[返回總目錄](../../README.md)

[上一章：元件總覽、分層與依賴主幹](./01-component-architecture-overview.md)

[下一章：平台能力元件](./03-platform-components.md)

---

## 1. 本章導讀

本章聚焦最核心的使用者互動主鏈路，也就是使用者每次真正看到、滾動、輸入與確認的那條核心流程：

`App -> Messages -> VirtualMessageList -> MessageRow -> Message -> messages/*`

以及：

`PromptInput -> footer / suggestions / dialogs / queued commands / history / typeahead`

先講結論：這裡不是「一個聊天面板 + 一個輸入框」，而是「一個訊息工作台 + 一個輸入編排器」。

---

## 2. App：根元件只負責 Provider 裝配

[`src/components/App.tsx`](../../src/components/App.tsx) 的設計非常克制。

它主要只做三件事：

* 使用 `AppStateProvider` 提供全域狀態
* 使用 `StatsProvider` 提供統計資訊
* 使用 `FpsMetricsProvider` 提供效能度量

這代表根元件本身不承擔業務分發，業務編排被刻意下放到工作台元件，這樣的好處包括：

* 根節點穩定
* 初始化與渲染邊界清楚
* 同一套狀態樹可以被不同入口重複使用

---

## 3. Messages：訊息工作台的總編排器

主入口是 [`src/components/Messages.tsx`](../../src/components/Messages.tsx)。

### 3.1 它負責的不只是渲染，而是訊息預處理

從 import 與實作可以看出，`Messages` 在真正渲染之前，會先完成多輪整理：

* 訊息標準化
* UI 重排
* read/search 摺疊
* hook 摘要摺疊
* teammate shutdown 摺疊
* 背景 bash 通知摺疊
* grouped tool use 合併
* brief 模式過濾

也就是說，`Messages` 不只是渲染元件，同時也是 transcript 的視圖轉換器。

### 3.2 它維護的是多視圖，而不是單一列表

`Messages` 同時需要適配：

* fullscreen 模式
* transcript 模式
* brief-only 模式
* 一般 prompt 畫面
* remote 模式下的特殊顯示邏輯

因此它內部不能只是單純把 `messages[]` 傳給子元件，而是必須先決定「目前使用者應該看到哪一組訊息」。

### 3.3 它有非常明顯的效能中心意識

`Messages` 中有幾個關鍵效能設計：

* 前置的 `LogoHeader` 單獨 memo，避免 header 節點拖慢整個畫面 repaint
* 長列表交由 [`src/components/VirtualMessageList.tsx`](../../src/components/VirtualMessageList.tsx) 處理
* 每一列再交給 [`src/components/MessageRow.tsx`](../../src/components/MessageRow.tsx)
* 離屏凍結透過 [`src/components/OffscreenFreeze.tsx`](../../src/components/OffscreenFreeze.tsx)

這代表作者把訊息區視為整個應用中最重的渲染熱點。

---

## 4. VirtualMessageList：長 transcript 的效能核心

[`src/components/VirtualMessageList.tsx`](../../src/components/VirtualMessageList.tsx) 是整個訊息系統中技術含量最高的元件之一。

### 4.1 它解決的不只是「滾動」，而是「可搜尋的虛擬滾動」

這個元件同時承擔：

* 虛擬列表
* 高度測量與快取
* transcript 搜尋
* 跳轉到匹配項
* sticky prompt 追蹤
* 鍵盤滾動與程式化滾動分離

對外暴露的 `JumpHandle` 也直接說明了這一點，它支援：

* `nextMatch`
* `prevMatch`
* `setAnchor`
* `warmSearchIndex`
* `disarmSearch`

### 4.2 它帶有明顯的終端特化設計

這個元件不是單純把瀏覽器虛擬列表搬進來，而是做了大量終端場景適配，例如：

* 必須量測訊息在終端中的實際高度
* 搜尋命中位置依賴畫面渲染後的行座標
* sticky prompt 需要根據滾動位置推斷「目前哪個使用者輸入停留在頂部」
* 高度快取必須與 `columns` 聯動，否則終端寬度改變後，換行結果會錯位

### 4.3 它的子元件是 VirtualItem

`VirtualItem` 不是業務元件，而是一層穩定包裝。

它的核心目標是：

* 減少 per-item 閉包配置
* 降低長會話滾動時的 GC 壓力

這也體現了整個元件實作的一個典型特徵：

很多程式碼並不是為了「功能能跑」，而是為了「終端高頻滾動時依然穩定」。

---

## 5. MessageRow：訊息列級編排器

[`src/components/MessageRow.tsx`](../../src/components/MessageRow.tsx) 的職責，是把「一個 renderable message」轉成「一個可顯示列單元」。

### 5.1 它負責推斷訊息的動態狀態

例如：

* collapsed read/search group 是否仍處於活躍狀態
* 目前訊息是否應該靜態渲染
* 目前訊息是否需要動畫
* 目前訊息後面是否還有真正內容

這裡有一個很重要的輔助函式：

* `hasContentAfterIndex(...)`

這個函式被單獨 export，就是為了讓 `Messages` 可以一次性預先計算，避免每個 `MessageRow` 都收到整段歷史陣列。

### 5.2 它是訊息域與渲染域之間的適配器

`MessageRow` 同時知道：

* message 分組／摺疊後的形態
* tool 是否仍在執行
* lookups 中是否能找到 sibling / progress / tool use id
* 目前畫面是 prompt 還是 transcript

因此它本質上是：

「訊息語義」與「顯示語義」之間的交界層。

---

## 6. Message：真正的訊息類型分發器

[`src/components/Message.tsx`](../../src/components/Message.tsx) 負責把一則訊息繼續分派給最終子元件。

### 6.1 分發方式

它會根據訊息類型，把渲染下發給：

* `AttachmentMessage`
* `AssistantTextMessage`
* `AssistantThinkingMessage`
* `AssistantToolUseMessage`
* `CollapsedReadSearchContent`
* `GroupedToolUseContent`
* `SystemTextMessage`
* `UserTextMessage`
* `UserImageMessage`
* `UserToolResultMessage`

以及 compact、advisor、shell output 等特殊分支。

這一層的價值在於：

上游只要把訊息整理成統一結構，下游就能透過固定元件樹進行消費。

### 6.2 子元件拆分得非常細

`src/components/messages/` 目錄中的子元件，幾乎已經覆蓋所有訊息亞型，例如：

* `AssistantTextMessage`
* `AssistantThinkingMessage`
* `AssistantRedactedThinkingMessage`
* `PlanApprovalMessage`
* `RateLimitMessage`
* `TaskAssignmentMessage`
* `UserBashInputMessage`
* `UserBashOutputMessage`
* `UserMemoryInputMessage`
* `UserTeammateMessage`
* `UserToolResultMessage/*`

這個目錄本質上是一層「訊息樣式協議層」。

新增訊息類型時，通常只需要新增一個 leaf component，而不需要重寫 `Messages` 的整體架構。

---

## 7. PromptInput：輸入編排器，而不是單純文字框

[`src/components/PromptInput/PromptInput.tsx`](../../src/components/PromptInput/PromptInput.tsx) 是另一條主鏈路的核心。

### 7.1 它涵蓋的職責非常廣

從 import 可以直接看出，它同時吸收了以下能力：

* 輸入緩衝與文字編輯
* arrow key history / history search
* prompt suggestion / speculation / typeahead
* slash command、thinking、token budget、ultraplan 等觸發器識別
* 圖片貼上與圖片快取
* model 選擇、fast mode、permission mode 切換
* quick open、global search、bridge、teams、background tasks 等對話框
* teammate 視角、overlay、notifications、queued commands

這代表 PromptInput 的本質不是 `TextInput`，而是一個「會話控制台」。

### 7.2 它的子元件分工清楚

`src/components/PromptInput/` 目錄下的子元件，大致可以分成四類。

#### 第一類：結構元件

* [`PromptInputFooter.tsx`](../../src/components/PromptInput/PromptInputFooter.tsx)
* [`PromptInputFooterLeftSide.tsx`](../../src/components/PromptInput/PromptInputFooterLeftSide.tsx)
* [`PromptInputModeIndicator.tsx`](../../src/components/PromptInput/PromptInputModeIndicator.tsx)

#### 第二類：建議與通知元件

* [`PromptInputFooterSuggestions.tsx`](../../src/components/PromptInput/PromptInputFooterSuggestions.tsx)
* [`Notifications.tsx`](../../src/components/PromptInput/Notifications.tsx)
* [`IssueFlagBanner.tsx`](../../src/components/PromptInput/IssueFlagBanner.tsx)

#### 第三類：輸入狀態與佇列元件

* [`PromptInputQueuedCommands.tsx`](../../src/components/PromptInput/PromptInputQueuedCommands.tsx)
* [`PromptInputStashNotice.tsx`](../../src/components/PromptInput/PromptInputStashNotice.tsx)
* [`HistorySearchInput.tsx`](../../src/components/PromptInput/HistorySearchInput.tsx)

#### 第四類：行為 hooks 與工具函式

* [`useMaybeTruncateInput.ts`](../../src/components/PromptInput/useMaybeTruncateInput.ts)
* [`usePromptInputPlaceholder.ts`](../../src/components/PromptInput/usePromptInputPlaceholder.ts)
* [`useShowFastIconHint.ts`](../../src/components/PromptInput/useShowFastIconHint.ts)
* [`useSwarmBanner.ts`](../../src/components/PromptInput/useSwarmBanner.ts)
* [`inputModes.ts`](../../src/components/PromptInput/inputModes.ts)
* [`inputPaste.ts`](../../src/components/PromptInput/inputPaste.ts)

### 7.3 設計亮點

PromptInput 最關鍵的亮點不只是「功能很多」，而是它成功把大量彼此衝突的輸入行為統一協調：

* 一般輸入與 vim 輸入並存
* 輸入編輯與 modal／overlay 快捷鍵衝突可被屏蔽
* suggestion 與外部 speculative prompt suggestion 可以共存
* 使用者輸入既能送往主會話，也能送往佇列中的 tool interaction 或 teammate channel

換句話說，它試圖把「終端裡所有可能發生的輸入行為」納入同一個協調器。

---

## 8. GlobalKeybindingHandlers：跨元件的全域控制面

[`src/hooks/useGlobalKeybindings.tsx`](../../src/hooks/useGlobalKeybindings.tsx) 雖然不是視覺元件，但它對整體互動行為影響極大。

它統一註冊了大量全域快捷鍵，例如：

* transcript 開關
* todo / teammate 面板切換
* brief view 切換
* terminal panel 切換

這代表整個工作台不是由某個單一元件「獨占所有快捷鍵」，而是透過獨立全域處理器，集中管理跨元件操作。

---

## 9. 這條主鏈路的架構評價

從實作來看，訊息鏈路與輸入鏈路形成了一個非常成熟的雙向閉環：

1. 輸入由 `PromptInput` 編排與提交
2. query / tool / task 執行結果轉成訊息
3. `Messages` 對訊息做語義級重排與摺疊
4. `VirtualMessageList`、`MessageRow`、`Message` 再將其渲染為終端可消費形態

這套拆分優於許多同類 CLI agent 的地方在於：

* 訊息層與輸入層都不是單一巨大檔案直接畫 UI
* transcript 搜尋、摺疊、虛擬滾動、brief 過濾都被納入正式架構
* tool call、thinking、plan approval、team message 都被視為一等訊息類型

---

## 10. 本章小結

核心互動主線可以總結為：

* `Messages` 是 transcript 語義整理器與渲染總管
* `VirtualMessageList` 是長會話效能與搜尋能力核心
* `MessageRow` 與 `Message` 是訊息語義到顯示語義的兩級適配層
* `PromptInput` 是輸入編排器，而不是傳統文字輸入框

也正因為這條主線拆分得足夠清楚，後續的權限、agent、MCP、團隊等能力，才能以面板／彈層形式穩定掛載進來，而不會直接污染訊息與輸入核心結構。

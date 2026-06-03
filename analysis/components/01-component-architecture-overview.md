# 元件體系詳解（一）：元件總覽、分層與依賴主幹

[返回總目錄](../../README.md)

[下一章：核心互動元件](./02-core-interaction-components.md)

## 1. 本章導讀

這一組章節不再從「執行核心」出發，而是專門從 `src/components/` 的角度，回答三個問題：

1. 元件樹是如何分層的，哪些元件才是真正的中樞。
2. 各元件族之間的依賴方向是什麼，子元件如何被上層編排。
3. 元件實作中有哪些共通設計手法。

先講結論：這個專案的元件體系並不是「頁面 + 幾個按鈕」的前端架構，而是一個圍繞終端 agent 工作台組織起來的 TUI 元件平台。它的典型路徑如下：

```text
App -> REPL/FullscreenLayout -> Messages + PromptInput
    -> 能力彈層 / 能力面板
    -> services/state/hooks/tools/tasks
```

其中真正的雙中樞是：

* [`src/components/Messages.tsx`](../../src/components/Messages.tsx)
* [`src/components/PromptInput/PromptInput.tsx`](../../src/components/PromptInput/PromptInput.tsx)

前者負責「展示已經發生的內容」，後者負責「組織下一步要做的事情」。

先看整體元件主幹圖：

```text
App
  -> REPL / FullscreenLayout
     -> Messages
     |    -> VirtualMessageList
     |         -> MessageRow / Message / messages/*
     |
     -> PromptInput
          -> Footer / Suggestions / Notifications
          -> QuickOpen / Search / Tasks / Teams / Bridge / ModelPicker

Messages 與 PromptInput 都向下依賴：
  -> AppState
  -> hooks
  -> services
```

---

## 2. 元件分層

### 2.1 Provider 與根包裝層

根包裝元件是 [`src/components/App.tsx`](../../src/components/App.tsx)。

它本身不負責複雜 UI，而是先把互動會話需要的上下文掛載起來：

* [`src/state/AppState.tsx`](../../src/state/AppState.tsx) 提供全域狀態儲存
* [`src/context/stats.tsx`](../../src/context/stats.tsx) 提供統計上下文
* [`src/context/fpsMetrics.tsx`](../../src/context/fpsMetrics.tsx) 提供渲染效能量測

這代表專案一開始就不是「純展示型元件樹」，而是「帶有執行期狀態、統計與效能採樣能力的工作台元件樹」。

### 2.2 會話工作台層

會話工作台層負責把訊息區、輸入區、捲動區、狀態列與彈層組裝起來。核心檔案包括：

* [`src/components/FullscreenLayout.tsx`](../../src/components/FullscreenLayout.tsx)
* [`src/components/Messages.tsx`](../../src/components/Messages.tsx)
* [`src/components/PromptInput/PromptInput.tsx`](../../src/components/PromptInput/PromptInput.tsx)
* [`src/components/ScrollKeybindingHandler.tsx`](../../src/components/ScrollKeybindingHandler.tsx)
* [`src/hooks/useGlobalKeybindings.tsx`](../../src/hooks/useGlobalKeybindings.tsx)

這一層是真正的「終端工作台外殼層」，主要負責：

* 把 transcript 與輸入框組裝到同一個互動平面
* 管理全域快捷鍵、捲動、搜尋、轉錄模式、brief 模式
* 提供各種對話框與面板的掛載位置

### 2.3 會話渲染層

會話渲染層由以下元件鏈組成：

* [`src/components/Messages.tsx`](../../src/components/Messages.tsx)
* [`src/components/VirtualMessageList.tsx`](../../src/components/VirtualMessageList.tsx)
* [`src/components/MessageRow.tsx`](../../src/components/MessageRow.tsx)
* [`src/components/Message.tsx`](../../src/components/Message.tsx)
* [`src/components/messages`](../../src/components/messages)

這一層的職責並不是「單純 map 一組訊息」，而是：

* 正規化訊息
* 對工具呼叫、read/search、hook、背景 bash 通知進行摺疊與分組
* 根據 fullscreen/transcript/brief 模式走不同渲染路徑
* 在長會話場景下，透過虛擬列表與 offscreen freeze 降低重繪成本

### 2.4 輸入編排層

輸入編排層以 [`src/components/PromptInput/PromptInput.tsx`](../../src/components/PromptInput/PromptInput.tsx) 為主要入口，向下拆分為：

* `PromptInputFooter`
* `PromptInputFooterLeftSide`
* `PromptInputFooterSuggestions`
* `PromptInputModeIndicator`
* `PromptInputQueuedCommands`
* `PromptInputStashNotice`
* `Notifications`
* 多個 `use*` 輔助 hooks

這一層負責整合：

* 使用者實際輸入
* 補全建議
* 歷史搜尋
* 圖片貼上
* mode 切換
* 背景任務入口
* team / bridge / quick open / global search 等功能

### 2.5 能力面板與能力彈層層

這一層屬於「控制面 UI」，元件分布最廣，主要包括：

* agents：[`src/components/agents`](../../src/components/agents)
* permissions：[`src/components/permissions`](../../src/components/permissions)
* tasks：[`src/components/tasks`](../../src/components/tasks)
* mcp：[`src/components/mcp`](../../src/components/mcp)
* Settings：[`src/components/Settings`](../../src/components/Settings)
* teams：[`src/components/teams`](../../src/components/teams)
* hooks：[`src/components/hooks`](../../src/components/hooks)
* memory：[`src/components/memory`](../../src/components/memory)
* skills：[`src/components/skills`](../../src/components/skills)
* sandbox：[`src/components/sandbox`](../../src/components/sandbox)

這些元件不直接驅動 query 主循環，但它們決定了工作台如何對外暴露 agent 平台能力。

### 2.6 設計系統與通用構件層

這一層主要位於：

* [`src/components/design-system`](../../src/components/design-system)
* [`src/components/ui`](../../src/components/ui)
* [`src/components/wizard`](../../src/components/wizard)
* [`src/components/CustomSelect`](../../src/components/CustomSelect)

它們提供終端 UI 的可重用基礎元件，例如：

* `Dialog`
* `Pane`
* `Tabs`
* `ListItem`
* `ThemedText`
* `TreeSelect`
* `WizardProvider`
* `Select`

專案並沒有直接依賴成熟的外部終端設計系統，而是在 Ink 之上自行建立一層元件基座。

---

## 3. 元件族分布

依目錄統計，`src/components/` 的主要元件族如下：

| 元件族              | 檔案數量 | 說明                      |
| ---------------- | ---: | ----------------------- |
| `permissions`    |   51 | 權限請求、檔案比對、規則與審批 UI      |
| `messages`       |   41 | 訊息類型渲染與 tool result 子元件 |
| `agents`         |   26 | agent 清單、詳情、編輯、建立精靈     |
| `PromptInput`    |   21 | 輸入框、建議、通知、footer、mode   |
| `design-system`  |   16 | 終端 UI 基礎元件              |
| `mcp`            |   13 | MCP 服務與工具檢視             |
| `tasks`          |   12 | 背景任務清單、詳情、進度檢視          |
| `Spinner`        |   12 | 各類狀態 spinner 變體         |
| `FeedbackSurvey` |    9 | 問卷／回饋 UI                |
| `CustomSelect`   |   10 | 下拉選單、選擇器、游標移動邏輯         |

這份統計非常能反映專案重心：在這個系統裡，「權限、訊息、agent、輸入、MCP、任務」才是真正的核心元件領域。

---

## 4. 依賴主幹

### 4.1 主幹依賴關係

從高到低，可以把元件依賴關係概括為：

1. `App` 先建立 Provider。
2. 工作台層將 `Messages` 與 `PromptInput` 並列掛載。
3. `Messages` 再拆成 `VirtualMessageList -> MessageRow -> Message -> messages/*`。
4. `PromptInput` 再拆成 footer、suggestions、dialogs、task/team/bridge/search 等子元件。
5. 面板類元件再向下依賴 `state/context/hooks/services/tools/tasks`。

這種依賴方向有兩個特點：

* 互動主幹非常清楚，主鏈路不會被「設定頁」之類的邊緣能力污染。
* 能力面板彼此之間不直接依賴，而是共同依賴 `AppState`、hooks 與 services，因此橫向耦合度可控。

也可以用「編排層 -> 渲染層 -> 狀態／服務層」理解：

```text
編排層
  - App
  - REPL
  - Messages
  - PromptInput
    |
    +--> 渲染層
    |      - message leaves
    |      - dialog leaves
    |      - select leaves
    |
    +--> 能力面板層
           - permissions
           - agents
           - mcp
           - tasks
           - teams

渲染層 / 能力面板層
  -> 狀態與上下文
     - AppState
     - overlay
     - notifications
  -> hooks / services / tools / tasks
```

### 4.2 狀態注入方式

元件層並沒有採用傳統 Redux `connect` 式寫法，而是大量使用：

* [`src/state/AppState.tsx`](../../src/state/AppState.tsx) 中的 `useAppState`
* `useSetAppState`
* `useAppStateStore`
* context 中的 overlay、notifications、mailbox、modal 等 provider

其中 `useAppState` 的切片訂閱設計非常關鍵。它要求 selector 直接返回穩定切片，而不是臨時物件，這樣元件就不會因為全域狀態的微小變化而整體重渲染。

### 4.3 hooks 驅動，而不是類控制器驅動

元件體系大量依賴 hooks 作為行為注入層，典型包括：

* [`src/hooks/useGlobalKeybindings.tsx`](../../src/hooks/useGlobalKeybindings.tsx)
* [`src/hooks/useVirtualScroll.ts`](../../src/hooks/useVirtualScroll.ts)
* [`src/hooks/useArrowKeyHistory.tsx`](../../src/hooks/useArrowKeyHistory.tsx)
* [`src/hooks/useTypeahead.tsx`](../../src/hooks/useTypeahead.tsx)
* [`src/hooks/useCommandQueue.ts`](../../src/hooks/useCommandQueue.ts)
* [`src/hooks/usePromptSuggestion.ts`](../../src/hooks/usePromptSuggestion.ts)

這代表元件的「顯示結構」與「互動行為」被明確拆分。後續新增能力時，優先是新增 hook 或 service，而不是繼續把單一元件越寫越肥。

---

## 5. 實作層面的共通設計

### 5.1 明確的 orchestrator / leaf 分層

幾乎每個元件族都能區分為兩類元件：

* orchestrator：管理狀態、切換視圖、呼叫 hooks 或 services
* leaf：只負責渲染具體子區塊

例如在訊息鏈路中：

* orchestrator 是 `Messages`、`MessageRow`、`Message`
* leaf 是 `AssistantTextMessage`、`UserTextMessage`、`RateLimitMessage` 等

例如在 agent 元件族中：

* orchestrator 是 `AgentsMenu`
* leaf 是 `AgentDetail`、`AgentEditor`、`ColorPicker`、`ToolSelector`

這種拆法讓上層專注於編排，下層專注於可替換渲染。

### 5.2 針對終端效能進行專門最佳化

從原始碼可以看到不少在一般 Web React 專案中不常見的最佳化：

* `VirtualMessageList` 負責訊息虛擬化與搜尋索引
* `OffscreenFreeze` 避免離屏區域重複重繪
* `MessageRow` 預先計算 `hasContentAfterIndex`，避免把整個歷史陣列傳入子元件
* `Messages` 對 logo header 做 memo，避免前導節點污染整個畫面 blit

這代表作者非常清楚：這類 UI 的瓶頸不是 DOM，而是終端畫面的重繪與超長 transcript。

### 5.3 透過 `feature()` 與按需 `require()` 進行編譯裁剪

許多元件中都能看到：

* `feature('...')`
* 條件式 `require(...)`

例如權限、workflow、monitor、theme watcher、brief/proactive 等功能，都採用了這類模式。其作用包括：

* ant-only 或內部管控功能不會洩漏到外部建置
* 打包時可進行 dead-code eliminate
* 元件不會為不可用功能平白引入依賴

### 5.4 對終端互動細節有系統化抽象

元件層不只是「能顯示」，而是對終端互動進行了系統化抽象，例如：

* Dialog 與 Confirmation keybinding
* overlay 註冊與衝突屏蔽
* sticky footer / modal / fullscreen scroll
* theme preview / auto theme watcher
* text input 與 vim input 的雙軌支援

這套抽象代表專案本質上是在打造「終端 IDE 風格工作台」，而不只是單頁聊天視窗。

---

## 6. 本章總結

對整體元件體系的總結如下：

* `Messages` 與 `PromptInput` 構成會話工作台的雙中樞。
* 其餘元件族大多圍繞權限、agent、MCP、任務、團隊協作等平台能力展開。
* 元件設計非常強調「上層編排、下層專職渲染」，並針對終端長會話場景做了大量效能與互動細節最佳化。

接下來兩章會分別深入兩條主線：

* 一條是「訊息與輸入」的核心互動主線。
* 一條是「權限、agent、MCP、任務、團隊」的平台能力主線。

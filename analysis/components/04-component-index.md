# 元件體系詳解（四）：元件索引、長尾元件與目錄映射

[返回總目錄](../../README.md)

[上一章：平台能力元件](./03-platform-components.md)

## 1. 本章導讀

前面三章已經涵蓋了元件體系的主幹與關鍵元件族群。本章補充兩個目的：

1. 對尚未展開深入分析的元件目錄與頂層元件進行分類說明。
2. 提供後續原始碼檢視時的目錄索引與跳轉參考。

---

## 2. 頂層獨立元件的分組理解

`src/components/` 根目錄下仍有大量不屬於子目錄家族的獨立元件，可以依照職責分成幾組。

---

### 2.1 工作台外框與狀態列

代表檔案：

* [`FullscreenLayout.tsx`](../../src/components/FullscreenLayout.tsx)
* [`StatusLine.tsx`](../../src/components/StatusLine.tsx)
* [`StatusNotices.tsx`](../../src/components/StatusNotices.tsx)
* [`Stats.tsx`](../../src/components/Stats.tsx)
* [`CoordinatorAgentStatus.tsx`](../../src/components/CoordinatorAgentStatus.tsx)
* [`TeammateViewHeader.tsx`](../../src/components/TeammateViewHeader.tsx)

這一組主要負責將訊息區以外的「工作台外框」組裝起來。

---

### 2.2 輸入基礎元件

代表檔案：

* [`BaseTextInput.tsx`](../../src/components/BaseTextInput.tsx)
* [`TextInput.tsx`](../../src/components/TextInput.tsx)
* [`VimTextInput.tsx`](../../src/components/VimTextInput.tsx)
* [`ThinkingToggle.tsx`](../../src/components/ThinkingToggle.tsx)
* [`ModelPicker.tsx`](../../src/components/ModelPicker.tsx)
* [`LanguagePicker.tsx`](../../src/components/LanguagePicker.tsx)
* [`OutputStylePicker.tsx`](../../src/components/OutputStylePicker.tsx)

這些元件為 `PromptInput` 提供更底層、可組合的輸入能力。

---

### 2.3 搜尋、選擇與導覽彈窗

代表檔案：

* [`GlobalSearchDialog.tsx`](../../src/components/GlobalSearchDialog.tsx)
* [`HistorySearchDialog.tsx`](../../src/components/HistorySearchDialog.tsx)
* [`QuickOpenDialog.tsx`](../../src/components/QuickOpenDialog.tsx)
* [`SearchBox.tsx`](../../src/components/SearchBox.tsx)
* [`MessageSelector.tsx`](../../src/components/MessageSelector.tsx)
* [`LogSelector.tsx`](../../src/components/LogSelector.tsx)

這組元件將長對話與多資源環境中的搜尋與查找行為正式產品化。

---

### 2.4 顯示與渲染輔助元件

代表檔案：

* [`Markdown.tsx`](../../src/components/Markdown.tsx)
* [`MarkdownTable.tsx`](../../src/components/MarkdownTable.tsx)
* [`StructuredDiff.tsx`](../../src/components/StructuredDiff.tsx)
* [`StructuredDiffList.tsx`](../../src/components/StructuredDiffList.tsx)
* [`FileEditToolDiff.tsx`](../../src/components/FileEditToolDiff.tsx)
* [`HighlightedCode.tsx`](../../src/components/HighlightedCode.tsx)
* [`ToolUseLoader.tsx`](../../src/components/ToolUseLoader.tsx)

它們讓終端介面中的 markdown、表格、diff、程式碼與 tool loader 顯示成為可重複利用的能力。

---

### 2.5 生命周期、遠端與恢復類對話框

代表檔案：

* [`BridgeDialog.tsx`](../../src/components/BridgeDialog.tsx)
* [`RemoteEnvironmentDialog.tsx`](../../src/components/RemoteEnvironmentDialog.tsx)
* [`SessionPreview.tsx`](../../src/components/SessionPreview.tsx)
* [`ResumeTask.tsx`](../../src/components/ResumeTask.tsx)
* [`TeleportResumeWrapper.tsx`](../../src/components/TeleportResumeWrapper.tsx)
* [`WorktreeExitDialog.tsx`](../../src/components/WorktreeExitDialog.tsx)
* [`ExitFlow.tsx`](../../src/components/ExitFlow.tsx)

這一組體現的是「會話恢復、遠端環境、切換與退出」等能力。

---

### 2.6 更新、警示與新手引導

代表檔案：

* [`AutoUpdater.tsx`](../../src/components/AutoUpdater.tsx)
* [`AutoUpdaterWrapper.tsx`](../../src/components/AutoUpdaterWrapper.tsx)
* [`NativeAutoUpdater.tsx`](../../src/components/NativeAutoUpdater.tsx)
* [`PackageManagerAutoUpdater.tsx`](../../src/components/PackageManagerAutoUpdater.tsx)
* [`Onboarding.tsx`](../../src/components/Onboarding.tsx)
* [`ClaudeInChromeOnboarding.tsx`](../../src/components/ClaudeInChromeOnboarding.tsx)
* [`InvalidConfigDialog.tsx`](../../src/components/InvalidConfigDialog.tsx)
* [`InvalidSettingsDialog.tsx`](../../src/components/InvalidSettingsDialog.tsx)
* [`TokenWarning.tsx`](../../src/components/TokenWarning.tsx)

它們負責將安裝、升級、設定問題與使用風險回饋給使用者。

---

## 3. 目錄層級索引

下表整理了 `src/components/` 主要目錄的用途摘要，方便依照目錄檢視原始碼。

| 目錄                                                    | 用途                           | 備註                                     |
| ----------------------------------------------------- | ---------------------------- | -------------------------------------- |
| [`agents`](../../src/components/agents)               | agent 清單、詳情、編輯、建立精靈          | 平台控制面的核心之一                             |
| [`PromptInput`](../../src/components/PromptInput)     | 輸入編排、建議、通知、footer            | 與 `Messages` 並列的主中樞                    |
| [`messages`](../../src/components/messages)           | 各類訊息葉節點渲染器                   | 訊息協議層                                  |
| [`permissions`](../../src/components/permissions)     | 工具審批與規則 UI                   | 檔案數量最多                                 |
| [`tasks`](../../src/components/tasks)                 | 背景任務清單與詳情                    | 多類型任務統一檢視                              |
| [`mcp`](../../src/components/mcp)                     | MCP 服務與工具管理                  | transport/auth/tool 三層檢視               |
| [`teams`](../../src/components/teams)                 | teammate/swarm 控制台           | 面向多 agent 協作                           |
| [`memory`](../../src/components/memory)               | memory 檔案與通知入口               | 對接 user/project/auto/team/agent memory |
| [`skills`](../../src/components/skills)               | skills 瀏覽器                   | 依 source 聚合                            |
| [`hooks`](../../src/components/hooks)                 | hooks 設定瀏覽器                  | 唯讀瀏覽                                   |
| [`sandbox`](../../src/components/sandbox)             | sandbox 設定與 doctor           | 執行環境子系統                                |
| [`Settings`](../../src/components/Settings)           | 狀態、設定、用量                     | Tabs 式設定頁                              |
| [`design-system`](../../src/components/design-system) | Dialog、Tabs、Theme 等基礎元件      | 自建終端設計系統                               |
| [`CustomSelect`](../../src/components/CustomSelect)   | 選擇器元件基座                      | 多處重複使用                                 |
| [`wizard`](../../src/components/wizard)               | 精靈容器與導覽                      | agent 建立等場景重複使用                        |
| [`ui`](../../src/components/ui)                       | TreeSelect、OrderedList 等通用元件 | 輔助構件                                   |
| [`shell`](../../src/components/shell)                 | shell 輸出展開與時間顯示              | 服務於訊息與任務                               |
| [`Spinner`](../../src/components/Spinner)             | spinner 變體                   | 細粒度狀態回饋                                |

---

## 4. 其他值得注意的長尾目錄

還有一些檔案數量不多，但具有明確產品意義的目錄：

* [`LogoV2`](../../src/components/LogoV2)：品牌 Logo 與狀態標頭
* [`HelpV2`](../../src/components/HelpV2)：說明內容顯示
* [`FeedbackSurvey`](../../src/components/FeedbackSurvey)：回饋與調查
* [`TrustDialog`](../../src/components/TrustDialog)：信任／安全提示
* [`ManagedSettingsSecurityDialog`](../../src/components/ManagedSettingsSecurityDialog)：受管設定安全確認
* [`Passes`](../../src/components/Passes)：特定能力或權益顯示
* [`DesktopUpsell`](../../src/components/DesktopUpsell)：桌面版升級提示
* [`LspRecommendation`](../../src/components/LspRecommendation)：LSP 能力推薦
* [`diff`](../../src/components/diff)：diff 顯示輔助
* [`grove`](../../src/components/grove)：合規與隱私政策通知

這些目錄雖然不是工作台主幹，但它們讓產品、策略、推廣與幫助等非核心能力，也能納入統一的終端 UI 體系。

---

## 5. 如何檢視「每個元件及其子元件」

如果需要進一步進行細粒度原始碼檢視，建議依照以下順序閱讀：

1. 先閱讀 [`App.tsx`](../../src/components/App.tsx)、[`Messages.tsx`](../../src/components/Messages.tsx)、[`PromptInput/PromptInput.tsx`](../../src/components/PromptInput/PromptInput.tsx)
2. 再查看各主中樞對應的子目錄：[`messages`](../../src/components/messages)、[`PromptInput`](../../src/components/PromptInput)
3. 接著依照平台能力順序閱讀：[`permissions`](../../src/components/permissions)、[`agents`](../../src/components/agents)、[`mcp`](../../src/components/mcp)、[`tasks`](../../src/components/tasks)、[`teams`](../../src/components/teams)
4. 最後查看支撐層：[`design-system`](../../src/components/design-system)、[`wizard`](../../src/components/wizard)、[`ui`](../../src/components/ui)、[`src/hooks`](../../src/hooks)、[`src/context`](../../src/context)、[`src/state`](../../src/state)

這樣的閱讀順序能夠先掌握主幹，再逐步深入到子元件與輔助構件。

---

## 6. 本章總結

從元件索引層面來看，可以得到以下結論：

* `src/components/` 並不是零散堆疊的元件集合，而是依照「會話主幹 + 平台控制面 + 設計系統 + 長尾功能」進行組織。
* 大部分複雜度集中在訊息、輸入、權限、agent、MCP、任務與團隊幾個主題上。
* 長尾元件雖然分散，但大多仍能回歸到這幾個主題之中，沒有明顯失控的孤島式目錄。

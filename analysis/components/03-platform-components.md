# 元件體系詳解（三）：平台能力元件與控制面實作

[返回總目錄](../../README.md)

[上一章：核心互動元件](./02-core-interaction-components.md)

[下一章：元件索引](./04-component-index.md)

## 1. 本章導讀

如果說上一章分析的是「對話主幹」，那這一章分析的，就是這套 agent 平台對外暴露的能力控制面。

核心結論是：這個專案裡最複雜的元件，多數其實不在訊息展示層，而是在「權限、agent、任務、MCP、團隊、設定、memory、skills、hooks、sandbox」這些面板。它們共同把底層執行核心包裝成一套可操作的平台。

先給出平台控制面總覽：

```text
PromptInput / slash command / footer
  ├─> permissions
  ├─> tasks
  ├─> agents
  ├─> mcp
  ├─> teams
  ├─> Settings
  └─> memory / skills / hooks / sandbox

上述控制面統一向下依賴：
  -> AppState / Context / hooks
  -> services / tools / swarm / mcp / permissions / fs
```

---

## 2. permissions：權限元件族是最重的控制面

權限元件位於 [`src/components/permissions`](../../src/components/permissions) 下，檔案數量是整個元件目錄中最多的一組。

### 2.1 總入口

總入口是 [`src/components/permissions/PermissionRequest.tsx`](../../src/components/permissions/PermissionRequest.tsx)。

這個元件的實作方式非常直接：依據工具類型，把審批 UI 分派給對應的子元件。

它能分派到的子元件包括：

* `FileEditPermissionRequest`
* `FileWritePermissionRequest`
* `BashPermissionRequest`
* `PowerShellPermissionRequest`
* `WebFetchPermissionRequest`
* `NotebookEditPermissionRequest`
* `SkillPermissionRequest`
* `AskUserQuestionPermissionRequest`
* `FilesystemPermissionRequest`
* plan mode enter/exit 對應的 permission request

### 2.2 設計特點

這一層的亮點在於：

* 權限邏輯不是寫死在工具內，而是由權限元件族承接最終互動
* 同一個 `ToolUseConfirm` 協議可以被多個子元件共用
* sticky footer、reject/allow、使用者互動偵測、classifier auto-approve 等，都被納入統一介面

這讓 permission mode 真正成為系統級機制，而不只是「跳一個確認視窗」。

### 2.3 子元件結構

該目錄下還有幾類重要子元件：

* 檔案相關 UI：`FilePermissionDialog/*`
* 規則相關 UI：`permissions/rules/*`
* 計畫審批：`EnterPlanModePermissionRequest`、`ExitPlanModePermissionRequest`
* 專項工具審批：例如 bash、web fetch、skill、notebook edit

這組元件體現出一個原則：權限審批是情境化 UI，而不是用同一套模板硬套所有工具。

---

## 3. tasks：背景任務工作台

核心檔案位於 [`src/components/tasks`](../../src/components/tasks)。

### 3.1 總入口

[`src/components/tasks/BackgroundTasksDialog.tsx`](../../src/components/tasks/BackgroundTasksDialog.tsx) 是任務面板的總入口。

它會從 `AppState.tasks` 中取得背景任務，並進一步區分：

* local bash
* remote agent
* local agent
* in-process teammate
* local workflow
* monitor MCP
* dream

這代表在此專案中，「任務」不是單一型別，而是建立在統一抽象之上的多後端狀態集合。

### 3.2 詳細子元件

任務詳情分別交由：

* `AsyncAgentDetailDialog`
* `ShellDetailDialog`
* `RemoteSessionDetailDialog`
* `InProcessTeammateDetailDialog`
* `DreamDetailDialog`
* workflow/monitor 的 feature-gated detail dialog

也就是說，`BackgroundTasksDialog` 是狀態機與列表檢視控制器，而具體任務說明則交由各自 detail 元件負責。

### 3.3 任務元件的設計意義

這類元件正式把「背景執行體」納入 UI：

使用者不再只能等待模型回覆，而是可以直接查看 agent、shell、workflow、MCP monitor 的非同步狀態。

---

## 4. agents：agent 生命週期管理介面

核心目錄是 [`src/components/agents`](../../src/components/agents)。

### 4.1 總入口

[`src/components/agents/AgentsMenu.tsx`](../../src/components/agents/AgentsMenu.tsx) 是 agent 管理總控。

它負責：

* 彙整各來源的 agent 定義
* 依 source 分組顯示
* 合併 MCP tools 與本地 tools
* 在列表、詳情、編輯、建立精靈之間切換
* 刪除 agent 後刷新 `AppState.agentDefinitions`

### 4.2 子元件分工

一般管理子元件：

* [`AgentDetail.tsx`](../../src/components/agents/AgentDetail.tsx)
* [`AgentEditor.tsx`](../../src/components/agents/AgentEditor.tsx)
* [`AgentsList.tsx`](../../src/components/agents/AgentsList.tsx)
* [`AgentNavigationFooter.tsx`](../../src/components/agents/AgentNavigationFooter.tsx)

編輯輔助子元件：

* `ColorPicker`
* `ModelSelector`
* `ToolSelector`
* `validateAgent`
* `agentFileUtils`

建立精靈：

* [`new-agent-creation/CreateAgentWizard.tsx`](../../src/components/agents/new-agent-creation/CreateAgentWizard.tsx)
* 以及 `wizard-steps/*`

### 4.3 子元件亮點

[`AgentDetail.tsx`](../../src/components/agents/AgentDetail.tsx) 很具代表性。

它不只展示 agent 名稱與描述，還直接呈現：

* tools 解析結果
* model
* permission mode
* memory scope
* hooks
* skills
* 顏色
* system prompt

也就是說，agent 在 UI 中被視為一個完整的執行期設定單元，而不只是一段 prompt 文字。

---

## 5. mcp：MCP 管理元件族

核心目錄是 [`src/components/mcp`](../../src/components/mcp)。

### 5.1 總入口

[`src/components/mcp/MCPSettings.tsx`](../../src/components/mcp/MCPSettings.tsx) 是 MCP 面板總入口。

它會從 `AppState.mcp` 與 `agentDefinitions` 中提取：

* 一般 MCP client
* agent 綁定的 MCP server
* server transport 類型
* 驗證狀態
* 某 server 底下有哪些 tools

### 5.2 檢視狀態機

`MCPSettings` 內部並不是單頁，而是一套帶狀態機的選單系統，檢視包括：

* list
* server-menu
* agent-server-menu
* server-tools
* tool-detail

對應子元件包括：

* `MCPListPanel`
* `MCPStdioServerMenu`
* `MCPRemoteServerMenu`
* `MCPAgentServerMenu`
* `MCPToolListView`
* `MCPToolDetailView`

畫成狀態機會更直觀：

```text
MCPSettings 檢視狀態機

list
  -> server-menu
     -> server-tools
        -> tool-detail
        -> 返回 server-tools
     -> 返回 list

list
  -> agent-server-menu
     -> server-tools
        -> tool-detail
        -> 返回 server-tools
     -> 返回 list
```

### 5.3 設計評價

在這裡，MCP 並不只是「一個設定項目」，而是被視為一級平台能力管理。

UI 已經涵蓋：

* transport 區分
* auth 狀態
* tool 過濾
* server 級與 tool 級雙層瀏覽

這比許多 CLI 工具只做到「列出 MCP server 名稱」完整得多。

---

## 6. Settings：狀態、設定與用量三分結構

[`src/components/Settings/Settings.tsx`](../../src/components/Settings/Settings.tsx) 的結構相當清楚：

* `Status`
* `Config`
* `Usage`
* ant-only 的 `Gates`

它的實作亮點在於：

* 透過 `Tabs` 統一分頁
* 透過 `contentHeight` 同時適配 modal 與 terminal 兩種尺寸
* 允許 `Config` / `Gates` 暫時接管 Esc，避免搜尋狀態與全域取消鍵衝突

這代表設定頁並不只是靜態表單，而是一個帶有內部互動狀態的工具面板。

---

## 7. teams：多 agent 協作檢視

[`src/components/teams/TeamsDialog.tsx`](../../src/components/teams/TeamsDialog.tsx) 是 swarm/teammate 檢視的 UI 總入口。

### 7.1 雙層檢視

它只有兩個主要層級：

* teammateList
* teammateDetail

但行為層面非常重，支援：

* 查看 teammate 狀態
* 切換 permission mode
* kill teammate
* graceful shutdown
* hide/show teammate pane
* 一鍵 prune idle teammates
* 進入對應輸出 pane

### 7.2 依賴的後端很多

這個元件同時串接了：

* teammate mailbox
* swarm backends registry
* team helpers
* tasks 工具
* tmux/IT2 pane backend

所以它其實是「多 agent 協作後端」的終端控制台，而不只是一個列表。

從控制面角度來看，tasks / teams / permissions 三者的關係大致如下：

```text
使用者操作
  -> BackgroundTasksDialog
     -> AppState.tasks
     -> agent / shell / workflow / remote runtime

  -> TeamsDialog
     -> teammate mailbox / swarm backends / pane state
     -> agent / shell / workflow / remote runtime

  -> PermissionRequest/*
     -> ToolUseConfirm / permission rules / classifier state
     -> agent / shell / workflow / remote runtime
```

---

## 8. memory、skills、hooks、sandbox：設定與知識層面板

### 8.1 memory

memory 元件主要位於 [`src/components/memory`](../../src/components/memory)。

其中：

* [`MemoryFileSelector.tsx`](../../src/components/memory/MemoryFileSelector.tsx) 負責瀏覽與開啟 user、project、auto-memory、team-memory、agent-memory 的入口
* `MemoryUpdateNotification` 負責在記憶寫入後提示使用者路徑

這組元件很重要，因為它把原本散落於多個目錄下的 memory 檔案系統，統一映射成使用者可見入口。

### 8.2 skills

[`src/components/skills/SkillsMenu.tsx`](../../src/components/skills/SkillsMenu.tsx) 以 source 維度展示 skills：

* policy
* user
* project
* local
* plugin
* mcp

它的價值在於把「技能」從檔案系統散點，轉成可瀏覽的資產目錄。

### 8.3 hooks

[`src/components/hooks/HooksConfigMenu.tsx`](../../src/components/hooks/HooksConfigMenu.tsx) 是 hooks 設定瀏覽器。

這個選單刻意設計成唯讀，支援：

* 依 event 瀏覽
* 依 matcher 瀏覽
* 再查看具體 hook

這種設計相當務實：避免在 terminal 中重複打造一套 settings.json 編輯器。

### 8.4 sandbox

[`src/components/sandbox`](../../src/components/sandbox) 下的元件把 sandbox 拆分成：

* `SandboxSettings`
* `SandboxConfigTab`
* `SandboxDependenciesTab`
* `SandboxOverridesTab`
* `SandboxDoctorSection`

這代表 sandbox 在專案中並不是單純的布林開關，而是一整組可診斷、可設定、可覆寫的執行環境子系統。

---

## 9. Grove 與策略／合規類元件

[`src/components/grove/Grove.tsx`](../../src/components/grove/Grove.tsx) 很值得單獨提出。

它處理的是：

* 使用者是否看到新的 terms / policy notice
* opt-in / opt-out / defer 互動
* 與 API 的設定同步
* analytics 事件紀錄

這類元件與 `TrustDialog`、`ManagedSettingsSecurityDialog` 一起，構成專案中較少見但非常重要的一類：合規與策略提示元件。

---

## 10. design-system：終端設計系統的基座

設計系統目錄位於 [`src/components/design-system`](../../src/components/design-system)。

### 10.1 關鍵基礎元件

最核心的基礎元件包括：

* [`Dialog.tsx`](../../src/components/design-system/Dialog.tsx)
* [`Pane.tsx`](../../src/components/design-system/Pane.tsx)
* [`Tabs.tsx`](../../src/components/design-system/Tabs.tsx)
* [`ListItem.tsx`](../../src/components/design-system/ListItem.tsx)
* [`ThemeProvider.tsx`](../../src/components/design-system/ThemeProvider.tsx)
* `ThemedBox`
* `ThemedText`
* `KeyboardShortcutHint`
* `Byline`

### 10.2 代表性設計

`Dialog` 的設計顯示出這套系統對 terminal 輸入衝突非常敏感：

* 內建 `confirm:no`
* 支援 `isCancelActive`
* 支援自訂 input guide
* 支援 Ctrl+C/D 的 pending exit 提示

`ThemeProvider` 則說明主題系統並不是單純字串切換，而是支援：

* theme setting 持久化
* preview theme
* auto theme
* 監聽 terminal 系統主題變化

這套 design-system 讓上層業務元件能建立在統一互動語意上，而不需要每個對話框自己處理快捷鍵與邊框。

---

## 11. 本章小結

平台能力元件的總體判斷是：

* `permissions` 負責審批控制面
* `tasks` 負責非同步執行工作台
* `agents` 負責 agent 生命週期管理
* `mcp` 負責外部能力接入管理
* `teams` 負責多 agent 協作控制
* `memory/skills/hooks/sandbox/settings` 負責設定、知識與執行環境的可視化入口

換句話說，這套元件體系早已超越「聊天 UI」，而是在 terminal 裡實作出一整套 agent 平台控制台。

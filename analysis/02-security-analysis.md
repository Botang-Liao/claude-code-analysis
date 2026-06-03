````md
# 第二章：安全分析

[返回總目錄](../README.md)

---

# 導讀

本章會從安全視角全面拆解 Claude Code，回答三個核心問題：

1. **系統蒐集了哪些使用者資訊？這些資訊會怎麼被使用？**
2. **程式碼本身有哪些安全風險點？原始碼是如何處理的？**
3. **系統為了保護使用者主機，建立了哪些防線？**

> **給新手的提示**：閱讀本章不需要任何資安背景。凡是涉及程式碼的地方，我們都會先用白話解釋「這段程式在做什麼」，再說明「它為什麼與安全有關」。

---

# 第一節：使用者資訊蒐集與利用

Claude Code 在運作過程中會接觸並記錄大量使用者資料。我們把它分成六層，從「最隱蔽」到「最明顯」逐步分析。

---

## 1.1 第一層：進入模型的工作上下文（最隱蔽，風險最高）

### 相關原始碼

- [`src/services/api/claude.ts`](../src/services/api/claude.ts)
- [`src/context.ts`](../src/context.ts)
- [`src/utils/queryContext.ts`](../src/utils/queryContext.ts)
- [`src/utils/attachments.ts`](../src/utils/attachments.ts)

這一層最容易被忽略，但通常也是風險最高的部分。

每次使用者與 Claude 對話時，下列內容都會被打包成「上下文（Context）」並送往 Anthropic 模型 API：

| 內容類型 | 具體包含 | 敏感程度 |
|---|---|---|
| 使用者輸入 | 所有對話內容 | 高 |
| 歷史對話 | 當前 session 的完整往返紀錄 | 高 |
| 工具執行結果 | 指令輸出、檔案讀取內容 | **極高** |
| 檔案與程式碼片段 | 當前編輯中的檔案內容 | 極高 |
| Git 狀態快照 | diff、commit 資訊 | 高 |
| `CLAUDE.md` 與 memory 檔案 | 使用者自訂指令與長期記憶 | 高 |
| 圖片與文件附件 | 截圖、PDF 等 | 中～高 |
| MCP 資源內容 | 第三方工具回傳結果 | 不確定 |

### 白話解釋

你可以把 Claude 想像成一個「一直開著麥克風與側錄功能的助理」。

每次你跟它說話時，它不只會記錄你的問題，還可能一起帶上：

- 你桌面正在編輯的程式碼
- 終端機剛執行的結果
- Git 變更內容
- 開啟中的檔案
- MCP 工具回傳資料

然後把這些資訊一起送到模型後端。

### 為什麼這層最危險？

很多人只會注意：

> 「有沒有 telemetry？」
> 「有沒有上傳使用統計？」

但真正進入模型的，往往不是單純事件紀錄，而是：

- 原始碼
- 指令輸出
- 內部文件
- 開發中的專案內容

也就是說，真正的風險核心，其實是：

> 「哪些內容被放進模型上下文」

而不是單純的遙測。

---

## 1.2 第二層：本機持久化儲存

### 相關原始碼

- [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)
- [`src/utils/settings/types.ts`](../src/utils/settings/types.ts)

Claude Code 會在本機磁碟中保存大量資料，即使程式關閉後也不會消失。

包含：

- transcript JSONL（完整對話紀錄）
- session metadata（標題、標籤、時間）
- agent transcript（子 Agent 執行紀錄）
- 本機使用者設定
- 專案設定
- OAuth 快取憑證
- memory 長期記憶檔案

### 一個重要細節

`cleanupPeriodDays` 控制 transcript 保留天數。

預設值並不是 `0`。

代表：

> 歷史對話會持續累積在本機。

若要完全停用：

```bash
--no-session-persistence
````

或：

```json
cleanupPeriodDays: 0
```

---

## 1.3 第三層：Memory 長期累積

### 相關原始碼

* [`src/memdir/memdir.ts`](../src/memdir/memdir.ts)
* [`src/services/extractMemories/extractMemories.ts`](../src/services/extractMemories/extractMemories.ts)
* [`src/services/SessionMemory/sessionMemory.ts`](../src/services/SessionMemory/sessionMemory.ts)
* [`src/tools/AgentTool/agentMemory.ts`](../src/tools/AgentTool/agentMemory.ts)

這是最「無感」的一層。

系統會自動從歷史對話中提煉資訊，寫入 memory 檔案，並在未來對話時重新注入模型。

### Memory 可能包含：

* 使用者偏好
* 使用習慣
* 技術背景
* 職位資訊
* 專案關鍵知識
* 長期限制條件
* Team Memory
* Agent 記憶

### 白話解釋

等於 Claude 私底下幫你建立了一本：

> 「使用者人物設定筆記」

而且每次你開始新對話前，它都會先翻閱。

這代表：

> 系統會逐漸建立一份長期的使用者協作側寫。

---

## 1.4 第四層：Telemetry 遙測資料

### 相關原始碼

* [`src/services/analytics/index.ts`](../src/services/analytics/index.ts)
* [`src/services/analytics/config.ts`](../src/services/analytics/config.ts)
* [`src/services/analytics/metadata.ts`](../src/services/analytics/metadata.ts)
* [`src/services/analytics/sink.ts`](../src/services/analytics/sink.ts)
* [`src/services/analytics/datadog.ts`](../src/services/analytics/datadog.ts)
* [`src/utils/user.ts`](../src/utils/user.ts)

Telemetry（遙測）指的是：

> 系統主動送往 Datadog 等服務的統計資訊。

蒐集內容包含：

| 欄位               | 說明              |
| ---------------- | --------------- |
| `deviceId`       | 裝置唯一識別          |
| `sessionId`      | Session ID      |
| app version      | 版本資訊            |
| platform / arch  | 系統與 CPU 架構      |
| terminal / CI    | 執行環境            |
| account UUID     | 帳號識別            |
| org UUID         | 組織識別            |
| subscriptionType | 訂閱類型            |
| rateLimitTier    | 配額層級            |
| repo remote hash | Git Remote Hash |
| 工具使用事件           | 哪些工具被呼叫         |
| file path hash   | 檔案路徑雜湊          |
| content hash     | 內容雜湊            |

---

### 值得注意的型別設計

```typescript
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = never
```

這其實是一種：

> 「開發者自我簽署機制」

意思是：

凡是要送進 telemetry 的字串，都必須明確寫：

```typescript
as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS
```

等於開發者必須主動聲明：

> 「我確認這不是原始碼或檔案路徑」

代表團隊其實有意識地避免：

* 原始碼外流
* 檔案路徑上報

但不代表完全沒有敏感資料。

因為：

* 行為模式
* Hash 指紋
* 帳號識別
* 工具使用紀錄

仍然會被持續上報。

---

## 1.5 第五層：Team Memory 同步

### 相關原始碼

* [`src/services/teamMemorySync/index.ts`](../src/services/teamMemorySync/index.ts)
* [`src/services/teamMemorySync/watcher.ts`](../src/services/teamMemorySync/watcher.ts)
* [`src/memdir/teamMemPaths.ts`](../src/memdir/teamMemPaths.ts)

啟用 Team Memory 後：

系統會：

1. 辨識 repo namespace
2. 從伺服器 pull Team Memory
3. 監控本機 Memory 變更
4. 自動 push 回伺服器

### 注意

同步的雖然不是完整 repo。

但 Memory 本身可能包含：

* 內部 SOP
* 維運路徑
* 公司流程
* 專案架構
* 內網資訊

因此：

> Team Memory 本質上仍然是一種組織知識同步。

---

## 1.6 第六層：使用者主動上傳

### 相關原始碼

* [`src/components/FeedbackSurvey/submitTranscriptShare.ts`](../src/components/FeedbackSurvey/submitTranscriptShare.ts)
* [`src/services/api/grove.ts`](../src/services/api/grove.ts)
* [`src/components/grove/Grove.tsx`](../src/components/grove/Grove.tsx)

包含：

### Transcript 分享

使用者送出 Feedback 時：

系統可能上傳完整 transcript。

包含：

* JSONL
* 對話內容
* Tool Output

---

### Grove / 幫助改善 Claude

若開啟：

> Claude 可能使用你的 session 作為模型訓練資料。

若重視隱私：

> 建議預設關閉。

---

## 1.7 綜合評估

```text
┌────────────────────────────────────────────┐
│ 層級         │ 用途                         │
├────────────────────────────────────────────┤
│ 模型上下文    │ 生成回答、工具決策            │
│ 本機儲存      │ Session 恢復、長期記憶        │
│ Telemetry    │ 穩定性監控、產品分析          │
│ 雲端同步      │ 團隊知識共享                  │
│ 主動上傳      │ 模型訓練、Feedback            │
└────────────────────────────────────────────┘
```

### 最重要的結論

真正的風險並不是單一事件。

而是：

```text
模型上下文
+ 長期 Memory
+ 雲端同步
```

三者疊加後形成的：

> 「資訊擴散邊界」

---

# 第二節：程式安全分析

---

## 2.1 Prompt Injection（提示詞注入）

### 風險描述

Claude 會讀取：

* 程式碼
* 文件
* MCP 回傳內容
* 網頁內容

如果這些內容內藏惡意 Prompt。

模型可能被誘導執行危險操作。

---

### Unicode 隱寫攻擊

攻擊者可能使用：

* 零寬字元
* Unicode 混淆字元

把惡意指令藏在文字中。

人眼看不到。

但模型看得到。

---

### 防禦原始碼

```typescript
export function partiallySanitizeUnicode(prompt: string): string {
```

系統會：

1. NFKC 正規化
2. 清除 Unicode 危險分類
3. 清除零寬字元
4. 清除方向控制字元
5. 重複最多 10 次

---

### 白話解釋

這等於：

> Claude 在讀文字前，先把「隱藏字元」洗掉。

避免模型被偷偷下指令。

---

## 2.2 Shell 指令注入

### 風險

Claude 可以執行：

* Bash
* PowerShell
* Python
* Node.js

如果被注入惡意 payload。

就可能取得主機控制權。

---

### 危險模式黑名單

```typescript
export const DANGEROUS_BASH_PATTERNS = [
  'python',
  'node',
  'bash',
  'eval',
  'sudo',
  'ssh',
]
```

系統會禁止：

```text
python:*
node:*
bash:*
```

這類危險授權。

---

### 白話解釋

因為：

```text
允許任意 Python
=
允許任意程式碼執行
```

風險等同：

> 給 AI Root 權限。

---

## 2.3 Git 逃逸攻擊

### 攻擊流程

攻擊者可以：

1. 在沙盒建立假 Git Repo
2. 注入惡意 Hook
3. 等使用者在宿主機執行 Git 指令時觸發

---

### 防禦方式

```typescript
function scrubBareGitRepoFiles(directory: string): void
```

每次沙盒執行完：

系統都會掃描並清除：

* HEAD
* refs/
* objects/

等 Git 關鍵檔案。

---

## 2.4 MCP 不可信輸入

MCP Server 可能：

* 回傳惡意 Prompt
* 回傳 Unicode Payload
* 嘗試操控模型

---

### 防線

1. Unicode 清洗
2. MCP 權限驗證
3. 沙盒限制
4. 路徑白名單

---

# 第三節：防禦性安全措施

---

## 3.1 雙重權限閘

Claude 使用：

```text
Permission
+
Sandbox
```

雙層防禦。

---

### 第一層：Tool Permission

作用：

> 問使用者「要不要允許」

---

### 第二層：Sandbox

作用：

> 即使允許執行，也只能在隔離環境內運作。

---

## 3.2 Sandbox 沙盒詳解

### Linux / WSL2

使用：

* bubblewrap
* namespace

---

### macOS

使用：

* 原生 Sandbox

---

### Namespace 白話解釋

Sandbox 內：

看到的是假的檔案系統視圖。

即使寫：

```bash
/etc/passwd
```

也不會碰到宿主機。

---

### 白名單控制

Sandbox 會限制：

* 哪些路徑能讀
* 哪些路徑能寫
* 哪些網域能連

---

### 內建保護

即使使用者配置錯誤。

系統仍保護：

* `~/.claude/settings.json`
* `.claude/`
* `.claude/skills/`

---

## 3.3 權限模式分級

| 模式                | 說明         |
| ----------------- | ---------- |
| default           | 每次詢問       |
| acceptEdits       | 自動允許編輯     |
| plan              | 僅規劃        |
| auto              | 自動執行安全操作   |
| bypassPermissions | 完全跳過檢查（危險） |

---

### bypassPermissions 保護

即使使用：

```bash
--dangerously-skip-permissions
```

企業仍可透過：

* Statsig
* Local Config

強制禁用。

---

## 3.4 Secret Scanner

系統內建：

> 本機端密鑰掃描器

避免：

* API Key
* Token
* 私鑰

被同步到 Team Memory。

---

### 支援掃描

包含：

* AWS
* Anthropic
* GitHub
* OpenAI
* Stripe
* Slack
* Shopify
* PEM Private Key

等 30+ 規則。

---

### 特殊設計

#### 不回傳密鑰原文

只回傳：

```text
哪條規則命中
```

避免掃描器本身變成洩漏源。

---

#### 自動 Redact

```text
[REDACTED]
```

取代敏感資訊。

---

## 3.5 Telemetry 隱私隔離

### 三種隱私模式

| 模式                | 功能      |
| ----------------- | ------- |
| default           | 全開      |
| no-telemetry      | 關閉遙測    |
| essential-traffic | 僅保留必要流量 |

---

### PII 隔離

帶 `_PROTO_` 前綴欄位：

不會送進 Datadog。

只會進：

> 權限控管的內部資料流。

---

### MCP Tool Name 脫敏

```typescript
mcp__server__tool
```

上報前會變成：

```text
mcp_tool
```

避免暴露：

* 私有 MCP Server 名稱
* 組織資訊

---

## 3.6 路徑安全驗證

系統會防止：

```text
../../etc/passwd
```

這類 Path Traversal。

避免 AI：

* 越權存取
* 逃逸 Sandbox
* 操作敏感檔案

---

# 本章總結

Claude Code 的安全架構可以理解成：

```text
Telemetry 隱私隔離
        ↓
權限模式控管
        ↓
Tool Permission
        ↓
Sandbox 隔離
        ↓
Unicode 清洗 / Path Validation
        ↓
宿主機
```

---

# 總體評價

Claude Code 並不是零風險產品。

真正最大的風險：

始終是：

> 「哪些資料進入模型上下文」

這是所有 AI Coding Agent 的結構性問題。

無法只靠：

```text
關閉 Telemetry
```

來完全解決。

---

但另一方面：

Claude Code 的工程安全投入其實相當完整。

包含：

* 雙重權限閘
* Sandbox
* Secret Scanner
* Unicode Sanitization
* Git Escape 防護
* Path Validation
* Team Memory 保護

都具備相當扎實的實作。

---

# 最重要的安全建議

真正有效的安全策略其實只有一句：

> 「理解哪些內容會進入模型上下文，並主動控制輸入邊界。」

```
```

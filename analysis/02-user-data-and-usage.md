# 第二章：從使用者角度看，專案收集了哪些資訊，以及如何使用

[返回總目錄](../README.md)

## 1. 本章導讀

本章只站在使用者視角，不站在開發者視角，回答兩個問題：

1. 系統實際會接觸哪些使用者資訊。
2. 這些資訊分別會被拿去做什麼。

先講結論：最值得警惕的，其實不只是 telemetry，而是「會進入模型上下文的原始碼與工作資訊」，以及「長期持久化的 transcript / memory」。

---

## 2. 進入模型 API 的資訊

相關實作：

* [`src/services/api/claude.ts`](../src/services/api/claude.ts)
* [`src/context.ts`](../src/context.ts)
* [`src/utils/queryContext.ts`](../src/utils/queryContext.ts)
* [`src/utils/attachments.ts`](../src/utils/attachments.ts)

會進入模型上下文的內容包括：

* 使用者輸入
* 歷史對話
* 工具執行結果
* 檔案片段、程式碼片段、命令輸出
* `CLAUDE.md` 與 memory 檔案
* Git 狀態快照
* 圖片、文件等附件
* MCP 資源回傳內容
* 計畫、任務、診斷資訊

這些資訊的用途包括：

* 生成回覆
* 決策下一步是否呼叫工具
* 指導程式碼修改
* 執行 compact 與摘要
* 派生 subagent 的上下文

若從敏感程度來排序，這部分的風險通常高於一般 analytics。

---

## 3. 本地持久化的資訊

相關實作：

* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)
* [`src/utils/settings/types.ts`](../src/utils/settings/types.ts)

本地預設會保存：

* transcript JSONL
* session metadata
* agent transcript
* subagent metadata
* 本地使用者設定、專案設定
* OAuth 帳號快取資訊
* memory 檔案

具體用途包括：

* `--resume` 恢復工作階段
* 工作階段搜尋、標題、標籤
* compact 後恢復上下文連續性
* 提供 memory 萃取素材
* 讓子 agent 狀態可追溯

特別值得注意的是：

* `cleanupPeriodDays` 預設會保留 transcript
* 設定為 `0` 代表不保留 transcript，並清除既有 transcript

---

## 4. Memory 相關資訊

相關實作：

* [`src/memdir/memdir.ts`](../src/memdir/memdir.ts)
* [`src/memdir/paths.ts`](../src/memdir/paths.ts)
* [`src/services/extractMemories/extractMemories.ts`](../src/services/extractMemories/extractMemories.ts)
* [`src/services/SessionMemory/sessionMemory.ts`](../src/services/SessionMemory/sessionMemory.ts)
* [`src/tools/AgentTool/agentMemory.ts`](../src/tools/AgentTool/agentMemory.ts)

系統會沉澱的 memory 類型包括：

* 使用者偏好
* 使用者角色與背景
* 專案事實
* 參考資訊
* 當前工作階段摘要
* agent 角色記憶
* team 共用記憶

這些資訊會被用於：

* 後續 prompt 注入
* 相關 memory 檢索
* compact 後補償長歷史
* agent 長期行為一致性
* 團隊共享專案知識

從使用者角度來看，這等於系統正在持續建立「長期協作輪廓」。

---

## 5. Analytics / Telemetry 收集的資訊

相關實作：

* [`src/services/analytics/index.ts`](../src/services/analytics/index.ts)
* [`src/services/analytics/config.ts`](../src/services/analytics/config.ts)
* [`src/services/analytics/metadata.ts`](../src/services/analytics/metadata.ts)
* [`src/services/analytics/sink.ts`](../src/services/analytics/sink.ts)
* [`src/services/analytics/datadog.ts`](../src/services/analytics/datadog.ts)
* [`src/utils/user.ts`](../src/utils/user.ts)
* [`src/utils/fileOperationAnalytics.ts`](../src/utils/fileOperationAnalytics.ts)

原始碼顯示，專案其實有刻意避免把「程式碼正文、檔案路徑原文」直接送進通用 analytics，但仍然會收集大量中繼資料：

* `deviceId`
* `sessionId`
* app version
* platform / arch / runtime / terminal / CI 環境
* account UUID / organization UUID
* subscriptionType / rateLimitTier
* repo remote hash
* GitHub Actions 中繼資料
* 工具使用事件、錯誤事件、compact 事件、bridge 事件、memory 事件
* 檔案路徑 hash 與內容 hash

主要用途包括：

* 產品行為分析
* 穩定性與錯誤監控
* feature gate / 實驗分流
* 使用規模統計
* 內部問題診斷

這裡需要區分的是：

* 這不代表使用者原始碼全文會直接上傳到 Datadog
* 但確實會形成相當完整的行為中繼資料輪廓

---

## 6. 帳號與身份資訊

相關實作：

* [`src/utils/user.ts`](../src/utils/user.ts)
* [`src/utils/config.ts`](../src/utils/config.ts)
* [`src/services/oauth`](../src/services/oauth)
* [`src/services/mcp/auth.ts`](../src/services/mcp/auth.ts)

專案會讀取或快取：

* OAuth token
* accountUuid
* organizationUuid
* emailAddress
* organizationName / role
* 方案、額度與資格資訊

用途包括：

* 登入驗證
* 方案與配額判斷
* Grove、team memory、remote control 等資格驗證
* analytics 維度標記

---

## 7. Team Memory 同步會接觸的資訊

相關實作：

* [`src/services/teamMemorySync/index.ts`](../src/services/teamMemorySync/index.ts)
* [`src/services/teamMemorySync/watcher.ts`](../src/services/teamMemorySync/watcher.ts)
* [`src/memdir/teamMemPaths.ts`](../src/memdir/teamMemPaths.ts)

當 team memory 開啟，且使用者符合 OAuth 條件時，系統會：

* 依 repo 辨識 team memory 空間
* pull 遠端 team memory 到本地
* watch 本地目錄
* push 本地變更回伺服器

上傳的不是整個 repository，而是 team memory 目錄內的內容。但這些內容本身可能就包含：

* 專案流程
* 內部知識
* 維運路徑
* 團隊規範
* 特殊規章

雖然專案加入了：

* path traversal 防護
* secret scanner

但本質上仍然屬於「組織級知識同步」。

---

## 8. 使用者主動觸發的附加上傳

### 8.1 Transcript 分享

相關實作：

* [`src/components/FeedbackSurvey/submitTranscriptShare.ts`](../src/components/FeedbackSurvey/submitTranscriptShare.ts)

在回饋場景中，使用者可能主動上傳：

* transcript
* subagent transcripts
* raw JSONL transcript

程式碼會做部分脫敏，但這仍然屬於「對話內容上傳」。

---

### 8.2 Grove / Help improve Claude

相關實作：

* [`src/services/api/grove.ts`](../src/services/api/grove.ts)
* [`src/components/grove/Grove.tsx`](../src/components/grove/Grove.tsx)

這部分對使用者的意義其實非常直接：

* 允許使用 chats 與 coding sessions 來訓練或改善模型

因此，如果使用者不希望自己的程式開發工作階段進入模型訓練或改善流程，就不應開啟這項功能。

---

## 9. Remote / Bridge 場景下的資訊

相關實作：

* [`src/bridge/bridgeMain.ts`](../src/bridge/bridgeMain.ts)
* [`src/services/api/sessionIngress.ts`](../src/services/api/sessionIngress.ts)

在遠端或 bridge 場景下，系統還會涉及：

* 遠端環境識別資訊
* session ingress 日誌
* 遠端工作階段中繼資料
* 橋接狀態、heartbeat 與 session ID

這並不是一般本地模式的預設資料流，但一旦啟用，資訊流範圍會明顯擴大。

---

## 10. 本章總結

從使用者角度來看，本專案接觸的資訊大致可分成三層：

1. 進入模型的工作上下文
2. 本地落地保存的 transcript 與 memory
3. 遙測、同步、分享、遠端等附加上傳

其中真正關鍵的，並不是某一條日誌事件，而是這些能力疊加後，逐步形成的「長期、可恢復、可檢索、可同步」的使用者工作輪廓。

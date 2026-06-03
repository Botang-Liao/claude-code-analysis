# 第三章：從使用者角度看，如何規避或降低資訊蒐集

[返回總目錄](../README.md)

## 1. 本章導讀

本章討論的不是「理論上能否做到零蒐集」，而是「使用者實際能做哪些事情來降低暴露面」。

先說結論：如果使用者想盡量降低資訊暴露，需要同時控制三件事：

1. 不讓敏感內容進入模型上下文
2. 不讓 transcript / memory 長期落盤保存
3. 不開啟同步、遙測、分享與遠端功能

---

## 2. 先分清三類風險

要規避資訊蒐集，至少需要區分：

1. `送進模型的內容`
2. `本機持久化保存的內容`
3. `上傳到外部服務的內容`

很多人只盯著第 3 類，但對 coding agent 而言，第 1 類通常才是更敏感的部分。

---

## 3. 最有效的技術規避方式

### 3.1 關閉遙測與非必要網路連線

相關實作：

* [`src/utils/privacyLevel.ts`](../src/utils/privacyLevel.ts)

可用方式：

* `DISABLE_TELEMETRY`
* `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`

效果差異：

* `DISABLE_TELEMETRY`：主要關閉 telemetry / analytics
* `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`：限制更嚴格，會關閉非必要的網路能力

如果目標是「盡量減少對外連線」，後者會更有效。

### 3.2 關閉 transcript 持久化

相關實作：

* [`src/main.tsx`](../src/main.tsx)
* [`src/utils/settings/types.ts`](../src/utils/settings/types.ts)
* [`src/bootstrap/state.ts`](../src/bootstrap/state.ts)

可用方式：

* CLI：`--no-session-persistence`
* 設定：`cleanupPeriodDays: 0`

收益：

* 不產生可恢復的 transcript
* 降低會話再次被用於 memory、resume、share 的機會

### 3.3 關閉 Auto Memory

相關實作：

* [`src/memdir/paths.ts`](../src/memdir/paths.ts)

可用方式：

* `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`
* `settings.autoMemoryEnabled = false`
* `--bare` / SIMPLE 模式

收益：

* 不再自動提取長期記憶
* 降低「使用者輪廓長期累積」
* 減少後續 prompt 自動注入 memory

### 3.4 不啟用 Team Memory

原因：

* team memory 會觸發目錄監聽、pull、push、伺服器同步

相關實作：

* [`src/services/teamMemorySync/index.ts`](../src/services/teamMemorySync/index.ts)
* [`src/services/teamMemorySync/watcher.ts`](../src/services/teamMemorySync/watcher.ts)

如果使用者或團隊不希望專案知識被持續同步，就應該關閉這項功能。

### 3.5 不啟用 Remote / Bridge / Transcript Share

這些功能都會擴大系統邊界：

* `remote-control` / bridge：擴大會話控制面與遠端資料面
* transcript share：直接上傳會話內容

對隱私敏感的場景而言，建議預設關閉。

---

## 4. 行為層面的規避建議

即使所有 telemetry 都已關閉，只要使用者把敏感資訊直接交給模型，風險依然存在。

建議：

* 不要在 prompt 中直接貼上金鑰、token、私有憑證
* 不要把整份 `.env`、正式環境設定、客戶資料檔案送進上下文
* 不要讓 agent 掃描包含敏感資料的大型目錄
* 不要把敏感知識寫入 auto memory 或 team memory
* 不要在開啟 Grove 的狀態下處理敏感專案

---

## 5. 團隊與企業使用者的治理建議

如果是團隊使用情境，只靠單一開發者的手動習慣，通常不足以真正降低風險，應該採用統一策略：

* 預設關閉 auto memory
* 預設關閉 team memory
* `cleanupPeriodDays` 設為 `0` 或極短時間
* 預設啟用 `essential-traffic`
* 禁止 remote / bridge
* 使用隔離倉庫、去識別化映像或臨時 worktree 執行 agent

---

## 6. 一個現實判斷

如果使用者真正的需求是：

* 程式碼絕不離開本機
* 不進入模型
* 不形成長期記憶
* 不留下任何可恢復痕跡

那麼這類產品本質上就不適合作為預設工作方式。

最接近這個目標的使用形態，只能是：

* `--bare`
* no telemetry
* no persistence
* no auto memory
* no team memory
* no remote
* 嚴格控制輸入上下文

也就是說，本專案可以「降低暴露面」，但並不是「以零蒐集為優先」的架構。

---

## 7. 本章小結

對使用者而言，最實際的規避路線是：

1. 先關閉網路與遙測
2. 再關閉 transcript 與 memory
3. 最後控制自己的輸入行為

如果只做第 1 步，而忽略第 2、3 步，實際獲得的隱私收益通常會遠低於預期。

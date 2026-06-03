# 附錄 A：外部對比資料

[返回總目錄](../README.md)

## 1. 本章導讀

本章僅記錄對比分析所使用的外部公開資料，避免將外部資料與原始碼證據混合在一起。

---

## 2. Codex

* OpenAI Help Center：Using Codex with your ChatGPT plan
  [https://help.openai.com/en/articles/11096431](https://help.openai.com/en/articles/11096431)

* OpenAI Help Center（法文鏡像，用於交叉比對段落差異）
  [https://help.openai.com/fr-fr/articles/11369540-utiliser-codex-avec-votre-offre-chatgpt](https://help.openai.com/fr-fr/articles/11369540-utiliser-codex-avec-votre-offre-chatgpt)

* OpenAI Developers Codex 文件入口
  [https://developers.openai.com/](https://developers.openai.com/)

用於支撐的判斷：

* Codex 已覆蓋 CLI、IDE 擴充套件、Web、App、SDK、Slack 等多種入口
* Codex 區分 local 與 cloud 的權限與治理邊界
* Codex 是一條同時覆蓋本地與雲端、多入口整合的 coding agent 產品線

---

## 3. Gemini CLI

* Gemini CLI 官方儲存庫 README
  [https://github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

用於支撐的判斷：

* Gemini CLI 是公開開源 CLI agent 的高標準基準案例
* 其公開能力包含 built-in tools、MCP、checkpointing、sandboxing、trusted folders、telemetry

---

## 4. Aider

* Aider 首頁
  [https://aider.chat/](https://aider.chat/)

* Aider 文件總覽
  [https://aider.chat/docs/](https://aider.chat/docs/)

用於支撐的判斷：

* Aider 強調終端機 pair programming
* Aider 強調 repo map、git、lint/test 的閉環流程
* Aider 更輕量，平台化程度低於目前專案

---

## 5. Cursor

* Cursor Background Agents
  [https://docs.cursor.com/en/background-agents](https://docs.cursor.com/en/background-agents)

* Cursor MCP
  [https://docs.cursor.com/en/context/mcp](https://docs.cursor.com/en/context/mcp)

* Cursor CLI MCP
  [https://docs.cursor.com/cli/mcp](https://docs.cursor.com/cli/mcp)

用於支撐的判斷：

* Cursor 強調 background agents
* Cursor 強調 IDE 協作與遠端執行環境
* Cursor 具備 MCP 擴充能力

---

## 6. 使用說明

這些資料僅用於「同類產品公開能力邊界對比」，並非用來證明本專案的原始碼細節。

與原始碼相關的內容，仍應以本倉庫中的 [`analysis/07-code-evidence-index.md`](./07-code-evidence-index.md) 及其對應程式碼檔案為準。

---

## 7. 本章小結

對比結論所依據的證據來源已獨立拆分，方便後續持續更新或替換同類產品參考對象。

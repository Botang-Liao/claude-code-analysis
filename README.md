已完整改寫為繁體中文，並調整用語為台灣較常見說法。

# Claude Code 原始碼分析

## 事件背景

美國東部時間 2026 年 3 月 31 日凌晨 4 點 23 分，安全研究者 [Chaofan Shou](https://x.com/Fried_rice) 在 X 發布[貼文](https://x.com/Fried_rice/status/2038894956459290963?s=20)，指出 Anthropic 發布到 npm 的 Claude Code 套件中，官方並未移除 source map 檔案。這代表 Claude Code 的完整 TypeScript 原始碼遭到外洩，內容包含 1,902 個原始碼檔案，以及 513,237 行程式碼。

## 目錄結構

本倉庫是一套針對 Claude Code 外洩原始碼所整理的靜態分析文件集。

```text
claude-code-analysis/
├── README.md                        # 本說明文件（總索引）
├── analysis/                        # 主要分析文件目錄
├── src.zip                          # 原始碼壓縮檔
└── src/                             # 原始碼（僅供分析與跳轉引用）
```

## 總覽

本目錄中的分析文件，是基於 `src/` 原始碼的靜態閱讀與整理，主要探討以下系統設計議題：

1. 軟體架構設計與程式啟動流程。
2. 安全分析：使用者資訊的收集與使用方式、潛在安全風險，以及防範措施。
3. Agent Memory 機制：多層級儲存與 Session 壓縮邏輯，以及相關實作細節。
4. 能力擴充機制：Skills 擴充、Tool Call 機制、MCP 整合的技術實作與運作方式。
5. 隔離機制：透過 Sandbox 降低本機操作風險的設計與實作。
6. 內部程式架構設計與模組特色。
7. UI 拆解：`src/components/` 內 TUI 終端介面元件的組成方式。
8. 競品比較：與 `Codex`、`Gemini CLI`、`Aider`、`Cursor` 等工具在功能與架構上的差異分析。
9. 原始碼證據與外部公開資料的交叉對照。

主要系統特徵如下：

* 本專案屬於本機端程式碼 Agent 平台，具備獨立的執行邏輯與完整的環境閉環設計。
* 核心功能包含統一執行核心、分層 Memory 系統，以及基於 MCP 與 Skills 的外部擴充支援。
* 在架構防禦層面，系統採用了本機 Sandbox 隔離與工具呼叫權限（Tool Permission）控制機制。
* 在隱私層面，資料可能流出的環節主要包含模型上下文互動、本機持久化儲存，以及外部元件的遠端通訊功能。

## 一張圖看懂整體架構

```text
+---------------------------+
| CLI / 多入口               |
| entrypoints/cli.tsx       |
| main.tsx                  |
+---------------------------+
            |
            v
+---------------------------+
| 初始化與執行環境             |
| init.ts / setup.ts        |
+---------------------------+
      |                |
      v                v
+----------------+   +---------------------------+
| 指令與控制層     |   | TUI / REPL 工作區          |
| commands.ts    |-->| App / REPL / Messages     |
| PromptInput... |   | / PromptInput             |
+----------------+   +---------------------------+
                             |
                             v
                  +---------------------------+
                  | Query / Agent 執行核心     |
                  | query.ts / QueryEngine.ts |
                  +---------------------------+
                    |           |           |
                    v           v           v
          +---------------+ +--------------------+ +----------------------+
          | Tool/Perm     | | Transcript/Memory  | | 平台擴充層             |
          | Tool.ts       | | sessionStorage     | | MCP/Plugin/Remote/   |
          | orchestration | | memdir/SessionMem  | | Swarm                |
          +---------------+ +--------------------+ +----------------------+
                    \______________   |   ______________/
                                   \  |  /
                                    \ v /
                              回流至執行核心
```

## 章節目錄

### 第一部分：整體架構

* [第一章：軟體架構與程式入口](./analysis/01-architecture-overview.md)

### 第二部分：安全分析

* [第二章 §1：使用者資訊收集與使用——系統會接觸哪些資訊、如何被使用](./analysis/02-security-analysis.md#第一節使用者資訊收集與使用)
* [第二章 §2：軟體程式碼安全分析——原始碼中的風險點與攻擊路徑](./analysis/02-security-analysis.md#第二節軟體程式碼安全分析)
* [第二章 §3：防禦性安全措施——系統為保護宿主環境所建立的多層防線](./analysis/02-security-analysis.md#第三節防禦性安全措施)

### 第三部分：核心機制

* [第三章：Agent Memory 機制如何實作](./analysis/04-agent-memory.md)
* [第四章：Skills 的技術實作細節與運作方式](./analysis/04c-skills-implementation.md)
* [第五章：Tool Call 機制實作細節](./analysis/04b-tool-call-implementation.md)
* [第六章：MCP 技術實作細節與運作機制](./analysis/04d-mcp-implementation.md)
* [第七章：Sandbox 技術實作細節與運作機制](./analysis/04e-sandbox-implementation.md)
* [第八章：Context 上下文管理實作細節](./analysis/04f-context-management.md)
* [第九章：Prompt 管理機制與實作細節](./analysis/04g-prompt-management.md)
* [第十章：Multi-Agent 機制與實作細節](./analysis/04h-multi-agent.md)
* [第十一章：Session Storage / Transcript / Resume 持久化機制](./analysis/04i-session-storage-resume.md)

### 第四部分：程式架構與亮點

* [第十二章：程式架構與亮點](./analysis/05-differentiators-and-comparison.md)

### 第五部分：延伸分析

* [第十三章：額外探索與補充發現](./analysis/06-extra-findings.md)
* [第十四章：隱藏指令、Feature Flags 與彩蛋](./analysis/11-hidden-features-and-easter-eggs.md)
* [第十五章：負面關鍵字偵測與挫折感訊號機制](./analysis/06b-negative-keyword-analysis.md)

### 第六部分：元件系統詳解

* [元件詳解（一）：元件總覽、分層與依賴主幹](./analysis/components/01-component-architecture-overview.md)
* [元件詳解（二）：核心互動元件與訊息 / 輸入主流程](./analysis/components/02-core-interaction-components.md)
* [元件詳解（三）：平台能力元件與控制層實作](./analysis/components/03-platform-components.md)
* [元件詳解（四）：元件索引、長尾元件與目錄對應](./analysis/components/04-component-index.md)
* [元件詳解（五）：核心元件函式層級實作拆解](./analysis/components/05-function-level-core-walkthrough.md)
* [元件詳解（六）：平台控制層函式層級實作拆解](./analysis/components/06-function-level-platform-walkthrough.md)
* [元件詳解（七）：葉節點元件與子函式實作拆解](./analysis/components/07-function-level-leaf-walkthrough.md)

### 第七部分：同類產品比較

* [第十六章：同類產品比較](./analysis/08-competitive-comparison.md)
* [附錄 A：外部比較資料](./analysis/08-reference-comparison-sources.md)

### 第八部分：證據與資料

* [第十七章：程式碼證據索引](./analysis/07-code-evidence-index.md)
* [附錄 B：src 詳細檔案樹（含檔案說明）](./analysis/10-src-file-tree.md)

### 第九部分：總結

* [第十八章：總結結論](./analysis/09-final-summary.md)

---

## 聲明

> **本專案僅供學術研究與技術學習使用。**
>
> 本倉庫所有內容皆為對公開資訊的二次整理與分析。Claude Code 的所有權利皆歸 [Anthropic](https://www.anthropic.com) 所有。
>
> 1. **無侵權意圖**：本分析文件基於已在公共網路上廣泛流傳的資訊整理撰寫，目的在於協助開發者理解 AI Coding Agent 的安全邊界、隱私設計與工程架構，屬於正當的技術研究行為。
> 2. **禁止商業使用**：禁止將本倉庫內容用於任何商業目的，或用於繞過、破壞 Claude Code 的安全機制與使用條款。
> 3. **免責聲明**：本倉庫作者不對因參考本文所造成的任何直接或間接損失負責。如有任何合規疑慮，請以 Anthropic 官方文件與使用條款為準。
> 4. **如需移除**：若 Anthropic 認為本倉庫內容侵犯其合法權益，請透過 Issue 聯繫。我們將在查證後盡快處理並移除相關內容。

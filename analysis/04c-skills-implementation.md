# 第五章：Skills 技能機制實作細節與運作方式

[返回總目錄](../README.md)

---

## 1. 導讀與結論

Claude Code 透過 **Skills（技能）機制** 實現平台化擴充，其核心概念是將 Markdown 文件、YAML 中繼資料，以及可選的 Bash 腳本三者結合，讓 AI 能以極低門檻取得特定領域能力。

主要原始碼檔案：

* [`src/skills/loadSkillsDir.ts`](../src/skills/loadSkillsDir.ts) — 技能探索、解析與實例化
* [`src/skills/bundledSkills.ts`](../src/skills/bundledSkills.ts) — 內建封裝技能
* [`src/utils/promptShellExecution.ts`](../src/utils/promptShellExecution.ts) — Prompt 內嵌 Shell 執行機制

---

## 2. Skills 的三種來源

| 類型                     | 來源                          | 關鍵 `loadedFrom` 值                    |
| ---------------------- | --------------------------- | ------------------------------------ |
| **File-based（檔案系統技能）** | 本機 `.claude/skills/` 目錄及其變體 | `'skills'` / `'commands_DEPRECATED'` |
| **Bundled（內建封裝技能）**    | 原始碼內硬編碼，由建置流程打包             | `'bundled'`                          |
| **MCP Skills（協議映射技能）** | 來自 MCP Server 的工具能力         | `'mcp'`                              |

---

## 3. 技能探索：`getSkillDirCommands()`

**實際原始碼**（[`src/skills/loadSkillsDir.ts:638`](../src/skills/loadSkillsDir.ts)）：

```typescript
export const getSkillDirCommands = memoize(
  async (cwd: string): Promise<Command[]> => {
    const userSkillsDir    = join(getClaudeConfigHomeDir(), 'skills')  // ~/.claude/skills
    const managedSkillsDir = join(getManagedFilePath(), '.claude', 'skills')  // 策略管理目錄
    const projectSkillsDirs = getProjectDirsUpToHome('skills', cwd)   // 專案目錄向上搜尋

    // --bare 模式：跳過自動探索，只載入 --add-dir 明確指定的路徑
    if (isBareMode()) {
      return additionalDirs.flatMap(dir =>
        loadSkillsFromSkillsDir(join(dir, '.claude', 'skills'), 'projectSettings')
      )
    }

    // 正常模式：平行載入所有來源
    const [managedSkills, userSkills, projectSkillsNested, additionalSkillsNested, legacyCommands] =
      await Promise.all([
        loadSkillsFromSkillsDir(managedSkillsDir, 'policySettings'),    // 策略層技能
        loadSkillsFromSkillsDir(userSkillsDir,    'userSettings'),      // 使用者層技能
        Promise.all(projectSkillsDirs.map(dir =>
          loadSkillsFromSkillsDir(dir, 'projectSettings'))),            // 專案層技能（多目錄）
        Promise.all(additionalDirs.map(dir =>
          loadSkillsFromSkillsDir(join(dir, '.claude', 'skills'), 'projectSettings'))), // --add-dir
        loadSkillsFromCommandsDir(cwd),                                 // 舊版 /commands/ 目錄
      ])

    // 合併 + 去重（inode 層級，避免軟連結重複）
    return deduplicateByRealpath([
      ...managedSkills, ...userSkills,
      ...projectSkillsNested.flat(),
      ...additionalSkillsNested.flat(),
      ...legacyCommands,
    ])
  }
)
```

### 關鍵設計重點

* 使用 `memoize` 包裝：同一個 `cwd` 只會探索一次，結果會被快取
* 使用 `Promise.all` 平行化：所有來源同步讀取，提高載入效率
* 去重透過 `fs.realpath` 取得 inode 真實路徑，避免軟連結造成重複載入

---

## 4. 技能解析：Frontmatter 欄位

每個 `SKILL.md` 的 YAML 前置區塊，會透過 [`parseSkillFrontmatterFields()`](../src/skills/loadSkillsDir.ts) 解析：

```typescript
// src/skills/loadSkillsDir.ts:185
export function parseSkillFrontmatterFields(frontmatter: FrontmatterData): {
  name?:              string
  description?:       string | string[]
  when_to_use?:       string
  allowed_tools?:     string[]
  model?:             string
  effort?:            EffortValue     // 任務估時: 'low' | 'medium' | 'high'
  user_invocable?:    boolean         // false = 僅供模型內部呼叫，不顯示於 REPL 指令列表
  paths?:             string[]        // 條件技能觸發路徑（檔案變更時自動啟用）
  version?:           string
  context?:           'inline' | 'fork'
  agent?:             string          // 綁定指定 agent 類型
  shell?:             'bash' | 'powershell'
} { ... }
```

### `paths` 欄位是核心魔法

宣告了 `paths` 的技能，會成為**條件技能（Conditional Skill）**。

當使用者操作或修改符合 glob pattern 的檔案時，該技能會自動啟用並注入上下文。

這本質上是一種精準觸發的 Hook 訂閱機制。

---

## 5. 技能實例化：`createSkillCommand()`

**實際原始碼**（[`src/skills/loadSkillsDir.ts:270`](../src/skills/loadSkillsDir.ts)，精簡節錄）：

```typescript
export function createSkillCommand({
  skillName, markdownContent, allowedTools,
  loadedFrom, baseDir, paths, shell, ...rest
}: SkillCommandOptions): Command {
  return {
    type: 'prompt',
    name: skillName,
    paths,   // 條件技能觸發路徑
    isHidden: !userInvocable,
    // ...

    // 核心執行邏輯：模型呼叫技能時觸發 getPromptForCommand
    async getPromptForCommand(args, toolUseContext) {
      let finalContent = markdownContent  // 原始 Markdown 內容

      // 1. 展開 CLI 參數佔位符
      finalContent = substituteArguments(finalContent, args, true, argumentNames)

      // 2. 展開內建變數（skill 目錄、session ID）
      if (baseDir) {
        const skillDir = baseDir.replace(/\\/g, '/')  // Windows 路徑標準化
        finalContent = finalContent.replace(/\${CLAUDE_SKILL_DIR}/g, skillDir)
      }
      finalContent = finalContent.replace(/\${CLAUDE_SESSION_ID}/g, getSessionId())

      // 3. 執行 Prompt 內嵌 Shell 指令（僅受信任來源可執行，MCP 來源跳過）
      if (loadedFrom !== 'mcp') {
        finalContent = await executeShellCommandsInPrompt(
          finalContent, toolUseContext, `/${skillName}`, shell
        )
      }

      return [{ type: 'text', text: finalContent }]
    },
  }
}
```

---

## 6. 內嵌 Shell 執行：`executeShellCommandsInPrompt()`

這是 Skills 系統最精妙的能力之一：

Markdown 內容內可以直接嵌入 Shell 指令，而這些指令會在技能被呼叫前，先於宿主機執行，再將輸出結果替換回 Markdown 正文。

### 語法範例

（位於 `.claude/skills/my-skill/SKILL.md`）

```markdown
---
name: git-status-helper
description: 查看目前 Git 狀態並提供建議
---

目前分支資訊：
!`git log --oneline -5`

尚未提交的變更：
!`git status --short`

請根據以上資訊幫我分析目前程式碼狀態。
```

### 實際原始碼

（[`src/utils/promptShellExecution.ts:69`](../src/utils/promptShellExecution.ts)）

````typescript
export async function executeShellCommandsInPrompt(
  text: string,
  context: ToolUseContext,
  slashCommandName: string,
  shell?: FrontmatterShell,
): Promise<string> {
  let result = text

  // 選擇執行工具：預設 BashTool，frontmatter 可指定 PowerShell
  const shellTool = shell === 'powershell' && isPowerShellToolEnabled()
    ? getPowerShellTool()
    : BashTool

  // 掃描兩種語法：!`command`（行內）與 ```!\ncommand\n```（程式碼區塊）
  const blockMatches  = text.matchAll(BLOCK_PATTERN)
  const inlineMatches = text.includes('!`') ? text.matchAll(INLINE_PATTERN) : []

  await Promise.all(
    [...blockMatches, ...inlineMatches].map(async match => {
      const command = match[1]?.trim()
      if (!command) return

      // 1. 權限檢查（共用同一套 ToolPermission 流程）
      const permissionResult = await hasPermissionsToUseTool(
        shellTool, { command }, context,
        createAssistantMessage({ content: [] }), '',
      )
      if (permissionResult.behavior !== 'allow') {
        throw new MalformedCommandError(`Permission denied: ${permissionResult.message}`)
      }

      // 2. 執行 Shell 指令
      const { data } = await shellTool.call({ command }, context)

      // 3. 取出輸出並替換原始 pattern
      const output = typeof toolResultBlock.content === 'string'
        ? toolResultBlock.content
        : formatBashOutput(data.stdout, data.stderr)

      // 注意：使用函式形式 replace，避免 $& 等特殊替換符號污染輸出
      result = result.replace(match[0], () => output)
    })
  )

  return result
}
````

### 安全性切斷機制

`loadedFrom !== 'mcp'` 這段判斷極其重要。

來自 MCP Server 的技能，不允許執行內嵌 Shell 指令，避免惡意遠端服務透過 MCP 注入 RCE（遠端程式碼執行）攻擊。

此外，所有 Shell 指令在執行前，都必須經過 `hasPermissionsToUseTool` 權限檢查，因此整個系統共用同一套安全權限模型。

---

## 7. 技能載入完整流程總結

```text
使用者目錄 / 專案目錄 /.claude/skills/<skill-name>/SKILL.md
        │
        ▼
getSkillDirCommands(cwd)           
        │
        ├── 平行掃描所有技能目錄
        └── 結果 memoize 快取
        ▼
loadSkillsFromSkillsDir(basePath)  
        │
        └── 讀取目錄並篩選 SKILL.md
        ▼
parseFrontmatter(content)          
        │
        ▼
parseSkillFrontmatterFields(fm)    
        │
        └── 擷取 name / paths / model / effort 等欄位
        ▼
createSkillCommand(fields)         
        │
        └── 實例化為 Command 物件並掛入命令系統
        ▼
（使用者呼叫 /<skill-name> 或模型自主選擇）
        ▼
getPromptForCommand(args, ctx)
  ├── substituteArguments()        
  │     └── 展開 CLI 參數
  │
  ├── 展開 ${CLAUDE_SKILL_DIR}
  │     └── 內建變數替換
  │
  └── executeShellCommandsInPrompt()
        └── 執行內嵌 Shell（僅受信任來源）
        ▼
回傳給模型的最終 Prompt（包含即時系統狀態）
```

---

## 8. 設計總結

| 特性      | 實作方式                                            |
| ------- | ----------------------------------------------- |
| 低門檻擴充   | Markdown + YAML，無需撰寫 TypeScript                 |
| 即時系統上下文 | `!`command`` 內嵌 Shell，Prompt 可攜帶真實環境資訊          |
| 條件精準觸發  | `paths` 欄位訂閱檔案變更 Hook，避免認知負載過高                  |
| 安全隔離    | MCP 來源跳過 Shell 執行，所有指令共用統一權限系統                  |
| 可組合性    | File-based / Bundled / MCP 三種來源統一為 `Command` 物件 |

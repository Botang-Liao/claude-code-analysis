# 第七章：Sandbox 技術實作細節與運作機制

[返回總目錄](../README.md)

## 1. 本章導讀

這一章不再停留在「Claude Code 有個 sandbox 開關」這種層次，而是直接回答四個實作問題：

1. 一條 Bash 指令到底什麼時候會進入沙箱
2. 設定檔裡的 `permissions` / `sandbox` 規則，是怎麼被翻譯成底層隔離設定的
3. sandbox 和應用層 permission system 是什麼關係，誰先判斷、誰負責兜底
4. 程式碼裡有哪些明確的沙箱逃逸防護，而不是抽象意義上的「更安全」

本章主要依據以下實作：

* [`src/tools/BashTool/shouldUseSandbox.ts`](../src/tools/BashTool/shouldUseSandbox.ts)
* [`src/tools/BashTool/bashPermissions.ts`](../src/tools/BashTool/bashPermissions.ts)
* [`src/tools/BashTool/BashTool.tsx`](../src/tools/BashTool/BashTool.tsx)
* [`src/utils/Shell.ts`](../src/utils/Shell.ts)
* [`src/utils/sandbox/sandbox-adapter.ts`](../src/utils/sandbox/sandbox-adapter.ts)
* [`src/utils/permissions/pathValidation.ts`](../src/utils/permissions/pathValidation.ts)
* [`src/components/permissions/SandboxPermissionRequest.tsx`](../src/components/permissions/SandboxPermissionRequest.tsx)
* [`src/components/sandbox/SandboxDoctorSection.tsx`](../src/components/sandbox/SandboxDoctorSection.tsx)

先講結論：

這個專案裡的 sandbox 並不是單純「執行前包一層 bwrap」這麼簡單，而是一個四層結構：

1. `shouldUseSandbox()` 決定某條指令是否需要進沙箱
2. `convertToSandboxRuntimeConfig()` 把 Claude Code 自己的 settings 語義翻譯成 sandbox runtime 能理解的檔案系統與網路限制
3. `bashPermissions.ts` 把「沙箱自動放行」與「顯式 deny / ask 規則」整合在一起，避免 sandbox 把 permission system 繞過去
4. `Shell.ts` 與 `cleanupAfterCommand()` 負責把指令真正包進隔離環境，並在執行完成後做宿主機層級清理

因此，sandbox 在這個專案裡並不是外掛模組，而是 Bash 執行鏈路的一部分。

---

## 2. 整體架構：不是單點功能，而是一條執行鏈

先看整體流程：

```text
模型產生 BashTool 呼叫
  -> shouldUseSandbox()
     -> false: 走一般 Bash 權限流程
     -> true:
        -> bashPermissions.checkSandboxAutoAllow()
        -> Shell.ts
        -> SandboxManager.wrapWithSandbox()
        -> sandbox-runtime / bwrap / macOS runtime
        -> 指令執行
        -> cleanupAfterCommand()
        -> scrubBareGitRepoFiles()

settings.permissions / settings.sandbox
  -> convertToSandboxRuntimeConfig()
  -> 影響 wrapWithSandbox() 的 runtime config
  -> 同時影響 bashPermissions 與 pathValidation

網路越權存取
  -> SandboxPermissionRequest

依賴缺失 / 平台不支援
  -> SandboxDoctorSection
```

這張圖說明了一件很重要的事：

* sandbox 並不是獨立於 permissions 的第二套系統
* 它其實是「指令執行隔離」與「權限決策系統」共同作用的結果

如果只看 `sandbox-adapter.ts`，很容易誤以為它只是個設定轉換器；但如果把 [`src/tools/BashTool/bashPermissions.ts`](../src/tools/BashTool/bashPermissions.ts) 和 [`src/utils/Shell.ts`](../src/utils/Shell.ts) 串起來看，就會發現它已經深入到：

* 指令放行
* 執行階段
* 執行後清理

三個不同階段。

---

## 3. 第一步：指令什麼時候會進入沙箱

相關實作：

* [`src/tools/BashTool/shouldUseSandbox.ts`](../src/tools/BashTool/shouldUseSandbox.ts)
* [`src/tools/BashTool/BashTool.tsx`](../src/tools/BashTool/BashTool.tsx)
* [`src/utils/Shell.ts`](../src/utils/Shell.ts)

這裡最核心的判斷函式就是 `shouldUseSandbox()`。

### 3.1 原始實作

**真實原始碼**（摘自 [`src/tools/BashTool/shouldUseSandbox.ts`](../src/tools/BashTool/shouldUseSandbox.ts)）：

```ts
export function shouldUseSandbox(input: Partial<SandboxInput>): boolean {
  if (!SandboxManager.isSandboxingEnabled()) {
    return false
  }

  if (
    input.dangerouslyDisableSandbox &&
    SandboxManager.areUnsandboxedCommandsAllowed()
  ) {
    return false
  }

  if (!input.command) {
    return false
  }

  if (containsExcludedCommand(input.command)) {
    return false
  }

  return true
}
```

這段實作非常重要，因為它把「是否啟用 sandbox」從單純的全域設定，變成由：

* 全域開關
* 單次工具呼叫參數
* excludedCommands

三者共同決定。

### 3.2 可以改寫成以下偽程式碼

```text
如果 sandbox 本身不可用:
  不進沙箱

如果這次呼叫明確要求停用 sandbox
  且策略允許執行 unsandboxed command:
  不進沙箱

如果目前沒有 command:
  不進沙箱

如果 command 命中 excludedCommands:
  不進沙箱

否則:
  進沙箱
```

### 3.3 `excludedCommands` 是「便利功能」，不是安全邊界

這點在原始碼裡寫得非常直白：

```ts
// NOTE: excludedCommands is a user-facing convenience feature, not a security boundary.
// It is not a security bug to be able to bypass excludedCommands — the sandbox permission
// system (which prompts users) is the actual security control.
```

這代表：

* `excludedCommands` 的設計目的不是安全防護
* 它只是告訴系統「這類指令不要自動進沙箱」
* 真正的安全邊界仍然是 permission system 與 sandbox runtime 本身

這其實是一個很工程化的設計：

使用者可以針對 `bazel`、`docker` 或某些本地測試指令做相容性豁免，但不能把它當成可信的安全規則語言。

### 3.4 決策結果如何進入執行鏈

[`src/tools/BashTool/BashTool.tsx`](../src/tools/BashTool/BashTool.tsx) 最終會把這個布林值傳給 shell 執行層：

```ts
const shellCommand = await exec(command, abortController.signal, 'bash', {
  timeout: timeoutMs,
  preventCwdChanges,
  shouldUseSandbox: shouldUseSandbox(input),
  shouldAutoBackground
})
```

到了 [`src/utils/Shell.ts`](../src/utils/Shell.ts) 才真正包上一層 runtime：

```ts
if (shouldUseSandbox) {
  commandString = await SandboxManager.wrapWithSandbox(
    commandString,
    sandboxBinShell,
    undefined,
    abortSignal,
  )
}
```

也就是說：

* `BashTool` 只負責判斷
* `Shell.ts` 才真正把指令轉成「沙箱內執行的指令」

這是一個非常清楚的分層。

---

## 4. 第二步：Claude Code 的 settings 是怎麼翻譯成沙箱設定的

相關實作：

* [`src/utils/sandbox/sandbox-adapter.ts`](../src/utils/sandbox/sandbox-adapter.ts)

這部分的核心函式是 `convertToSandboxRuntimeConfig()`。

它做的並不是單純 merge 設定，而是在做一層「語義翻譯」。

### 4.1 這個函式做的不是 merge，而是語義重解釋

先看原始碼入口：

```ts
export function convertToSandboxRuntimeConfig(
  settings: SettingsJson,
): SandboxRuntimeConfig {
  const permissions = settings.permissions || {}

  const allowedDomains: string[] = []
  const deniedDomains: string[] = []

  const allowWrite: string[] = ['.', getClaudeTempDir()]
  const denyWrite: string[] = []
  const denyRead: string[] = []
  const allowRead: string[] = []
```

這裡已經能看出兩件事：

1. `permissions` 和 `sandbox.*` 兩套設定都會被納入 runtime config
2. runtime 本身存在一批內建預設規則，而不是完全依照使用者設定

例如：

* `allowWrite` 預設就包含 `.` 與 Claude temp dir
* settings 檔案路徑會被強制加入 `denyWrite`

### 4.2 路徑語義分成兩套，不能混著理解

這部分是目前最容易被忽略，但實際上最重要的實作細節之一。

原始碼裡特別分成兩個不同的解析函式：

```ts
export function resolvePathPatternForSandbox(
  pattern: string,
  source: SettingSource,
): string

export function resolveSandboxFilesystemPath(
  pattern: string,
  source: SettingSource,
): string
```

它們分別處理兩種不同路徑：

1. permission rule 裡的路徑
2. `sandbox.filesystem.*` 裡的路徑

而且兩者語義並不相同。

**真實原始碼註解**（摘自 [`src/utils/sandbox/sandbox-adapter.ts`](../src/utils/sandbox/sandbox-adapter.ts)）：

```ts
 * Claude Code uses special path prefixes in permission rules:
 * - `//path` → absolute from filesystem root
 * - `/path` → relative to settings file directory
```

但對於 `sandbox.filesystem.*`：

```ts
 * Unlike permission rules (Edit/Read), these settings use standard path semantics:
 * - `/path` → absolute path
 * - `~/path` → expanded to home directory
 * - `./path` or `path` → relative to settings file directory
```

這代表：

* `permissions.allow = ["Edit(/foo)"]` 裡的 `/foo` 是相對於 settings 根目錄
* `sandbox.filesystem.allowWrite = ["/foo"]` 裡的 `/foo` 才是真正的絕對路徑

如果沒把這件事講清楚，很容易整個 sandbox 行為都理解錯誤。

---

## 5. 第三步：程式碼裡有哪些內建逃逸防護

相關實作：

* [`src/utils/sandbox/sandbox-adapter.ts`](../src/utils/sandbox/sandbox-adapter.ts)
* [`src/utils/Shell.ts`](../src/utils/Shell.ts)

如果只是把 sandbox 理解成「限制讀寫目錄」，其實低估了這套實作的安全強度。

這裡有很多地方明顯是針對真實攻擊路徑加上的補丁。

### 5.1 settings 檔案與 `.claude/skills` 被強制加入 denyWrite

原始碼裡這段非常關鍵：

```ts
const settingsPaths = SETTING_SOURCES.map(source =>
  getSettingsFilePathForSource(source),
).filter((p): p is string => p !== undefined)
denyWrite.push(...settingsPaths)
denyWrite.push(getManagedSettingsDropInDir())

denyWrite.push(resolve(originalCwd, '.claude', 'skills'))
if (cwd !== originalCwd) {
  denyWrite.push(resolve(cwd, '.claude', 'skills'))
}
```

這代表系統保護的不只是「程式碼檔案」，而是 Claude 自己的控制平面：

* settings 檔案不能被 sandbox 內指令偷偷修改
* `.claude/skills` 也不能被植入惡意內容

為什麼 `.claude/skills` 需要特別保護？

原始碼註解寫得很直接：

```ts
// Skills have the same privilege level
// (auto-discovered, auto-loaded, full Claude capabilities)
```

也就是說，一旦允許寫入 skills 目錄，本質上就等於允許命令注入未來會被自動載入的高權限能力。

### 5.2 針對 Git bare repo 逃逸做了專門清理

這是整套 sandbox 裡最具代表性的「真實攻擊面防護」。

原始碼註解：

```ts
// SECURITY: Git's is_git_directory() treats cwd as a bare repo if it has
// HEAD + objects/ + refs/. An attacker planting these (plus a config with
// core.fsmonitor) escapes the sandbox when Claude's unsandboxed git runs.
```

這段註解幾乎已經把攻擊鏈完整寫出來：

1. 沙箱內指令在 cwd 植入偽造 bare repo 檔案
2. 後續 Claude 在宿主機無沙箱執行某些 git 指令
3. Git 把目前目錄當成 repo 處理
4. 惡意 `core.fsmonitor` 等設定被宿主機 git 消費
5. 從「沙箱內寫檔」升級成「宿主機執行惡意邏輯」

對應實作分成兩步。

第一步：在建構 config 時，盡量把已存在的關鍵路徑直接加入 `denyWrite`

```ts
const bareGitRepoFiles = ['HEAD', 'objects', 'refs', 'hooks', 'config']
for (const dir of cwd === originalCwd ? [originalCwd] : [originalCwd, cwd]) {
  for (const gitFile of bareGitRepoFiles) {
    const p = resolve(dir, gitFile)
    try {
      statSync(p)
      denyWrite.push(p)
    } catch {
      bareGitRepoScrubPaths.push(p)
    }
  }
}
```

第二步：對「設定時不存在、執行後才被種出來」的檔案，在指令結束後同步清理

```ts
function scrubBareGitRepoFiles(): void {
  for (const p of bareGitRepoScrubPaths) {
    try {
      rmSync(p, { recursive: true })
    } catch {
      // ENOENT is the expected common case
    }
  }
}
```

而這個清理又被掛到 `cleanupAfterCommand()`：

```ts
cleanupAfterCommand: (): void => {
  BaseSandboxManager.cleanupAfterCommand()
  scrubBareGitRepoFiles()
}
```

最後由 [`src/utils/Shell.ts`](../src/utils/Shell.ts) 在指令結束時觸發：

```ts
if (shouldUseSandbox) {
  SandboxManager.cleanupAfterCommand()
}
```

這代表 sandbox 的安全邊界並不是「進了隔離環境就結束」，而是：

* 執行前：建構限制
* 執行中：runtime 隔離
* 執行後：宿主機殘留清理

這是一種從完整攻擊鏈角度出發的防護，而不是只看單次呼叫。

---

## 6. 第四步：sandbox 和 permission system 是怎麼耦合的

相關實作：

* [`src/tools/BashTool/bashPermissions.ts`](../src/tools/BashTool/bashPermissions.ts)
* [`src/utils/permissions/pathValidation.ts`](../src/utils/permissions/pathValidation.ts)

這層最容易被誤解。

很多人會以為：「既然已經進 sandbox，就不需要 permission prompt 了。」

但原始碼不是這樣設計的。

### 6.1 `autoAllowBashIfSandboxed` 不是無條件放行

[`src/tools/BashTool/bashPermissions.ts`](../src/tools/BashTool/bashPermissions.ts) 主邏輯裡有這段：

```ts
if (
  SandboxManager.isSandboxingEnabled() &&
  SandboxManager.isAutoAllowBashIfSandboxedEnabled() &&
  shouldUseSandbox(input)
) {
  const sandboxAutoAllowResult = checkSandboxAutoAllow(
    input,
    appState.toolPermissionContext,
  )
  if (sandboxAutoAllowResult.behavior !== 'passthrough') {
    return sandboxAutoAllowResult
  }
}
```

注意它的真正含義：

只有在：

* sandbox 已啟用
* autoAllowBashIfSandboxed 已開啟
* 目前指令確實會進 sandbox

這三個條件同時成立時，才會進入自動放行邏輯。

### 6.2 自動放行之前，仍然尊重顯式 deny / ask

`checkSandboxAutoAllow()` 的實作寫得非常清楚：

```ts
// Check for explicit deny/ask rules on the full command
const { matchingDenyRules, matchingAskRules } = matchingRulesForInput(...)

if (matchingDenyRules[0] !== undefined) {
  return { behavior: 'deny', ... }
}
```

而且還特別處理 compound command：

```ts
const subcommands = splitCommand(command)
if (subcommands.length > 1) {
  for (const sub of subcommands) {
    const subResult = matchingRulesForInput(...)
    if (subResult.matchingDenyRules[0] !== undefined) {
      return { behavior: 'deny', ... }
    }
    firstAskRule ??= subResult.matchingAskRules[0]
  }
}
```

這裡展現的是一種非常成熟的安全判斷順序：

1. 先檢查完整指令是否命中顯式 deny
2. 再檢查 compound command 裡每個 subcommand 是否命中 deny / ask
3. 只有完全沒有顯式規則時，才會回傳：

```ts
return {
  behavior: 'allow',
  decisionReason: {
    type: 'other',
    reason: 'Auto-allowed with sandbox (autoAllowBashIfSandboxed enabled)',
  },
}
```

也就是說：

sandbox 的 auto-allow 只是「預設允許」，並不是「覆蓋既有拒絕規則」。

---

## 7. 第五步：初始化、依賴檢查與熱更新怎麼做

相關實作：

* [`src/utils/sandbox/sandbox-adapter.ts`](../src/utils/sandbox/sandbox-adapter.ts)
* [`src/components/sandbox/SandboxDoctorSection.tsx`](../src/components/sandbox/SandboxDoctorSection.tsx)

### 7.1 sandbox 並不是只看 `sandbox.enabled`

原始碼裡的 `isSandboxingEnabled()`：

```ts
function isSandboxingEnabled(): boolean {
  if (!isSupportedPlatform()) {
    return false
  }

  if (checkDependencies().errors.length > 0) {
    return false
  }

  if (!isPlatformInEnabledList()) {
    return false
  }

  return getSandboxEnabledSetting()
}
```

這代表：

「settings 裡寫了 `sandbox.enabled: true`」與「實際真的在 sandbox 模式執行」並不是同一件事。

中間還隔著：

* 平台是否支援
* runtime 依賴是否完整
* 是否被 `enabledPlatforms` 限制掉

### 7.2 `failIfUnavailable` 代表嚴格安全模式

原始碼裡有：

```ts
function isSandboxRequired(): boolean {
  const settings = getSettings_DEPRECATED()
  return (
    getSandboxEnabledSetting() &&
    (settings?.sandbox?.failIfUnavailable ?? false)
  )
}
```

這代表：

* 預設情況下，sandbox 不可用時可以退化執行
* 但如果使用者明確設定 `failIfUnavailable`
* 那 sandbox 就從「安全強化」升級成「必要條件」

### 7.3 明確告知「為什麼 sandbox 沒真正啟用」

這部分做得非常細。

原始碼裡的 `getSandboxUnavailableReason()` 並不只是回傳 `true/false`，而是會給出具體原因，例如：

* 平台不支援
* 是 WSL1 而不是 WSL2
* 缺少依賴
* 平台不在 `enabledPlatforms` 清單裡

對應 UI 側的 [`src/components/sandbox/SandboxDoctorSection.tsx`](../src/components/sandbox/SandboxDoctorSection.tsx) 會把 dependency error 與 warning 顯示出來：

```ts
const depCheck = SandboxManager.checkDependencies()
const hasErrors = depCheck.errors.length > 0
const hasWarnings = depCheck.warnings.length > 0
```

這不只是「體驗優化」。

它是在避免一個非常危險的情況：

* 使用者以為自己已經開啟 sandbox
* 實際上因為依賴缺失，指令根本沒進 sandbox
* 但系統卻完全沒提醒

原始碼註解直接把這稱為 security footgun，這個判斷其實非常準確。

---

## 8. 第六步：網路越權時如何向使用者拋出互動

相關實作：

* [`src/components/permissions/SandboxPermissionRequest.tsx`](../src/components/permissions/SandboxPermissionRequest.tsx)

sandbox 不只管理檔案系統，也管理網路。

對於超出 allowlist 的網路存取，UI 端有獨立的 permission dialog。

它的標題非常直接：

```ts
<PermissionDialog title="Network request outside of sandbox">
```

可選項包含：

* `Yes`
* `Yes, and don't ask again for <host>`
* `No, and tell Claude what to do differently`

但如果 `allowManagedDomainsOnly` 開啟，這個「don't ask again」選項會被移除：

```ts
const managedDomainsOnly = shouldAllowManagedSandboxDomainsOnly()
...
!managedDomainsOnly ? [yes-dont-ask-again] : []
```

這再次驗證前面的結論：

* policy 不只是影響 runtime config
* 它甚至會進一步收縮 UI 上允許使用者做出的選擇

---

## 9. 更準確的理解：sandbox 在這個專案裡扮演什麼角色

到這裡，可以給出一個更準確的定義。

### 9.1 它不是 Docker 式的「黑箱容器」

這個專案裡的 sandbox，更像是：

「圍繞 Bash 執行鏈所建構的策略型隔離層」

它的特徵包括：

* 直接從 Claude Code 的 settings / permissions 產生 runtime config
* 能與應用層 permission system 聯動
* 有專門為 CLI 工作流程補上的後處理邏輯，例如 bare repo scrub
* 會把 sandbox allowlist 反向回饋給 path validation

這和單純「拉一個 container 跑指令」完全不同。

### 9.2 它也不是唯一的安全邊界

原始碼已經反覆強調這點：

* `excludedCommands` 不是 security boundary
* auto-allow 仍然必須尊重顯式 deny / ask
* path validation 與 permission rules 依然保留

因此，更準確的說法是：

* sandbox 負責 OS 層級隔離
* permission system 負責應用層規則與使用者確認
* 兩者彼此引用、互相補位

---

## 10. 本章總結

這一章最核心的結論有四點：

1. sandbox 的入口並不在 `sandbox-adapter.ts`，而是在 `shouldUseSandbox()` 對每條 Bash 指令做路由決策
2. `convertToSandboxRuntimeConfig()` 的本質不是欄位映射，而是把 Claude Code 自己的 permission 語義翻譯成 runtime 的檔案系統與網路限制
3. `bashPermissions.ts` 並沒有把「進 sandbox」視為免審通行證，而是先尊重顯式 deny / ask，再做 auto-allow
4. 這套實作明確考慮了真實逃逸路徑，例如 settings 投毒、skills 注入、Git bare repo 殘留逃逸，並在執行後做宿主機層級清理

因此，Claude Code 的 sandbox 並不是一個外圍安全外掛，而是與：

* Bash
* permissions
* settings
* UI
* 清理流程

深度耦合的執行安全基礎設施。

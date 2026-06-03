# 第十四章：隱藏命令、Feature Flags 與彩蛋

[返回總目錄](../README.md)

[上一章：深度發現與邊界案例分析](./06-extra-findings.md)

## 1. 本章導讀

前面幾章主要在談主幹架構、memory、元件體系和平台能力。本章專門回答另一個問題：

這個專案裡，除了已經明確露出的功能之外，還藏著哪些「未公開能力、內部版差異、實驗開關、品牌彩蛋」？

我的結論是：這套程式碼不是單純「寫了一些之後可能會用到的 TODO」。它明確存在：

* 一層內部版與外部版的編譯分流。
* 一層大量依賴 `feature(...)` 的編譯期開關體系。
* 一層隱藏但已接入主程式的命令。
* 一層純 `stub` 佔位命令。
* 一層產品化得很完整的品牌人格化能力，例如 `buddy`、`Clawd`、`stickers`、`passes`。

## 2. 先看整體機制：它如何把「隱藏能力」藏起來

最核心的機制有三個：

1. `process.env.USER_TYPE === 'ant'` 這種內部建置身分判斷。
2. `feature('...')` 這種 `bun:bundle` 編譯期開關。
3. 命令物件裡的 `isHidden` / `isEnabled`。

證據分別在：

* [`src/commands.ts`](../src/commands.ts)
* [`src/types/command.ts`](../src/types/command.ts)
* [`src/utils/undercover.ts`](../src/utils/undercover.ts)

可以用純文字圖概括：

```text
原始碼中的能力
    |
    +-- 編譯期分流
    |      |
    |      +-- USER_TYPE === ant
    |      |      -> 注入 internal only commands
    |      |
    |      +-- feature('...')
    |             -> 決定是否把命令/模組編進產物
    |
    +-- 執行期分流
           |
           +-- isEnabled()
           |      -> 依賴帳號類型、平台、實驗 gate、環境變數
           |
           +-- isHidden
                  -> 即使存在，也不出現在 help / typeahead
```

命令系統本身就明講了 `isHidden` 的語意是「是否應該從 typeahead/help 中隱藏」，見 [`src/types/command.ts`](../src/types/command.ts)。

## 3. 隱藏命令分成三層

### 3.1 內部版專屬命令

`commands.ts` 裡有一份非常直接的清單：`INTERNAL_ONLY_COMMANDS`。註解也寫得很直白，叫做「Commands that get eliminated from the external build」，見 [`src/commands.ts#L224`](../src/commands.ts#L224)。

這份清單包括：

* `backfillSessions`
* `breakCache`
* `bughunter`
* `commit`
* `commitPushPr`
* `ctx_viz`
* `goodClaude`
* `issue`
* `initVerifiers`
* `mockLimits`
* `bridgeKick`
* `version`
* `resetLimits`
* `onboarding`
* `share`
* `summary`
* `teleport`
* `antTrace`
* `perfIssue`
* `env`
* `oauthRefresh`
* `debugToolCall`
* `agentsPlatform`
* `autofixPr`

其中又有一批依賴 `feature(...)` 或內部身分才會被載入，例如：

* `ultraplan`
* `subscribePr`
* `agentsPlatform`

對應程式碼見 [`src/commands.ts#L48`](../src/commands.ts#L48)、[`src/commands.ts#L62`](../src/commands.ts#L62)、[`src/commands.ts#L225`](../src/commands.ts#L225)。

這說明這個專案並不是「程式碼裡剛好殘留一些內部腳本」，而是把內部命令當成一等公民維護，只是在外部建置中裁掉。

### 3.2 隱藏但仍然是真命令

還有一類不是 `stub`，而是正式命令，只是刻意不在說明文件裡展示。

典型例子：

* [`heapdump`](../src/commands/heapdump/index.ts)：描述就是 “Dump the JS heap to ~/Desktop”，但 `isHidden: true`，見 [`src/commands/heapdump/index.ts#L3`](../src/commands/heapdump/index.ts#L3)
* [`rate-limit-options`](../src/commands/rate-limit-options/index.ts)：註解直接寫了 “Hidden from help - only used internally”，見 [`src/commands/rate-limit-options/index.ts#L15`](../src/commands/rate-limit-options/index.ts#L15)
* [`output-style`](../src/commands/output-style/index.ts)：已經棄用，但仍保留隱藏入口，見 [`src/commands/output-style/index.ts#L3`](../src/commands/output-style/index.ts#L3)
* [`thinkback-play`](../src/commands/thinkback-play/index.ts)：註解寫明「Hidden command that just plays the animation」，由 thinkback skill 在生成結束後呼叫，見 [`src/commands/thinkback-play/index.ts#L4`](../src/commands/thinkback-play/index.ts#L4)

這類命令更像「內部工作流程節點」或「除錯／過渡相容入口」，不是完全未實作的功能。

### 3.3 純 stub 佔位命令

另一類就真的是佔位。很多命令目錄只有一行：

```js
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

典型檔案包括：

* [`src/commands/good-claude/index.js`](../src/commands/good-claude/index.js)
* [`src/commands/share/index.js`](../src/commands/share/index.js)
* [`src/commands/summary/index.js`](../src/commands/summary/index.js)
* [`src/commands/onboarding/index.js`](../src/commands/onboarding/index.js)
* [`src/commands/bughunter/index.js`](../src/commands/bughunter/index.js)
* [`src/commands/oauth-refresh/index.js`](../src/commands/oauth-refresh/index.js)
* [`src/commands/ctx_viz/index.js`](../src/commands/ctx_viz/index.js)
* [`src/commands/teleport/index.js`](../src/commands/teleport/index.js)
* [`src/commands/break-cache/index.js`](../src/commands/break-cache/index.js)
* [`src/commands/ant-trace/index.js`](../src/commands/ant-trace/index.js)
* [`src/commands/backfill-sessions/index.js`](../src/commands/backfill-sessions/index.js)
* [`src/commands/issue/index.js`](../src/commands/issue/index.js)
* [`src/commands/autofix-pr/index.js`](../src/commands/autofix-pr/index.js)
* [`src/commands/perf-issue/index.js`](../src/commands/perf-issue/index.js)

這一組通常代表：

* 外部原始碼快照裡沒有提供真實實作。
* 但命令名稱和接線位置被保留下來。
* 真正的實作可能在內部 repo、可能被建置流程替換，也可能已經下線但介面位置還留著。

因此像 `good-claude` 這種名字，確實帶一點彩蛋感，但從目前快照來看，它更像「內部介面的殘影」，而不是完整功能。

## 4. `feature(...)` 說明專案有一整套實驗／裁剪矩陣

我在 `src/` 全倉掃描到了 **89 個不同的 `feature(...)` 開關**。這不是零星幾處 if 判斷，而是一整套編譯期開關體系。

代表性開關包括：

* 互動與產品能力：`VOICE_MODE`、`BUDDY`、`BRIDGE_MODE`、`TERMINAL_PANEL`、`QUICK_SEARCH`
* agent / 協作：`FORK_SUBAGENT`、`COORDINATOR_MODE`、`TEAMMEM`、`AGENT_MEMORY_SNAPSHOT`
* memory / compact：`EXTRACT_MEMORIES`、`REACTIVE_COMPACT`、`CACHED_MICROCOMPACT`
* 平台擴充：`WORKFLOW_SCRIPTS`、`MCP_RICH_OUTPUT`、`MCP_SKILLS`、`WEB_BROWSER_TOOL`
* 內部產品線：`KAIROS`、`KAIROS_BRIEF`、`KAIROS_DREAM`、`KAIROS_GITHUB_WEBHOOKS`
* 實驗與觀測：`PERFETTO_TRACING`、`ENHANCED_TELEMETRY_BETA`、`SLOW_OPERATION_LOGGING`
* 更激進或更偏內部的能力名稱：`ULTRAPLAN`、`TORCH`、`LODESTONE`、`CHICAGO_MCP`

這套矩陣在命令層尤其明顯。比如：

* `VOICE_MODE` 才會引入 `/voice`，見 [`src/commands.ts#L80`](../src/commands.ts#L80)
* `ULTRAPLAN` 才會引入 `ultraplan`，見 [`src/commands.ts#L104`](../src/commands.ts#L104)
* `BUDDY` 才會引入 `buddy`，見 [`src/commands.ts#L118`](../src/commands.ts#L118)
* `BRIDGE_MODE` 才會引入 bridge 能力，見 [`src/commands.ts#L73`](../src/commands.ts#L73)

這一層很適合繼續做一張「開關矩陣表」，因為它能回答三個問題：

1. 哪些能力在原始碼裡已經存在。
2. 哪些能力只是內部版或實驗版開啟。
3. 哪些能力和公開文件裡的功能邊界並不完全一致。

## 5. beta headers 也是重要線索

另一個很有價值的線索不是命令，而是 beta header。
[`src/constants/betas.ts`](../src/constants/betas.ts) 裡直接列出了一批能力名稱和日期：

* `context-1m-2025-08-07`
* `web-search-2025-03-05`
* `fast-mode-2026-02-01`
* `token-efficient-tools-2026-03-28`
* `advisor-tool-2026-03-01`
* `afk-mode-2026-01-31`
* `cli-internal-2026-02-09`

見 [`src/constants/betas.ts#L3`](../src/constants/betas.ts#L3)。

這些字串至少說明兩點：

* 專案和上游模型能力之間，是透過明確的 beta 協定標頭進行協商。
* 一些今天在產品表面不一定很顯眼的能力，其實已經在程式碼裡佔了穩定介面位置。

這裡要做一個謹慎推論：

* 「程式碼裡有 beta header」不等於「你現在就能在公開版裡使用這項能力」。
* 但它至少說明，這些能力不是純概念，而是已經進入工程接線階段。

## 6. 真正像「彩蛋」的，是 buddy / Clawd / stickers 這一層

### 6.1 buddy 不是一句玩笑，而是一套完整人格化子系統

`buddy` 相關程式碼並不薄。最關鍵的地方在 [`src/buddy/prompt.ts`](../src/buddy/prompt.ts)：

* 它明確告訴主模型：輸入框旁邊坐著一個小生物，會偶爾在氣泡裡留言。
* 當使用者直接叫這個生物的名字時，主模型要「退開」，只用一行以內回覆，不要替它說話。

見 [`src/buddy/prompt.ts#L7`](../src/buddy/prompt.ts#L7)。

這說明它不是普通歡迎文案，而是已經進入對話協定層的一種「第二角色」設計。

### 6.2 companion 的「骨架」和「靈魂」是分開存的

[`src/buddy/companion.ts`](../src/buddy/companion.ts) 說明，這套系統不是「隨機生成一個小寵物」那麼簡單，而是把 companion 拆成兩層：

* `bones`：確定性骨架，包含 `rarity`、`species`、`eye`、`hat`、`shiny`、`stats`
* `soul`：模型生成的靈魂，包含 `name`、`personality`
* 持久化時只存 `soul + hatchedAt`，讀取時再用使用者 ID 重新 roll 出 `bones`

見 [`src/buddy/companion.ts#L78`](../src/buddy/companion.ts#L78) 與 [`src/buddy/types.ts#L103`](../src/buddy/types.ts#L103)。

這個設計很值得注意，因為它同時解決了三件事：

* companion 對同一個使用者是穩定的，不會每次重啟都變種。
* 調整 `SPECIES` 清單或重新命名物種時，不會把舊存檔弄壞。
* 使用者也不能靠手改設定，把自己偽造成 `legendary`。

程式碼裡甚至把這件事寫得很直白：`Bones never persist`，見 [`src/buddy/companion.ts#L124`](../src/buddy/companion.ts#L124)。

更具體地說，這個「孵化」流程是：

* `companionUserId()` 優先取 `oauthAccount.accountUuid`，否則取 `userID`，再否則退到 `anon`，見 [`src/buddy/companion.ts#L119`](../src/buddy/companion.ts#L119)
* 用 `userId + "friend-2026-401"` 做雜湊種子，見 [`src/buddy/companion.ts#L78`](../src/buddy/companion.ts#L78)
* 再餵給一個很小的 seeded PRNG `mulberry32()`，見 [`src/buddy/companion.ts#L14`](../src/buddy/companion.ts#L14)
* 最後按固定順序 roll 出 rarity、species、eye、hat、shiny、stats，見 [`src/buddy/companion.ts#L83`](../src/buddy/companion.ts#L83)

這代表：真正「每一個使用者獨有 buddy」的只有名字和 personality；而從靜態原始碼可以完整還原的，是全部確定性的 body archetype，也就是下面會列出的 18 種 species、眼睛、帽子和屬性 roll 點規則。

### 6.3 稀有度、眼睛、帽子和屬性都做成了完整抽卡規則

對應型別定義在 [`src/buddy/types.ts`](../src/buddy/types.ts)：

* 稀有度：`common`、`uncommon`、`rare`、`epic`、`legendary`
* 物種：共 18 種，分別是 `duck`、`goose`、`blob`、`cat`、`dragon`、`octopus`、`owl`、`penguin`、`turtle`、`snail`、`ghost`、`axolotl`、`capybara`、`cactus`、`robot`、`rabbit`、`mushroom`、`chonk`
* 眼睛：`·`、`✦`、`×`、`◉`、`@`、`°`
* 帽子：`none`、`crown`、`tophat`、`propeller`、`halo`、`wizard`、`beanie`、`tinyduck`
* 屬性：`DEBUGGING`、`PATIENCE`、`CHAOS`、`WISDOM`、`SNARK`

見 [`src/buddy/types.ts#L1`](../src/buddy/types.ts#L1)。

其中一些細節已經明顯不是「隨便玩玩」的程度：

* 稀有度權重是明確寫死的：`60 / 25 / 10 / 4 / 1`，見 [`src/buddy/types.ts#L126`](../src/buddy/types.ts#L126)
* `common` 不戴帽子，非 `common` 才會從帽子池抽一頂，見 [`src/buddy/companion.ts#L87`](../src/buddy/companion.ts#L87)
* `shiny` 機率固定為 `1%`，見 [`src/buddy/companion.ts#L88`](../src/buddy/companion.ts#L88)
* 屬性不是平均分配，而是「一項峰值、一項短板、其他散點」，而且 rarity 會抬高屬性地板，見 [`src/buddy/companion.ts#L51`](../src/buddy/companion.ts#L51)

也就是說，這套 buddy 實際上已經具備一套很輕量的「收集遊戲」語法。

其中還有一個很有意思的註解：物種名稱裡有一個會撞上「模型代號 canary」，所以程式碼刻意用 `String.fromCharCode` 動態構造全部 species 名稱，避免字面量進入 bundle，見 [`src/buddy/types.ts#L4`](../src/buddy/types.ts#L4)。這已經不是普通 UI 彩蛋，而是「彩蛋與內部安全約束共存」。

### 6.4 它還有完整的上線節奏、發現機制和互動閉環

`buddy` 不只是藏在程式碼裡，它還有一套相當完整的投放路徑：

* 2026 年 4 月 1 日到 2026 年 4 月 7 日，本地日期命中 teaser window 且使用者還沒 hatch companion 時，啟動會跳出一個彩虹色 `/buddy` 提示，持續 15 秒，見 [`src/buddy/useBuddyNotification.tsx#L8`](../src/buddy/useBuddyNotification.tsx#L8)
* 從 2026 年 4 月開始，`isBuddyLive()` 就會回傳 true，說明命令本身被視為正式上線，見 [`src/buddy/useBuddyNotification.tsx#L14`](../src/buddy/useBuddyNotification.tsx#L14)
* 輸入框會對 `/buddy` 關鍵字做彩虹高亮，見 [`src/buddy/useBuddyNotification.tsx#L79`](../src/buddy/useBuddyNotification.tsx#L79) 和 [`src/components/PromptInput/PromptInput.tsx#L728`](../src/components/PromptInput/PromptInput.tsx#L728)
* Footer 裡如果選中 `companion`，按 Enter 會直接送出 `/buddy`，見 [`src/components/PromptInput/PromptInput.tsx#L1788`](../src/components/PromptInput/PromptInput.tsx#L1788)

有一個需要如實說明的點：

* `commands.ts` 明確註冊了 `./commands/buddy/index.js`，見 [`src/commands.ts#L118`](../src/commands.ts#L118)
* 但目前外流出的 `src/` 目錄裡沒有這份實作檔案

所以關於 `/buddy` 命令本身的全部子動作，我們不能百分之百逐條復原；但從旁邊的狀態位和 UI 行為來看，至少可以確定它涉及 hatch，而且還存在 `/buddy pet` 這種互動動作，因為 `companionPetAt` 的註解已經直接寫了「Timestamp of last /buddy pet」，見 [`src/state/AppStateStore.ts#L170`](../src/state/AppStateStore.ts#L170)。

### 6.5 執行時互動不是靜態裝飾，而是一個完整的小狀態機

這一層主要散落在 [`src/buddy/CompanionSprite.tsx`](../src/buddy/CompanionSprite.tsx)、[`src/screens/REPL.tsx`](../src/screens/REPL.tsx)、[`src/utils/config.ts`](../src/utils/config.ts)：

* companion 有常駐渲染位置，會占用輸入框右邊的寬度，見 [`src/buddy/CompanionSprite.tsx#L167`](../src/buddy/CompanionSprite.tsx#L167)
* 窄終端機下會退化成單行 `face + name/quip` 模式，見 [`src/buddy/CompanionSprite.tsx#L225`](../src/buddy/CompanionSprite.tsx#L225)
* 寬終端機下會渲染完整 ASCII sprite，並跑 500ms tick 的 idle/fidget/blink 動畫序列，見 [`src/buddy/CompanionSprite.tsx#L18`](../src/buddy/CompanionSprite.tsx#L18) 與 [`src/buddy/CompanionSprite.tsx#L242`](../src/buddy/CompanionSprite.tsx#L242)
* 如果被 pet，會有大約 2.5 秒的愛心上浮動畫，見 [`src/buddy/CompanionSprite.tsx#L19`](../src/buddy/CompanionSprite.tsx#L19)
* 如果說話，會出現 speech bubble，大約 10 秒後消失，最後約 3 秒進入 fade，見 [`src/buddy/CompanionSprite.tsx#L17`](../src/buddy/CompanionSprite.tsx#L17)
* 非全螢幕模式下，氣泡會貼著 sprite 左側；全螢幕模式下，氣泡會浮到右下角 overlay 層，見 [`src/buddy/CompanionSprite.tsx#L277`](../src/buddy/CompanionSprite.tsx#L277)
* 使用者一捲動 transcript，就會把氣泡關掉，避免擋住內容，見 [`src/screens/REPL.tsx#L1297`](../src/screens/REPL.tsx#L1297)
* 說話內容來自 `fireCompanionObserver(...)`，它會在每輪 query 結束後被呼叫，見 [`src/screens/REPL.tsx#L2803`](../src/screens/REPL.tsx#L2803)

這裡還有第二個要謹慎說明的點：

* `AppStateStore` 註解寫的是 `friend observer (src/buddy/observer.ts)`，見 [`src/state/AppStateStore.ts#L168`](../src/state/AppStateStore.ts#L168)
* 但 `src/buddy/observer.ts` 這份原始碼在目前目錄裡同樣缺失

因此，我們能確認「它會在每輪對話後給一個 companion reaction」，但 reaction 的具體 prompt 和篩選規則，目前還不能從這份外流目錄裡完整復原。

### 6.6 把每一個 buddy 原型都還原出來

如果嚴格說「每一個 buddy」，靜態原始碼其實只能完整還原「每一種 body archetype」，不能還原每個使用者專屬的名字與 personality，因為後者屬於模型生成的 `soul`。但僅就可確定的部分而言，18 個 species 已經可以逐個還原。

下面這份圖鑑基於 [`src/buddy/sprites.ts`](../src/buddy/sprites.ts) 的 frame 0，統一用 `◉` 代替眼睛，並省略頂部統一的帽子空位；真實執行時還會疊加不同眼型、帽子和 3 幀動畫。

```text
duck
    __
  <(◉ )___
   (  ._>
    `--´

goose
     (◉>
     ||
   _(__)_
    ^^^^

blob
   .----.
  ( ◉  ◉ )
  (      )
   `----´

cat
   /\_/\
  ( ◉   ◉)
  (  ω  )
  (")_(")

dragon
  /^\  /^\
 <  ◉  ◉  >
 (   ~~   )
  `-vvvv-´

octopus
   .----.
  ( ◉  ◉ )
  (______)
  /\/\/\/\

owl
   /\  /\
  ((◉)(◉))
  (  ><  )
   `----´

penguin
  .---.
  (◉>◉)
 /(   )\
  `---´

turtle
   _,--._
  ( ◉  ◉ )
 /[______]\
  ``    ``

snail
 ◉    .--.
  \  ( @ )
   \_`--´
  ~~~~~~~

ghost
   .----.
  / ◉  ◉ \
  |      |
  ~`~``~`~

axolotl
}~(______)~{
}~(◉ .. ◉)~{
  ( .--. )
  (_/  \_)

capybara
  n______n
 ( ◉    ◉ )
 (   oo   )
  `------´

cactus
 n  ____  n
 | |◉  ◉| |
 |_|    |_|
   |    |

robot
   .[||].
  [ ◉  ◉ ]
  [ ==== ]
  `------´

rabbit
   (\__/)
  ( ◉  ◉ )
 =(  ..  )=
  (")__(")

mushroom
 .-o-OO-o-.
(__________)
   |◉  ◉|
   |____|

chonk
  /\    /\
 ( ◉    ◉ )
 (   ..   )
  `------´
```

如果再配合 [`renderFace(...)`](../src/buddy/sprites.ts#L303) 看，會發現不同 species 不只是「大圖不同」，連窄終端機模式下的一行臉譜都分別設計了：

* `duck` / `goose` 是 `(${eye}>`
* `cat` 是 `=${eye}ω${eye}=`
* `dragon` 是 `<${eye}~${eye}>`
* `octopus` 是 `~(${eye}${eye})~`
* `axolotl` 是 `}${eye}.${eye}{`
* `robot` 是 `[${eye}${eye}]`

這說明團隊並不是只做了一個「隨機寵物貼圖」，而是把 buddy 當作一整套可收集、可辨識、可互動的 companion UI 系統在做。

### 6.7 Clawd 是可以點擊互動的

`LogoV2` 裡的 `Clawd` 不是靜態 logo。
[`src/components/LogoV2/AnimatedClawd.tsx`](../src/components/LogoV2/AnimatedClawd.tsx) 裡明確做了：

* 點擊觸發動畫
* 動作包括 crouch-jump wave
* 或者左右張望 look-around

見 [`src/components/LogoV2/AnimatedClawd.tsx#L27`](../src/components/LogoV2/AnimatedClawd.tsx#L27) 和 [`src/components/LogoV2/AnimatedClawd.tsx#L49`](../src/components/LogoV2/AnimatedClawd.tsx#L49)。

這類細節對主能力沒有任何必要，但對產品氣質很重要，所以它很典型地屬於「工程化彩蛋」。

### 6.8 `/stickers` 是直接通往周邊頁面的

`/stickers` 也不是玩笑命令。
它會直接開啟 `https://www.stickermule.com/claudecode`，見 [`src/commands/stickers/stickers.ts#L4`](../src/commands/stickers/stickers.ts#L4)。

這說明團隊把實體周邊都當成產品體系的一部分，接進了命令介面。

### 6.9 `passes` / guest passes / referral upsell 也帶明顯「產品彩蛋感」

[`src/components/LogoV2/GuestPassesUpsell.tsx`](../src/components/LogoV2/GuestPassesUpsell.tsx) 裡會：

* 檢查 guest passes 資格快取
* 控制 upsell 展示次數
* 展示 “3 guest passes at /passes”
* 或者展示 “Share Claude Code and earn ... extra usage”

見 [`src/components/LogoV2/GuestPassesUpsell.tsx#L22`](../src/components/LogoV2/GuestPassesUpsell.tsx#L22) 和 [`src/components/LogoV2/GuestPassesUpsell.tsx#L57`](../src/components/LogoV2/GuestPassesUpsell.tsx#L57)。

這部分不算「隱藏命令」，但非常像產品層面的半隱藏營運入口。

## 7. 還有一條很值得單獨寫：undercover 模式

如果說前面幾節更像彩蛋或實驗功能，那麼 `undercover` 則體現了很強的內部產品文化。

[`src/utils/undercover.ts`](../src/utils/undercover.ts) 的邏輯是：

* 在公開 / 開源 repo 裡，內部版會預設進入 undercover 模式
* 自動加安全說明，避免 commit message 或 PR 洩漏內部代號、版本號、專案名稱、Slack 頻道、短網址
* 甚至明確禁止寫 “Claude Code” 或暴露自己是 AI

見 [`src/utils/undercover.ts#L1`](../src/utils/undercover.ts#L1)。

這說明專案在「公開協作場景下如何偽裝內部 agent 身分」這件事上，是有明確設計的。
它不是彩蛋，但它比彩蛋更能揭示這個專案背後的組織形態和真實使用場景。

## 8. 本章結論

關於「還有什麼能分析」的結論可以收斂成四點：

1. 最值得繼續深入的不是零散彩蛋，而是「隱藏命令 + feature flags + beta headers」組成的隱藏能力矩陣。
2. 真正意義上的彩蛋，主要集中在 `buddy`、`Clawd`、`stickers`、`passes` 這一層。
3. `undercover`、`INTERNAL_ONLY_COMMANDS`、大量 `stub` 命令說明這個專案公開版與內部版之間存在明確且系統性的分層。
4. 這套程式碼庫最有研究價值的「隱藏資訊」，不是單個玩笑命令，而是它如何工程化地同時維護：

   * 對外可發布版本
   * 對內實驗版本
   * 品牌人格化體驗
   * 安全與組織邊界

## 9. 如果繼續往下挖，最適合的三個後續專題

1. `feature(...)` 全量開關矩陣：把 89 個開關按子系統整理成表。
2. 隱藏命令與內部命令索引：逐個判斷是真實作、半實作還是純 `stub`。
3. buddy / Clawd / passes 專題：專門寫「人格化設計與產品彩蛋系統」。

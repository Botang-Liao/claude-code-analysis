# 第十五章：負面關鍵字偵測與挫敗感訊號機制

[返回總目錄](../README.md)

## 1. 本章導讀

這一章專門回答一個看起來很小、但其實非常產品化的問題：

**為什麼原始碼裡會有一個用正則匹配 `wtf`、`this sucks`、`damn it` 之類詞彙的函式？**

先講結論：

這段程式碼不是安全過濾器，也不是內容審查器，更不是用來攔截使用者輸入的。

它的主要作用是：

1. 在使用者送出 prompt 時，快速替輸入打一個「負面情緒／不滿」標籤
2. 把這個標籤寫進埋點事件 `tengu_input_prompt`
3. 作為產品分析與體驗評估的輕量訊號，輔助識別「使用者是否正在煩躁、是否對體驗不滿意」

再往更高層看，這段程式碼並不是孤立存在的，它會和另一條更高層級的產品鏈路互相配合：

* 一層是**輸入級的輕量關鍵字打標**
* 一層是**會話級的 frustration detection**
* 最後可能導向**回饋問卷 / transcript sharing**

因此它真正的定位，不是什麼「文字處理技巧」，而是 **product telemetry + frustration sensing** 的一部分。

本章主要依據以下實作：

* [`src/utils/userPromptKeywords.ts`](../src/utils/userPromptKeywords.ts)
* [`src/utils/processUserInput/processTextPrompt.ts`](../src/utils/processUserInput/processTextPrompt.ts)
* [`src/utils/processUserInput/processSlashCommand.tsx`](../src/utils/processUserInput/processSlashCommand.tsx)
* [`src/screens/REPL.tsx`](../src/screens/REPL.tsx)
* [`src/components/FeedbackSurvey/useFeedbackSurvey.tsx`](../src/components/FeedbackSurvey/useFeedbackSurvey.tsx)
* [`src/components/FeedbackSurvey/submitTranscriptShare.ts`](../src/components/FeedbackSurvey/submitTranscriptShare.ts)
* [`src/commands/insights.ts`](../src/commands/insights.ts)

---

## 2. 先看原始函式：它到底做了什麼

相關實作：

* [`src/utils/userPromptKeywords.ts`](../src/utils/userPromptKeywords.ts)

原始函式如下：

```typescript
export function matchesNegativeKeyword(input: string): boolean {
  const lowerInput = input.toLowerCase()

  const negativePattern =
    /\b(wtf|wth|ffs|omfg|shit(ty|tiest)?|dumbass|horrible|awful|piss(ed|ing)? off|piece of (shit|crap|junk)|what the (fuck|hell)|fucking? (broken|useless|terrible|awful|horrible)|fuck you|screw (this|you)|so frustrating|this sucks|damn it)\b/

  return negativePattern.test(lowerInput)
}
```

如果只從函式本身來看，它做的事情其實非常簡單：

```text
輸入字串
  -> 轉成小寫
  -> 用一組負面詞／抱怨詞的正則進行匹配
  -> 回傳 true / false
```

也就是說，它本身並沒有：

* 改寫 prompt
* 阻止 prompt 發送
* 降低模型回答權重
* 觸發任何權限拒絕
* 直接跳出使用者介面

它就只是一個布林判定器。

---

## 3. 這段程式碼真正被用在什麼地方

相關實作：

* [`src/utils/processUserInput/processTextPrompt.ts`](../src/utils/processUserInput/processTextPrompt.ts)

這個函式唯一的直接呼叫點在 `processTextPrompt()`：

```typescript
const isNegative = matchesNegativeKeyword(userPromptText)
const isKeepGoing = matchesKeepGoingKeyword(userPromptText)
logEvent('tengu_input_prompt', {
  is_negative: isNegative,
  is_keep_going: isKeepGoing,
})
```

這段程式碼非常關鍵，因為它說明：

1. `matchesNegativeKeyword()` 發生在**使用者輸入剛進入系統**的時候
2. 它的輸出只被寫進 analytics event
3. 與它並列的還有 `matchesKeepGoingKeyword()`

這代表作者把它視為一種**輸入意圖標籤**，而不是控制流程邏輯。

### 3.1 它所在的位置

`processTextPrompt()` 這條鏈路大致如下：

```text
使用者輸入文字
  -> 產生 promptId
  -> 記錄 OTEL user_prompt
  -> 計算 is_negative / is_keep_going
  -> logEvent('tengu_input_prompt', ...)
  -> 建立 UserMessage
  -> 正常進入 query
```

也就是說，關鍵字匹配雖然發生得很早，但它並不會改變後續 query 的邏輯。

### 3.2 slash command 反而沒有這個標籤

這是一個很有意思的細節。

在 [`src/utils/processUserInput/processSlashCommand.tsx`](../src/utils/processUserInput/processSlashCommand.tsx) 裡，slash command 也會記錄同名事件：

```typescript
logEvent('tengu_input_prompt', {});
```

但這裡沒有 `is_negative` 和 `is_keep_going`。

這代表產品上的假設是：

* 自然語言 prompt 值得做情緒與意圖打標
* slash command 本身比較像結構化命令，沒必要做這種文字情緒分析

---

## 4. 這段正則為什麼會存在：從產品角度來看

這類程式碼最容易被誤解成「模型行為控制邏輯」，但它其實更像是體驗分析基礎設施。

它存在的原因，大致可以歸納成以下四個工程目的。

### 4.1 識別明顯的挫敗／抱怨輸入

像下面這類詞：

* `wtf`
* `wth`
* `this sucks`
* `so frustrating`
* `damn it`
* `piece of shit`

都不是一般任務描述，而更像是使用者對產品狀態的即時反應。

這類訊號對產品團隊非常有價值，因為它們往往代表：

* 使用者覺得 Claude Code 剛剛做錯事
* 使用者覺得目前互動很卡、很煩
* 使用者正在失去耐心

而這些訊號不一定會出現在顯式回饋按鈕中。

### 4.2 給後端分析一個廉價而穩定的標籤

比起每次都用模型去分類「使用者是不是生氣了」，這種正則方案有幾個很現實的優勢：

1. 成本低
   不需要額外 API 呼叫。

2. 延遲低
   本地同步計算即可完成。

3. 穩定
   相同輸入永遠得到相同結果，不受模型波動影響。

4. 容易統計
   可以直接在埋點中對布林欄位進行聚合分析。

因此它更像是一種**廉價的 frustration heuristic**。

### 4.3 作為更複雜體驗系統的前置訊號

單看 `matchesNegativeKeyword()`，它只是打標。

但在整個產品裡，「使用者是否 frustrated」顯然是一個更大的分析維度。

例如在 [`src/commands/insights.ts`](../src/commands/insights.ts) 裡，滿意度標籤中就有：

```typescript
frustrated: 'Frustrated',
dissatisfied: 'Dissatisfied',
likely_satisfied: 'Likely Satisfied',
satisfied: 'Satisfied',
happy: 'Happy',
```

而 facet 提取 prompt 裡還明確舉例：

```text
"this is broken", "I give up" → frustrated
```

這代表「frustrated 使用者」是一個正式的分析維度，而不是臨時拼湊出來的東西。

### 4.4 為回饋收集與品質改進提供觸發條件

在 REPL 裡可以看到一句很關鍵的註解：

```typescript
// Frustration detection: show transcript sharing prompt after detecting frustrated messages
const frustrationDetection = useFrustrationDetection(...)
```

接著在 UI render 裡又有：

```typescript
{frustrationDetection.state !== 'closed' && <FeedbackSurvey ... />}
```

這代表系統中明確存在一條產品鏈路：

```text
偵測到挫敗感
  -> 跳出回饋 / transcript sharing 提示
  -> 使用者允許時上傳 transcript
  -> 用來改進 Claude Code
```

雖然目前提取出的 `src/` 中沒有找到 `useFrustrationDetection` 的原始碼，但 REPL 接線與 transcript sharing trigger 已經足以證明這條鏈路存在。

---

## 5. 它和 transcript sharing 的關係

相關實作：

* [`src/components/FeedbackSurvey/useFeedbackSurvey.tsx`](../src/components/FeedbackSurvey/useFeedbackSurvey.tsx)
* [`src/components/FeedbackSurvey/submitTranscriptShare.ts`](../src/components/FeedbackSurvey/submitTranscriptShare.ts)
* [`src/screens/REPL.tsx`](../src/screens/REPL.tsx)

### 5.1 transcript sharing 是一條正式產品路徑

`submitTranscriptShare.ts` 裡定義了：

```typescript
export type TranscriptShareTrigger =
  | 'bad_feedback_survey'
  | 'good_feedback_survey'
  | 'frustration'
  | 'memory_survey'
```

注意這裡明確有一個 trigger 叫 **`frustration`**。

這不是推測，而是正式列舉值。

### 5.2 bad/good survey 已經是顯式鏈路

在 `useFeedbackSurvey.tsx` 裡，當使用者選了 `good` 或 `bad`，會進一步觸發 transcript prompt，並在同意後呼叫：

```typescript
const result = await submitTranscriptShare(messagesRef.current, trigger_0, appearanceId_2);
```

也就是說，產品已經有成熟的「回饋 -> transcript upload」機制。

既然 `TranscriptShareTrigger` 裡已經有 `frustration`，再結合 REPL 中明確存在的 `useFrustrationDetection(...)`，就能推論：

* `matchesNegativeKeyword()` 很可能是 frustration signal 的早期輕量輸入之一
* 更高層的 frustration detection 再決定是否跳出 transcript sharing

### 5.3 transcript sharing 上傳的內容非常完整

這也解釋了為什麼產品會在意 frustration。

`submitTranscriptShare()` 上傳的資料不只包含：

* normalize 後的 transcript

還包含：

* subagent transcripts
* 原始 JSONL transcript（含大小保護）
* trigger
* version
* platform

這代表它不是單純「點一下不滿意」而已，而是為了能夠回放與分析整段出問題的會話。

---

## 6. 它沒有做什麼：避免過度解讀

這一節很重要，因為這段程式碼非常容易被過度解讀。

### 6.1 它不是內容審查

從呼叫鏈來看，它不會：

* 屏蔽髒話
* 拒絕請求
* 替換使用者輸入
* 觸發安全策略

如果它是 moderation 或 safety classifier，呼叫點不會只是 `logEvent(...)`。

### 6.2 它不是模型提示增強

這個布林值沒有被注入 prompt，也沒有進入 tool permission 分支。

所以它並不是在告訴模型：

* 「使用者現在很生氣」
* 「請更加謹慎」
* 「請切換成更安撫的回覆風格」

至少從目前原始碼證據來看，沒有這層用途。

### 6.3 它不是完整的 frustration detection 系統

它只是一個輕量級、輸入層的 heuristic。

真正的 frustration detection 很可能還會結合：

* 會話訊息序列
* 近期 assistant 輸出
* 是否已有 survey 正在顯示
* 目前是否有 active prompt

從 REPL 裡 `useFrustrationDetection(messages, isLoading, hasActivePrompt, ...)` 的函式簽名就看得出來，它顯然比單個正則更複雜。

---

## 7. 為什麼用正則而不是模型分類

從工程角度來說，這裡使用正則其實非常合理。

### 7.1 這是即時輸入路徑

`processTextPrompt()` 位於使用者送出 prompt 的主鏈路上。

如果這裡還要額外做模型推理來判斷「你是不是不高興」，會帶來：

* 額外延遲
* 額外成本
* 更大的隱私暴露面
* 不穩定結果

而正則可以做到近乎零成本的即時計算。

### 7.2 產品只需要粗訊號，不需要語義完美

這裡想解決的問題並不是 NLP 精準分類，而是：

「這個使用者輸入裡，是不是明顯帶有負面情緒詞？」

對這種粗粒度問題來說，正則已經足夠。

### 7.3 它與 `matchesKeepGoingKeyword()` 形成對照

同檔案裡還有：

```typescript
export function matchesKeepGoingKeyword(input: string): boolean {
  ...
  const keepGoingPattern = /\b(keep going|go on)\b/
  return keepGoingPattern.test(lowerInput)
}
```

這代表這個檔案本身的定位就是：

**把使用者 prompt 中少量高價值意圖，提取成簡單標籤。**

一個標籤代表負面情緒，
一個標籤代表繼續執行意圖。

這是一種非常典型的 product instrumentation 設計。

---

## 8. 用偽程式碼還原整條產品鏈路

下面給出一個更接近原始碼語義的偽程式碼。

### 8.1 輸入打標層

```text
on user text prompt:
    userPromptText = extractText(input)

    isNegative = matchesNegativeKeyword(userPromptText)
    isKeepGoing = matchesKeepGoingKeyword(userPromptText)

    logEvent("tengu_input_prompt", {
        is_negative: isNegative,
        is_keep_going: isKeepGoing
    })

    continue normal query flow
```

### 8.2 更高層的 frustration 鏈路

```text
during REPL runtime:
    frustrationDetection = useFrustrationDetection(messages, ...)

    if frustrationDetection decides user looks frustrated:
        show feedback survey / transcript share prompt

    if user agrees:
        submitTranscriptShare(messages, trigger="frustration", ...)
```

### 8.3 整體結構圖

```text
使用者輸入文字
   |
   v
matchesNegativeKeyword()
   |
   +--> is_negative = true/false
   |
   v
logEvent('tengu_input_prompt', { is_negative })
   |
   v
正常進入 query / 會話
   |
   v
更高層 frustration detection
   |
   +--> 如果識別到使用者明顯 frustrated
           |
           v
      FeedbackSurvey / TranscriptSharePrompt
           |
           v
      submitTranscriptShare(trigger='frustration')
```

---

## 9. 這套設計的優點與代價

### 9.1 優點

1. **簡單**
   只靠本地正則就能取得一個非常有價值的產品訊號。

2. **便宜**
   零額外模型成本，零額外網路請求。

3. **足夠穩定**
   對「明顯帶髒話或抱怨語氣」的輸入，匹配結果可預測。

4. **方便統計**
   `is_negative` 很適合作為漏斗、留存、失敗會話、回饋轉換率的分層維度。

### 9.2 代價

1. **召回率有限**
   使用者可能表達不滿，但不一定使用這些詞，例如「這完全不對」，就未必會命中。

2. **誤判存在**
   某些引號、程式碼、引用上下文中的詞也可能被觸發。

3. **語言覆蓋差**
   這套正則幾乎只覆蓋英文口語與髒話。

4. **不能取代真正的會話級判斷**
   單條輸入中的負面詞，不一定代表使用者對整段會話真的 frustrated。

---

## 10. 本章小結

原始碼裡出現 `matchesNegativeKeyword()`，本質上不是因為 Claude Code 想「審查使用者措辭」，而是因為它需要一個低成本、即時的**負面體驗訊號**。

從程式碼證據來看，可以明確確認三件事：

1. 這個函式目前直接用於 `processTextPrompt()` 中的埋點打標
2. 它不會阻斷輸入，也不會直接改變模型行為
3. 它和更高層的 frustration / transcript sharing 產品鏈路，在概念上是連貫的

因此，這段函式真正存在的原因，可以濃縮成一句話：

**Claude Code 需要盡早識別「使用者是不是正在罵它、是不是已經不耐煩了」，並把這類訊號轉換成產品分析與回饋收集體系的一部分。**

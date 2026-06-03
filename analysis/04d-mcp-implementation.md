# 第七章：MCP 技術實作細節與運作機制

[返回總目錄](../README.md)

---

## 1. 導讀

MCP（Model Context Protocol）是由 Anthropic 主導的開放標準，讓 AI 模型能以統一方式接入外部工具與資料來源。Claude Code 對 MCP 進行了深度整合，支援四種傳輸協議、完整的認證機制，以及並行安全管理。

主要原始碼檔案：

* [`src/services/mcp/client.ts`](../src/services/mcp/client.ts) — MCP 用戶端核心
* [`src/services/mcp/auth.ts`](../src/services/mcp/auth.ts) — OAuth 認證與 Step-up 偵測
* [`src/services/mcp/mcpStringUtils.ts`](../src/services/mcp/mcpStringUtils.ts) — 工具命名規則
* [`src/utils/mcpWebSocketTransport.ts`](../src/utils/mcpWebSocketTransport.ts) — WebSocket 傳輸層

---

## 2. 工具命名規則

所有 MCP 工具在被整合進工具池時，都會透過 `buildMcpToolName()` 進行標準化命名：

```typescript
// src/services/mcp/mcpStringUtils.ts
export function buildMcpToolName(serverName: string, toolName: string): string {
  return `mcp__${serverName}__${toolName}`
  // 範例：
  //   mcp__filesystem__read_file
  //   mcp__puppeteer__screenshot
  //   mcp__ide__getDiagnostics
}
```

這種一致性的命名格式，讓 MCP 工具與內建工具能共用同一套 Schema，模型本身不需要區分工具來源。

---

## 3. 連線管理：`connectToServer()`

**實際原始碼**（[`src/services/mcp/client.ts:595`](../src/services/mcp/client.ts)）：

```typescript
// 使用 memoize 包裝：相同 server 設定只建立一次連線
export const connectToServer = memoize(
  async (
    name: string,
    serverRef: ScopedMcpServerConfig,
    serverStats?: { totalServers: number; stdioCount: number; ... },
  ): Promise<MCPServerConnection> => {
    let transport

    // 根據 serverRef.type 選擇傳輸層
    if (serverRef.type === 'sse') {
      const authProvider = new ClaudeAuthProvider(name, serverRef)
      transport = new SSEClientTransport(serverRef.url, {
        authProvider,
        fetch: wrapFetchWithTimeout(
          wrapFetchWithStepUpDetection(createFetchWithInit(), authProvider)
        ),
      })
    } else if (serverRef.type === 'ws' || serverRef.type === 'ws-ide') {
      transport = new WebSocketTransport(serverRef.url)
    } else if (serverRef.type === 'http' || serverRef.type === 'streamable-http') {
      transport = new StreamableHTTPClientTransport(serverRef.url, {
        fetch: wrapFetchWithTimeout(createClaudeAiProxyFetch(baseFetch)),
      })
    } else {  // 預設：stdio
      transport = new StdioClientTransport({
        command: serverRef.command,
        args: serverRef.args,
        env: serverRef.env,
      })
    }

    const client = new Client({ name: 'claude-code', version: ... })
    await client.connect(transport)
    return { client, transport, ... }
  },
  getServerCacheKey  // 快取鍵 = name + JSON(serverRef)
)
```

四種傳輸協議比較：

| 類型                         | 適用場景                     | 底層傳輸                            |
| -------------------------- | ------------------------ | ------------------------------- |
| `stdio`                    | 本機程序（最常見）                | `StdioClientTransport`          |
| `sse` / `sse-ide`          | 遠端 HTTP 長連線              | `SSEClientTransport`            |
| `ws` / `ws-ide`            | 長時間 WebSocket 通道（IDE 整合） | `WebSocketTransport`            |
| `http` / `streamable-http` | HTTP + claude.ai 代理      | `StreamableHTTPClientTransport` |

---

## 4. 逾時控制：`wrapFetchWithTimeout()`

**實際原始碼**（[`src/services/mcp/client.ts:492`](../src/services/mcp/client.ts)）：

```typescript
export function wrapFetchWithTimeout(baseFetch: FetchLike): FetchLike {
  return async (url: string | URL, init?: RequestInit) => {
    const method = (init?.method ?? 'GET').toUpperCase()

    // GET 請求不加逾時 —— SSE 是長連線 GET，不能被逾時中斷
    if (method === 'GET') return baseFetch(url, init)

    // 使用 setTimeout 而非 AbortSignal.timeout()
    // 原因：AbortSignal.timeout() 在 Bun 中存在記憶體洩漏問題
    // （每個請求約殘留 2.4KB，直到 GC 前都不會釋放）
    const controller = new AbortController()
    const timer = setTimeout(
      c => c.abort(new DOMException('The operation timed out.', 'TimeoutError')),
      MCP_REQUEST_TIMEOUT_MS,
      controller,
    )
    timer.unref?.()  // 不阻止程序結束

    try {
      const response = await baseFetch(url, { ...init, signal: controller.signal })
      clearTimeout(timer)
      return response
    } catch (error) {
      clearTimeout(timer)
      throw error
    }
  }
}
```

### 工程實作細節

註解中直接說明了為何不用更簡潔的 `AbortSignal.timeout()` —— 這是針對 Bun 執行環境已知記憶體洩漏問題所做的工程級避坑處理。

---

## 5. 描述長度限制

```typescript
// src/services/mcp/client.ts:218
// 原始註解：OpenAPI-generated MCP servers have been observed dumping 15-60KB
// of endpoint docs into tool.description; this caps the p95 tail without losing the intent.
const MAX_MCP_DESCRIPTION_LENGTH = 2048
```

這個常數會作用在工具列表轉換階段：所有超過 2048 字元的工具描述都會被強制截斷，避免某些由 OpenAPI 自動產生的 MCP Server，把過長的 API 文件塞進模型 Context Window。

---

## 6. 並行連線控制

```typescript
// src/services/mcp/client.ts:552
export function getMcpServerConnectionBatchSize(): number {
  // 可透過環境變數覆寫，預設本機同時 3 個並行連線
  return parseInt(process.env.MCP_SERVER_CONNECTION_BATCH_SIZE || '', 10) || 3
}

function getRemoteMcpServerConnectionBatchSize(): number {
  // 遠端連線預設 20 個並行（網路 IO 並行效益較高）
  return parseInt(process.env.MCP_REMOTE_SERVER_CONNECTION_BATCH_SIZE || '', 10) || 20
}
```

系統透過：

```typescript
pMap(servers, connectToServer, { concurrency: batchSize })
```

控制連線並行數量，避免啟動時大量 MCP 同時初始化造成系統卡死。

---

## 7. 認證快取：避免「認證雪崩」

### 問題背景

如果某個 Token 失效，100 個並行工具呼叫可能同時收到 401/403，接著全部一起發起 Token Refresh，形成典型的「認證雪崩」。

### 解決方案

系統使用本機檔案快取「此 Server 是否需要重新認證」：

（[`src/services/mcp/client.ts:259`](../src/services/mcp/client.ts)）

```typescript
type McpAuthCacheData = Record<string, { timestamp: number }>

// 快取檔案路徑：~/.claude/mcp-needs-auth-cache.json
function getMcpAuthCachePath(): string { ... }

// 讀取（Promise 結果 memoize，避免並行重複 fs.readFile）
function getMcpAuthCache(): Promise<McpAuthCacheData> {
  authCachePromise ??= readFile(getMcpAuthCachePath(), 'utf-8')
    .then(data => jsonParse(data) as McpAuthCacheData)
    .catch(() => ({}))
  return authCachePromise
}

// 寫入：標記某 serverId 認證失敗
function setMcpAuthCacheEntry(serverId: string): void {
  // 非同步寫入，不阻塞呼叫端
}

// 檢查：若服務在 15 分鐘內已知需要認證，直接回傳 needs-auth
async function isMcpAuthCached(serverId: string): Promise<boolean> {
  const cache = await getMcpAuthCache()
  const entry = cache[serverId]
  if (!entry) return false
  const MCP_AUTH_CACHE_TTL_MS = 15 * 60 * 1000  // 15 分鐘
  return Date.now() - entry.timestamp < MCP_AUTH_CACHE_TTL_MS
}
```

### 效果

當某個 Server 發生認證失敗後，接下來 15 分鐘內所有對該 Server 的請求都會直接短路回傳 `needs-auth`，不再重複消耗 Token 與網路資源。

---

## 8. Session 過期檢測與重連

```typescript
// src/services/mcp/client.ts:193
export function isMcpSessionExpiredError(error: Error): boolean {
  const httpStatus = (error as Error & { code?: number }).code
  if (httpStatus !== 404) return false

  // MCP 規範：
  // Session 過期時，服務端會回傳 HTTP 404 + JSON-RPC 錯誤碼 -32001
  return (
    error.message.includes('"code":-32001') ||
    error.message.includes('"code": -32001')
  )
}
```

當系統偵測到 Session 已過期時，會清除連線快取：

```typescript
connectToServer.cache.clear()
```

接著重新呼叫 `connectToServer()` 建立新連線。

---

## 9. IDE 工具白名單

IDE 整合（`ws-ide`）能向 Claude 推送 LSP 診斷資訊、程式碼上下文等內容，但並非所有 IDE 工具都允許使用。

```typescript
// src/services/mcp/client.ts:569
const ALLOWED_IDE_TOOLS = [
  'mcp__ide__getDiagnostics',
  'mcp__ide__getOpenEditorFiles',
  // ... 僅少數高權限工具列入白名單
]

function isIncludedMcpTool(tool: Tool): boolean {
  // 非 IDE 工具全部允許
  // IDE 工具則必須存在於白名單中
  return !tool.name.startsWith('mcp__ide__') || ALLOWED_IDE_TOOLS.includes(tool.name)
}
```

---

## 10. claude.ai 代理專屬處理

```typescript
// src/services/mcp/client.ts:372
export function createClaudeAiProxyFetch(innerFetch: FetchLike): FetchLike {
  return async (url, init) => {
    const response = await innerFetch(url, init)

    // 若 claude.ai 回傳 401（Token 過期）
    // 主動觸發 OAuth Token Refresh 後重試
    if (response.status === 401) {
      await refreshOAuthToken()
      return innerFetch(url, {
        ...init,
        headers: { ...getUpdatedAuthHeaders() }
      })
    }

    return response
  }
}
```

這個包裝函式專門處理 claude.ai 端點的 OAuth 過期問題，讓 HTTP MCP 連線不需要使用者手動重新登入。

---

## 11. 工具池整合

MCP 工具載入完成後，會透過 `assembleToolPool()` 與內建工具合併為統一工具池：

```typescript
// src/tools.ts（偽代碼）
export function assembleToolPool(
  permissionContext: ToolPermissionContext,
  mcpTools: Tool[],
): Tool[] {
  const builtinTools = getTools(permissionContext)

  return [
    ...builtinTools,                           // 內建工具優先
    ...mcpTools.filter(isIncludedMcpTool),     // MCP 工具白名單過濾
  ]
    .sort((a, b) => a.name.localeCompare(b.name))  // 排序
    .filter(deduplicateByName())                    // 去重（內建優先）
}
```

對模型而言，無論工具來自內建系統還是 MCP，都只是 `Tool` 介面的實例，Schema 完全一致。

---

## 12. 總結

| 機制         | 實作重點                                                     |
| ---------- | -------------------------------------------------------- |
| 連線建立       | `connectToServer()` 使用 memoize，支援四種傳輸協議與 OAuth           |
| 逾時控制       | `wrapFetchWithTimeout()` 使用 `setTimeout` 避免 Bun 記憶體洩漏    |
| 描述截斷       | `MAX_MCP_DESCRIPTION_LENGTH = 2048`，避免 Context Window 爆炸 |
| 並行控制       | `pMap` 控制並行，本機 3 / 遠端 20                                 |
| 認證雪崩防護     | 15 分鐘 Auth Cache，失敗一次即短路後續請求                             |
| Session 重連 | 偵測 HTTP 404 + JSON-RPC -32001，自動清除快取並重連                  |
| IDE 隔離     | `isIncludedMcpTool()` 以白名單限制 IDE 高權限能力                   |

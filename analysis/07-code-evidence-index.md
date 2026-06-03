# 第十七章：程式碼證據索引

[返回總目錄](../README.md)

## 1. 本章導讀

本章不進行延伸分析，僅作為證據索引，方便從總目錄快速跳轉至對應原始碼。

---

## 2. 入口與啟動流程

* [`src/entrypoints/cli.tsx`](../src/entrypoints/cli.tsx)
* [`src/main.tsx`](../src/main.tsx)
* [`src/entrypoints/init.ts`](../src/entrypoints/init.ts)
* [`src/setup.ts`](../src/setup.ts)
* [`src/replLauncher.tsx`](../src/replLauncher.tsx)
* [`src/screens/REPL.tsx`](../src/screens/REPL.tsx)

---

## 3. Query / Agent 核心

* [`src/query.ts`](../src/query.ts)
* [`src/QueryEngine.ts`](../src/QueryEngine.ts)
* [`src/utils/queryContext.ts`](../src/utils/queryContext.ts)
* [`src/constants/prompts.ts`](../src/constants/prompts.ts)
* [`src/context.ts`](../src/context.ts)

---

## 4. 工具與權限

* [`src/tools.ts`](../src/tools.ts)
* [`src/Tool.ts`](../src/Tool.ts)
* [`src/services/tools/toolOrchestration.ts`](../src/services/tools/toolOrchestration.ts)
* [`src/utils/permissions/permissionSetup.ts`](../src/utils/permissions/permissionSetup.ts)

---

## 5. 狀態與 UI

* [`src/state/AppStateStore.ts`](../src/state/AppStateStore.ts)
* [`src/state/store.ts`](../src/state/store.ts)
* [`src/interactiveHelpers.tsx`](../src/interactiveHelpers.tsx)

---

## 6. transcript / 持久化 / 工作階段恢復

* [`src/utils/sessionStorage.ts`](../src/utils/sessionStorage.ts)
* [`src/services/api/sessionIngress.ts`](../src/services/api/sessionIngress.ts)
* [`src/utils/settings/types.ts`](../src/utils/settings/types.ts)
* [`src/utils/gracefulShutdown.ts`](../src/utils/gracefulShutdown.ts)

---

## 7. memory 體系

* [`src/memdir/memdir.ts`](../src/memdir/memdir.ts)
* [`src/memdir/paths.ts`](../src/memdir/paths.ts)
* [`src/memdir/findRelevantMemories.ts`](../src/memdir/findRelevantMemories.ts)
* [`src/memdir/teamMemPaths.ts`](../src/memdir/teamMemPaths.ts)
* [`src/services/extractMemories/extractMemories.ts`](../src/services/extractMemories/extractMemories.ts)
* [`src/services/SessionMemory/sessionMemory.ts`](../src/services/SessionMemory/sessionMemory.ts)
* [`src/services/compact/sessionMemoryCompact.ts`](../src/services/compact/sessionMemoryCompact.ts)
* [`src/tools/AgentTool/agentMemory.ts`](../src/tools/AgentTool/agentMemory.ts)
* [`src/tools/AgentTool/agentMemorySnapshot.ts`](../src/tools/AgentTool/agentMemorySnapshot.ts)
* [`src/tools/AgentTool/loadAgentsDir.ts`](../src/tools/AgentTool/loadAgentsDir.ts)

---

## 8. analytics / 隱私 / 回饋

* [`src/services/analytics/index.ts`](../src/services/analytics/index.ts)
* [`src/services/analytics/config.ts`](../src/services/analytics/config.ts)
* [`src/services/analytics/metadata.ts`](../src/services/analytics/metadata.ts)
* [`src/services/analytics/sink.ts`](../src/services/analytics/sink.ts)
* [`src/services/analytics/datadog.ts`](../src/services/analytics/datadog.ts)
* [`src/utils/privacyLevel.ts`](../src/utils/privacyLevel.ts)
* [`src/utils/user.ts`](../src/utils/user.ts)
* [`src/utils/fileOperationAnalytics.ts`](../src/utils/fileOperationAnalytics.ts)
* [`src/services/api/grove.ts`](../src/services/api/grove.ts)
* [`src/components/grove/Grove.tsx`](../src/components/grove/Grove.tsx)
* [`src/components/FeedbackSurvey/submitTranscriptShare.ts`](../src/components/FeedbackSurvey/submitTranscriptShare.ts)

---

## 9. MCP / remote / swarm / team memory

* [`src/services/mcp/client.ts`](../src/services/mcp/client.ts)
* [`src/services/mcp/auth.ts`](../src/services/mcp/auth.ts)
* [`src/entrypoints/mcp.ts`](../src/entrypoints/mcp.ts)
* [`src/bridge/bridgeMain.ts`](../src/bridge/bridgeMain.ts)
* [`src/utils/swarm/backends/registry.ts`](../src/utils/swarm/backends/registry.ts)
* [`src/utils/swarm/spawnInProcess.ts`](../src/utils/swarm/spawnInProcess.ts)
* [`src/services/teamMemorySync/index.ts`](../src/services/teamMemorySync/index.ts)
* [`src/services/teamMemorySync/watcher.ts`](../src/services/teamMemorySync/watcher.ts)

---

## 10. 本章小結

本索引章節的目的，是將「結論」與「證據」拆分處理。前幾章負責敘述與分析，本章則專門用於原始碼追溯與交叉驗證。

# Claude Code Agent Runtime 源码课程大纲

> 目标：既能应对 Agent / RAG / LLM Application 面试，也能把 Claude Code 中可迁移的 Agent Runtime 原理用于后续自研。

## 1. 课程边界

### 1.1 当前材料是什么

- 当前 `src/` 是仓库所称的 2026-03-31 source-map 源码快照，共 1,902 个源码文件；本地统计约 514,587 行。
- 仓库没有保存原 npm package 的明确版本号、tag、下载地址或 hash，因此只能称为“2026-03-31 源码快照”，不能称为某个已确认的 Claude Code 版本。
- 当前分析资料共有 31 篇 Markdown。总索引见 [README.md](README.md)，已经覆盖架构、Tool、Permission、Sandbox、Prompt、Context、Memory、MCP、Skills、Multi-Agent、Session 和 UI。
- [MILESTONE.md](MILESTONE.md) 已明确教学原则：主流程优先、例子驱动、源码可点击、面试可复述。本课程继续沿用该原则。

### 1.2 三类知识必须分开

| 层级 | 含义 | 学习方式 |
|---|---|---|
| 源码事实 | 当前快照中可以定位的函数、状态和调用链 | 给出文件与行号，逐段核验 |
| 可迁移原理 | Agent loop、Tool protocol、权限、压缩、恢复等稳定工程模式 | 提炼设计约束和取舍 |
| 快照私有实现 | Feature flag、内部命令、具体 Prompt、实验功能 | 只作案例，不当作官方稳定 API |

每节课的结论继续标记为：`源码事实`、`语义抽象`、`设计推论` 或 `外部资料`。

### 1.3 Claude Code 能教什么、不能替代什么

Claude Code 最适合学习 **Agent Runtime 控制面**：

```text
用户任务
   │
   ▼
指令与上下文组装
   │
   ▼
模型流式响应 ◄────────────────┐
   │                          │
   ├─ 直接回答 ───────────────► 结束
   │                          │
   └─ tool_use               │
          │                   │
          ▼                   │
      校验与权限              │
          │                   │
          ▼                   │
      沙箱或宿主执行          │
          │                   │
          ▼                   │
      tool_result 回灌 ───────┘

每一轮同时记录：Transcript / Memory / Compact 状态
长任务可继续进入：Resume / Fork / Subagent
```

它不能替代企业 RAG 数据面课程。OCR、Parser、Chunking、Embedding、BM25/ANN、Reranker、Citation 和 RAG Evaluation 继续以 [Resume/learning/agent/Agent.km](../../Resume/learning/agent/Agent.km) 为主，并在本课程最后接入 Runtime。

## 2. 学完后的验收目标

完成课程后，应能独立做到：

1. 画出并讲清 Claude Code 从输入到工具结果回灌的完整链路。
2. 解释 Agent 与单次 LLM API、Workflow、Tool Runner、Agent SDK 的差别。
3. 解释 Tool 为什么需要 Schema、语义校验、权限、并发标记和错误回传。
4. 解释 Permission、Hook、Sandbox 为什么是不同安全层。
5. 解释 Prompt、CLAUDE.md、Memory、Transcript 和 Compaction 的职责边界。
6. 解释 Subagent、Background Task、Fork、Teammate 和 Team Task 的不同状态机。
7. 从零设计一个最小但可恢复、可审计、可扩展的 Agent Runtime。
8. 用 2–3 分钟回答常见 Agent 系统设计题，并能继续承受源码级追问。

## 3. 每课固定模板

每一课不按文件机械导览，而按以下顺序进行：

1. **场景**：先给一个具体用户任务。
2. **位置**：说明该机制位于总链路哪一环。
3. **主流程**：先画状态流，再读实现。
4. **源码锚点**：只读关键函数和数据结构。
5. **设计取舍**：为什么不采用更简单的方案。
6. **失效案例**：删掉该机制会发生什么。
7. **迁移练习**：把原理实现到最小 Agent Runtime。
8. **面试复述**：形成 30 秒、2 分钟、深挖三个版本。
9. **验收**：能够脱离教材复画、复述并回答追问后才进入下一课。

贯穿课程使用三个递进案例：

- **案例 A：** “读取 README 并总结”——学习输入、上下文、streaming、Read Tool 和结果回灌。
- **案例 B：** “定位 Bug、制定计划、修改代码、运行测试”——学习 Plan、Edit/Bash、Permission、Hook、Sandbox。
- **案例 C：** “大型重构中断后恢复，并委派子 Agent 验证”——学习 Compact、Memory、Transcript、Resume、Fork、Multi-Agent。

## 4. 正式课程

### 第一阶段：建立正确地图

#### 第 0 课：源码快照、证据等级与阅读方法

- 核心问题：这份仓库能证明什么，不能证明什么？
- 源码/材料：[README.md:3-31](README.md#L3-L31)、[MILESTONE.md:7-28](MILESTONE.md#L7-L28)、[代码证据索引](analysis/07-code-evidence-index.md)。
- 面试产出：能说明为什么“读源码实现”不等于“依赖私有 API”。
- 验收：给任意结论标出证据等级和版本风险。

#### 第 1 课：Agent、Workflow 与四类 Claude 开发界面

- 核心问题：单次 API、手写 Tool Loop、API Tool Runner、Claude Agent SDK、Claude Code、Managed Agents 分别解决什么？
- 重点：Harness 与 Deployment 是两个独立维度；Claude Code 是产品，Agent SDK 是可嵌入的 Claude Code Harness。
- 面试产出：能回答“什么时候不该做 Agent”。
- 注意：产品能力以学习当日的 Anthropic 官方文档为准，源码快照只提供实现案例。

#### 第 2 课：把 Claude Code 看成 Local Agent Runtime

- 核心问题：为什么它不是“命令行聊天框”？
- 材料：[架构总览](analysis/01-architecture-overview.md)、[架构亮点](analysis/05-differentiators-and-comparison.md)。
- 源码：[CLI 入口](src/entrypoints/cli.tsx)、[main.tsx](src/main.tsx)、[query.ts:219-320](src/query.ts#L219-L320)。
- 面试产出：一张控制面、执行面、状态面的总体架构图。

### 第二阶段：跑通一轮 Agent

#### 第 3 课：启动、多入口与运行形态

- 核心问题：Interactive、Headless、SDK、MCP Server、Remote 为什么共享同一执行内核？
- 源码：[cli.tsx:33-48](src/entrypoints/cli.tsx#L33-L48)、[main.tsx:585-856](src/main.tsx#L585-L856)、[QueryEngine.ts:209-325](src/QueryEngine.ts#L209-L325)。
- 设计取舍：入口只负责适配，不复制 Agent loop。
- 练习：画出三类入口汇入 Query 的路径。

#### 第 4 课：用户输入与 Context Assembly

- 核心问题：用户输入在调用模型前经历哪些加工？
- 源码：[QueryEngine.ts:335-463](src/QueryEngine.ts#L335-L463)、[context.ts:36-189](src/context.ts#L36-L189)、[queryContext.ts](src/utils/queryContext.ts)。
- 重点：命令、附件、Hook、System/User Context、消息历史的职责边界。
- 练习：追踪案例 A，从输入字符串到首个 API request。

#### 第 5 课：Query 状态机——Agent 的真正心脏

- 核心问题：为什么 Agent loop 不是简单的 `while tool_use`？
- 源码：[query.ts:201-320](src/query.ts#L201-L320)、[query.ts:365-549](src/query.ts#L365-L549)、[query.ts:1360-1729](src/query.ts#L1360-L1729)。
- 重点：跨轮 State、Transition、Auto Compact、Stop Hook、Tool Result、Attachment、Max Turns。
- 面试产出：能从空白画出一次完整状态转移。

#### 第 6 课：模型请求、Streaming、Retry 与 Fallback

- 核心问题：流式内容、Thinking、Tool JSON、Usage、Stop Reason 如何被可靠组装？
- 源码：[claude.ts:1538-1728](src/services/api/claude.ts#L1538-L1728)、[claude.ts:1776-2303](src/services/api/claude.ts#L1776-L2303)、[withRetry.ts](src/services/api/withRetry.ts)。
- 重点：partial JSON、watchdog、mid-stream fallback、重试边界、不可重复执行。
- 练习：模拟流在 tool input 中断，说明系统应怎样收尾。

### 第三阶段：Tool Runtime 与安全

#### 第 7 课：统一 Tool Contract

- 核心问题：一个生产级 Tool 除了函数体还需要什么？
- 源码：[Tool.ts:362-472](src/Tool.ts#L362-L472)、[Tool.ts:743-792](src/Tool.ts#L743-L792)、[tools.ts:253-389](src/tools.ts#L253-L389)。
- 重点：Schema、Description、Call、ReadOnly、ConcurrencySafe、Destructive、Permission、Result Mapping、UI。
- 设计取舍：未知 Tool 默认按不可并发、可能写入处理。

#### 第 8 课：Tool 执行流水线与错误协议

- 核心问题：参数合法为什么仍不能直接执行？
- 源码：[toolExecution.ts:337-490](src/services/tools/toolExecution.ts#L337-L490)、[toolExecution.ts:599-861](src/services/tools/toolExecution.ts#L599-L861)、[toolExecution.ts:893-1745](src/services/tools/toolExecution.ts#L893-L1745)。
- 流程：Zod → Semantic Validation → Pre Hook → Permission → Call → Result Mapping → Post Hook/Failure。
- 面试产出：能解释错误为什么要作为 `tool_result` 回给模型，而不是只抛异常。

#### 第 9 课：并发、顺序、取消与后台执行

- 核心问题：模型并行发出多个 Tool Use 后，哪些可以并发？
- 源码：[toolOrchestration.ts](src/services/tools/toolOrchestration.ts)、[StreamingToolExecutor.ts](src/services/tools/StreamingToolExecutor.ts)。
- 重点：连续安全批次、写操作串行、结果顺序、Progress、Sibling Abort、User Interrupt。
- 练习：为 Read、Edit、Bash、WebFetch 设计调度表。

#### 第 10 课：Permission 与 Human-in-the-loop

- 核心问题：allow、ask、deny 为什么不能简化成布尔值？
- 源码：[permissions.ts:1071-1318](src/utils/permissions/permissions.ts#L1071-L1318)、[useCanUseTool.tsx](src/hooks/useCanUseTool.tsx)、[interactiveHandler.ts](src/hooks/toolPermission/handlers/interactiveHandler.ts)。
- 重点：规则优先级、模式转换、审批竞态、Remote Approval、`claim once`。
- 面试产出：说明为什么 bypass mode 仍不能绕过所有安全检查。

#### 第 11 课：Hooks——可扩展生命周期，而非安全捷径

- 核心问题：Hook 如何修改输入、阻断执行、追加上下文而不越过管理员规则？
- 源码：[hooks.ts](src/utils/hooks.ts)、[hookEvents.ts](src/utils/hooks/hookEvents.ts)、[execHttpHook.ts](src/utils/hooks/execHttpHook.ts)。
- 重点：Workspace Trust、Matcher、Timeout、Abort、并行聚合、deny > ask > allow、SSRF 防护。
- 练习：设计一个“执行测试前必须检查工作树”的 Hook。

#### 第 12 课：Sandbox、Bash 与文件一致性

- 核心问题：Permission 和 Sandbox 为什么必须同时存在？
- 源码：[sandbox-adapter.ts](src/utils/sandbox/sandbox-adapter.ts)、[bashPermissions.ts](src/tools/BashTool/bashPermissions.ts)、[FileEditTool.ts:185-525](src/tools/FileEditTool/FileEditTool.ts#L185-L525)。
- 重点：OS Boundary、AST/Allowlist、Path Constraint、Bare Git、防 UNC/NTLM、Read-before-Write、Stale-read 检查。
- 面试产出：一套 Agent Code Execution 的纵深防御答案。

### 第四阶段：Prompt、Context 与长期状态

#### 第 13 课：Prompt Runtime、CLAUDE.md 与缓存边界

- 核心问题：为什么 System Prompt 不应是一个大字符串？
- 源码：[prompts.ts:444-577](src/constants/prompts.ts#L444-L577)、[systemPrompt.ts:28-123](src/utils/systemPrompt.ts#L28-L123)、[claudemd.ts:790-1007](src/utils/claudemd.ts#L790-L1007)。
- 重点：Section、Static/Dynamic Boundary、Override/Append、Instruction Priority、Include 深度与审批。
- 练习：给稳定和动态信息安排 cache policy。

#### 第 14 课：Context Budget、Microcompact 与 Compaction

- 核心问题：长会话为什么不能只靠一次 Summary？
- 源码：[query.ts:365-549](src/query.ts#L365-L549)、[autoCompact.ts](src/services/compact/autoCompact.ts)、[compact.ts](src/services/compact/compact.ts)、[microCompact.ts](src/services/compact/microCompact.ts)。
- 重点：先清 Tool Result，再有损 Summary；PTL 重试、Circuit Breaker、压缩后状态重注入。
- 面试产出：回答“如何降低 Token，又不丢工作状态”。

#### 第 15 课：Memory——长期事实、会话摘要与 Agent Scope

- 核心问题：Memory、RAG、Transcript、Summary 分别是什么？
- 源码：[memdir.ts](src/memdir/memdir.ts)、[findRelevantMemories.ts](src/memdir/findRelevantMemories.ts)、[SessionMemory](src/services/SessionMemory/)、[extractMemories](src/services/extractMemories/)。
- 重点：索引 + Topic File、Relevant Recall、受限 Writer、增量 Cursor、Auto/Session/Agent/Team Memory。
- 边界：该 Memory 是文件索引与轻量召回，不是向量 RAG。

#### 第 16 课：Transcript、Session、Resume 与 Fork

- 核心问题：为什么恢复 Agent 比保存聊天记录复杂得多？
- 源码：[sessionStorage.ts](src/utils/sessionStorage.ts)、[conversationRecovery.ts](src/utils/conversationRecovery.ts)、[sessionRestore.ts](src/utils/sessionRestore.ts)、[forkedAgent.ts](src/utils/forkedAgent.ts)。
- 重点：Append-only JSONL、UUID/Parent Chain、Sidechain、Tool Pair Repair、Interrupted Turn、Session Fork 与 Query Fork。
- 面试产出：解释“Transcript 是可重建事件图，不是消息数组”。

### 第五阶段：扩展与多 Agent

#### 第 17 课：Skills、Commands、Plugins 与 MCP

- 核心问题：怎样扩展能力而不修改 Agent 核心？
- 源码：[SkillTool.ts](src/tools/SkillTool/SkillTool.ts)、[loadSkillsDir.ts](src/skills/loadSkillsDir.ts)、[MCP client.ts](src/services/mcp/client.ts)、[pluginLoader.ts](src/utils/plugins/pluginLoader.ts)。
- 重点：Discovery、Frontmatter、Dynamic Activation、Remote Content Trust、Transport、Auth、Reconnect、Policy、Tool Pool 合并。
- 面试产出：回答“已有 API 为什么还需要 MCP”，同时说明何时直接 API 更简单。

#### 第 18 课：Plan Mode 是权限状态机

- 核心问题：Plan Mode 为什么不只是 Prompt 中说“先别写代码”？
- 源码：[EnterPlanModeTool.ts](src/tools/EnterPlanModeTool/EnterPlanModeTool.ts)、[ExitPlanModeV2Tool.ts](src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts)、[plans.ts](src/utils/plans.ts)。
- 重点：Permission Mode、Plan Artifact、Approval、Resume/Fork 恢复、Teammate Structured Approval。
- 练习：画 Enter → Explore → Write Plan → Approval → Implementation 状态图。

#### 第 19 课：Subagent、Fork Agent 与 Background Task

- 核心问题：委派任务时哪些状态应继承，哪些必须隔离？
- 源码：[AgentTool.tsx](src/tools/AgentTool/AgentTool.tsx)、[runAgent.ts](src/tools/AgentTool/runAgent.ts)、[forkSubagent.ts](src/tools/AgentTool/forkSubagent.ts)、[TaskOutputTool](src/tools/TaskOutputTool/)。
- 重点：Context Clone、Explicit Share、Sidechain、Cache-safe Prefix、Task Output Pointer、Kill/Abort、Cleanup。
- 面试产出：比较短生命周期 Subagent 与后台任务。

#### 第 20 课：Teams、Mailbox 与共享 Task List

- 核心问题：Multi-Agent 为什么不能只是多个 Agent 互相发自然语言？
- 源码：[spawnMultiAgent.ts](src/tools/shared/spawnMultiAgent.ts)、[inProcessRunner.ts](src/utils/swarm/inProcessRunner.ts)、[teammateMailbox.ts](src/utils/teammateMailbox.ts)、[tasks.ts](src/utils/tasks.ts)。
- 重点：Durable Mailbox、Identity、Task Claim、File Lock、Blocker、Idle Loop、Permission Relay、Structured Approval。
- 面试产出：回答“什么时候多 Agent 反而更差”。

#### 第 21 课：UI、Observability、Cost 与 Debuggability

- 核心问题：生产 Agent 如何知道自己为什么慢、贵、卡住或做错？
- 源码：[AppState.tsx](src/state/AppState.tsx)、[ContextVisualization.tsx](src/components/ContextVisualization.tsx)、[sessionTracing.ts](src/utils/telemetry/sessionTracing.ts)、[cost-tracker.ts](src/cost-tracker.ts)。
- 重点：Reactive Store、Selector、Task UI、Context Breakdown、Trace、TTFT/TTLT、Redaction、Span Cleanup。
- 练习：为一次案例 C 运行定义最小 Trace Schema。

### 第六阶段：迁移、实战与面试

#### 第 22 课：从零实现 Mini Claude-Code Runtime

按以下顺序实现，不复制私有 Prompt：

1. Message/Event Store：UUID、Parent、Tool Pair、Append-only。
2. Context Assembler：System Policy、Project Instructions、Runtime Snapshot、Messages。
3. Agent Loop：Streaming、Tool Use、Abort、Max Turns、Stop Hooks。
4. Tool Registry：Schema、Validation、Permission、Result Protocol。
5. Task Registry：Background、Output Pointer、Notification、Kill。
6. Compaction：Tool Result Clearing、Summary、State Rehydration。
7. Session：Resume、Fork、Load-time Repair。
8. Telemetry：Trace、Usage、Cost、Redaction。

验收：完成案例 A/B/C，并能在进程中断后恢复案例 C。

#### 第 23 课：把 RAG 数据面接入 Agent Runtime

- 数据面：Ingestion、ACL、Chunk、Embedding、Hybrid Retrieval、Rerank、Citation。
- 控制面：把 Retrieval 暴露为受权限约束的 Tool，结果作为不可信数据进入 Context。
- 评估面：Retrieval、Generation、Agent 三层分开测。
- 资料：[Agent.km](../../Resume/learning/agent/Agent.km)、[面经题库](../../Resume/learning/agent/Interview-56078-Knowledge-RAG-Prep.md)。
- 关键结论：RAG 负责 Evidence Selection；Agent Runtime 负责决策、工具、权限、上下文和持久化。

#### 第 24 课：系统设计与源码追问模拟

必须能够完成：

1. 3 分钟白板：Claude Code Runtime 总图。
2. 10 分钟深挖：Query / Tool / Permission / Context 任一链路。
3. 30 分钟系统设计：设计一个支持 RAG、工具、恢复和审计的生产 Agent。
4. 故障排查：离线好线上差、Tool 循环、权限死锁、Context 爆炸、Resume 失败、Multi-Agent 重复劳动。
5. Trade-off：质量、延迟、Token、并发、安全、开发复杂度和运维成本。

## 5. 两条学习路线

### 面试速通路线

按顺序学习：`0 → 2 → 5 → 7 → 10 → 12 → 14 → 15 → 19 → 23 → 24`。

目标不是背文件，而是先形成以下一句完整主线：

> Agent Runtime 将模型的不确定决策包在可验证的状态机中：Context 决定模型看见什么，Tool Protocol 决定它能请求什么，Permission 与 Sandbox 决定什么真的能执行，Transcript、Memory 与 Compaction 决定系统能否长期工作和恢复，Subagent 与 Task System 决定如何安全扩展并发。

### 完整掌握路线

严格按 `0 → 24` 学习，每课通过验收后再进入下一课；第 22 课贯穿实现自己的 Mini Runtime。

## 6. 真实运行 Case 的使用方式

源码课程不再只使用静态示意。每课优先打开本地 Run 的：

1. `14-TEACHING-REPLAY.md`：先理解任务如何运行；
2. `15-PROMPT-TURNS.md`：查看每轮模型实际收到的可观察 Context；
3. `16-TOOL-LIFECYCLES.md`：查看 Tool 的校验、Permission 与执行；
4. `17-API-TURNS.md`：查看 Request/Response 跨轮变化；
5. `13-CAPTURE-COVERAGE.md`：确认哪些结论是直接捕获，哪些只是部分或未触发；
6. 按页面源码链接回到当前 `src/` 快照。

Observer 架构见 [runtime-observer/RUNTIME-ARCHITECTURE.md](runtime-observer/RUNTIME-ARCHITECTURE.md)，Case 索引见 [RUNTIME-CASEBOOK.md](RUNTIME-CASEBOOK.md)。

## 7. 第一课之后的学习记录

每课完成后，在 [COURSE.km](COURSE.km) 对应节点记录：

- 是否能独立复画流程；
- 已核验的源码锚点；
- 仍不清楚的问题；
- 30 秒与 2 分钟答案；
- 练习是否通过。

后续正式开课从 **第 0 课：源码快照、证据等级与阅读方法** 开始，然后进入第 2 课建立总图；产品边界第 1 课会结合学习当日官方文档动态校正。
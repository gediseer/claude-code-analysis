# Claude Code Runtime Casebook

本索引把源码课程映射到正式 Claude Code 的真实运行案例。Run 数据保存在本地 [`.claude/claude-code-runs/`](../../.claude/claude-code-runs/)，不进入 Git。

Observer v2 以 [Runtime Reference Model](runtime-observer/RUNTIME-ARCHITECTURE.md) 和 [68 个 Observation Points](runtime-observer/OBSERVATION-POINTS.md) 为完整度依据。每个 Run 的第一入口是：

```text
runtime-replay.html      自包含交互式 Session 执行回放
```

页面默认展示 User → Main Agent → Model API → Tool/Hook/Subagent → Persistence 的真实时序，而不是任务业务报告。Prompt/API、Tools、Agents、Coverage、Cost/Timing 和完整事件表都在同一页面。以下 Markdown/JSON 保留为 Raw/legacy evidence：

```text
replay-model.json        Dashboard 统一语义模型
13-CAPTURE-COVERAGE.md   哪些节点真实录到、部分、缺失或未触发
14-TEACHING-REPLAY.md    中文顺序说明
15-PROMPT-TURNS.md       每轮 Messages / Tool Schemas / 参数
16-TOOL-LIFECYCLES.md    校验 / Hook / Permission / Execution / Result
17-API-TURNS.md          实际 Request / Raw SSE Response
```

旧 Case 创建于 Recording Proxy 接入前，因此覆盖矩阵会主动将 Prompt/API Request 标为 MISSING；它们不会被误称为完整案例。

## PhoneInput：完整报告但预算终止

主入口：[runtime-replay.html](../../.claude/claude-code-runs/phoneinput-transport-focused-report-complete-budget-exhausted/runtime-replay.html)

这个 Run 展示六轮模型请求和 27 个 Tool 生命周期。Claude Code 已产生完整可见报告，但随后以预算超限终止；Dashboard 同时显示 `Budget exhausted` 与 `Report available`，不会把“存在报告”误画成执行成功。

## PhoneInput：并行 Explore Subagent

主入口：[runtime-replay.html](../../.claude/claude-code-runs/phoneinput-transport-parallel-budget-exhausted/runtime-replay.html)

这个 Run 用于观察两个并行 Explore Agent、父 Agent Tool、Sidechain 与预算终止前的 handback 状态。

## Case 00：当前主会话

入口：[runtime-replay.html](../../.claude/claude-code-runs/case-00-current-session/runtime-replay.html)

当前可观察内容：

- 主 Transcript 与 UUID/parentUuid；
- Tool Use / Tool Result；
- Subagent Sidechain 和 metadata；
- Attachment、Queue、Task Notification；
- File History；
- Tool 大结果文件。

限制：该 Session 启动时没有打开 `--debug-file`、partial SSE 和 Hook Stream，因此这些内容不能事后重建。

## Case 01：Read / Search 主循环

运行方式见 [runtime-observer/README.md](runtime-observer/README.md)。

学习映射：

```text
用户任务
  → CLI Headless 初始化
  → API stream
  → Read / Glob / Grep tool_use
  → Tool Result
  → 下一轮模型请求
  → final result
  → Transcript 持久化
```

源码：

- [cli/print.ts:847-929](src/cli/print.ts#L847-L929)
- [services/api/claude.ts:1940-2303](src/services/api/claude.ts#L1940-L2303)
- [query.ts:742-845](src/query.ts#L742-L845)
- [services/tools/toolExecution.ts:337-1745](src/services/tools/toolExecution.ts#L337-L1745)
- [query.ts:1360-1729](src/query.ts#L1360-L1729)

## Case 02：Bug Fix + Test

观察 Plan、Read、Edit、Bash、测试失败、修复、File History 和 Workspace Diff。

源码：

- [FileEditTool.ts](src/tools/FileEditTool/FileEditTool.ts)
- [BashTool.tsx](src/tools/BashTool/BashTool.tsx)
- [fileHistory.ts](src/utils/fileHistory.ts)

## Case 03：Subagent 委派

观察 Agent Tool、父 Tool Use、Sidechain、Task 状态、Handback 与主 Agent 汇总。

源码：

- [AgentTool.tsx](src/tools/AgentTool/AgentTool.tsx)
- [runAgent.ts](src/tools/AgentTool/runAgent.ts)
- [forkedAgent.ts](src/utils/forkedAgent.ts)

## Case 04：Hook / Permission

观察 PreToolUse、Permission、Tool、PostToolUse 事件。

源码：

- [hooks.ts](src/utils/hooks.ts)
- [permissions.ts](src/utils/permissions/permissions.ts)
- [toolExecution.ts](src/services/tools/toolExecution.ts)

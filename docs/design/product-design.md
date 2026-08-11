# Pi Taskboard 产品设计

| 项目 | 值 |
|---|---|
| 文档状态 | 可评审设计基线 |
| 版本 | 1.0-draft |
| 日期 | 2026-08-11 |
| 产品形态 | 本机 Web-first，未来可封装桌面端 |
| 决策基线 | `docs/grill/` 中已接受的 ADR-0001～ADR-0024 与 `recommended-defaults.md` |
| 技术基线 | Pi SDK `@earendil-works/pi-coding-agent@0.84.1`，官方提交 `53fa77ccd8a279eb87e92294ef3687b03ff80112` |

> 本文从已确认的产品决策重新建立 P0 设计，不继承旧版以 Pi TUI、Open Request、`newSession()` replacement 或“Web Chat=P2”为中心的流程。较早 ADR 中与后续 ADR 冲突的措辞，以编号更高的已接受 ADR 为准：特别是 ADR-0019 对目录安全语义的修订，以及 ADR-0020～ADR-0024 对 Session 所有权、项目资源、平台和架构的修订。

## 1. 产品定位

Pi Taskboard 是面向个人开发者的本机任务与 Agent 会话工作台。用户既可以先与 Pi 探索一个尚未成形的问题，再把结论整理成 Task；也可以先在看板创建 Task，再启动或接续一个 Pi Session 完成它。

产品以 dashi-taskboard 的核心产品语义为基准：

- Task 是可跟踪、可验收的工作目标，不是聊天消息的别名；
- Session 是可持续接续的 Agent 对话，Run 是其中一次可观察、可停止的执行；
- Agent 交付到 `in_review`，用户验收后才进入 `done`；
- 同一 Session 不并行执行两个 Run，不同 Session 可以受控并发；
- 重启后恢复 Session 和事实状态，不自动重放不确定是否已产生副作用的 Run；
- 看板、Task、Session、产出和执行历史相互可追溯。

dashi 的这些语义在实现和测试中可见：七种 Task 状态由数据库约束（`E:\File\self\github\dashi-taskboard\server\database.mjs:349-385`），Agent 交付和人工验收规则位于 `skills/manage-taskboard/SKILL.md:14-19`，会话、Run、Event 分层及单会话单 Run 约束位于 `server/database.mjs:446-499`，跨会话并发由 `test/ai-chat-runner.test.mjs:273-300` 验证。

Pi Taskboard 不照搬 dashi 的 Codex CLI、Codex sandbox、`codex://` 导航、macOS Tauri launcher 或 Unix 进程组实现。Pi 没有内置 sandbox，且 Session、SDK、扩展和 UI 生命周期不同；这些差异必须由本产品自己的 daemon、worker、状态机和 Web 交互桥补齐。

## 2. 目标用户与核心问题

### 2.1 目标用户

- 同时维护多个本地代码项目、需要追踪 Agent 工作进展的个人开发者；
- 经常先探索再确定目标，无法在第一次输入时写出完整 Task 的用户；
- 希望在浏览器中管理多个 Pi Session、运行状态、文件产出和人工验收，而不依赖 TUI 主流程的用户；
- 在 Windows x64 或 macOS Apple silicon 上工作的用户。

### 2.2 要解决的问题

1. 用户不必先精确定义 Task，也能立即开始对话和探索。
2. 探索结论能显式转为 Task，并保留来源 Session 与文件。
3. Task 能绑定精确代码上下文，避免 Project 配置变化后静默跑错目录。
4. 多个 Pi Session 能并发但彼此故障隔离；一个 Session 的崩溃不拖垮所有会话。
5. 浏览器刷新、断线或 daemon 重启后，用户能看见可信状态并明确处理不确定执行。
6. Agent 的完成不等于业务完成；用户拥有最终验收权。
7. 中间材料、正式产出、来源文件和项目源码的归属清楚且可追溯。

## 3. P0 范围与成功标准

### 3.1 P0 必须包含

- Project 的创建、编辑、归档、恢复、目录解绑和受约束删除；
- Project 一个主要目录和零到多个附加目录；
- Inbox 与 Project 看板，Task 七状态、排序、创建、编辑、归档、恢复和永久删除；
- 浏览器中创建、打开、恢复 Taskboard-owned Pi Session；
- 实时显示模型回复、工具调用、工具结果、错误、等待用户交互和稳定完成；
- 会话优先与任务优先两条完整流程；
- 来源关系、执行关系、Session 接力和人工接手；
- 每个顶层用户请求一个 Run，支持停止、重试、恢复处理、steering 与 FIFO follow-up；
- Task 精确代码上下文、每 Run 不可变执行快照和上下文失效拦截；
- Session Directory、Task Directory、`work/`、`outputs/`、来源文件复制和产出清单；
- 常用 Pi 项目资源与标准 Web extension UI bridge；
- 默认最多 3 个活跃 worker，不同 Session 并行、同一 Session 串行；
- 应用内待验收、失败、阻塞、恢复待处理和未读提醒；
- Windows x64 与 macOS Apple silicon 的安装、启动、停止、升级、卸载和恢复闭环；
- CLI 的安装、启动、停止、状态、配置和诊断入口。

### 3.2 P0 成功标准

满足以下全部条件才称为 P0 可用：

1. 新用户可在 5 分钟内完成“创建 Project → 建 Task → 发起 Session → 得到结果 → 人工验收”。
2. 新用户也可完成“直接对话 → 整理为 Task → 延续或接力执行 → 人工验收”。
3. 浏览器刷新不丢失已持久化输入、Task 状态、队列、关联和 UI 请求。
4. daemon/worker 故障注入后，不发生静默重复执行；不确定 Run 明确进入 `recovery_required`。
5. 同一 Task 和同一 Session 的执行互斥由数据库与服务端共同保证，不能靠按钮禁用保证。
6. Windows x64 与 macOS Apple silicon 真机发布门禁全部通过；macOS Intel 若未完成真机门禁必须标为实验。
7. 所有 P0 功能具有自动化验收或明确的双平台人工发布检查项。

### 3.3 明确延期

- 强制 sandbox、Codex 等价的三级权限与恶意本机代码隔离；
- 扫描、接管或并发控制用户从 Pi CLI/TUI 创建的外部 Session；
- Session tree、原地回退、fork、clone；
- 自动创建、迁移或删除 Git worktree；
- 终端模拟器、自动拉起独立 Pi TUI 窗口；
- 任意 Pi TUI widget、overlay、自定义终端组件和完整 TUI parity；
- 复杂 provider 管理、完整模型 preset、automation；
- 浏览器/系统级通知；
- LAN、云端、多人协作；
- Windows ARM64、Linux 正式支持；
- Electron 桌面包、签名、公证和自动更新。

## 4. 领域概念

### 4.1 用户可见概念

| 概念 | 定义 | 不是什么 |
|---|---|---|
| Project | 长期逻辑容器，保存名称、一个主要目录、零到多个附加目录和项目资源启用状态 | 不是额外的 Workspace 实体，不复制源码，不等同于一个进程 |
| Task | 用户明确创建的可跟踪目标，拥有业务状态、验收信息、稳定目录、代码上下文版本、产出和执行历史 | 不是一次 prompt，也不是自动从聊天推断出的隐式对象 |
| Session | 一段可持续恢复的 Pi 对话，可作为多个 Task 的来源，并可在不同时段执行不同 Task | 不是 Run，不等同于 worker 进程，不因 worker 退出而消失 |

“临时会话”只是 UI 标签：Session 创建时没有 Project/Task 上下文，且当前没有执行焦点。它不是独立数据类型；后来成为 Task 来源不会改写其创建来源，正式执行 Task 时界面显示当前 Task 焦点。

### 4.2 内部概念

| 概念 | 定义 |
|---|---|
| Run | 一个已被 daemon 接受并持久化的顶层用户请求；拥有独立状态、时间、错误、上下文快照和产出引用 |
| Turn | Run 内的一次模型交互。steering 在同一 Run 中形成后续 Turn |
| Session Worker | 只承载一个活跃 Session 的独立 Node 子进程；可跨多个 Run 复用，也可在空闲时退出 |
| Source Link | Task 与 Session 的长期来源/讨论/创建关系，不表示当前执行权 |
| Task Execution | Session 在一段时间内正式执行某个 Task 的关系，含开始、结束、接手原因和上下文版本 |
| Execution Context Snapshot | Run 调度前冻结的主要目录、附加目录、仓库/分支/worktree 身份、Project 资源版本和模型选择 |
| Session Directory | 无 Project Session 的受管工作目录 |
| Task Directory | Task 独有的受管材料与产出目录 |

### 4.3 关系与基数

```text
Project 1 ── 0..N Task
Project 1 ── 1..N ProjectDirectory
Task    N ── 0..N Session        （经 Source Link）
Task    1 ── 0..N TaskExecution ── 1 Session
Session 1 ── 0..N Run
Run     1 ── 1..N Turn/Message
Run     1 ── 1 ExecutionContextSnapshot（有执行焦点时）
Task/Session 1 ── 0..N File/Artifact reference
```

不使用 `session.taskId` 或 `task.sessionId` 表达完整关系。同一时刻：

- 一个 Session 最多有一个未结束 Task Execution；
- 一个 Task 最多有一个未结束 Task Execution；
- 一个 Session 最多有一个活跃 Run；
- 不同 Session 可在全局 worker 上限内并发。

## 5. Project、目录与代码上下文

### 5.1 Project

Project 由服务端管理：

- 主要目录：默认 cwd、仓库识别和项目资源发现起点；
- 附加目录：显式加入本次工作的其他本地目录；
- 资源状态：`disabled / pending_confirmation / enabled / load_error`；
- 归档状态与目录解绑记录。

Project Directory 是工作上下文，不是安全边界。P0 只支持普通本地磁盘；UNC、网络盘、复杂 reparse/symlink 边界和逐目录大小写模式必须拒绝并解释原因。

### 5.2 Task 代码上下文

Project Task 创建时固定一个可版本化的代码上下文：

- Project ID；
- 解析后的主要目录；
- 显式附加目录；
- 若为 Git 仓库：repository identity、HEAD/branch、已有 worktree identity；
- 创建时间与验证结果。

Task 改名、换状态或 Project 后续改目录不修改已有上下文。每个 Run 启动前基于 Task 当前绑定版本再生成不可变 snapshot。以下任一事实失效时禁止新 Run：

- 主要目录不存在或解析到不同真实位置；
- Git repository identity 或 worktree identity 不匹配；
- 必需附加目录缺失；
- Task 已移动 Project 但尚未显式重绑。

用户必须通过“重新绑定上下文”查看差异并确认新版本；系统不得回退到 Project 当前主目录。P0 只消费现有 checkout/worktree，不创建或删除 worktree。

### 5.3 Session 与 Project 切换

Session 不以单个可变 `projectId` 充当全部历史事实。每个执行时段和 Run snapshot 记录实际 Project/目录/资源版本。

- 同 Project、目录兼容、Session 空闲：默认继续当前 Session；
- Session 忙、用户要求干净上下文或上下文不兼容：默认创建新 Session；
- 跨 Project：默认创建新 Session；用户明确要求沿用当前 Session 时，必须先结束当前执行焦点和队列，展示“将保留对话历史但重载项目资源”的提示，随后重建 worker 并创建新的执行时段；
- 跨 Project 切换不改写历史 Run 的上下文。

这使 ADR-0002 的“可覆盖推荐”可实现，同时避免在一个活跃 Run 内热切换 cwd 和项目扩展。

## 6. Task 生命周期与人工验收

### 6.1 状态

| 状态 | 用户含义 | 进入方式 |
|---|---|---|
| `backlog` | 想法池，尚未排期 | 用户创建或移动 |
| `todo` | 准备开始 | 用户创建或移动 |
| `in_progress` | 正在处理或等待继续 | 首次正式执行自动进入；用户手工恢复 |
| `in_review` | Agent 已交付，等待用户确认 | 成功 Run 的 Task 交付动作 |
| `blocked` | 需要外部条件或用户处理 | 用户或经用户确认的 Agent 动作 |
| `done` | 用户已验收完成 | 仅用户从 `in_review` 确认，或用户显式强制完成 |
| `canceled` | 不再继续 | 用户操作 |

`archivedAt` 与业务状态正交，不是第八种状态。主看板默认展示 `todo / in_progress / blocked / in_review`，Backlog、Done、Canceled 与 Archive 使用次级视图。

### 6.2 服务端迁移规则

- Agent 身份不能直接写 `done`；Agent 交付只能到 `in_review`。
- `in_review → done` 必须记录用户身份、时间和可选验收备注。
- 用户从 `in_review` 发送修改意见或重试时，Task 回到 `in_progress`。
- Run 的 `failed / interrupted / recovery_required` 不自动把 Task 改为 `blocked`。
- 已 `done` 或 `canceled` 的 Task 发起新 Run 前必须显式“重新打开”为 `in_progress`。
- Task 状态变更、Run 终态和人工验收均写活动记录。

dashi 当前主要通过 skill 与 UI 表达人工验收，但后端允许任意合法状态跳转（`E:\File\self\github\dashi-taskboard\server\app.mjs:602-640`、`server\database.mjs:1477-1516`）。Pi Taskboard 把这条产品语义提升为服务端可机械执行规则。

## 7. Session、Run 与执行焦点

### 7.1 Session 所有权

P0 只管理 Taskboard 自己创建的 Pi Session：

- Pi JSONL 存入 Taskboard 私有 session store；
- SQLite 保存精确 Pi session ID、JSONL 路径、cwd、持久化状态和 runtime generation；
- 活跃时只有该 Session 的 worker 写 Pi JSONL；
- 不扫描 `~/.pi/agent/sessions` 推断业务状态；
- 外部 Pi CLI/TUI Session 不自动出现，也不被接管。

Pi `SessionManager.create(cwd, sessionDir)` 和 `open(path, sessionDir, cwdOverride)` 支持指定私有存储与精确恢复（官方 `packages/coding-agent/src/core/session-manager.ts:1514-1549`）。新 session 会先分配 ID/路径，但文件可能到首条 assistant message 才创建（同文件 `:930-955,1015-1030`），因此 UI 必须区分 `provisional` 与 `durable`。

### 7.2 Run 状态

| 状态 | 含义 | 允许后继 |
|---|---|---|
| `queued` | 已持久化，等待 Session/worker/前序 Run | `dispatching / canceled` |
| `dispatching` | 已选择 worker，等待该 generation 明确 ACK | `running / interrupted / recovery_required` |
| `running` | worker 已接受，Pi 正在处理 | `waiting_for_user / completed / failed / interrupted / recovery_required` |
| `waiting_for_user` | 扩展阻塞等待 Web UI 回答，仍占用当前 Run | `running / failed / interrupted / recovery_required` |
| `completed` | 对应 `prompt()` 已结束，结果可证明成功且未报告失败 | 终态 |
| `failed` | 已知执行失败，错误已持久化 | 终态 |
| `interrupted` | 已知被用户停止或在可证明未完成的边界终止 | 终态 |
| `recovery_required` | ACK、工具副作用或最终结果不确定，必须由用户处置 | 终态 |
| `canceled` | queued Run 在执行前被撤回 | 终态 |

`agent_end` 不是 Run 稳定终点，因为其后仍可能发生 retry、compaction 或 continuation。`agent_settled` 只说明一次普通 Pi agent cycle 回到 idle：事件本身没有 Taskboard `runId`，也不携带成功/失败结果；扩展命令或 input handler 完全处理输入时还可能不启动 agent cycle。worker 必须独占当前 Run 调用并等待该次 `session.prompt()` Promise 结束；它结合订阅期间累计的 assistant 终态、错误、停止原因或“输入已由扩展处理”结果，才向 daemon 发出带 `runId` 的规范化 `run_settled`。普通 agent 路径在 `_runAgentPrompt()` 的 `finally` 中先发 `agent_settled`，随后 `prompt()` 才 resolve/reject；而扩展命令可提前返回（`packages/coding-agent/src/core/agent-session.ts:1063-1075,1116-1273`），settled 发射实现见同文件 `:596-604`。

### 7.3 执行焦点生命周期

Task Execution 在 Session 首次正式开始 Task 时原子取得，并跨连续 Run 保持，直到以下任一显式边界：

- 用户结束 Task 执行；
- 用户验收 `done` 或将 Task 取消；
- 用户把执行权接手到另一 Session；
- Session 要开始另一个 Task；
- Task 要移动 Project 或重绑代码上下文。

停止、失败、浏览器断线和单个 Run 完成不自动释放焦点；queued follow-up 继续属于当前焦点。若用户要换 Task，UI 必须先说明旧焦点如何结束或接手。

### 7.4 消息投递

Session 空闲时发送顶层消息，立即创建新 Run。

Session 有活跃 Run 时：

- 默认“补充当前要求”：消息先持久化，关联当前 Run，状态为 `pending_delivery`；到 Pi 安全点后调用 SDK `steer()`，交付后成为同一 Run 的后续 Turn；
- 用户选择“完成后再处理”：立即创建 `queued` 的后续 Run；
- 多条消息 FIFO；尚未交付的 steering 可撤回并恢复为草稿；尚未执行的 follow-up Run 可编辑或取消；
- P0 不提供拖拽重排。

为保持一个顶层输入一个 Run 的边界，P0 不把 Taskboard follow-up 直接塞进 Pi 原生 `followUp()` 队列。worker 等当前自己持有的 `session.prompt()` Promise 结束并完成 `run_settled` 交付后，daemon 才调度下一个 Run。Pi SDK 的 `steer()`、`followUp()`、`subscribe()`、`abort()` 和 `dispose()` 均存在（`packages/coding-agent/docs/sdk.md:66-114,220-234`），这里是有意选择更可审计的上层 Run 边界。

## 8. 两类完整用户流程

### 8.1 会话优先：先探索，再形成 Task

1. 用户在首页选择“开始对话”，可选 Project；不选时系统分配 Session Directory。
2. daemon 创建 Session 记录和 `provisional` Pi session，启动或排队 worker。
3. 用户输入首条消息；输入先落库为 Run，再调度给 worker。
4. Web 通过 SSE 收到状态提示并拉取 snapshot，展示流式回复、工具活动与扩展交互。
5. 用户继续探索；运行中输入默认 steering，也可选择后续 Run。
6. 当目标清晰时，用户点击“整理为任务”；系统可用当前对话生成标题、说明和验收标准草稿，但只有用户确认才创建 Task。
7. 用户选择目标 Project 或 Inbox。创建后：
   - 记录当前 Session 为来源；
   - 分配但不一定创建 Task Directory；
   - Project Task 固定精确代码上下文；
   - 来源文件只建立引用，不整目录复制。
8. 系统判断当前 Session 是否兼容：
   - 兼容且空闲：推荐继续当前 Session；
   - 忙、不兼容或用户要干净上下文：创建专用 Session；
   - 跨 Project：默认新建，显式覆盖时按 5.3 重建执行时段。
9. 开始执行时原子取得 Task Execution，Task 进入 `in_progress`。
10. Agent 稳定完成后 Task 进入 `in_review`，用户查看差异、产出和执行记录：
    - 接受：进入 `done` 并结束执行焦点；
    - 要求修改：回到 `in_progress`，在原 Session 发送新 Run；
    - 接手：切换到另一 Session，历史不覆盖。

### 8.2 任务优先：先定义，再执行

1. 用户从 Project 看板某列或 Inbox 创建 Task。
2. 用户填写标题；说明、验收标准、Project、初始状态和代码上下文按需填写。
3. 系统持久化 Task，立即分配稳定 Task Directory 路径，但没有文件动作时不创建目录。
4. 用户在 Task 详情点击“开始执行”：
   - 若有兼容空闲 Session，列为推荐；
   - 否则创建新的 Taskboard-owned Session；
   - 若 Task 上下文失效，先阻止并引导重绑。
5. daemon 原子创建 Task Execution、首个 Run 和 snapshot，随后调度 worker。
6. UI 展示当前 Session、排队位置、运行状态、工具活动、待回答 UI 请求和产出。
7. 用户可停止当前 Run；停止不删除 Session、文件或 Task。
8. 成功交付进入 `in_review`；用户验收、返工、接手或取消。

## 9. 停止、重试、恢复与接手

### 9.1 停止

- 停止目标始终是当前 Run，不是 Session。
- 服务端先持久化 `stop_requested_at`，再向匹配的 worker generation 发送 abort。
- worker 确认对应 `prompt()` 已结束且 abort 边界明确后，Run 为 `interrupted(reason=user_stopped)`。
- 超时后 supervisor 终止完整进程树；若无法证明边界，Run 为 `recovery_required`。
- Session、Pi JSONL、Task Execution、工作目录、已产生修改和 queued follow-up 保留。

### 9.2 重试

- 重试永远创建新 Run，`retry_of_run_id` 指向旧 Run。
- 不覆盖旧输入、错误、事件或产出。
- 重试前重新验证 Task Execution、代码上下文和 Session 状态。
- `recovery_required` 不提供“一键原样自动重放”；用户需选择：
  - “继续原 Session”：发送一条新的确认/检查型 Run；
  - “新 Run 重试”：明确接受可能重复副作用后创建新 Run；
  - “只标记已处理”：不执行，只关闭恢复提醒。

### 9.3 daemon/worker 恢复

- 页面刷新或 SSE 断线：GET snapshot 是事实源，SSE 只提示变化。
- daemon 重启：先迁移/打开 SQLite，再对账 Session、Run、worker generation 与 Pi JSONL。
- 遗留 `dispatching/running/waiting_for_user` 若无持久终态证据，进入 `recovery_required`；不得自动重新发送输入。
- queued Run 保留，但再次调度前重新校验执行焦点和上下文。
- worker 崩溃不删除 Session；下一次用户动作可从精确 Pi JSONL 恢复新 generation。

dashi 同样把重启语义定义为“旧 Run 中断、会话 continuation 保留、下一次创建新 Run”，而不是自动续跑（`E:\File\self\github\dashi-taskboard\server\database.mjs:1176-1201`、`test\ai-chat-database.test.mjs:85-115`）。

### 9.4 接手

当用户选择“用另一会话继续”：

1. 若旧 Session 有活跃 Run，必须先等待结束或停止；
2. daemon 在单个事务中关闭旧 Task Execution、创建新 Task Execution，并记录 handoff；
3. 新 Session 使用 Task 当前代码上下文版本创建自己的 Run snapshot；
4. 旧 Session 仍为来源/历史执行会话，不被重命名、删除或覆盖；
5. 新 Session 不自动复制完整聊天上下文；Task 说明、验收标准、来源链接、选定文件和交接摘要作为显式上下文。

## 10. Web 会话与信息架构

### 10.1 一级入口

- 首页：开始对话、最近 Session、运行中/待处理摘要；
- Projects：Project 列表与目录状态；
- Project Board：看板、新建 Task、Project Session；
- Inbox：未归属 Project 的 Task；
- Task Detail：目标、验收、状态、代码上下文、关联 Session、Run、文件与产出；
- Session Workspace：对话、运行状态、队列、当前 Task 焦点、工具活动和 UI 请求；
- Archive：归档 Task/Session；
- Settings & Diagnostics：受管根、并发、模型默认值、项目资源、daemon/worker/数据库诊断。

Session Workspace 是全局能力，不应因用户离开某个 Project 页面而卸载。dashi 也把 AI 面板挂在全局 App 层（`E:\File\self\github\dashi-taskboard\web\src\App.tsx:2946-2952`），并对后台运行会话维护未读状态（`web\src\components\AiChat.tsx:1147-1273`）。

### 10.2 状态呈现

- 任何 running、waiting、queued、failed、recovery_required 状态均有文字，不只靠颜色；
- Session launcher 聚合运行、失败、待回答、未读；
- Task 卡展示正在执行的 Session、最近 Run 进度和 `in_review` 的“完成验收”动作；
- 队列消息明确区分“等待交给当前执行”和“完成后作为新 Run”；
- 页面重连时显示“正在对账”，snapshot 完成前不允许基于旧状态重复提交。

## 11. Pi 项目资源与 Web extension UI

### 11.1 启用边界

选择 Project Directory 不自动执行其中的项目扩展。检测到受保护项目资源时，Project 显示单独的启用卡片；用户明确确认后，新的 worker generation 才加载资源。

P0 兼容：

- `AGENTS.override.md / AGENTS.md / CLAUDE.md` 等项目上下文文件；
- `.pi/settings.json` 中 P0 兼容矩阵列出的模型、工具和运行设置；
- `.pi/skills`、`.agents/skills` 与 prompts；
- 注册工具、生命周期/事件处理和不依赖 TUI 专属组件的扩展；
- 项目 package 资源只在精确锁定来源且安装流程可观察时启用。

P0 不在 Web 中实现完整 provider 登录和凭据编辑。没有可用模型/凭据时，Run 在调度前失败为可操作的配置错误，页面显示锁版 Pi 对应的登录/配置命令和 `doctor` 结果；用户完成配置后可新建 Run。Taskboard 是否默认继承用户全局 Pi 资源见 D-04。

Pi Project Trust 只控制项目设置、资源、包和扩展的加载，不是 sandbox；部分 context files 默认甚至不受 trust 拦截（官方 `packages/coding-agent/docs/security.md:5-37`、`docs/usage.md:119-131`）。因此 Taskboard worker 必须通过自己的 ResourceLoader 配置实现“资源关闭时不加载”，不能把 Project Trust 当作目录访问控制。

### 11.2 标准 Web 交互桥

支持：

- `confirm`：确认/拒绝；
- `select`：单项选择；
- `input`：短文本；
- `editor`：多行文本；
- notify/status：Web 提示和 Session 状态。

阻塞式请求必须持久化，Run 进入 `waiting_for_user`；浏览器断线不自动拒绝或批准。重连 snapshot 恢复待答请求；同一个 request 只接受一次响应。

不支持 widget、overlay、任意自定义 TUI component、键位或终端光标控制。扩展请求不支持能力时，Run 暂停并显示 `unsupported_extension_ui`，用户可停止；系统不得静默选择默认值。Pi SDK 可通过 `AgentSession.bindExtensions({ uiContext, mode, ... })` 注入 UI bridge（官方源码 `packages/coding-agent/src/core/agent-session.ts:2237-2260,2315-2323`），其 UI 方法类型见 `packages/coding-agent/src/core/extensions/types.ts:131-195`。

## 12. 文件与产出

### 12.1 受管目录

```text
<Documents>/Pi Taskboard/<local-date>/<slug>-<short-id>/
  work/
  outputs/
```

- Session Directory 归 Session，跨 Run 保留；
- Task Directory 归 Task，创建 Task 时分配稳定路径，首次写文件/复制/打开时才实体化；
- `work/` 是中间材料；
- `outputs/` 中的文件，或用户明确标记的 Task 文件，才是正式产出；
- 数据库、Pi JSONL、日志、凭据和 daemon 状态留在平台应用数据目录，不进入 Documents。

路径使用实体创建时的本地日期并持久化。Task/Session 改名、状态变化、时区变化或受管根修改不自动移动旧路径。

### 12.2 来源与复制

- 从 Session 创建 Task 不复制整个 Session Directory；
- 来源文件保留原归属，Task 只记录引用；
- 用户选择“复制到 Task”时创建独立副本，记录源 Session、源路径、目标路径、hash、时间和发起者；
- 后续修改不反向同步；
- 仅副本进入 Task `outputs/` 或被明确标记时才成为正式产出。

### 12.3 归档、删除与清理

- Task/Session 默认先归档，可恢复；
- 只有已归档记录可永久删除；
- 有未结束 Run、Task Execution、pending UI 或来源引用时禁止永久删除；
- Project 有任何活跃或已归档 Task 时禁止删除；目录解绑是独立动作；
- 删除业务记录默认保留受管目录；
- “清除文件”是独立选择，展示大小和引用，二次确认后移入系统回收站/废纸篓，不递归硬删除；
- P0 不按时间自动清理。

若 Task 仍引用 Session 文件，Session 只能归档，不能永久删除其 provenance 记录；用户可先把文件复制到 Task、移除引用，或保留 Session。dashi 的“先归档、后永久删除”由 `server/database.mjs:1524-1604` 和 `test/server.test.mjs:1782-1859` 验证，Pi Taskboard 将文件保留作为额外的独立动作。

在 D-05 决定前，保守规则是：有历史 Session link、Task Execution、Run 或文件 provenance 的 Task 只能归档，不能物理删除业务记录；Project 有任何 Task、Session origin/context epoch 或历史 context 引用时也只能归档。这避免 P0 在没有 tombstone/历史脱敏协议时破坏审计链。

## 13. Windows 与 macOS 支持

| 平台 | P0 承诺 |
|---|---|
| Windows 11 x64 | 正式支持；Windows 10 是否纳入由发布兼容测试结果决定 |
| macOS 13.5+ Apple silicon | 正式支持；最低版本随锁版 Node 24 的实际运行门禁复核 |
| macOS Intel | 代码路径支持；只有 CI 或真机发布门禁通过后才宣称正式，否则实验 |
| Windows ARM64 / Linux | 实验，不阻塞 P0 |

双平台必须覆盖：

- Documents 和应用数据目录通过平台 API 解析；
- Unicode、空格、长路径、大小写差异和常见 Git checkout/worktree；
- daemon 单例、端口发现、启动/停止和异常退出；
- worker 子进程树的优雅停止与强制回收；
- SQLite 迁移、备份恢复、WAL 与崩溃对账；
- SSE 断线重连、休眠/唤醒和浏览器重开；
- 安装、升级、卸载不删除用户 Task/Session 文件。

不以在 Windows 上交叉构建 macOS 包或反向构建代替真机门禁。

浏览器正式矩阵为 Windows 上当前与前一稳定版 Edge/Chrome，以及 macOS 上当前与前一主版本 Safari/Chrome；Firefox 作为兼容测试但不阻塞 P0。若系统默认浏览器不在矩阵内，启动页必须显示支持范围并允许复制受支持浏览器 URL。

## 14. 安全与信任的真实边界

P0 的目录和独立 worker 是工作上下文与故障隔离，不是强制安全边界。Pi worker、Shell、工具和已加载扩展继承启动 Taskboard 的本机用户权限；恶意代码理论上可访问该用户有权访问的其他位置。Pi 官方对此有明确说明（`packages/coding-agent/docs/security.md:31-53`）。

P0 仍实施防误操作和本机服务完整性：

- 只监听 loopback，不开放 LAN；
- 项目资源需单独明确启用；
- daemon API 使用同源校验、实例 capability 和幂等控制；
- UI 显示实际 cwd、代码上下文和资源状态；
- 破坏性文件动作二次确认并优先移入回收站；
- 日志不记录模型凭据、完整 prompt 或 extension UI 私密输入。

这些措施不得在 UI 中描述为 sandbox 或“只能访问选定目录”。强制 sandbox 与 Codex 等价权限语义明确延期。

## 15. 可机械验证的功能需求

下表中的“验收”必须实现为自动化测试，或明确列入双平台发布脚本。

| ID | 需求 | 验收标准 |
|---|---|---|
| FR-001 | 创建 Project | 给定有效主要目录，POST 成功后 snapshot 含一个 Project 和且仅一个 primary directory；重复 idempotency key 不重复创建 |
| FR-002 | 附加目录 | 同一路径规范化后不能在一个 Project 重复；移除只解绑，不删除磁盘文件 |
| FR-003 | 创建 Task | API 必须记录用户显式动作；未确认的对话建议不得产生 Task |
| FR-004 | Inbox | `projectId=null` 的 Task 只出现在 Inbox；绑定 Project 后从 Inbox 消失且历史活动保留 |
| FR-005 | 单 Project | 数据库约束阻止一个 Task 同时关联两个 Project |
| FR-006 | Task 七状态 | 非枚举值在 API 和 DB 均失败；Archive 不改变业务状态 |
| FR-007 | 人工验收 | Agent actor 写 `done` 返回 409；User actor 可 `in_review→done` 并产生验收活动 |
| FR-008 | Task Directory 懒创建 | 纯编辑 Task 后计划路径存在于 DB、磁盘不存在；首次文件动作后 `work/` 和 `outputs/` 原子可用 |
| FR-009 | 路径稳定 | 改名、换状态、改受管根后旧实体路径不变 |
| FR-010 | 目录冲突 | 计划路径被未知文件占用时停止并返回冲突，不接管、不覆盖 |
| FR-011 | 创建 Session | Session 先落 SQLite，再启动 worker；同 idempotency key 返回同一 Session |
| FR-012 | 私有 Session store | 新 Pi JSONL 只位于应用私有 session store，外部 `~/.pi/agent/sessions` 不被扫描导入 |
| FR-013 | provisional/durable | 首条 assistant message 前允许 `provisional`；文件/header 校验成功后只能单向进入 `durable` |
| FR-014 | 单 Session 单 Run | 两个并发开始请求最多一个进入 `dispatching/running`，另一个为 `queued` 或 409 |
| FR-015 | 单 Task 执行权 | 两个 Session 并发取得同一 Task，数据库只允许一个 open Task Execution |
| FR-016 | Run 先持久化 | 任意 worker IPC 前，Run、输入和 idempotency record 已在同一事务提交 |
| FR-017 | 稳定完成 | `agent_end` 或裸 `agent_settled` 均不得结束 Run；只有持有该 `runId` 的 worker 等对应 `prompt()` resolve/reject，并依据最终 assistant、扩展处理结果、错误或停止原因生成匹配 generation 的 `run_settled` 后，daemon 才可原子写终态 |
| FR-018 | Steering | 活跃 Run 中默认输入关联原 Run；worker ACK 前显示 pending，交付后产生同 Run Turn |
| FR-019 | Follow-up | “完成后再处理”立即创建独立 queued Run；当前 Run 终态后按 FIFO 一次启动一个 |
| FR-020 | 队列编辑撤回 | queued Run 可编辑且 revision 增加；取消后永不发送；已 dispatching 后拒绝编辑 |
| FR-021 | 停止 | 停止只改变当前 Run；Session、Task Execution、历史、文件和后续队列仍存在 |
| FR-022 | 重试 | 每次重试生成新 Run ID，保留 `retryOfRunId`，旧 Run 不变 |
| FR-023 | 未知结果 | 在 dispatch ACK 丢失或运行中 worker 被杀时，不自动重放；Run 进入 `recovery_required` |
| FR-024 | 页面刷新 | 任意运行阶段刷新后，GET snapshot 恢复当前 revision、Run、队列、UI request 和未读状态 |
| FR-025 | SSE 重连 | SSE 丢事件/断线后，客户端依据 revision 拉 snapshot；最终状态与 SQLite 一致 |
| FR-026 | daemon 重启 | 遗留非终态 Run 对账后无第二次 prompt 发送；不确定项进入恢复列表 |
| FR-027 | worker 隔离 | 杀死 Session A worker 不终止 daemon、Session B worker 或浏览器连接 |
| FR-028 | 全局并发 | 默认同时最多 3 个 worker；第 4 个 Run 为 queued；释放槽位后 FIFO 启动 |
| FR-029 | 代码上下文 | Project 目录被重映射后旧 Task 新 Run 返回 context-invalid，不能自动用新目录 |
| FR-030 | Run snapshot | Project 配置在 Run 开始后改变，不影响该 Run 已保存 snapshot |
| FR-031 | 接手 | 无活跃 Run 时 handoff 事务关闭旧 execution 并创建新 execution；任一约束失败则全部回滚 |
| FR-032 | 来源文件 | 创建 Task 不复制 Session Directory；显式复制生成独立文件和 provenance |
| FR-033 | 正式产出 | 仅 Task `outputs/` 或显式标记文件出现在产出列表；Session 来源文件默认不出现 |
| FR-034 | 项目资源启用 | 未确认时 worker 不加载受保护资源；确认后仅新 generation 加载并显示清单 |
| FR-035 | Extension UI | confirm/select/input/editor 断线后仍可恢复；相同 request 的第二次响应返回 409 |
| FR-036 | 不支持 UI | widget/overlay 请求不会自动确认；Run 显示 unsupported 并允许停止 |
| FR-037 | 归档删除 | 活跃对象不能永久删除；未归档对象不能永久删除；D-05 未决前，有 Session/Run/provenance 历史的 Task 或被引用的 Session 删除失败 |
| FR-038 | 文件清除 | 永久删除记录不删除目录；用户另选清除时进入系统回收站/废纸篓 |
| FR-039 | 双平台路径 | Windows/macOS 路径 fixture 与真机测试覆盖 Unicode、空格、长路径、Git worktree |
| FR-040 | 诊断 | `doctor` 能报告版本、路径、数据库迁移、daemon owner、worker、Pi SDK 和脱敏日志位置 |

## 16. 非功能要求与发布指标

- **一致性**：SQLite 是 Project/Task/Session/Run/关系/队列的权威事实源；Pi JSONL 是对话内容权威记录。任何双源差异必须可诊断，不能静默猜测。
- **可靠性**：所有有副作用的 HTTP 命令支持 idempotency key 或 expected revision；worker 事件按 generation/sequence 去重。
- **恢复时间**：普通页面重连 2 秒内得到 snapshot；daemon 启动对账 10 秒内给出进度或明确长任务状态。
- **性能**：1 万 Task、1 千 Session、10 万活动记录下，看板和单 Session snapshot 的 P95 本机响应小于 300 ms（不含模型时间）。
- **资源**：默认 3 个活跃 worker；空闲 worker 可回收但 Session 不丢失。
- **可诊断性**：每个请求、Run、worker generation 有 correlation ID；日志结构化、滚动、脱敏。
- **可迁移性**：schema 迁移单向、有备份、有失败回滚/恢复说明；旧版本不得打开更高 schema 后继续写。
- **可访问性**：关键状态不只靠颜色；键盘可完成发送、停止、回答扩展 UI 和验收。

## 17. 仍待用户决策

以下事项不会被本文隐藏为“实现细节”：

### D-01：P0 安装载体

- **推荐**：先发布带锁版 Node runtime 的独立 CLI bundle；`pi-taskboard start` 启动 daemon 并打开系统浏览器，用户不需要预装正确 Node/Pi。Windows 与 macOS 分别构建、签名策略先按 CLI 产物处理。
- **备选**：首版只发 npm 包，要求用户自行安装兼容 Node。
- **影响**：前者发布流水线更重但行为可复现；后者开发更快，却会把 Node 版本、原生依赖和 PATH 问题暴露给用户。
- **阻塞范围**：不阻塞领域、API 和 worker 开发；在 P0 安装/升级门禁实现前必须确定。

### D-02：Windows 10 是否属于正式支持

- **推荐**：P0 文案先承诺 Windows 11 x64；若 Windows 10 x64 真机完整门禁通过，再纳入正式支持。
- **影响**：不改变架构，但影响平台测试设备、支持声明和发布成本。
- **阻塞范围**：发布声明前确定。

### D-03：macOS Intel 是否与首发同步正式支持

- **推荐**：有 Intel 真机或等价发布门禁才正式支持，否则明确实验；不得用 Apple silicon 构建成功替代。
- **影响**：影响构建产物、测试设备和支持承诺，不影响核心领域开发。
- **阻塞范围**：首发候选版前确定。

### D-04：用户全局 Pi 资源的继承范围

- **推荐**：Taskboard 使用独立 runtime profile，只读取用户现有 Pi `auth.json` 与 `models.json` 作为凭据/模型来源；不隐式加载用户全局 extensions、skills、prompts 和 settings。兼容资源以后由 Taskboard 设置页显式启用。
- **备选**：直接使用完整 `~/.pi/agent`，自动继承所有全局配置和资源。
- **影响**：推荐方案更可复现，避免不兼容 TUI 扩展进入每个 Web worker，但与 Pi CLI 的全局自定义不会天然一致；备选兼容感更强，却会扩大 P0 UI bridge、版本漂移和并发资源加载范围。
- **阻塞范围**：Pi worker composition root 和项目资源实现前必须确定。

### D-05：执行过的 Task 是否允许在 P0 永久删除

- **推荐**：P0 只允许永久删除从未执行、无 Session/Run/文件引用的已归档 Task；有历史的 Task 只能归档。后续用 tombstone 与可验证的数据擦除协议支持完整删除。
- **备选**：P0 即实现级联删除，同时把 Run/Session 所需的最小历史快照和保留目录迁移到 tombstone。
- **影响**：推荐方案最少破坏 provenance，但用户无法立即彻底删除已执行 Task 的元数据；备选满足删除预期，却显著增加外键、审计、文件保留和隐私语义。
- **阻塞范围**：永久删除 API 与首版 schema 冻结前必须确定。

若独立审查发现新的高影响分叉，应追加到本节，不得由实现者默选。

## 18. 决策与证据追踪

| 设计主题 | 决策来源 |
|---|---|
| 双入口、探索转 Task | ADR-0001、ADR-0002、ADR-0009 |
| dashi 语义基准、Web P0 | ADR-0003、ADR-0004 |
| 独立 worker、Session Directory | ADR-0005、ADR-0006 |
| Project/Task/Session 模型 | ADR-0007～ADR-0012 |
| 单执行焦点、Run、队列 | ADR-0013～ADR-0015 |
| 文件、Task Directory、Documents | ADR-0016～ADR-0018 |
| 安全边界延期、Session 所有权 | ADR-0019、ADR-0020 |
| 代码上下文、项目资源 | ADR-0021、ADR-0022 |
| 双平台、技术基线 | ADR-0023、ADR-0024 |
| 状态、验收、恢复、删除、并发 | `docs/grill/recommended-defaults.md:11-54` |

关键外部事实基线：

- Pi 0.84.1 SDK API：`C:\Users\lzk\AppData\Local\Temp\pi-taskboard-review\pi-0.84.1\packages\coding-agent\docs\sdk.md:66-167`。
- Pi Session 持久化：同仓库 `packages\coding-agent\src\core\session-manager.ts:930-1030,1514-1549`。
- Pi extension UI 注入：同仓库 `packages\coding-agent\src\core\agent-session.ts:2237-2260,2315-2323`。
- Pi Project Trust 与 sandbox 边界：同仓库 `packages\coding-agent\docs\security.md:5-53`。
- dashi Task 状态与验收：`E:\File\self\github\dashi-taskboard\shared\domain.mjs:1-9`、`skills\manage-taskboard\SKILL.md:14-19`。
- dashi Run/并发/恢复：`server\database.mjs:446-499,1176-1201`、`test\ai-chat-runner.test.mjs:273-300`。
- dashi SSE snapshot 模式：`server\app.mjs:1898-1924`、`web\src\components\AiChat.tsx:1168-1250`、`test\ai-chat-server.test.mjs:341-374`。

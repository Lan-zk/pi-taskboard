# Pi Taskboard 产品设计

| 项目 | 值 |
|---|---|
| 文档状态 | 独立审查后修订；待第二次隔离复审 |
| 版本 | 1.1-draft |
| 日期 | 2026-08-11 |
| 产品形态 | 本机 Web-first，未来可封装桌面端 |
| 决策基线 | `docs/grill/` 中已接受的 ADR-0001～ADR-0024 与 `recommended-defaults.md` |
| 技术基线 | Pi SDK `@earendil-works/pi-coding-agent@0.84.1`，官方提交 `53fa77ccd8a279eb87e92294ef3687b03ff80112` |
| 证据快照 | `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112` (`v0.84.1`)；`refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b`；`refer/pi-web@a82cd54262e551e1153742938fd04a874a2a419d` |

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

dashi 的这些语义在固定快照中可见：七种 Task 状态由 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b/server/database.mjs:349-385` 约束，Agent 交付和人工验收规则位于 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b/skills/manage-taskboard/SKILL.md:14-19`，会话、Run、Event 分层及单会话单 Run 约束位于 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b/server/database.mjs:446-499`，跨会话并发由 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b/test/ai-chat-runner.test.mjs:273-300` 验证。

Pi Taskboard 不照搬 dashi 的 Codex CLI、Codex sandbox、`codex://` 导航、macOS Tauri launcher 或 Unix 进程组实现。Pi 没有内置 sandbox，且 Session、SDK、扩展和 UI 生命周期不同；这些差异必须由本产品自己的 daemon、worker、状态机和 Web 交互桥补齐。

### 1.1 dashi 哲学到 Pi 产品合同

| dashi 的设计哲学 | Pi Taskboard 合同 | 正式章节/FR |
|---|---|---|
| 以 Task 为中心，而不是以聊天线程为中心 | Task 保留七状态、执行焦点和人工验收；Session/Run 是可追溯的执行事实 | §6；FR-006、FR-015、FR-056 |
| 显式 claim → delivered → `in_review` → 用户 `done` | `begin-execution` 原子取得 Task Execution；只有成功 Run 的 `report_task_outcome(delivered)` 才送审，`done` 只由用户确认 | §6.2–6.3、§8；FR-007、FR-041 |
| 状态与排序是服务端事实 | 每个看板列保存 rank 与 board revision，移动使用 expected revision/CAS | §3.1、§10；FR-049 |
| 任务反馈独立于对话 | 用户/Agent 追加 Task feedback，Run snapshot 冻结 feedback revision，不混入 Pi transcript | §6.3；FR-050 |
| 文件归属和 provenance 可追溯 | daemon upload/copy 与 Taskboard 可包装的 path-aware file tools 产生可验证 receipt；opaque shell/custom tool 与 bounded scan 只产生 unowned observation；Agent 可用 `register_run_file(path, expectedHash, class)` 登记 allocation 内观察，但正式 output 仍需 mark-output 或有效 outcome evidence | §12.2–12.4；FR-032、FR-033、FR-051 |
| 业务变化可审计、技术事件受限 | 状态、交付、验收、恢复与文件 provenance 写 activity；run event 仅存有上限的技术摘要 | §6、§9、§15；FR-059 |
| 保留产品哲学，不复制实现 | 不照搬 Codex CLI/sandbox/thread resume/事件模型；Pi SDK 能力由 Taskboard daemon、worker 和 Web bridge 重新形成同等可审计合同 | §1、§3.3、§7、§11；FR-017、FR-023、FR-035 |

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
- Inbox 与 Project 看板，Task 七状态、持久排序、创建、编辑、反馈、归档、恢复和受 D-05 约束的永久删除；
- 浏览器中创建、打开、恢复 Taskboard-owned Pi Session；
- 实时显示模型回复、工具调用、工具结果、错误、等待用户交互和稳定完成；
- 会话优先与任务优先两条完整流程；
- 来源关系、执行关系、Session 接力和人工接手；
- 每个顶层用户请求一个 Run，支持停止、重试、恢复处理、steering 与 FIFO follow-up；
- Task 精确代码上下文、每 Run 不可变执行快照和上下文失效拦截；
- Session Directory、Task Directory、`work/`、`outputs/`、来源文件复制和产出清单；
- Task 文件上传、列表、受控预览、下载和在系统文件管理器中显示；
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
| Execution Context Snapshot | 创建 `queued` Run 的同一事务中冻结的判别联合：Project Task 使用 `project_context`；Inbox Task 使用 `task_directory_only`；尚未执行 Task 的探索 Run 使用 `session_context`。`session_context` 有两种合法形态：选 Project 时冻结 `projectId`、实际 cwd、resource fingerprint、`projectAccess=true`，不需要 Task context/task directory；不选 Project 时 `projectId=null`、使用 Session Directory、`projectAccess=false`。三者都冻结实际目录、资源、模型与思考级别，且不得在调度时隐式补 Project |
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
Run     1 ── 1 ExecutionContextSnapshot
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
- 资源状态：`disabled / pending_confirmation / enabled / reload_pending / load_error`；
- 归档状态与目录解绑记录。

`disabled / pending_confirmation / enabled` 是持久化的用户授权状态；`load_error` 是一次已授权加载失败后的持久化诊断结果。`reload_pending` 不是新的授权，也不是“扫描到变化就拥有资源”：它是由持久化的 resource-reload hold 与当前权威 fingerprint 推导出的运行状态。hold 至少保存 Project、旧/新 fingerprint、观察来源、阻塞 generation 和创建时间，直到新 generation 在安全点完成重载，或用户明确禁用/重新确认资源后，才在同一事务中解除。daemon 重启时先读取 hold，再重算 fingerprint：任何未解决 hold 都继续投影为 `reload_pending`，即使当前 fingerprint 暂时匹配；若没有 hold 但重算发现失配，则先持久化 hold 再投影。不得因重启自动清除、授权或加载旧 worker。

资源快照与 Run admission 必须保持不可变边界。创建 `queued` Run 时，在同一事务中冻结资源 fingerprint **F1**；F1 属于该 Run 的 immutable snapshot，排队期间和 dispatch 前都不得静默改写。dispatch admission 必须重新读取权威 fingerprint **F2**：若 F2 与 F1 不一致，旧 Run 在任何 worker IPC 或 dispatch 之前以 `failed`/`RESOURCE_SNAPSHOT_STALE` 终止；不得把旧 Run 改写为 F2，也不得让它以 F2 执行。用户只能显式重试或创建新的 Run；新 Run 在 admission 前重新取得并冻结 F2（或当时的最新 fingerprint）。

Project Directory 是工作上下文，不是安全边界。P0 只支持普通本地磁盘；UNC、网络盘、复杂 reparse/symlink 边界和逐目录大小写模式必须拒绝并解释原因。

### 5.2 Task 代码上下文

Project Task 创建时固定一个可版本化的代码上下文：

- Project ID；
- 解析后的主要目录；
- 显式附加目录；
- 若为 Git 仓库：repository identity、HEAD/branch、已有 worktree identity；
- 创建时间与验证结果。

Task 改名、换状态或 Project 后续改目录不修改已有上下文。每个 queued Run 必须在创建 queued 记录的同一事务中基于 Task 当前绑定版本生成不可变 snapshot；以下任一事实失效时禁止新 Run：

- 主要目录不存在或解析到不同真实位置；
- Git repository identity 或 worktree identity 不匹配；
- 必需附加目录缺失；
- Task 已移动 Project 但尚未显式重绑。

用户必须通过“重新绑定上下文”查看差异并确认新版本；系统不得回退到 Project 当前主目录。P0 只消费现有 checkout/worktree，不创建或删除 worktree。

Inbox Task 可以在不绑定 Project 的情况下正式执行，但只能生成自身材料与产出。其 execution snapshot 使用：

```text
kind = task_directory_only
taskDirectory = <已分配且已验证的 Task Directory>
sessionDirectory = <该 Session 的受管目录>
attachedFileIds = <创建 Run 时显式选择的文件>
projectAccess = false
```

此模式的 `projectId/contextVersionId` 为空，但 snapshot 本身不能为空。代码目录、Project 资源或 Git 工具在该模式下返回确定性 `PROJECT_CONTEXT_REQUIRED`；不得创建伪 Project、使用 daemon cwd 或猜测最近目录。Inbox Task 只有在用户显式选择 Project 并完成代码上下文绑定后，后续 Run 才能使用 `project_context`。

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

user actor 的状态迁移冻结如下；`=` 为幂等 no-op，`A` 为允许，`Q` 表示必须先清空 active/queued Run、未观测 steering 与 pending UI，否则返回 409 `EXECUTION_QUEUE_NOT_EMPTY`，`X` 为 409 `TASK_TRANSITION_FORBIDDEN`：

| from \ to | backlog | todo | in_progress | in_review | blocked | done | canceled |
|---|---:|---:|---:|---:|---:|---:|---:|
| backlog | = | A | A | X | A | X | A |
| todo | A | = | A | X | A | X | A |
| in_progress | X | X | = | X | Q | X | Q |
| in_review | X | X | Q | = | Q | Q | Q |
| blocked | Q | Q | A | X | = | X | Q |
| done | X | X | Q | X | X | = | X |
| canceled | X | X | Q | X | X | X | = |

Agent actor 的通用 7×7 迁移全部禁止，并统一返回 HTTP 403 `AGENT_TASK_TRANSITION_FORBIDDEN`（包括同状态写入）；`report_task_outcome(delivered)` 是由 daemon 校验后执行 `in_progress → in_review` 的唯一例外。用户强制完成使用独立命令、必填 reason 且满足 Q，不扩张通用矩阵。`blocked → backlog/todo` 满足 Q 后关闭 open Execution；进入 `blocked` 时保留 Execution，但 scheduler 暂停，直至用户回到 `in_progress`。

### 6.3 Agent 交付与 Task 反馈协议

Pi 的 `prompt()` 正常结束只代表本次输入处理已经结束，不代表 Task 已交付。Taskboard 向受管 Agent 暴露宿主工具：

```ts
report_task_outcome({
  runId,
  outcome: "progress" | "delivered" | "blocked",
  summary,
  evidenceFileIds?: string[]
})
```

- 工具调用只记录当前 Run 的业务意图，不在 worker 内直接改 Task；
- `progress` 追加 Task 反馈和活动，不改变 Task 状态；
- `blocked` 追加原因并提醒用户，由用户确认后才能把 Task 移到 `blocked`；
- `delivered` 只有在同一 Run 已知成功结算，且 daemon 原子校验 Task Execution、actor、`runId`、Session、worker generation/lease 和 recovery hold 后，才执行 `in_progress → in_review`；
- 没有 `delivered` 意图的普通 `completed`、解释性回答、澄清或 extension-only command 都不改变 Task；
- Run 失败、停止或进入 `recovery_required` 时，未提交的 `delivered` 意图作废并保留审计记录。

Task 详情提供独立于聊天 transcript 的反馈时间线。用户与 Agent 可追加反馈；编辑或删除历史反馈不进入 P0，纠正通过追加新记录完成。每次 Agent 正式执行前，snapshot 必须包含 Task 说明、验收标准和截至该 Run 创建时的反馈版本。

dashi 当前主要通过 skill 与 UI 表达人工验收，但后端允许任意合法状态跳转（`refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b/server/app.mjs:602-640`、`refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b/server/database.mjs:1477-1516`）。Pi Taskboard 把这条产品语义提升为服务端可机械执行规则。

## 7. Session、Run 与执行焦点

### 7.1 Session 所有权

P0 只管理 Taskboard 自己创建的 Pi Session：

- Pi JSONL 存入 Taskboard 私有 session store；
- SQLite 保存精确 Pi session ID、JSONL 路径、cwd、持久化状态和 runtime generation；
- 活跃时只有该 Session 的 worker 写 Pi JSONL；
- 不扫描 `~/.pi/agent/sessions` 推断业务状态；
- 外部 Pi CLI/TUI Session 不自动出现，也不被接管。

Pi `SessionManager.create(cwd, sessionDir, { id })` 和 `open(path, sessionDir, cwdOverride)` 支持指定私有存储与精确恢复（固定快照 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112`，`v0.84.1`，`refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/src/core/session-manager.ts:918-955,1015-1042,1514-1550`）。新 session 会先分配 ID/路径，但文件可能到首条 assistant message 才创建，因此 UI 必须区分 `provisional` 与 `durable`。

worker crash recovery 必须先按 JSONL 耐久性分支，不能把缺文件的 provisional session 当作普通文件恢复：

- **durable JSONL**：SQLite 保存的 exact path 存在且通过 session header、checkpoint、prefix/leaf identity 和 Pi ID 校验时，只能 `open(exactPath, privateSessionDir, cwdOverride)`，取得该 Session 的新 generation/lease；不得创建新 Session、改写 ID 或按目录扫描另找文件。对账失败或文件被截断/分叉时保留 `recovery_required`，不猜测内容。
- **provisional create-with-id**：exact path 不存在或是零字节，且 SQLite 没有任何 durable JSONL entry 时，禁止 `open()`（Pi 会生成新 ID）；必须 `create(cwd, privateSessionDir, { id: persistedPiSessionId })`，再原子更新新生成的 planned path。路径可以变化，持久 Pi session ID 不得变化；在首个可持久化 assistant/header 证据出现前仍标为 `provisional`。有非空但非法内容时走 `recovery_required`，不能降级为 create-with-id。

### 7.2 Run 状态

| 状态 | 含义 | 允许后继 |
|---|---|---|
| `queued` | 已持久化，等待 Session/worker/前序 Run | `dispatching / failed / canceled` |
| `dispatching` | 已选择 worker，等待该 generation 明确 ACK | `running / interrupted / recovery_required` |
| `running` | worker 已接受，Pi 正在处理 | `waiting_for_user / completed / failed / interrupted / recovery_required` |
| `waiting_for_user` | 扩展阻塞等待 Web UI 回答，仍占用当前 Run | `running / failed / interrupted / recovery_required` |
| `completed` | 对应 `prompt()` 已结束，结果可证明成功且未报告失败 | 终态 |
| `failed` | 已知执行失败，错误已持久化 | 终态 |
| `interrupted` | 已知被用户停止或在可证明未完成的边界终止 | 终态 |
| `recovery_required` | ACK、工具副作用或最终结果不确定，必须由用户处置 | 终态 |
| `canceled` | queued Run 在执行前被撤回 | 终态 |

`agent_end` 不是 Run 稳定终点，因为其后仍可能发生 retry、compaction 或 continuation。`agent_settled` 只说明一次普通 Pi agent cycle 回到 idle：事件本身没有 Taskboard `runId`，也不携带成功/失败结果；扩展命令或 input handler 完全处理输入时还可能不启动 agent cycle。worker 必须独占当前 Run 调用并等待该次 `session.prompt()` Promise 结束；它结合订阅期间累计的 assistant 终态、错误、停止原因或“输入已由扩展处理”结果，才向 daemon 发出带 `runId` 的规范化 `run_settled`。普通 agent 路径在 `_runAgentPrompt()` 的 `finally` 中先发 `agent_settled`，随后 `prompt()` 才 resolve/reject；而扩展命令可提前返回（固定快照 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112` 的 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/src/core/agent-session.ts:1063-1075,1116-1273`），settled 发射实现见同文件 `:596-604`。

### 7.3 执行焦点生命周期

Task Execution 在 Session 首次正式开始 Task 时原子取得，并跨连续 Run 保持，直到以下任一显式边界：

- 用户结束 Task 执行；
- 用户验收 `done` 或将 Task 取消；
- 用户把执行权接手到另一 Session；
- Session 要开始另一个 Task；
- Task 要移动 Project 或重绑代码上下文。

停止、失败、浏览器断线和单个 Run 完成不自动释放焦点；queued follow-up 继续属于当前焦点。若用户要换 Task，UI 必须先说明旧焦点如何结束或接手。

关闭、接手或改变执行焦点时使用同一事务规则：只要旧 Execution 仍有 active Run、queued Run、`persisted/dispatching/accepted_by_pi` 且未观测的 steering 或 pending UI request，`handoff / done / cancel / switch-task / project-move / context-rebind` 均返回 `EXECUTION_QUEUE_NOT_EMPTY`。用户必须先停止或等待 active Run，并显式取消所有 queued Run 与未交付 steering；系统不得把旧 Run 改挂到新 Execution，也不得静默迁移队列。完成清理后，daemon 才能在事务中关闭旧 Execution，并按目标动作创建新 Execution、关闭 Task 或更新上下文。

### 7.4 消息投递

Session 空闲时发送顶层消息，立即创建新 Run。

Session 有活跃 Run 时：

- 默认“补充当前要求”：消息先持久化，关联当前 Run，状态为 `persisted`；到 Pi 安全点后调用 SDK `steer()`，交付后成为同一 Run 的后续 Turn；
- 用户选择“完成后再处理”：立即创建 `queued` 的后续 Run；
- 多条消息 FIFO；仍是 DB-only、尚未 dispatch 的 steering 可撤回并恢复为草稿；已 dispatch/ACK 的 steering 按 abort+clearQueue 对账规则处理；尚未执行的 follow-up Run 可编辑或取消；
- P0 不提供拖拽重排。

steering 的可观察状态固定为 `persisted → dispatching → accepted_by_pi → observed_as_turn`。尚未尝试向 worker/Pi dispatch、仍是 DB-only 的 `persisted` steering 可以直接进入 `canceled`；这只把 steering 的文本退回 UI 草稿，当前 Run 继续运行，不得借撤回改变 Run。Pi 0.84.1 没有按 Taskboard message ID 删除队列的能力，因此 P0 每次最多向 Pi 提交一条 steering。进入 `dispatching`、`accepted_by_pi` 或 ACK/Turn 边界不确定后，撤回不再是 DB-only：Session worker 必须在串行控制通道依次执行 `abort()`、`clearQueue()` 并逐条对账。若能证明边界，当前 Run 以 `interrupted` 终止；若不能证明是否已成为 Turn 或产生副作用，当前 Run 进入 `recovery_required`。撤回操作只把可编辑文本退回 UI 草稿，永远不把同一 Run 恢复、续跑或重新派发；已进入 `observed_as_turn` 的消息不再伪装成未发送。

为保持一个顶层输入一个 Run 的边界，P0 不把 Taskboard follow-up 直接塞进 Pi 原生 `followUp()` 队列。worker 等当前自己持有的 `session.prompt()` Promise 结束并完成 `run_settled` 交付后，daemon 才调度下一个 Run。Pi SDK 的 `steer()`、`followUp()`、`subscribe()`、`abort()` 和 `dispose()` 均存在（固定快照 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112` (`v0.84.1`) 的 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/docs/sdk.md:66-114,220-234`），这里是有意选择更可审计的上层 Run 边界。

## 8. 两类完整用户流程

### 8.1 会话优先：先探索，再形成 Task

1. 用户在首页选择“开始对话”，可选 Project；不选时系统分配 Session Directory。
2. daemon 创建 Session 记录和 `provisional` Pi session，启动或排队 worker。
3. 用户输入首条消息；daemon 在创建 `queued` Run 的同一事务中冻结 `session_context`：选 Project 时记录 `projectId`、实际 cwd、资源 fingerprint、`projectAccess=true`；不选 Project 时记录 `projectId=null`、Session Directory、`projectAccess=false`；再调度给 worker。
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
10. Agent 在成功 Run 中显式报告 `delivered` 且 daemon 校验通过后，Task 才进入 `in_review`；用户查看差异、产出和执行记录：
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
8. 成功 Run 中的显式 `delivered` 交付进入 `in_review`；普通 Run 完成仍留在 `in_progress`。用户随后验收、返工、接手或取消。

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
- daemon 重启同时恢复每个 Project 的 resource-reload hold：对账会重算权威 fingerprint，并把持久化 hold 投影为 `reload_pending`；只在新 generation 完成授权资源重载并提交新的 fingerprint/checkpoint 后，才清除 hold。重启本身既不复用旧 worker，也不把 `reload_pending`、`load_error` 或待确认资源静默变成 `enabled`。
- 遗留 `dispatching/running/waiting_for_user` 若无持久终态证据，进入 `recovery_required`；不得自动重新发送输入。
- queued Run 保留，但再次调度前重新校验执行焦点、上下文和资源快照；若该 Run 的 F1 与 admission 时权威 F2 不一致，必须在 dispatch 前失败为 `RESOURCE_SNAPSHOT_STALE`，不得重写 snapshot 或以 F2 静默执行。
- 任一 Run 进入 `recovery_required` 时，对所属 Session 与 open Task Execution 建立 durable `recovery_hold`；hold 未解决前，后续 queued Run 只能浏览、编辑或取消，scheduler 不得派发。
- “解决恢复”必须在一个事务中选择 `keep_queue` 或 `cancel_queue`，或先选择 `inspection_run`。inspection 选择只把 hold 置为 `inspecting`，不释放 hold；只有这条带优先级的 inspection Run 可以绕过 hold，原有 FIFO queued Run 继续停放。inspection Run 进入终态后，hold 仍需用户明确选择 `keep_queue`（重新开放并重新校验队列）或 `cancel_queue`（取消停放队列）才能解除；只写说明文本不能解除 hold。
- worker 崩溃不删除 Session；下一次用户动作按 7.1 的 durable JSONL `open(exactPath)` 或 provisional `create({ id })` 分支恢复新 generation，不能因缺少 JSONL 就生成新的 Pi session ID。

dashi 同样把重启语义定义为“旧 Run 中断、会话 continuation 保留、下一次创建新 Run”，而不是自动续跑（固定快照 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b` 的 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:server/database.mjs:1176-1201`、`refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:test/ai-chat-database.test.mjs:85-115`）。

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

Session Workspace 是全局能力，不应因用户离开某个 Project 页面而卸载。dashi 也把 AI 面板挂在全局 App 层（`refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:web/src/App.tsx:2946-2952`），并对后台运行会话维护未读状态（`refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:web/src/components/AiChat.tsx:1147-1273`）。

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

Pi Project Trust 只控制项目设置、资源、包和扩展的加载，不是 sandbox；部分 context files 默认甚至不受 trust 拦截（固定快照 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112` (`v0.84.1`) 的 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/docs/security.md:5-37`、`refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/docs/usage.md:119-131`）。因此 Taskboard worker 必须通过自己的 ResourceLoader 配置实现“资源关闭时不加载”，不能把 Project Trust 当作目录访问控制。

### 11.2 标准 Web 交互桥

支持：

- `confirm`：确认/拒绝；
- `select`：单项选择；
- `input`：短文本；
- `editor`：多行文本；
- notify/status：Web 提示和 Session 状态。

阻塞式请求必须持久化并带生命周期 scope：`runtime_start / run / runtime_shutdown`。三种 scope 都提供显式 Cancel：`run` scope 使 Run 进入 `waiting_for_user`；启动期请求使 runtime 进入 `starting_waiting_ui`，其 `runId` 为空；关闭期请求属于正在退出的 runtime，`runId` 同样为空。浏览器断线不自动拒绝或批准。重连 snapshot 恢复待答请求；同一个 request 的回答或取消只接受一次。

dialog 的 timeout、`AbortSignal`、用户 stop、显式 Cancel、worker channel close 和 daemon shutdown 必须原子收敛到 `timed_out / canceled / orphaned` 之一，并且只能 resolve 一次。runtime scope 的 stop/cancel 直接结束该 runtime 生命周期，不伪造或补建一个 Run；run scope 的 stop/cancel 结束等待中的 Run，边界不明时按恢复规则进入 `recovery_required`。不支持的交互不能靠 timeout 或断线隐式批准。

不支持 widget、overlay、任意自定义 TUI component、键位或终端光标控制。扩展请求不支持能力时，必须持久化为可刷新查看的 `unsupported_extension_ui`，永不自动确认。`run` scope 的 Run 保持 `waiting_for_user` 并显示 unsupported reason，只有用户显式取消该请求或停止/取消 Run 才能退出等待；不得用默认值继续，也不得让同一 Run 假装恢复。`runtime_start`/`runtime_shutdown` scope 没有 Run 可等待或结束，用户只能显式取消请求或停止 runtime，系统据此结束/标记 runtime，不得把生命周期请求挂到伪造的 Run。Pi SDK 可通过 `AgentSession.bindExtensions({ uiContext, mode, ... })` 注入 UI bridge（固定快照 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112` (`v0.84.1`) 的 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/src/core/agent-session.ts:2237-2260,2315-2323`），其 UI 方法类型见 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/src/core/extensions/types.ts:131-195`。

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

### 12.3 文件所有权与变更对账

文件事实必须区分“看见了什么”和“业务上归谁”：

- `business ownership` 由 daemon 的显式 upload/copy、或 allocation 内经 daemon 重算 hash 的显式 Agent 登记/既有 owner 记录建立；`provenance` 记录 owner、source、actor、Run、worker generation、操作类型、时间和 before/after hash。Task/Session allocation 本身只限定允许观察范围，不自动授予 ownership；
- `discovered` 只表示扫描或对账观察到路径、指纹或变化，永远不自动建立 owner、Task 关联或正式产出；
- 未能和 daemon intent、有效 Run/tool receipt、allocation 及 hash 对上的变化记为 `external_edit`，可供用户查看和显式导入，但不改变业务 ownership/provenance；扫描结果不得因为位于 `work/` 或 `outputs/` 就被视为拥有。

两条写入路径都必须闭环：

1. **daemon upload/copy**：服务端只接受 owner/file ID 和受控目标 class，先验证 allocation 与源引用，再执行 temp + fsync + rename；文件落盘成功后，在同一事务写 `file_object` 与 provenance。任一步失败不得留下“已拥有”的半成品记录。
2. **Pi 工具或 shell 直接写、改、删**：只有 Taskboard 可包装的 path-aware file tools 才能在每次工具返回后提交带 `runId`、generation、canonical path、操作类型和 before/after fingerprint 的可验证 receipt。opaque shell/custom tool 的结果或 path hint 不能证明所有写入；post-tool 与 post-Run reconciliation 仅在当前 Run snapshot allowlist 内做 bounded scan，并把无法归因的变化记录为 unowned `discovered`/`external_edit`。allowlist 外只写脱敏 diagnostic，不登记 file/provenance。

Agent 可调用宿主工具 `register_run_file(path, expectedHash, class)` 显式登记 allocation 内 observation。daemon 必须重新 canonicalize、检查 allocation 并重算 hash；通过后写 `agent_registered` provenance，证明的是登记/归属和当时内容，不声称该 Agent 创建了文件。正式 output 仍必须经过 `mark-output` 或有效 outcome evidence；删除只有在 path-aware receipt 或现有 owner 记录可验证时才写 tombstone。worker 在 receipt 前崩溃、opaque shell 未登记或路径不在 allocation 内时，不能从扫描反推 owner。

已有业务文件即使被外部编辑仍保留原 owner，但该次未归因变化单独记为 `external_edit`；用户必须通过显式 import/mark 或 daemon copy 才能把一个 discovered 文件纳入业务 provenance。reconciliation 不得静默把 Session 来源文件变成 Task 产出。

### 12.4 浏览器文件闭环

- Browser 只能使用 Task/Session owner ID 与 `fileId` 上传、列表、预览、下载或 reveal；不接受任意绝对路径读取参数；
- 上传采用 multipart、大小/数量/MIME/文件名上限，并写入 owner 的 `work/` 或显式允许的 `outputs/`；temp + fsync + rename 成功后再写 provenance；
- 文本、图片等受控 MIME 可 inline；HTML、SVG、脚本或未知类型强制 attachment；所有响应设置 `nosniff`，inline 响应使用隔离 CSP；
- reveal 只对数据库已登记、仍位于 owner allocation 内且身份重新校验成功的文件调用系统文件管理器；
- Markdown 禁止 raw HTML，链接只允许 `http/https/mailto` 与受控内部路由，外链使用 `noopener noreferrer`。

### 12.5 归档、删除与清理

- Task/Session 默认先归档，可恢复；
- 只有 D-05 最终授权的对象/条件且已归档时才可永久删除；D-05 未决前，执行过的 Task 或有历史引用的对象不进入永久删除实现承诺；
- 有未结束 Run、Task Execution、pending UI 或来源引用时禁止永久删除；
- Project 有任何活跃或已归档 Task 时禁止删除；目录解绑是独立动作；
- 删除业务记录默认保留受管目录；
- “清除文件”是独立选择，展示大小和引用，二次确认后移入系统回收站/废纸篓，不递归硬删除；
- P0 不按时间自动清理。

若 Task 仍引用 Session 文件，Session 只能归档，不能永久删除其 provenance 记录；用户可先把文件复制到 Task、移除引用，或保留 Session。dashi 的“先归档、后永久删除”由固定快照 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b` 的 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:server/database.mjs:1524-1604` 和 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:test/server.test.mjs:1782-1859` 验证，Pi Taskboard 将文件保留作为额外的独立动作。

在 D-05 决定前，保守规则是：有历史 Session link、Task Execution、Run 或文件 provenance 的 Task 只能归档，不能物理删除业务记录；Project 有任何 Task、Session origin/context epoch 或历史 context 引用时也只能归档。这避免 P0 在没有 tombstone/历史脱敏协议时破坏审计链。

## 13. Windows 与 macOS 支持

| 平台 | P0 承诺 |
|---|---|
| Windows x64 | 正式支持范围待 D-02：推荐先承诺 Windows 11；Windows 10 只有完整真机门禁通过并经用户确认后纳入 |
| macOS Apple silicon | 正式支持；最低 macOS 版本由锁版 Node/Pi/浏览器真机门禁形成发布证据后冻结，当前不猜测 `13.5+` |
| macOS Intel | 代码路径支持；只有 CI 或真机发布门禁通过后才宣称正式，否则实验 |
| Windows ARM64 / Linux | 实验，不阻塞 P0 |

双平台必须覆盖：

- Documents 和应用数据目录通过平台 API 解析；
- Unicode、空格、长路径、大小写差异和常见 Git checkout/worktree；
- daemon 单例、端口发现、启动/停止和异常退出；
- worker 子进程树的优雅停止与强制回收；
- 每个 Session 的 Pi JSONL OS 排他锁、worker lease 与 orphan 故障注入；Windows 使用 kill-on-close Job Object 或通过同等真机门禁的约束，macOS 使用受测 process group、IPC watchdog 与排他锁；
- SQLite 迁移、备份恢复、WAL 与崩溃对账；
- SSE 断线重连、休眠/唤醒和浏览器重开；
- 安装、升级、卸载不删除用户 Task/Session 文件。

不以在 Windows 上交叉构建 macOS 包或反向构建代替真机门禁。

浏览器正式矩阵为 Windows 上当前与前一稳定版 Edge/Chrome，以及 macOS 上当前与前一主版本 Safari/Chrome；Firefox 作为兼容测试但不阻塞 P0。若系统默认浏览器不在矩阵内，启动页必须显示支持范围并允许复制受支持浏览器 URL。

## 14. 安全与信任的真实边界

P0 的目录和独立 worker 是工作上下文与故障隔离，不是强制安全边界。Pi worker、Shell、工具和已加载扩展继承启动 Taskboard 的本机用户权限；恶意代码理论上可访问该用户有权访问的其他位置。Pi 官方对此有明确说明（固定快照 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112` (`v0.84.1`) 的 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/docs/security.md:31-53`）。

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
| FR-007 | 人工验收 | Agent actor 任何通用 Task transition（含写 `done` 或同状态）返回 403 `AGENT_TASK_TRANSITION_FORBIDDEN`；User actor 可 `in_review→done` 并产生验收活动 |
| FR-008 | Task Directory 懒创建 | 纯编辑 Task 后计划路径存在于 DB、磁盘不存在；首次文件动作后 `work/` 和 `outputs/` 原子可用 |
| FR-009 | 路径稳定 | 改名、换状态、改受管根后旧实体路径不变 |
| FR-010 | 目录冲突 | 计划路径被未知文件占用时停止并返回冲突，不接管、不覆盖 |
| FR-011 | 创建 Session | Session 先落 SQLite，再启动 worker；同 idempotency key 返回同一 Session |
| FR-012 | 私有 Session store | 新 Pi JSONL 只位于应用私有 session store，外部 `~/.pi/agent/sessions` 不被扫描导入 |
| FR-013 | provisional/durable | 首条 assistant message 前允许 `provisional`；durable JSONL 必须通过 exact path/header/checkpoint 校验后只能单向进入 `durable`，不得通过扫描补认 Session |
| FR-014 | 单 Session 单 Run | 两个并发开始请求最多一个进入 `dispatching/running`，另一个为 `queued` 或 409 |
| FR-015 | 单 Task 执行权 | 两个 Session 并发取得同一 Task，数据库只允许一个 open Task Execution |
| FR-016 | Run 先持久化 | 任意 worker IPC 前，Run、输入和 idempotency record 已在同一事务提交 |
| FR-017 | 稳定完成 | `agent_end` 或裸 `agent_settled` 均不得结束 Run；只有持有该 `runId` 的 worker 等对应 `prompt()` resolve/reject，并依据最终 assistant、扩展处理结果、错误或停止原因生成匹配 generation 的 `run_settled` 后，daemon 才可原子写终态 |
| FR-018 | Steering | 活跃 Run 中默认输入关联原 Run；仍是 DB-only 的未派发 steering 可取消且当前 Run 继续，文本只退回 UI 草稿；进入 `dispatching`/`accepted_by_pi` 或 ACK/Turn 不确定后必须串行 `abort + clearQueue`，边界明确则当前 Run `interrupted`，否则 `recovery_required`；同一 Run 不得恢复或续跑 |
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
| FR-030 | Run snapshot | queued Run 创建事务冻结资源快照 F1 且不可改写；dispatch admission 读取 F2，若 F2≠F1 则在任何 dispatch 前以 `RESOURCE_SNAPSHOT_STALE` 失败；只有用户显式重试/创建新 Run 才重新冻结 F2，不得静默改写或以 F2 执行旧 Run |
| FR-031 | 接手 | 无活跃 Run 时 handoff 事务关闭旧 execution 并创建新 execution；任一约束失败则全部回滚 |
| FR-032 | 来源文件 | 创建 Task 不复制 Session Directory；显式复制生成独立文件和 provenance |
| FR-033 | 正式产出 | 仅 Task `outputs/` 或显式标记文件出现在产出列表；Session 来源文件默认不出现 |
| FR-034 | 项目资源启用 | 未确认时 worker 不加载受保护资源；确认后仅新 generation 加载并显示清单 |
| FR-035 | Extension UI | confirm/select/input/editor 断线后仍可恢复；相同 request 的第二次响应返回 409 |
| FR-036 | 不支持 UI | widget/overlay 请求持久化为可刷新查看的 `unsupported_extension_ui`，绝不自动确认；`run` scope 保持 `waiting_for_user` 并显示 unsupported reason，只有显式 Cancel 或 stop/cancel Run 才退出；`runtime_start`/`runtime_shutdown` scope 可显式取消/停止且不伪造 Run |
| FR-037 | 归档删除 | 活跃对象不能永久删除；未归档对象不能永久删除；D-05 未决前，有 Session/Run/provenance 历史的 Task 或被引用的 Session 删除失败 |
| FR-038 | 文件清除 | 永久删除记录不删除目录；用户另选清除时进入系统回收站/废纸篓 |
| FR-039 | 双平台路径 | Windows/macOS 路径 fixture 与真机测试覆盖 Unicode、空格、长路径、Git worktree |
| FR-040 | 诊断 | `doctor` 能报告版本、路径、数据库迁移、daemon owner、worker、Pi SDK 和脱敏日志位置 |
| FR-041 | 显式 Task outcome | 普通 `completed` 不改变 Task；只有匹配成功 Run 的 `report_task_outcome(delivered)` 能在 daemon 事务中把 `in_progress` 改为 `in_review` |
| FR-042 | Inbox 执行 | `projectId=null` 的 Task 可用 `task_directory_only` 生成 `outputs/`；项目/Git 工具确定性返回 `PROJECT_CONTEXT_REQUIRED` |
| FR-043 | Session 单写者 | generation 永不复用；旧 lease 未释放或 JSONL OS lock 未取得时，新 worker 不得 ready；daemon/worker crash 故障注入不出现双写 |
| FR-044 | steering 撤回/停止 | 每次最多一条 steering dispatching；DB-only steering 可撤回而当前 Run 继续；进入 `dispatching`/`accepted_by_pi` 或 ACK/Turn 不确定后经串行 `abort + clearQueue` 对账，边界明确则当前 Run `interrupted`，否则 `recovery_required`；文本只回 UI 草稿，同一 Run 永不恢复 |
| FR-045 | recovery hold | unresolved recovery 阻止同 Session/Execution 的 queued Run；`inspection_run` 只把 hold 置为 `inspecting`，仅 priority inspection Run 可绕过且旧 FIFO 继续停放；inspection 终态后用户仍须选择 `keep_queue` 或 `cancel_queue` 才能解除 hold |
| FR-046 | UI lifecycle | `runtime_start`/`run`/`runtime_shutdown` 均持久化、可刷新且有显式 Cancel；timeout、signal、stop、channel close 与重复响应都有唯一 durable 终态；unsupported UI 永不自动确认，run scope 以 unsupported reason 等待，runtime scope 可取消/停止且 `runId` 为空 |
| FR-047 | crash recovery 分支 | durable JSONL 只用 exact path `open()` 恢复；JSONL 缺失/零字节且无 durable entry 时用 `create(...,{id:persistedPiSessionId})`，原子更新 planned path 但 ID 不变；非法非空文件进入 `recovery_required`，extension-only 与首轮 crash fixture 通过 |
| FR-048 | Execution 关闭 | active/queued Run、pending steering/UI 存在时 handoff/done/cancel/switch/project-move/rebind 均被阻止，显式清队列后才可事务执行 |
| FR-049 | 看板排序 | 每个 Project/Inbox + status 的 rank 持久化；move 使用 expected board revision，并发冲突返回 409，刷新顺序不漂移 |
| FR-050 | Task 反馈 | 用户与 Agent 只能追加反馈；Run snapshot 冻结反馈 revision；反馈不与 Pi transcript 混为同一事实源 |
| FR-051 | 文件所有权与 Web 闭环 | daemon upload/copy 与 owner/file ID 驱动的 list/inline/download/reveal 通过 allocation、上限、MIME、provenance、CSP、`nosniff` 与 attachment fallback；只有 path-aware file tools 产生可验证 before/after receipt，opaque shell/custom tool 与 snapshot allowlist 内 bounded scan 只产生 unowned `discovered`/`external_edit`，allowlist 外只写脱敏 diagnostic；`register_run_file(path, expectedHash, class)` 重算 hash 后写 `agent_registered`，正式 output 仍需 `mark-output` 或有效 outcome evidence |
| FR-052 | 资源授权 | fixture 证明 worker 只加载 D-04 最终选择所授权的全局资源；未授权的 `~/.pi/agent` / `~/.agents/skills` 不可见，已确认 Project 的 `.agents/skills` 仍可加载 |
| FR-053 | 资源变更 | 每次 Run admission 重算权威 fingerprint；queued Run 的 F1 与当前 F2 不一致时在 dispatch 前失败为 `RESOURCE_SNAPSHOT_STALE`，不得重写 snapshot 或让旧 Run 以 F2 执行；资源变更仍持久化 resource-reload hold，旧 worker 不接新 Run，UI 投影为 `reload_pending`；daemon 重启保留 hold，只有新 generation 提交新 fingerprint/checkpoint 后才解除 |
| FR-054 | 受管目录 allocation | 全局规范化 `pathKey` 唯一，保存 root revision 与 marker identity；Windows/macOS 大小写与 slug 冲突 fixture 通过 |
| FR-055 | JSONL checkpoint | offset、file size、prefix hash、entry/leaf identity 与 projection 同事务提交；截断、同尺寸覆盖和 branch mismatch 可检测 |
| FR-056 | Task actor 矩阵 | 七状态 × user/agent 的全部组合有唯一结果、错误码和 execution/queue/activity 副作用；Agent 通用 transition 固定为 403 `AGENT_TASK_TRANSITION_FORBIDDEN`，并由表驱动测试覆盖 |
| FR-057 | Web 内容安全 | Markdown raw HTML 被禁用；危险 URL scheme 被拒绝；同源模型文本与 HTML/SVG 文件不能携实例 cookie 执行脚本 |
| FR-058 | 模型快照 | app 默认、Session preference 与 Run provider/model/thinking snapshot 分层；排队后默认变化不改写 Run，不可用时不静默换模 |
| FR-059 | 事件存储上限 | run event 只存技术摘要，activity 只存业务变化；原始 stdout、正文和 secret 不入库，大小与保留门禁通过 |

## 16. 非功能要求与发布指标

### 16.1 Release manifest 与浏览器/300 ms 门禁

“小于 300 ms”只对附带不可变 `release-manifest.json` 的候选版声明有效。manifest 至少固定：产品/daemon 版本与 commit、锁版 Node/Pi/依赖 integrity、操作系统 build、具体硬件（机型、CPU、RAM、磁盘）、浏览器字段 `browser.name` 与 `browser.version`（精确 build/version）、数据库规模 fixture 及其 SHA-256、`cold`/`warm` cache mode、并发度、warmup 次数、有效样本数和统计算法。Windows 与 macOS 每个平台、每个浏览器矩阵组合分别保存报告，不能用另一平台或开发机结果替代。

每个 cold/warm/profile 组合必须先完成 20 次 warmup，再采集至少 200 个有效样本，warmup 不计入样本数。`cold` 定义为每个 warmup/测量样本都重建或清空到同一固定初始状态；`warm` 定义为连续预热 20 次后保持热状态采样。P95 使用 nearest-rank（排序后取 1-indexed 的 `ceil(0.95 × n)` 样本）计算。门禁对象是看板与单 Session snapshot 的本机响应，不含模型时间；超出 300 ms 或缺少上述 manifest 字段即视为未通过。G4 双平台候选版必须以同一 release manifest 作为版本、硬件、fixture、浏览器与性能门禁的唯一输入，并将 manifest、原始样本和汇总报告一并归档。

- **一致性**：SQLite 是 Project/Task/Session/Run/关系/队列的权威事实源；Pi JSONL 是对话内容权威记录。任何双源差异必须可诊断，不能静默猜测。
- **可靠性**：所有有副作用的 HTTP 命令支持 idempotency key 或 expected revision；worker 事件按 generation/sequence 去重。
- **恢复时间**：普通页面重连 2 秒内得到 snapshot；daemon 启动对账 10 秒内给出进度或明确长任务状态。
- **性能**：在 16.1 所述 manifest 固定的 1 万 Task、1 千 Session、10 万活动记录 fixture 下，看板和单 Session snapshot 的 cold/warm P95 本机响应均小于 300 ms（不含模型时间）。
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

- **推荐**：Taskboard 使用独立 runtime profile，只把用户现有 Pi `auth.json` 与 `models.json` 作为凭据/模型来源；`models.json` 始终只读，`auth.json` 的任何写权限（仅可能是 OAuth refresh）完全由 D-06 决定，D-04 本身不授权写入；不隐式加载用户全局 extensions、skills、prompts 和 settings。兼容资源以后由 Taskboard 设置页显式启用。
- **备选**：直接使用完整 `~/.pi/agent`，自动继承所有全局配置和资源。
- **影响**：推荐方案更可复现，避免不兼容 TUI 扩展进入每个 Web worker，但与 Pi CLI 的全局自定义不会天然一致；备选兼容感更强，却会扩大 P0 UI bridge、版本漂移和并发资源加载范围。
- **阻塞范围**：Pi worker composition root 和项目资源实现前必须确定；models 读取适配与 auth 写入适配必须分别受只读/D-06 合同约束。

### D-05：执行过的 Task 是否允许在 P0 永久删除

- **推荐**：P0 只允许永久删除从未执行、无 Session/Run/文件引用的已归档 Task；有历史的 Task 只能归档。后续用 tombstone 与可验证的数据擦除协议支持完整删除。
- **备选**：P0 即实现级联删除，同时把 Run/Session 所需的最小历史快照和保留目录迁移到 tombstone。
- **影响**：推荐方案最少破坏 provenance，但用户无法立即彻底删除已执行 Task 的元数据；备选满足删除预期，却显著增加外键、审计、文件保留和隐私语义。
- **阻塞范围**：永久删除 API 与首版 schema 冻结前必须确定。

### D-06：OAuth refresh 是否可写用户全局 `auth.json`

- **推荐**：Taskboard 只允许锁版 Pi 的 OAuth refresh 在文件锁保护下更新对应 provider 的全局 `auth.json` 凭据；`models.json` 仍只读；不提供登录、删除或任意凭据编辑，并记录不含秘密的 provider、时间和前后文件 hash 诊断。
- **备选**：全局凭据严格只读；access token 到期后 Run 以 `AUTH_REFRESH_REQUIRED` 失败，用户必须回到外部 Pi CLI 登录后再新建 Run。
- **影响**：推荐方案保持长时间运行，但 Taskboard 会修改 Pi CLI 共享的数据；备选拥有清晰只读所有权，却会中断后台或长会话。两者不能由 worker 隐式选择。
- **阻塞范围**：Credential adapter 和多 worker auth contract 冻结前必须确定；决定前 adapter 禁止写全局 `auth.json`，不得把 refresh 伪装为只读或由 D-04 隐式授权。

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

- Pi 0.84.1 SDK API：固定 commit `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112`（tag `v0.84.1`）的 `packages/coding-agent/docs/sdk.md`。
- Pi Session 持久化与 provisional 恢复：同一 pinned commit 的 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/src/core/session-manager.ts:918-955,1015-1042,1514-1550`。
- Pi extension UI 注入与队列：同一 pinned commit 的 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/src/core/agent-session.ts:1335-1391,1513-1554,2237-2260,2315-2323`。
- Pi Project Trust 与 sandbox 边界：同一 pinned commit 的 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/docs/security.md:5-53`。
- dashi Task 状态、验收、排序和附件：固定 commit `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b` 的 `shared/domain.mjs`、`server/database.mjs`、`skills/manage-taskboard/SKILL.md` 与 `server/app.mjs`。
- pi-web 的 runtime registry、snapshot/SSE 与 file viewer 仅作实现参照：固定 commit `refer/pi-web@a82cd54262e551e1153742938fd04a874a2a419d` 的 `lib/rpc-manager.ts`、`lib/agent-event-stream.ts` 与 `app/api/files/[...path]/route.ts`。

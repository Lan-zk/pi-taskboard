# Pi Taskboard 高层技术概设

| 项 | 基线 |
|---|---|
| 文档角色 | P0 技术形状与职责基线 |
| 上层契约 | [`product-design.md`](./product-design.md)、[`docs/grill/README.md`](../grill/README.md)、已接受 ADR-0001..0024 |
| 详细设计 | 未来的 contracts、schema、迁移、测试和 UI 设计文档；本文不替代它们 |
| Web | React + TypeScript + Vite SPA |
| daemon | Node.js 24.19.0，本机 loopback 服务 |
| database | SQLite，经 `DatabasePort` 隔离 |
| runtime | `@earendil-works/pi-coding-agent@0.84.1`；每个活跃 Session 一个 Pi worker |
| 平台 | Windows 与 macOS 正式 P0；Linux/桌面壳延期或实验 |
| 未决 | D-01..D-06 仍 pending，影响范围内不得默选 |

本文把产品决定翻译成可分工的系统边界：做什么、由谁负责、事实存在哪里、跨进程如何恢复。它不重复产品流程、不冻结逐字段 schema、不列逐条 HTTP 路由，也不替代未来详细设计或 contracts。dashi-taskboard 只提供 Task 中心、交付后人工验收、可追溯恢复等哲学；Pi Taskboard 使用自己的 daemon、状态机、worker 和 Web bridge，不复制 Codex CLI、Codex sandbox 或 dashi 的启动实现。

## 1. 目标与边界

### 1.1 P0 目标

- 支持“先开始对话”和“先创建任务”两条 Web 一等入口。
- 用户显式创建 Task；探索会话可在确认后转为 Task 来源。
- 浏览器创建、恢复和控制 Taskboard-owned Pi Session，显示回复、工具活动、待用户交互和产出。
- Task、Session、Run、执行关系、反馈、文件和人工验收可追溯。
- 每个活跃 Session 独立进程；不同 Session 受控并发，同一 Session 串行。
- 刷新、断线、daemon/worker 重启后恢复可信状态，不重复未知副作用。
- Windows 与 macOS 共用领域、协议、daemon、worker、SPA，仅平台适配不同。

### 1.2 非目标

- 强制 sandbox、OS 级隔离、Codex 三级权限或“只能访问选定目录”的承诺。
- 扫描、接管或继续执行外部 Pi CLI/TUI Session。
- 自动 Git worktree 生命周期、Session tree/fork/clone、终端模拟器、任意 TUI widget。
- 云端、LAN、多人协作、WebSocket、系统通知、复杂 provider/automation。
- Electron 安装包、签名、公证和自动更新。

## 2. 总体架构

```mermaid
flowchart LR
  B[Browser<br/>React/Vite SPA] -->|HTTP commands| D[Taskboard daemon]
  B <-->|SSE snapshot hints| D
  C[CLI] -->|start/stop/status/doctor| D
  D --> DB[(SQLite<br/>DatabasePort)]
  D --> FS[App data + managed files]
  D <-->|versioned IPC| W1[Pi worker A]
  D <-->|versioned IPC| W2[Pi worker B]
  D <-->|versioned IPC| WN[Pi worker N]
  W1 --> J1[Pi JSONL]
  W2 --> J2[Pi JSONL]
  WN --> JN[Pi JSONL]
```

### 2.1 进程职责

| 进程 | 负责 | 不负责 |
|---|---|---|
| Browser | 路由、草稿、命令提交、snapshot 对账、展示 | 直接访问 DB/JSONL；决定并发或最终业务状态 |
| CLI | daemon 生命周期、配置、浏览器启动、诊断 | Agent runtime、业务表写入 |
| daemon | HTTP/SSE、鉴权、SQLite、领域事务、scheduler、supervision、恢复 | Pi SDK、长时间模型执行 |
| Pi worker | 单 Session 的 Pi SDK、JSONL、资源、事件规范化、UI bridge | SQLite、Task 状态机、多个 Session、自动 replay |

### 2.2 依赖方向与 seam

```text
web/cli -> contracts -> application -> domain
daemon -> application + contracts + database + platform
pi-worker -> contracts + Pi SDK + platform primitives
```

Domain 不依赖 React、HTTP 框架、SQLite、Pi SDK 或 OS API。适配器只位于真实 seam：`DatabasePort`、`PiRuntimePort`、`PlatformPathPort`、`ProcessSupervisorPort`、`FileSystemPort`、`ClockPort`。所有 HTTP/SSE/IPC payload 使用同一 contracts 包校验。

## 3. 核心 Modules

### Web Module

提供 SPA 路由、列表/详情视图、编辑草稿、命令 client、SSE client 和 snapshot reducer。它把 SSE 当作对账提示，不把连接内存当作事实；revision 冲突显示服务器结果并回滚乐观状态。

### Application/Domain Module

提供 Project、Task、Session、Run、Execution 的 use case、状态机、actor policy、queue/recovery policy、outcome 和 activity policy。Task 七态、交付与人工验收、执行互斥、上下文快照规则在这里集中定义；Pi event 只能经验证后触发业务副作用。

### Persistence Module

实现 `DatabasePort`、repositories、迁移、备份和 revision journal。daemon 是 SQLite 唯一写者；数据库约束和事务共同保证关系、幂等、排序、互斥和 append-only 事实。持久化层不扫描目录或进程来推断业务关系。

### Scheduler/Supervisor Module

管理 Run FIFO、worker slot、generation/lease、heartbeat、启动/停止、crash reconciliation 和资源 reload gate。默认最多 3 个活跃 worker；同 Session/Execution 的 recovery hold 阻止普通 queued Run；不同 Session 可并发。

### Pi Runtime Adapter Module

封装锁版 Pi 0.84.1 的 create/open、prompt、steer、abort、clearQueue、dispose、JSONL marker、事件规范化和 extension UI bridge。它只拥有一个 Session 的运行时；`agent_settled` 不等于 Run 完成，不拥有 Task 状态，也不在不确定边界自动重放。

### File/Resource Module

管理 Documents 下的 Session/Task managed allocation、Project 资源启用、fingerprint、文件 copy/upload、provenance、bounded observation、MIME 和内容服务。Project 目录与 managed allocation 是不同所有权；receipt、observation、正式 output 分层。

### Platform/CLI Module

封装 Windows/macOS 应用路径、Documents、owner lock、进程树终止、回收站、系统浏览器和诊断。业务模块不散布 `process.platform` 分支；平台差异必须通过 port/adapter 暴露。

## 4. 领域对象与事实源

| 对象 | 语义与所有权 |
|---|---|
| Project | 长期逻辑容器；一个 primary 目录、零至多个 additional 目录、资源策略 |
| Task | 用户明确创建的目标；Inbox 或恰好一个 Project；七态、验收、反馈、产出 |
| Session | Taskboard 创建并单写者控制的持续 Pi 对话；可关联多个 Task |
| Run | 一次顶层用户输入的执行尝试；可包含 steering Turn；有模型和上下文快照 |
| Execution | Task 与 Session 的时间段正式执行关系；可接力、不可并行 |
| Source Link | Task 与 Session 的来源/讨论/创建关系；不表示执行权 |
| Context Snapshot | Run 创建时冻结的实际目录、资源、模型、反馈和访问模式 |
| Managed files | Session/Task allocation 内的 work、outputs、source reference 与 provenance |

事实源分工：SQLite 权威管理 Project/Task/关系/状态/队列/Run/恢复/revision/幂等；Pi JSONL 权威管理完整 Pi 对话树；文件系统保存内容，SQLite 保存文件 ID、owner、hash、allocation 和 provenance；SSE、worker 内存和 PID 只是瞬时投影。

### 4.1 Task 状态与验收

状态固定为 `backlog`、`todo`、`in_progress`、`in_review`、`blocked`、`done`、`canceled`；`archived_at` 与七态正交。

```mermaid
stateDiagram-v2
  [*] --> backlog
  backlog --> todo
  todo --> in_progress
  in_progress --> in_review: matching Run + delivered
  in_progress --> blocked: user-confirmed
  in_review --> done: user acceptance
  in_review --> in_progress: feedback/retry
  done --> in_progress: explicit reopen
  canceled --> in_progress: explicit reopen
```

Agent 不能调用通用 Task transition，统一返回 403 `AGENT_TASK_TRANSITION_FORBIDDEN`。只有成功结算、Session/Execution/generation/lease 匹配且无 recovery hold 的 Run，调用 `report_task_outcome(delivered)` 后，daemon 才能在同一事务把 `in_progress` 送入 `in_review`。普通 `completed`、解释性回答、`agent_end` 或 `agent_settled` 不交付；`done` 只能由用户验收或用户显式强制完成。

### 4.2 执行与目录边界

- 一个 Session 最多一个 active Run；一个 Task 最多一个 open Execution；一个 Session 最多一个 open Execution。
- 一个 Task 可关联多个 Session，一个 Session 可关联多个 Task；Source Link 与 Execution 分开保存。
- Session Directory 与 Task Directory 归属 `managed_directory_allocations(owner_type, owner_id)`；Project primary/additional directory 不属于这些 allocation。
- Inbox Task 的正式 Run 使用 `task_directory_only`，明确 `projectAccess=false`；访问 Project/Git/代码目录返回 `PROJECT_CONTEXT_REQUIRED`。
- Project Task 的 Run 使用固定 context version；Project 后续换目录不改写历史 snapshot，失效时要求用户重新绑定。

## 5. 两条主流程

### 5.1 探索优先

1. Browser 创建无 Task 的 Taskboard-owned Session。
2. daemon 分配 Session Directory，写 Session 和 provisional lock 事实，再启动 worker。
3. 用户发送输入；daemon 先提交 Run、输入、`session_context` snapshot 和 model snapshot，再调度 worker。
4. 用户确认“整理为 Task”后，daemon 显式创建 Task、Source Link 和 Task Directory；原 Session 仍是来源，不自动获得执行权。
5. 用户选择继续当前 Session 或新建执行 Session；Execution 与 context snapshot 单独记录。

### 5.2 任务优先

1. Browser 显式创建 Inbox 或 Project Task，保存 acceptance criteria 和稳定目录计划。
2. 用户绑定/确认 Project context（若需代码），再选择新 Session 或兼容的空闲来源 Session。
3. daemon 原子取得 Task Execution，创建 queued Run 和 immutable snapshot。
4. scheduler 验证资源 F2、模型、worker slot 和 recovery gate 后派发；worker 运行 Pi 并回传规范化事件。
5. 成功 Run 报告 delivered → `in_review`；用户反馈/验收后 `in_progress` 或 `done`。

## 6. 执行、队列与恢复原则

### 6.1 Queue 与 snapshot

- 每个顶层用户请求生成一个 Run；follow-up 生成下一个 queued Run；同 Session FIFO。
- active Run 中默认 steering；“完成后再处理”是独立 queued Run；queued 项可编辑/撤回，dispatch 后不可编辑。
- stop 只停止当前 Run，保留 Session、Execution、历史、目录和后续队列；retry 创建新 Run，不覆盖旧 Run。
- Run 创建事务同时冻结 `ExecutionContextSnapshot`、`run_model_snapshot` 和资源 fingerprint F1；scheduler 只读取这些快照。
- dispatch admission 重算权威资源 F2；F1≠F2 时在任何 IPC 前以 `RESOURCE_SNAPSHOT_STALE` 失败，用户必须显式 retry/new Run。

### 6.2 Recovery 与稳定完成

- SQLite commit 之后才发送 `start_run`；worker ACK 只表示接纳，不表示完成。
- worker 必须等待对应 `prompt()` Promise resolve/reject；`agent_settled` 只是 idle 观测。
- run-boundary/settled marker 用于 JSONL 对账，不提供 exactly-once。
- ACK 丢失、worker 被杀、锁丢失或副作用未知时，Run 进入 `recovery_required`；建立 durable recovery hold；不自动 replay。
- hold 阻止同 Session/Execution 普通 queued Run。priority inspection 可读取事实但不释放 hold；用户随后选择 `keep_queue` 或 `cancel_queue`。
- 可证明未执行/已停止的边界收敛为 `interrupted`；不可证明的边界保持 recovery，等待用户处置。

### 6.3 两把锁与 generation

1. 在 Pi `create/open` 前取得按 Taskboard `sessionId` 派生的稳定 sidecar OS 排他锁。
2. durable Session 再取得 SQLite 保存的 exact JSONL path OS 排他锁；provisional 在 JSONL 生成后补锁。
3. worker ready 必须同时证明 sidecar lock、JSONL lock（如适用）、不可复用 generation、boot/lease 和 Session/Pi ID 匹配。
4. lock loss、lease 失效或 IPC 断开触发 abort/clearQueue/dispose；释放顺序为 JSONL → sidecar。
5. durable 缺失或非法非空 JSONL 不得 create 替代；只有 provisional 且无 durable entry 才可用原 Pi ID create 并原子更新 exact path。

## 7. HTTP、SSE 与 IPC 形状

### 7.1 HTTP

HTTP 分为：health/proof/bootstrap；snapshot 与 Project/Task/Session/Run 查询；Task/board/status/context/feedback 命令；Run start/steer/follow-up/stop/retry/recovery/handoff 命令；UI response/cancel；file/source/output/trash；settings/model/preference；diagnostics。具体路由由 contracts 详细设计冻结。

所有副作用命令使用 `requestId`、幂等 key、expected row/revision 和结构化错误；同 key 不同 body 返回冲突。列表使用有界 cursor 分页；HTTP 不等待完整模型执行，只等待持久化/快速 admission。浏览器只能通过 daemon 访问 DB、JSONL 和文件。

### 7.2 SSE

SSE 提供 `hello`、持久 `transaction.batch`、`snapshot.required`、瞬时 `run.delta`、heartbeat。一个可见 SQLite transaction 递增一个 global revision，并在 commit 后发布一个 batch；batch 需包含该事务改变的全部 Browser-visible summary（Project、Task、Session、Run、UI、feedback、execution、file、activity、recovery、resource reload、output）。payload 过大时设置 `requiresSnapshot`，不得发送误导性局部 batch。

`run.delta` 只用于流式显示，不写 revision journal、数据库或备份；断线后以 snapshot/JSONL projection 为准。SSE 重连按 `afterRevision` 对账，gap/boot change/overflow 要求 snapshot；未知 schema 不猜测。

### 7.3 Versioned IPC

daemon 与 worker 使用结构化 JSON IPC；每条消息携带 `protocolVersion`、`bootId`、`sessionId`、可选 `runId`、`requestId`、`generation`、`leaseId`、sequence 和时间。

命令类别：initialize、start run、steer/cancel steering、abort、UI response/cancel、get state、shutdown。事件类别：hello/ready、ack/rejected、run started、Pi event、file receipt/registration、UI request/resumed/canceled、run settled、outcome report、resource diagnostic、heartbeat、fatal。

generation 永不复用；旧 boot/lease/generation 事件丢弃并记录诊断；重复 sequence 幂等，发现 gap 请求 state。IPC 顺序不能替代 SQLite 事务，worker queue 不能替代 daemon queue。

## 8. 数据设计原则（详细 schema 在 G1 冻结）

详细表、字段、CHECK、partial unique、迁移和 contracts 在 G1 详细设计中冻结。高层必须保留以下聚合：

| 表组 | 原则 |
|---|---|
| metadata/settings/revision/idempotency | schema version、global revision、batch journal、默认模型、请求去重 |
| projects/project_directories/resources | Project identity、目录身份、资源策略与 fingerprint |
| tasks/boards/context/feedback | Task 七态、持久 rank、当前 context owner、append-only feedback |
| sessions/epochs/preferences/projection | Pi ID/exact path、generation 分配器、checkpoint、Session preference |
| links/executions/runs/messages | Source Link 与 Execution 分离；Run/snapshot/execution/session/context co-ownership |
| holds/runtimes/ui_requests | recovery hold、lease/runtime 投影、scope-aware UI CAS |
| files/allocations/provenance/receipts/observations | owner discriminator、managed allocation、normalized evidence-file joins、output joins |
| activities/notifications | 业务可审计变化与应用内提醒；技术事件有界 |

关键约束：Task 最多一个 Project；allocation 的 `owner_type` 由 DB 约束为 task/session；Task current context 只有一个指针；Run 必须持有不可变 context/model snapshot；同 Session 一个 active Run；同 Task/Session 一个 open Execution；recovery hold 同时归属 source Run 与 Session/Execution；`task_outputs` 允许 `run_id NULL`，支持无 Run 的用户正式产出；UUIDv7、partial unique、revision 和幂等贯穿所有命令。

## 9. 文件、资源、安全与平台

### 9.1 文件与资源

- Documents 下默认保存用户材料和产出；数据库、日志、密钥、内部状态留在 app-data。
- Task/Session allocation 先分配稳定路径，首次文件动作再 materialize；未知冲突不接管、不覆盖。
- daemon copy/upload/reference 写 provenance；path-aware wrapper 才能写 before/after receipt；opaque shell/custom tool 与 bounded scan 只能写 unowned observation。
- `register_run_file` 证明 Agent 在 Run 中登记文件，不宣称创建；`mark-output` 或有效 outcome evidence 才能建立正式 output join。
- Project resource 加载需显式授权、manifest 和 fingerprint；资源变化等待 idle、重建 generation，不能在 active Run 热替换。

### 9.2 安全与 D fences

- Pi worker、shell、工具和扩展继承当前用户权限；managed directory 不是 sandbox。UI 必须诚实说明。
- loopback-only、bootstrap capability、同源/CSRF、CSP、MIME allowlist、`nosniff`、危险 URL 拒绝、file ID 内容服务和 attachment fallback 是产品护栏。
- D-04 未决前，不隐式继承全局 extensions/skills/prompts/settings；`models.json` 只读。
- D-06 未决前禁止写全局 `auth.json`，不得隐式 OAuth refresh。
- D-05 未决前有历史引用的 Task/Session/file 只可归档或 tombstone，不级联物理删除。
- D-01 安装载体、D-02 Windows 10、D-03 macOS Intel 只在对应发布声明前决定；实现不得把实验门禁写成正式支持。

### 9.3 生命周期与平台

daemon 启动：取得 owner lock → 打开/迁移 SQLite → 读取 recovery/resource holds → 对账非终态 Run → 提供 HTTP/SSE → 仅在 gate 通过后调度。daemon/worker 正常停止先 abort/dispose，超时再终止完整进程树。Windows 使用 Job Object；macOS 使用 process group；两者由 `PlatformProcessSupervisor` 隔离。备份包含 DB、batch journal、manifest 引用和 exact JSONL；迁移前备份并校验 checksum/FK。

## 10. G0–G5 实施阶段

| 阶段 | 交付重点 | 决策/出口 |
|---|---|---|
| G0 spike | Pi 0.84.1 services-first、exact create/open、两锁、prompt settle、UI bridge、Node SQLite/IPC proof | 不能证明 runtime seam 就不进入产品开发 |
| G1 domain + DB | 聚合、七态、board、context、allocations、feedback/outcome joins、revision/idempotency、详细 schema/contracts | 冻结数据库和命令模型；D-04/D-05/D-06 仍 fenced |
| G2 execution + recovery | scheduler、3 worker slots、queue、steering、stable completion、generation/lease、checkpoint、hold、crash recovery | 所有未知副作用不 replay；FR execution/recovery tests pass |
| G3 resources + files + Web | resource F1/F2、reload hold、UI bridge、file provenance/observation、SSE snapshot、Web journeys、CSP/MIME | D-04/D-06 决定 runtime/credential scope |
| G4 dual-platform | Windows/macOS install/start/stop/upgrade/uninstall、paths、process tree、SQLite、SSE、recovery 真机门禁 | D-01/D-02/D-03 决定支持声明 |
| G5 P0 release | 产品 FR 验收、release manifest、性能/诊断/备份/迁移 | D-01..D-06 影响的 scope 无未决放行 |

### 10.1 功能覆盖索引

FR-001..FR-010：Project、Inbox、单 Project、七态、Task Directory 与稳定路径（G1/G3）。

FR-011..FR-020：Session ownership、provisional/durable、单 Run/Execution、持久化顺序、steering/follow-up/queued edit（G2）。

FR-021..FR-030：stop/retry/unknown recovery、刷新/SSE/daemon restart、worker/concurrency、精确 context、F1/F2（G2/G3）。

FR-031..FR-040：handoff、source/output files、resource authorization、UI bridge、archive/delete/trash、双平台与 doctor（G2–G4；D-05）。

FR-041..FR-050：delivered outcome、Inbox context、generation/locks、steering/recovery hold/UI lifecycle、JSONL checkpoint、queue-empty、board/feedback（G1/G2）。

FR-051..FR-059：file Web loop、D-04 resources、reload hold、allocation identity、checkpoint、actor matrix、content security、model snapshot、event limits（G1/G3/G5）。

## 11. Evidence 与复现

[`docs/references.lock.json`](../references.lock.json) 是唯一参考 manifest：Pi `v0.84.1` @ `53fa77ccd8a279eb87e92294ef3687b03ff80112`，dashi-taskboard @ `25f48966d77bb7e6b839d4b379b5fad0108c2c9b`，pi-web @ `a82cd54262e551e1153742938fd04a874a2a419d`。引用源码时必须从 manifest 对应 pinned commit 读取；当前 checkout HEAD、目录扫描、PID 或 SSE 内存不能证明业务事实。Pi 能力用于确认 SDK seam，dashi 能力用于确认产品哲学，pi-web 仅作非规范实现参考。

实现团队先完成 G0 proof，再在 G1 详细设计中冻结 contracts、schema、migration、测试和 route registry；任何未被本文模块边界、事实源、生命周期原则或上层产品/ADR 覆盖的行为，都不应由实现者自行扩展。

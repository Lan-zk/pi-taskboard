# 2026-08-11 独立架构审查后整改报告

| 项 | 值 |
|---|---|
| 报告状态 | 1.1-draft；本轮整改完成，待第二次隔离复审 |
| 对应原审查 | [2026-08-11 独立产品与系统架构审查](./2026-08-11-independent-product-architecture-review.md) |
| 整改对象 | [产品设计](../design/product-design.md)、[技术概要设计](../design/high-level-design.md)、[ADR 索引](../grill/README.md) |
| 证据约定 | 本报告使用稳定章节名、FR 编号和 ADR 编号，不依赖会随修订移动的行号 |

## 1. 报告范围与结论

本报告记录对修订前独立审查的逐项处置。原审查的 Sections 1–10 是 `1.0-draft` 的历史快照，原始结论仍为“不通过”；本报告不把主 Agent 的一致性复核冒充第二次独立审查。第二次复审必须在隔离上下文中重新读取 1.1-draft、ADR、contracts 和实现门禁。

正式证据路径固定为仓库内的 `refer/` 快照：

- `refer/pi@v0.84.1 (53fa77ccd8a279eb87e92294ef3687b03ff80112)`；
- `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b (v0.2.2-17-g25f4896)`；
- 历史 `pi-web` 事实只使用当前固定 checkout `refer/pi-web@a82cd54262e551e1153742938fd04a874a2a419d (v0.8.7-46-ga82cd54)`，不作为当前架构依据。

## 2. 重写文档与采用技术架构

### 2.1 本轮重写或校准的文档

- `docs/design/product-design.md`：1.1-draft，补齐产品语义、人工验收、队列/恢复、文件闭环、FR-041～FR-059 和 D-01～D-06。
- `docs/design/high-level-design.md`：1.1-draft，补齐协议、schema、单写者、generation/lease、OS lock、recovery hold、资源重载、文件安全、G0～G5 门禁。
- `docs/grill/adr/0001`～`0024`：统一当前状态和术语；工作上下文边界不再冒充安全访问控制；来源文件、懒实体化、Documents 根和技术架构与正式默认一致。
- `docs/design/README.md` 与 `docs/grill/README.md`：状态统一为“1.1-draft；整改完成，待第二次隔离复审”，并链接原审查与本报告。
- `docs/design/pi-web-study.md`：加历史/非规范 watermark；旧 Open Request、existing TUI 接单、Browser 替换 Session 和旧 P2 runner 仅保留为历史研究，内部编号改为 PW-01～PW-05。
- 原审查仅更新元数据和 Section 11，保留 Sections 1–10 的历史结论、原始行号和“不通过”判断。

### 2.2 采用技术架构

当前技术基线是：**React/Vite SPA、独立 Node daemon、SQLite single writer behind `DatabasePort`、每 Session 子 worker 锁定 Pi v0.84.1、HTTP/SSE、versioned IPC、managed dirs、双事实源、OS lock/lease**。

- Browser 只通过 HTTP 命令和 SSE 与 daemon 交互；不直接读 SQLite、Pi JSONL 或 worker。
- daemon 是 Project/Task/Session/Run、队列和恢复状态的持久事实源；Pi JSONL 是对话内容事实源，两者通过 generation、checkpoint 和 projection 对账。
- 每个 Session 一个受管 Node 子 worker；worker 使用锁版 Pi SDK，daemon-worker 使用版本化结构化 IPC。
- owner lock、descriptor/proof、每 Session generation/lease 和 JSONL OS 排他锁共同证明单写者；PID/heartbeat 只是诊断投影。
- managed root 下的 Session/Task allocation 立即入库、目录按需实体化；路径、marker、root revision 和 provenance 均由 DB 保存。
- P0 不宣称 sandbox。工作目录、Project 附加目录和 managed dirs 是工作上下文边界；真实安全隔离仍以 ADR-0019 的无沙箱声明为准。

## 3. 独立审查原结论

原审查针对修订前 1.0-draft，结论为 **不通过**，共列出 **P0 7 项、P1 11 项、P2 8 项**。原审查认为这些问题会影响交付语义、单写者/恢复正确性、文件与 Web 内容安全、数据约束和可复现门禁；本轮没有把历史“不通过”改写成“通过”，而是逐项写入 1.1-draft 的产品契约、技术 schema、FR、ADR 和 G0～G5 门禁。

## 4. P0 逐条处置与证据

| 原问题 | 本轮处置 | 稳定证据 |
|---|---|---|
| P0-1 普通 Run 完成不等于 Task 交付 | 采纳。引入显式 `report_task_outcome(delivered)`，只有匹配 generation/lease 的成功 Run 才能把 Task 从 `in_progress` 变为 `in_review`；普通 `completed` 不推断交付。 | 产品设计“Agent 交付与人工验收”与 FR-041；HLD“Run outcome/Task 状态机”；ADR-0014、ADR-0015 |
| P0-2 Inbox Task 缺少独立执行上下文 | 采纳。Inbox 使用 `task_directory_only` snapshot，Project/Git 能力确定性拒绝，不能把 `projectId=null` 当成 daemon cwd。 | ADR-0010；产品流程“任务优先”、FR-042；HLD“Task 与上下文”schema |
| P0-3 generation/lease/OS 排他不足以证明单写者 | 采纳。generation 持久单调、boot/lease fence、每个 Pi JSONL OS lock、完整进程树回收和 crash injection 均列入门禁。 | ADR-0020、ADR-0019；产品“恢复与接手”、FR-043；HLD“daemon 单例”“Session runtime”“平台适配” |
| P0-4 steering 撤回和 Pi 队列语义未定义 | 采纳。每次最多一条 steering dispatching；撤回/停止串行执行 `abort + clearQueue` 并逐条对账，无法证明时进入 `recovery_required`，不自动重放。 | ADR-0015；产品“消息投递”、FR-044；HLD“steering/follow-up 与恢复” |
| P0-5 recovery hold 不阻断后续 Run | 采纳。open recovery hold 阻止同 Session/Execution 的 queued Run；用户只能通过 keep-queue、cancel-queue 或 inspection-run 明确处置。 | 产品“daemon/worker 恢复”、FR-045；HLD“recovery_holds”“Run 状态机” |
| P0-6 启动期 Extension UI 无 scope/终态 | 采纳。UI request 增加 `runtime_start/run/runtime_shutdown`，`runId` 判别约束、timeout/signal/stop/channel-close 统一 CAS 终态，启动期 dialog 不依赖 Run。 | ADR-0022；产品“标准 Web 交互桥”、FR-046；HLD“Extension UI bridge”“extension_ui_requests” |
| P0-7 provisional Session 无文件时恢复会换 Pi ID | 采纳。以持久 Pi session ID 调用专用 provisional recovery；允许 planned path 更新但不得更换 ID，并覆盖 extension-only/首轮 crash fixture。 | 产品“Session 所有权”、FR-047；HLD“Pi worker 构造”“JSONL 对账”；Pi `refer/pi@v0.84.1` SessionManager contract suite |

## 5. P1 逐条处置与证据

| 原问题 | 本轮处置 | 稳定证据 |
|---|---|---|
| P1-1 handoff/done/cancel 时 queued Run 命运未定义 | 采纳。active/queued Run、pending steering/UI 存在时阻止 handoff、done、cancel、switch、project move/rebind；显式清队列后才在一个事务中关闭旧 execution 并创建新 execution。 | 产品“接手与执行焦点”、FR-048；HLD“Execution/调度状态机”；ADR-0012、ADR-0013、ADR-0015 |
| P1-2 Task 排序无持久模型 | 采纳。Project/Inbox 每个 status 有持久 `sort_rank` 与 board revision；move 带 expected revision，冲突返回 409，必要时同事务重排。 | 产品 FR-049；HLD `tasks.board_scope`/`tasks.sort_rank`/`board_revisions`；dashi `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b` 排序实现仅作对照 |
| P1-3 缺少文件 upload/list/content/download/reveal | 采纳。owner/file-ID 驱动的上传、列表、inline/download/reveal、大小/MIME/文件名上限、provenance、CSP、`nosniff` 和 attachment fallback 形成同一 Web 文件闭环。 | ADR-0016、ADR-0017、ADR-0018；产品“浏览器文件闭环”、FR-051；HLD“文件 provenance”“上传、内容服务与同源安全” |
| P1-4 私有 agentDir 仍会发现全局 skills | 采纳。ResourceLoader 以 D-04 的显式授权为输入，过滤 `~/.pi/agent` 与 `~/.agents/skills`，只保留用户确认的全局资源和已启用 Project 资源，并以 fixture 验证 manifest。 | 产品“项目资源启用”、FR-052；HLD“资源策略与 RuntimeProfileAdapter”；D-04 |
| P1-5 只读 auth/models 与 OAuth refresh 冲突 | 采纳为 D-04/D-06 的来源语义：models 只读；auth 的写权限由 D-06 决定。CredentialAdapter 在 D-06 决定前禁止写全局 `auth.json`；若允许，仅限锁版 Pi OAuth refresh 的加锁写入并记录脱敏诊断，禁止登录/删除/任意编辑。 | 产品 D-04、D-06；HLD“凭据适配与资源组合”；Pi `refer/pi@v0.84.1` auth/resolve contract |
| P1-6 扩展 command 可替换 Session/tree | 采纳。`newSession/fork/navigateTree/switchSession/reload` 全部由 capability adapter 显式绑定为宿主管理或结构化拒绝，不能只禁止宿主调用 `newSession`。 | 产品“项目资源与 Web extension UI”；HLD“Extension lifecycle/capability adapter”；FR-034、FR-036 |
| P1-7 资源 fingerprint 无 admission 触发器 | 采纳。每次 Run admission 权威重算 resource fingerprint；不一致时旧 worker 进入 `reload_pending`，不得接新 Run，待安全点重建。 | 产品 FR-053；HLD“资源 fingerprint 与并发 cold start”“Scheduler” |
| P1-8 managed directory 无全局 allocation/root revision | 采纳。新增 `managed_roots` 与 `managed_directory_allocations`，全局规范化 `pathKey`、owner、root revision、marker identity 和状态；跨 Task/Session 统一唯一。 | ADR-0017、ADR-0018；产品 FR-054；HLD“元数据 schema”“受管目录实体化” |
| P1-9 JSONL 增量对账 checkpoint 未入 schema | 采纳。`session_projection_state` 持久化 exact file size、offset、prefix hash、entry/leaf identity 与 format version，并与 projection 在同事务提交。 | 产品 FR-055；HLD“Session schema”“Pi JSONL 对账” |
| P1-10 Task actor 状态机不能机械执行 | 采纳。冻结七状态 × user/agent 的转换、错误码和 execution/queue/activity 副作用，使用 table-driven tests。 | 产品“Task 生命周期与人工验收”、FR-056；HLD“Task 状态机” |
| P1-11 模型文本/文件内容没有同源 Web 安全合同 | 采纳。Markdown 禁 raw HTML，URL scheme allowlist，文件 inline allowlist、sandbox CSP、`nosniff`、attachment fallback 和主 SPA CSP 固定。 | ADR-0019；产品“安全与信任”、FR-057；HLD“上传、内容服务与同源安全”；dashi `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b` 内容服务只作对照 |

## 6. P2 逐条处置与证据

| 原问题 | 本轮处置 | 稳定证据 |
|---|---|---|
| P2-1 NULL 唯一约束允许重复来源关系 | 采纳。`source_run_id IS NULL` 与 `IS NOT NULL` 使用两个 partial unique index，分别保证无 Run 和有 Run 的关系唯一。 | HLD“Task–Session 关系”schema；产品 FR-012/FR-055 相关 DB 门禁 |
| P2-2 Session 文件布局写死为 `<id>.jsonl` | 采纳。Pi 文件名视为不透明值，SQLite 保存 exact path；doctor、恢复、备份和 projection 不按 ID 反推。 | HLD“应用数据布局”；Pi `refer/pi@v0.84.1` SessionManager；产品 FR-012、FR-047 |
| P2-3 SSE delta 无 schemaVersion/结构 | 采纳。冻结带 `schemaVersion` 的判别联合事件、snapshot-required、event ID、generation/seq、大小上限和未知版本处理；每个 revision 由单一 `transaction.batch` 提交，`run.delta` 明确为非持久流式 hint，snapshot/JSONL 才是事实。 | HLD“SSE 与 snapshot”“revision/transaction.batch”“协议兼容”；产品 FR-024/FR-025；ADR-0024 |
| P2-4 性能与浏览器门禁不可复现 | 采纳为发布门禁修正。release manifest 固定硬件、OS、Node/Pi/浏览器版本、fixture、冷/热缓存、并发、样本量和 percentile 算法；Windows/macOS 分开保存结果，未满足不宣称正式支持。 | 产品“非功能要求与发布指标”；HLD“测试策略”“G4 双平台候选版”；ADR-0023、ADR-0024 |
| P2-5 模型/provider/thinking 持久化归属不清 | 采纳。D-04 只决定用户全局资源/凭据来源语义，models 只读；增加 app settings、Session preference 与 Run model snapshot；排队后默认变化不改写 Run，不可用时确定性失败，不静默换模。 | 产品 FR-058、D-04/D-06 边界；HLD `app_settings`、`session_preferences`、`run_model_snapshots` |
| P2-6 run_events 与 activities 边界/payload 不清 | 采纳。run event 只保留受限技术摘要，activity 只保留业务变化并可引用 event；原始 stdout、模型/文件正文和 secret 不入库，大小与保留策略固定。 | 产品 FR-059；HLD“事件与活动”“日志与可观测性” |
| P2-7 G0 顺序与业务开发前声明矛盾 | 采纳。实施顺序改为 minimal contracts/validators 与 G0 spike harness 先行，再进入 G1 领域/迁移纵向切片；Pi、SQLite、平台或资源 spike 失败时先改 adapter/设计。 | HLD“G0 架构 spike”“实施顺序”；本报告“进入开发判断” |
| P2-8 ID 类型仍允许 UUIDv7/ULID 二选一 | 采纳。冻结 UUIDv7，contracts 提供唯一 runtime validator；FIFO 使用显式 ordinal/rank，不依赖 ID 排序。 | HLD“建议依赖”；产品可靠性约束与 FR-049 |

## 7. 从产品承诺到实现门禁的指向

整改不是把审查意见复制进报告，而是把每个产品承诺落到 FR、HLD/ADR 和可执行门禁：

| 产品承诺 | 可机械验证的 FR | HLD/ADR 落点 | 主要门禁 |
|---|---|---|---|
| Task 交付、人工验收与状态副作用 | FR-041、FR-056 | 产品“人工验收”；HLD“Task outcome/Task 状态机”；ADR-0014 | G1、G2 |
| Inbox、精确 context、目录 allocation 与文件 provenance | FR-042、FR-054、FR-051 | ADR-0010、0016～0018；HLD“Task schema”“路径与文件操作” | G1、G3 |
| Session 单写者、Run 队列、steering、恢复和 provisional | FR-043～FR-048 | ADR-0012、0013、0015、0020；HLD“IPC”“Session runtime”“恢复” | G0、G2 |
| Pi 资源、Extension UI 与资源变更 | FR-034～FR-036、FR-046、FR-052、FR-053 | ADR-0022；HLD“资源策略与 UI bridge” | G0、G3 |
| SSE/snapshot、同源内容安全和事件预算 | FR-024、FR-025、FR-057、FR-059 | ADR-0019、0024；HLD“SSE”“上传与内容服务” | G3 |
| Windows/macOS、性能、安装与支持声明 | FR-039、产品非功能指标 | ADR-0023、0024；HLD“平台适配”“G4” | G4 |

因此，FR 是产品承诺的验证入口，HLD/ADR 是实现边界，G0～G5 是放行条件；本报告只提供追踪，不改变这些文档的规范地位。

## 8. 已修问题汇总

本轮已在文档层修正以下高影响缺口：

1. 交付语义、人工验收、Task actor 矩阵和 recovery hold 已成为可机械验证的 FR/事务规则。
2. Inbox 的 `task_directory_only`、精确代码上下文、Session/Task 单执行焦点与 queued Run 处置已闭合。
3. daemon 单写者、generation/boot/lease fence、Pi JSONL OS lock、provisional recovery 和双平台进程树门禁已写入架构基线。
4. steering/follow-up/stop、未知 ACK、UI lifecycle scope、超时和重复响应的 durable 状态已写入协议与 schema。
5. managed root、全局 allocation、root revision、懒实体化、来源文件/provenance、文件 Web API 与内容安全已形成闭环。
6. SSE/HTTP/IPC 版本合同、SQLite partial unique、JSONL checkpoint、模型快照、事件大小/保留和 UUIDv7 已固定。
7. Pi 项目资源过滤、fingerprint admission、extension command 绑定和 OAuth refresh 所有权已从含混描述改为 D-04/D-06 的显式边界。
8. `pi-web` 研究、README、ADR 术语和证据路径已标明历史/非规范性质，原审查快照与整改状态不再混淆。

## 9. 未采纳意见及反证

**技术审查发现未采纳：0 项。** P0 7 项、P1 11 项、P2 8 项均已采纳为正式设计、FR、schema、ADR 或门禁修正；仍需测试和第二次隔离复审证明，不能把“文档已写入”当成实现已通过。

以下是未将审查员的“新增用户决策”建议单独扩成新 D 项的说明，它们不是被驳回的技术发现：

- “成功 Run 是否等于交付”没有新增决策：ADR-0014、产品人工验收协议和 FR-041 已明确普通 completed 不交付，`report_task_outcome(delivered)` 才能进入 `in_review`。
- “启动期 Extension UI 是否支持”没有新增决策：ADR-0022 已接受标准 `confirm/select/input/editor` Web bridge；FR-046 定义启动/运行/关闭 scope 及确定性失败。
- “dashi 字段 P0 范围”没有新增决策：排序、反馈、附件已分别进入 FR-049～FR-051；priority/labels/date/recurrence/assignee/依赖仍明确延期。

上述反证均来自当前 ADR/FR 的显式合同，而非实现者的默认推断。

## 10. 待用户决策 D-01～D-06

| 决策 | 当前推荐 | 被限制的范围 |
|---|---|---|
| D-01 P0 安装载体 | 自带锁版 Node runtime 的 CLI bundle；npm-only 作为开发预览 | 不限制领域/合同/G0；限制安装、升级、签名和正式发布产物 |
| D-02 Windows 10 是否正式支持 | 默认只承诺 Windows 11 x64；Windows 10 通过完整真机门禁后再纳入 | 不限制领域；限制 Windows 发布声明、平台 CI 和支持矩阵 |
| D-03 macOS Intel 是否首发正式支持 | 有 Intel 真机/CI 门禁才正式支持，否则明确实验 | 不限制领域；限制 macOS 发布产物、CI 和支持声明 |
| D-04 用户全局 Pi 资源/凭据来源范围 | 私有 runtime profile；显式决定全局资源来源；models 只读，auth 的写权限由 D-06 决定，不隐式加载 extensions/skills/prompts/settings | 限制 ResourceLoader、worker composition root、资源 manifest 和 FR-052；未决前不得隐式继承 |
| D-05 执行过的 Task 是否允许 P0 永久删除 | 保守方案：有历史引用的 Task 只能归档；完整删除以后用 tombstone/可验证擦除 | 限制删除 API、外键/schema、provenance、Trash 和 FR-037/FR-038；未决前拒绝级联删除 |
| D-06 OAuth refresh 是否可写用户全局 `auth.json` | 仅允许锁版 Pi OAuth refresh 在文件锁保护下写入，或选择严格只读并在过期时报错；不得隐式选择 | 限制 CredentialAdapter、multi-worker auth contract、刷新诊断和相关 Run；未决前禁止写全局 auth |

因此，**D-04/D-05/D-06 限制相关实现区块；D-01/D-02/D-03 主要限制正式发布与平台支持声明。**

## 11. 进入开发判断

当前判断严格限定为：**可进入 minimal contracts + G0 spike harness；不可进入完整业务开发；须第二次隔离复审。**

允许的下一步只包括：冻结 HTTP/SSE/IPC 最小 contracts 与 runtime validators，构造 Pi 0.84.1 worker、SQLite `DatabasePort`、OS lock/lease、进程树回收、private sessionDir、JSONL checkpoint 和资源过滤的 G0 harness，并运行故障注入。G0 任何一项失败都先修正 adapter/设计，不以“先做业务再补验证”绕过。

在第二次独立、隔离复审通过，且 D-04/D-05/D-06 的相关决策已分别约束实现区块前，不得进入完整 P0 业务纵向切片、生产迁移、完整 Web 文件闭环或发布候选版。D-01～D-03 未决时可以继续合同和 spike，但不得作相应 Windows/macOS/安装载体的正式发布承诺。

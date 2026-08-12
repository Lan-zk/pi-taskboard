# Pi Taskboard 独立产品与系统架构审查

> 审查日期：2026-08-11  
> 审查对象：重写后的 `product-design.md`、`high-level-design.md`（1.0-draft；历史快照）
> 审查性质：修订前、只读、独立审查；Sections 1–10 保留审查时点结论与原始行号
> 审查模型：`gpt-5.6-sol`，reasoning effort `max`
>
> 当前状态：1.1-draft 已完成本轮整改，尚未完成第二次独立、隔离复审。详见[审查后整改报告](./2026-08-11-post-review-remediation-report.md)；本文件 Sections 1–10 的“不通过”不因整改而改写。
> 上下文隔离：`fork_turns="none"`，未继承主线程对话或推理摘要  
> 原始结论：**不通过**

## 1. 审查边界与证据约定

审查员只获得并读取以下材料：

1. `E:\File\self\github\pi-taskboard\docs\grill\`：已确认的产品决策契约；
2. `E:\File\self\github\pi-taskboard\docs\design\product-design.md`；
3. `E:\File\self\github\pi-taskboard\docs\design\high-level-design.md`；
4. `E:\File\self\github\dashi-taskboard`；
5. 锁定版本 Pi 官方源码与文档：`@earendil-works/pi-coding-agent@0.84.1`，tag `v0.84.1`，commit `53fa77ccd8a279eb87e92294ef3687b03ff80112`。

审查没有读取 README 之外就停止，也没有把作者文档中的声明当成实现事实。Pi 能力结论均回到锁版源码、官方文档或测试；dashi 结论均回到具体实现、技能契约或数据库代码。

下文的 `product-design.md`、`high-level-design.md` 行号指向**修订前 1.0-draft**。审查后的 1.1-draft 会移动行号，因此本报告保留原始路径和行号作为审计快照，而不把它们改写成修订后的行号。

## 2. 总体结论

**不通过。**

设计已经正确建立 Task、Session、Run 分层、人工验收、SQLite 与 Pi JSONL 的事实源边界、SSE 重连、保守恢复，以及“Pi 没有内置 sandbox”的真实安全边界；React/Vite、Node daemon、SQLite、每 Session 独立 worker 的总体方向可行。

但修订前仍有 7 个 P0 缺陷：没有区分“Pi prompt 技术结束”和“Task 业务交付”；Inbox Task 不能进入现有执行模型；worker generation 与 Pi JSONL 单写者缺少持久排他闭环；停止后可能残留幽灵 steering；`recovery_required` 不会阻止后续 Run；Extension UI 无法覆盖无 active Run 的生命周期阶段；provisional Pi Session 无文件时无法按原设计保持身份恢复。若直接按该版本开发，可能错误送审、重复副作用、越过恢复提醒执行、worker 启动挂起或丢失 Session 身份。

安全边界描述本身诚实：修订前 `product-design.md:463-476` 与 Pi `packages/coding-agent/docs/security.md:3-53` 均明确没有强制 sandbox。主要缺口是单写者、恢复协议和本机 Web 内容安全，不是虚构了 sandbox。

## 3. P0 问题

### P0-1 缺少可验证的 Task 业务交付协议

- **证据**：`product-design.md:18-25,188-207,286-289` 要求 Agent 交付后进入 `in_review`；`high-level-design.md:378-385,400-415,872-892` 只有 `run_settled` 和笼统的 Task transition，没有交付意图。Pi `packages/coding-agent/docs/sdk.md:194-222`、`src/core/agent-session.ts:1116-1130,1267-1301` 表明 `prompt()` 只代表一次输入处理结束；`packages/agent/src/agent.ts:486-535` 表明底层错误可转成 assistant error event 后正常 resolve。dashi 则要求 Agent 写评论并显式移到 `in_review`，见 `dashi-taskboard/skills/manage-taskboard/SKILL.md:14-19`。
- **影响**：一次解释、澄清或失败回答可能被误当成交付；反过来，实现者若等待不存在的“交付完成事件”，Task 会永久停在 `in_progress`。
- **失败路径**：用户让 Agent“先解释现状，不修改代码”。Pi 正常回答并 settle；若 daemon 把 settle 当交付，Task 错误进入 `in_review`，否则当前协议又没有合法送审动作。
- **最小修正**：增加 Taskboard-owned `report_task_outcome(progress|delivered|blocked)` 工具或内联扩展。工具调用只记录同一 Run 的业务意图；仅在该 Run 已知成功结算后，由 daemon 原子校验 execution、actor、runId、worker generation，再执行 `in_progress -> in_review`。普通 `completed` 不改变 Task。

### P0-2 Inbox Task 的非项目执行无法由 schema 表达

- **证据**：ADR-0010 `docs/grill/adr/0010-task-inbox-before-project.md:10-18` 允许 Inbox Task 使用自己的 Task Directory 产生非项目产出；修订前 `high-level-design.md:607-615,660-665,894-907` 却要求 project context 和 context version。
- **影响**：P0 已承诺的 Inbox 执行在数据库层无法创建；伪造 Project 又违反“不猜测项目目录”的契约。
- **失败路径**：创建 `project_id=null` 的 Inbox Task，只要求在 `outputs/` 生成文档；系统无法创建合法 execution snapshot。
- **最小修正**：把执行上下文建模为判别联合 `project_context | task_directory_only`。后一种 project FK 可空，但 snapshot 必须冻结 Task Directory、Session Directory、显式附加文件和 `projectAccess=false`；代码目录工具须返回确定性错误。

### P0-3 worker generation 与 Pi JSONL 单写者没有持久排他闭环

- **证据**：`product-design.md:218,527-532` 要求 SQLite 保存 generation；`high-level-design.md:344-350` 要求每次启动递增，但 generation 只出现在会删除的 `session_runtimes`（`:740-757,936-953`），`sessions`（`:627-638`）没有单调计数器，daemon 启动又清理旧 runtime 投影（`:963-978`）。ADR-0020 `:12-16,28-30` 明确 Pi JSONL 没有跨进程排他；Pi `src/core/session-manager.ts:1015-1042` 直接 `appendFileSync`。Windows Job Object 在 `high-level-design.md:1120-1129` 被留作后续增强。
- **影响**：generation 可复用，历史事件唯一键可能碰撞；更严重的是旧 worker 与新 worker 可以同时写同一 JSONL、继续产生外部副作用。
- **失败路径**：generation 1 的 runtime 行被清除；daemon 崩溃后从 1 重建，而遗留 worker 或孙进程仍在，两个进程同时恢复同一 Session。
- **最小修正**：在 `sessions` 保存永不回退的 `next_worker_generation` 并事务分配；同时携带 boot/lease UUID；worker 打开 JSONL 前必须取得 per-session OS 排他锁；Windows P0 使用 kill-on-close Job Object 或等价约束，macOS 使用受测的 process group、IPC watchdog 与锁；daemon 只有证明旧 lease 释放后才能启动下一代。

### P0-4 steering 撤回或停止会留下 Pi 内存队列

- **证据**：`product-design.md:253-264` 与 ADR-0015 `:36-42` 承诺未交付 steering 可撤回；`high-level-design.md:266-289` 没有撤回端点，停止只有 abort。Pi `src/core/agent-session.ts:1335-1391` 表明 `steer()` 返回只表示入队；`:1547-1561` 的 `abort()` 不清队列；`:1513-1525` 和 `packages/agent/src/agent.ts:282-305` 表明只能整体 `clearQueue()`，没有按消息 ID 删除。
- **影响**：DB 已显示撤回或停止，但旧 steering 仍可能在下一个 Run 被消费。
- **失败路径**：Run A 工具执行中，steering 已进入 Pi 队列但还没形成 Turn；用户停止 A；worker 只 abort；Run B 的 prompt 启动时，旧消息被继续排空。
- **最小修正**：定义 `persisted -> dispatching -> accepted_by_pi -> observed_as_turn`；增加 steering cancel API；stop 必须在串行 worker 通道中依次 `abort()`、`clearQueue()`，用返回的字符串队列与 DB FIFO 对账。Pi 没有逐消息 ID，P0 每次只提交一条 steering；不能证明竞态结果时进入 `recovery_required`。

### P0-5 未解决的 `recovery_required` 不会阻止 queued Run

- **证据**：`product-design.md:320-330` 与 ADR-0015 `:38-42` 要求用户显式处置且不得自动重放；`high-level-design.md:843-870` 将它列为终态，但 scheduler `:920-934` 只校验 execution/context/resource，没有 recovery hold。
- **影响**：上一 Run 是否已经执行副作用尚不确定，后续 Run 却自动开始。
- **失败路径**：Run A 在工具调用后丢 ACK并进入 `recovery_required`，Run B 已 queued；scheduler 仍派发 B。
- **最小修正**：增加 Session/Execution 级 `recovery_hold`。`resolve-recovery` 必须以事务明确选择“解除 hold 并保留队列 / 取消队列 / 新建检查 Run”，而不是只写说明文本。

### P0-6 Extension UI 模型不能覆盖生命周期阶段、timeout 和 signal

- **证据**：`high-level-design.md:424-434` 在 worker ready 前 `bindExtensions()`；Pi `src/core/agent-session.ts:2237-2260` 显示绑定会同步触发 `session_start`。扩展可以此时等待 UI，但 `extension_ui_requests.run_id` 在 `high-level-design.md:728-738` 必填，桥接逻辑 `:522-532` 又要求把某个 Run 改成 `waiting_for_user`。Pi `src/core/extensions/types.ts:95-100` 还支持 `AbortSignal` 与 timeout。
- **影响**：合法扩展在启动阶段请求 confirm/input 时无法落表，worker 永远不能 ready；超时请求也可能永久挂起。
- **失败路径**：项目扩展在 `session_start` 中 `await ctx.ui.confirm(...)`；daemon 没有 runId，无法持久化和回传。
- **最小修正**：UIRequest 增加 `scope=runtime_start|run|runtime_shutdown`，`run_id` 可空；runtime 支持 `starting_waiting_ui`；timeout、signal、stop、channel close 原子转换为 `timed_out|canceled|orphaned`，且只能 resolve 一次。不支持的启动期 UI 必须确定性 `load_error`，不能挂起或静默确认。

### P0-7 provisional Pi Session 无文件时无法按原方案恢复

- **证据**：`product-design.md:218-223,268-272,496` 承认首条 assistant 前可能没有 JSONL；`high-level-design.md:424-430,963-970` 使用 `SessionManager.open(exactPath, ...)` 恢复。Pi `src/core/session-manager.ts:923-927` 在文件不存在时调用无参 `newSession()`，会生成新 ID；`:930-955` 生成原始 ID/路径；带指定 ID 的能力是 `SessionManager.create(...,{id})`，见 `:1514-1522`。
- **影响**：首次 assistant 前崩溃、idle 回收或只执行 extension command 后，恢复会产生新的 Pi ID，无法维持 DB 身份。
- **失败路径**：新 Session 首条输入是无需 agent cycle 的扩展命令，JSONL 未创建；idle 回收后按 exact path open，得到另一 ID。
- **最小修正**：定义 provisional 专用恢复：确认原路径不存在且没有 durable entry 后，用 `SessionManager.create(cwd, sessionDir, {id:persistedPiSessionId})` 重建，并原子更新新的 planned path；允许路径更新但 Pi ID 不变。

## 4. P1 问题

### P1-1 结束或接手 Execution 时，queued Run 的命运未定义

- **证据**：`product-design.md:241-251,335-343`；`high-level-design.md:660-693,894-907`。
- **影响**：旧 Session 的 queued Run 可能永久搁置、错误执行，或被含糊迁移。
- **失败路径**：Session A 有 queued B；当前 Run 结束后用户立即 handoff 到 C，A 的 execution 关闭而 B 仍引用旧 execution。
- **最小修正**：对 handoff、done、cancel、switch-task、project-move 定义事务矩阵。P0 推荐存在 queued/pending steering 时阻止动作，用户显式取消后继续；不得改写历史 Run 的 execution FK。

### P1-2 P0 承诺 Task 排序，但 schema/API 没有排序模型

- **证据**：`product-design.md:52-63`；`high-level-design.md:598-605,266-289`。dashi `server/database.mjs:349-385,1477-1516` 使用持久 `sort_order` 与 version 事务。
- **影响**：看板顺序只能存在前端内存，刷新漂移，并发移动无确定结果。
- **失败路径**：两个浏览器标签同时重排同一列，没有 rank/revision 可做 CAS。
- **最小修正**：增加 per-board/per-status rank、move endpoint、expected revision、中间值插入和重排规则，并测试并发冲突。

### P1-3 缺少文件上传、浏览、下载和 reveal API

- **证据**：ADR-0017 `:14-17,44`；`product-design.md:56-64,400-424`；`high-level-design.md:266-289`。dashi `server/app.mjs:2394-2426` 有 MIME、download disposition 和 sandbox CSP。
- **影响**：浏览器无法完成已承诺的上传和产出查看；实现者可能误做任意绝对路径读取 API。
- **失败路径**：用户在 Task Detail 上传文件或打开 Agent 输出，当前合同无对应端点。
- **最小修正**：定义 owner/file-ID 驱动的 multipart upload、list、inline/download、reveal；限制大小、数量、MIME、文件名与目标 class；temp + fsync + rename 后写 provenance；设置 `nosniff`、sandbox CSP 与严格 disposition，绝不接受浏览器任意绝对路径。

### P1-4 私有 `agentDir` 不会自动排除全局 `~/.agents/skills`

- **证据**：`product-design.md:559-563`、`high-level-design.md:424-431` 的隔离声明；Pi `packages/coding-agent/docs/sdk.md:332-365` 以及 `src/core/package-manager.ts:2375-2379,2457-2478` 表明固定的 `~/.agents/skills` 仍会被发现。
- **影响**：D-04 推荐实现仍可能运行未显示、未确认的全局 skill。
- **失败路径**：私有 agentDir 为空，但用户 home 有 `~/.agents/skills/foo`，worker 仍发现 foo。
- **最小修正**：使用 `skillsOverride` 或等价过滤按 metadata/path 排除全局目录，同时保留用户已确认的 project `.agents/skills`；用伪造 home 的 fixture 验证资源清单。

### P1-5 “只读 auth/models”与 OAuth 刷新冲突

- **证据**：`product-design.md:561`、`high-level-design.md:427,1345`；Pi `src/core/model-runtime.ts:172-181` 默认创建可写存储，`src/core/auth-storage.ts:157-201,328-350,450-481` 会加锁写回，`packages/ai/src/auth/resolve.ts:122-159` 在 OAuth 过期时调用 `credentials.modify()` 持久刷新。
- **影响**：要么 Taskboard 意外写全局凭据，要么只读适配导致 OAuth 到期后 Run 失败。
- **失败路径**：使用即将过期的 OAuth 凭据启动 Run；现设计既未授权 refresh 写，也没有私有凭据生命周期。
- **最小修正**：明确凭据所有权。推荐仅允许 Pi 通过自身锁刷新全局 auth，并如实告知；models/cache 使用 Taskboard 私有路径。若禁止写入，则明确 OAuth 到期需要外部 CLI 重新登录。

### P1-6 扩展命令可替换 Session 或操作 tree，不能只禁止宿主调用 `newSession`

- **证据**：`high-level-design.md:432-444`；Pi `src/core/extensions/types.ts:349-387` 暴露 `newSession/fork/navigateTree/switchSession/reload`，`src/core/extensions/runner.ts:280-294,414-430,753-789` 表明未绑定时部分默认返回“未取消”但没有执行。
- **影响**：扩展可能认为 replacement 成功而 Taskboard DB/worker 未变化；直接绑定官方动作又会绕过 daemon 所有权。
- **失败路径**：项目命令调用 `ctx.newSession()` 后继续按“新会话”工作，实际仍在旧 Session。
- **最小修正**：显式绑定所有 command actions。P0 对 new/fork/navigate/switch 返回 `cancelled:true` 和结构化 unsupported diagnostic；reload 只通过 daemon resource generation 安全重建。

### P1-7 项目资源变化后重建没有检测触发器

- **证据**：`high-level-design.md:502-520,924-932,1274-1282` 定义 fingerprint 和 reload，却未定义权威重算时点。
- **影响**：idle worker 可无限使用旧 AGENTS、settings 或扩展。
- **失败路径**：Run A 后修改 `.pi/settings.json`，Run B 复用 ready worker，无任何变化检测。
- **最小修正**：每次 Run admission 前重算权威 fingerprint；watcher 只作提示。不同则 `reload_pending`，旧 worker 禁止接新 Run，安全点重建。

### P1-8 受管目录缺少全局 allocation 与 managed-root version

- **证据**：`high-level-design.md:1079-1089` 依赖 managed root version，但 `:557-565,598-638` 没有相应 schema；Task/Session 路径也没有跨 owner 的唯一 path key。
- **影响**：Windows 大小写、slug 或短 ID 碰撞可能让两个实体分配同一路径；根目录变更后无法追踪 allocation 来源。
- **失败路径**：Task 与 Session 产生大小写等价路径，DB 均接受，第二次实体化才碰撞。
- **最小修正**：增加 `managed_roots` 和 `managed_directory_allocations`，规范化绝对 `path_key` 全局唯一，保存 owner、root revision、状态和 marker identity；实体引用 allocation ID。

### P1-9 JSONL 增量对账 checkpoint 没有落入 schema

- **证据**：`high-level-design.md:1021-1033` 要求 offset/hash/leaf；`:625-715` 无对应字段或表。
- **影响**：只能反复全量扫描，也无法可靠识别截断、同尺寸覆盖或 branch mismatch。
- **失败路径**：DB 投影后 JSONL 被截断并追加成相同大小，没有 prefix hash/leaf 可判断。
- **最小修正**：增加 `session_projection_state(session_id,file_size,last_offset,prefix_hash,last_entry_id,expected_leaf_id,format_version,updated_at)`，与 projection upsert 同事务提交。

### P1-10 Task 状态机不是可机械执行的 actor 矩阵

- **证据**：`product-design.md:200-207` 只列部分规则；`high-level-design.md:872-892` 用“合理范围”兜底。
- **影响**：不同 handler 会各自解释 user/agent 权限、execution 与队列副作用。
- **失败路径**：用户尝试 `blocked -> done`、`backlog -> in_review`，或 Agent 尝试 `todo -> blocked`，文档无法给出唯一 HTTP 结果。
- **最小修正**：提供完整 7×7×actor 转换表、错误码以及 execution/queue/activity 副作用；用 table-driven tests 覆盖全部组合。

### P1-11 缺少模型文本和文件内容的同源 Web 安全合同

- **证据**：`high-level-design.md:216-227` 使用同源、带实例 cookie 的 API；`product-design.md:463-476` 未约束 Markdown/raw HTML/URL/file serving。dashi `server/app.mjs:1632-1635,2417-2425` 设置 `nosniff` 与附件 sandbox CSP。
- **影响**：恶意模型输出或同源 HTML/SVG 可能形成存储型 XSS，并携带实例 cookie 调用 daemon。
- **失败路径**：模型输出 raw HTML，或产出包含脚本的 SVG/HTML，Task Detail 直接同源渲染。
- **最小修正**：Markdown 禁止 raw HTML；URL scheme allowlist；外链 `noopener`；inline 文件仅允许受控 MIME，使用 sandbox CSP、`nosniff` 和 attachment fallback；主 SPA 设置严格 CSP。

## 5. P2 问题

### P2-1 SQLite 中含 NULL 的唯一约束不能防止重复来源关系

- **证据**：`high-level-design.md:650-658` 对可空 `source_run_id` 使用 `UNIQUE(task_id,session_id,kind,source_run_id)`。
- **影响**：SQLite 允许多行 NULL，同一非 Run 来源关系可重复。
- **失败路径**：两次插入相同 `source` link 且 `source_run_id=NULL`，均成功。
- **最小修正**：分别建立 NULL/NOT NULL partial unique indexes，或用 `COALESCE` expression unique index。

### P2-2 Session 文件布局与 Pi 实现不符

- **证据**：`high-level-design.md:172-185` 写成 `sessions/<session-id>.jsonl`；Pi `src/core/session-manager.ts:930-955` 实际使用 `<timestamp>_<session-id>.jsonl`。
- **影响**：doctor、备份或实现者会按错误规则反推路径。
- **失败路径**：按 `<id>.jsonl` 查找，实际文件不存在。
- **最小修正**：文件名视为不透明值，始终使用 DB 保存的 exact path。

### P2-3 SSE 合同自相矛盾且 delta 无结构

- **证据**：`high-level-design.md:293-304` 使用 `delta: unknown` 且无 schemaVersion；`:1220-1226` 又要求实现时增加 schemaVersion。
- **影响**：Browser 和 daemon 可以各自实现不兼容结构，无法做兼容拒绝或大小限制。
- **失败路径**：服务端升级 delta shape，旧页面仍尝试解释并静默损坏状态。
- **最小修正**：冻结带 `schemaVersion` 的判别联合事件；定义 snapshot、entity-upsert、entity-delete、run-delta、notification 等结构、每类大小上限及未知版本处理。

### P2-4 性能与浏览器门禁不可复现

- **证据**：修订前 HLD 的性能/浏览器门禁只描述目标，没有固定参考硬件、fixture、冷/热缓存、并发、样本数、percentile 算法和候选版浏览器版本。
- **影响**：同一指标在不同机器和浏览器上没有可比性，无法成为发布 gate。
- **失败路径**：开发机通过“首屏/重连延迟”，CI 或候选版因样本和缓存不同得到完全不同结论。
- **最小修正**：发布 manifest 固定硬件档位、OS、Node/Pi/浏览器版本、fixture、预热、并发、样本量和 percentile 算法；Windows/macOS 分别保存报告。

### P2-5 模型与思考级别的持久化归属不清

- **证据**：`product-design.md:117,345-356` 要求 Run snapshot 冻结模型选择；`high-level-design.md:353-360` initialize 携带 model，但 schema/API 没有 Session 默认 provider/model/thinking 或 Run 显式选择字段。
- **影响**：queued Run 在重启或全局默认变化后可能使用另一模型。
- **失败路径**：Run 排队后用户修改默认模型；派发时无法判断应使用创建时还是当前值。
- **最小修正**：增加 app settings、Session preference 和 Run snapshot 的规范化 provider/model/thinking；不可用时确定性报错，不静默换模。

### P2-6 `run_events` 与 `activities` 边界和 payload 约束不清

- **证据**：`high-level-design.md:464-476` 将工具事件同时写 RunEvent 与 activity；表定义在 `:710-715,783-790`，但没有 DB payload 大小、敏感字段或保留规则。
- **影响**：重复存储、通知噪声，大 stdout、文件正文或秘密进入 SQLite。
- **失败路径**：同一个巨大工具结果同时成为 run event payload 和 activity metadata，数据库持续膨胀。
- **最小修正**：run_events 只保留受限技术摘要；activities 只保留业务变化并可引用 run_event ID；禁止原始 stdout/file body/secret，规定单项上限与保留策略。

### P2-7 G0 顺序与“业务开发前”声明矛盾

- **证据**：`high-level-design.md:1272-1282` 声明 G0 在业务开发前；`:1319-1323` 的顺序却先做 domain/DB migration 再做 G0。
- **影响**：Pi、SQLite 或平台 spike 失败时，已冻结 schema 与领域实现会返工。
- **失败路径**：先完成 migrations，随后发现 provisional、UI bridge 或 `node:sqlite` 假设不成立。
- **最小修正**：改为“最小 contracts/spike harness -> G0 -> schema/domain vertical slice”。

### P2-8 基础 ID 类型仍留给实现者任选

- **证据**：`high-level-design.md:73-83` 写“UUIDv7/ULID 之一”。
- **影响**：contracts、validator、fixture 和跨进程实现可能出现两套格式。
- **失败路径**：Web 生成 ULID，daemon schema 只接受 UUIDv7。
- **最小修正**：冻结 UUIDv7 并提供运行时 validator；业务 FIFO 使用显式 ordinal，不依赖 ID 排序。

## 6. dashi 中最值得借鉴但修订前遗漏的设计

1. **显式 Agent 完成协议**：`skills/manage-taskboard/SKILL.md:12-19` 与 `references/cli.md:65-94` 将读取 Task、CAS 到 `in_progress`、执行、验证、写评论、CAS 到 `in_review` 组成完整工作流。Pi Taskboard 应把它转成宿主工具和 daemon actor policy，不只依赖 prompt 文案。
2. **持久排序与乐观版本**：`server/database.mjs:349-385,1477-1516` 的 `sort_order + version` 能保证刷新和并发移动的一致性。
3. **Task 级反馈历史**：`server/database.mjs:387-416` 将评论与 AI Session 分开；Agent 执行前读取评论，见 `skills/manage-taskboard/SKILL.md:14-18`，有利于验收和 handoff。
4. **附件生命周期与内容安全**：附件归属见 `server/database.mjs:418-429`；输入附件验证和受限临时目录见 `server/ai-chat.mjs:259-295,460-513`；内容服务见 `server/app.mjs:2394-2426`。应借鉴其契约和安全响应，再接入 Taskboard provenance。
5. **关系语义**：`skills/manage-taskboard/references/cli.md:98-127` 对 parent、blocks、blocked_by、related 做去重、自关联和跨 Project 限制，适合 P0 后的依赖设计。
6. **priority、labels、日期、assignee 的扩展方向**：实现证据在 `server/database.mjs:358-377`。审查建议 P0 先补排序、反馈、附件；priority/labels、日期、recurrence、assignee、依赖按真实需求延期。

## 7. 不适合照搬的 dashi 实现

1. **Codex CLI、sandbox、approval 和 thread resume**：`server/ai-chat-process.mjs:163-217` 依赖 `codex exec --json` 与 Codex 专属能力；Pi 应使用锁版 SDK、SessionManager 和 extension bridge。
2. **Codex JSONL 事件归一化**：`server/ai-chat-process.mjs:315-332` 的 `item.started/updated/completed` 不是 Pi 事件模型。
3. **Unix 负 PID/process group 与 macOS Tauri launcher**：`server/ai-chat-process.mjs:335-370` 和 `src-tauri/src/main.rs:1-10` 不能承担 Windows P0 supervisor。
4. **启动时把所有 running Run 一律标 interrupted**：`server/database.mjs:1176-1201` 没有处理 Pi JSONL、工具副作用和 IPC ACK 不确定性；Pi Taskboard 必须保留 `recovery_required`。
5. **Task 强制 Project 和单一 thread_id**：`server/database.mjs:349-361` 与 Inbox、多 Session 历史、单 execution focus 不兼容。
6. **临时 per-turn 附件替代正式文件系统**：`server/ai-chat.mjs:489-510` 不能替代 Task Directory、source reference、copy hash 和 output provenance。
7. **Codex sandbox 文案**：Pi `packages/coding-agent/docs/security.md:31-53` 明确没有内置 sandbox，不能原样迁移 read-only/workspace-write/danger-full-access。

## 8. Pi 能力不足或版本敏感部分

- `prompt/steer/followUp/subscribe/abort`、services-first 构造、private sessionDir、`bindExtensions` 和 custom entry 在 0.84.1 中存在，worker adapter 总体可实现。
- Pi 没有 Taskboard message ID、逐条队列查询或逐条取消；只有字符串镜像和整队列 clear。Taskboard 必须持久化身份并串行投递。
- 首条 assistant 前 JSONL 不落盘，也没有跨进程文件锁；provisional 恢复和 OS 排他必须由 Taskboard 补齐。
- `bindExtensions()` 会触发生命周期事件；dialog 有 signal/timeout；命令上下文可以替换 Session。这些都必须进入 adapter contract tests。
- 私有 agentDir 仍发现固定的 `~/.agents/skills`，必须显式 override/filter。
- OAuth 正常刷新会持久修改凭据；“只读全局 auth”不是现成行为。
- Pi 没有内置 sandbox；本报告不把目录护栏当成强安全隔离。
- 顶层包锁到 0.84.1 仍不够：其 Pi 家族依赖在 `packages/coding-agent/package.json:45-66` 使用范围版本，正式构建必须 lockfile、overrides 与 integrity 一起冻结。
- Pi engine 要求 Node `>=22.19.0`（`packages/coding-agent/package.json:100-106`）；Taskboard 选择 Node 24.18.0 仍需 Windows/macOS 自己的真机门禁。
- 审查因材料边界没有联网复核 Node、浏览器、Fastify、Vite 的“当前版本”声明；发布前必须重新验证时效性。

## 9. 审查员当时提出的待决策建议

以下是审查结束时的建议快照，不等于主 Agent 最终认定每项都需要用户再次决策：

1. 安装载体：推荐自带锁版 Node runtime 的 CLI bundle；npm-only 作为开发预览。
2. Windows 10：推荐首发只承诺 Windows 11 x64，真机门禁后再扩展。
3. macOS Intel：推荐先标实验，独立真机/CI与产物通过后转正式。
4. 全局资源与凭据：推荐私有 agentDir、自定义过滤未显式启用的全局资源；OAuth refresh 是否可写全局 auth 需明确。
5. 历史 Task 永久删除：推荐 P0 只归档，不做不可逆清除。
6. 成功 Run 是否自动代表交付：推荐否，必须显式 `report_task_outcome(delivered)`。
7. 无 active Run 的阻塞 Extension UI：推荐支持 runtime-scoped durable UI；若不支持则确定性加载失败。
8. dashi 字段范围：排序、Task 反馈和附件进入 P0；priority/labels/dates/recurrence/assignee/关系延期。
9. OAuth 凭据变更权：若不允许 refresh 写全局 auth，则接受 token 到期后失败并要求外部 Pi CLI 登录；推荐允许仅限 refresh 的加锁写入。

## 10. 原始最终开发门禁

- [ ] 显式 Task outcome/delivery 协议冻结，普通 Run 完成不自动送审。
- [ ] Inbox `task_directory_only` schema/API/E2E 通过。
- [ ] Session generation 持久单调并含 boot/lease fence。
- [ ] 每个 Pi JSONL 有真实 OS 排他锁；daemon/worker/tool orphan 故障注入通过。
- [ ] provisional 无文件恢复保持 Pi ID；extension-only 与首轮 crash 测试通过。
- [ ] steering 持久化、ACK、Turn 观测、撤回、stop/clearQueue 对账全覆盖。
- [ ] unresolved recovery hold 阻断后续 Run，用户处置后才恢复调度。
- [ ] Execution 关闭/handoff 对 queued Run 与 pending steering 有确定事务规则。
- [ ] Extension UI 覆盖 startup/run/shutdown scope、timeout、signal、stop、断线和重复响应。
- [ ] 所有 extension command lifecycle actions 显式绑定或确定性拒绝。
- [ ] 资源过滤测试证明私有 profile 不加载 `~/.agents/skills` 等未启用资源。
- [ ] OAuth/auth/models 所有权决定，并通过多 worker 与外部 Pi 并发测试。
- [ ] 每次 Run admission 重算 resource fingerprint，旧 worker 不接新版本 Run。
- [ ] Task rank、move API 与并发 revision 测试通过。
- [ ] managed root/allocation/path_key 全局唯一与双平台冲突测试通过。
- [ ] JSONL projection checkpoint、prefix hash、leaf mismatch 和截断恢复测试通过。
- [ ] 完整 Task transition × actor × side-effect 矩阵冻结并生成表驱动测试。
- [ ] upload/list/content/download/reveal、provenance、CSP、MIME 和 Trash 测试通过。
- [ ] SSE/HTTP/IPC 使用版本化运行时 schema、大小上限及正反例测试。
- [ ] Windows Job Object（或等价约束）与 macOS process group/IPC watchdog 真机通过。
- [ ] Node/Pi 家族版本、integrity、浏览器版本进入 release manifest，并联网复核时效性。
- [ ] 性能基准固定硬件、fixture、缓存、并发与统计方法。
- [ ] P0/P1 缺陷全部关闭，或由用户明确接受缩小后的范围。

## 11. 主 Agent 复核与处置（审查后）

主 Agent 逐项回到锁版 Pi 0.84.1 源码和 dashi 实现复核。审查列出的技术事实均有充分证据，**没有驳回任何技术发现**。处置如下：

| 审查意见 | 处置 |
|---|---|
| 7 个 P0 | 全部采纳，写入正式设计 1.1-draft 的产品语义、协议、数据模型、恢复流程与门禁。 |
| 11 个 P1 | 全部采纳；排序、Task 反馈、文件上传/查看被纳入 P0 闭环，其余按对应协议或门禁修正。 |
| 8 个 P2 | 全部采纳为合同明确化、数据约束、实施顺序或可复现门禁修正。 |
| “成功 Run 是否等于交付”作为新用户决策 | 不新增决策。ADR 与已确认的 dashi 语义已经规定 Agent 交付到 `in_review`、用户最终 `done`；`report_task_outcome` 是把既有语义变成可机械验证协议。 |
| “启动期 Extension UI 是否支持”作为新用户决策 | 不新增决策。已接受的项目资源与 Web UI bridge 范围要求支持标准阻塞交互；文档补齐 lifecycle scope 和失败行为，不改变产品范围。 |
| “dashi 字段的 P0 范围”作为新用户决策 | 不新增决策。排序、反馈、附件是现有流程闭环所必需；priority、labels、日期、recurrence、assignee、依赖继续延期。 |
| OAuth refresh 是否可写全局 auth | 新增为唯一的后审查待用户决策 D-06；在决定前必须通过凭据适配边界隔离，不得偷偷写入。 |

原始结论保持为“不通过”，因为它描述的是修订前 1.0-draft，不能被后续作者自行追溯改成“通过”。1.1-draft 对这些问题的修订由主 Agent 做一致性复核，但**尚未经过第二次独立、隔离上下文复审**。

本节只记录主 Agent 的后续处置，不是第二次独立审查结果。P0/P1/P2 的逐条证据、未采纳建议说明、D-01..D-06 约束和进入开发判断见[审查后整改报告](./2026-08-11-post-review-remediation-report.md)。

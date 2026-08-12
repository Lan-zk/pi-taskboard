# 已采用的推荐默认项

| 项 | 值 |
|---|---|
| 状态 | 已并入正式设计 1.1-draft；本文件作为同步参考 |
| 日期 | 2026-08-11 |
| 依据 | 用户授权低风险分支采用推荐方案，并以 dashi-taskboard 的产品语义为基线 |
| 证据快照 | `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112` (`v0.84.1`)；`refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b` |

本文件只记录不会改变 Pi Taskboard 核心产品语义、且已并入 1.1-draft 的默认项。会改变 P0 范围、安全承诺、平台范围或用户心智的事项仍放在[开放决策](./open-decisions.md)中逐项确认。

## Task 状态与验收

- 沿用 dashi-taskboard 的七个状态：`backlog`、`todo`、`in_progress`、`in_review`、`blocked`、`done`、`canceled`。
- Agent 在一次已知成功的 Run 中显式报告 `delivered` 后，Task 才进入 `in_review`，界面显示为“待你确认”；普通 Run `completed` 不等于交付，只有用户明确验收后才进入 `done`。
- Run 的 `completed`、`failed` 或 `interrupted` 是执行事实，不直接等同于 Task 的业务状态。失败或中断不会静默把 Task 改成 `blocked`。
- 以上规则由服务端状态机保证，不只依赖 Agent 遵守提示词。
- Agent 不得调用通用 Task transition；任何此类请求统一返回 403 `AGENT_TASK_TRANSITION_FORBIDDEN`，只有成功 Run 中经 daemon 校验的 `report_task_outcome(delivered)` 才能派生 `in_progress → in_review`。

证据：固定 commit `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b` 的状态枚举位于 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:shared/domain.mjs:1`；“待你确认”位于 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:web/src/components/BoardColumn.tsx:16`；Agent 交付与用户验收规则位于 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:skills/manage-taskboard/SKILL.md:14`。

## Run 停止、恢复与消息队列

- 停止操作只终止当前 Run，保留 Session、历史记录、工作目录和已产生的修改。
- 服务重启后先对账；可证明未完成的遗留 Run 收敛为 `interrupted`。若无法确认某项有副作用的操作是否已经执行，标记 `recovery_required` 并建立 recovery hold，不得自动重放或继续派发同 Session/Execution 的后续 Run。
- 用户重试时创建新的 Run；旧 Run 保留为审计记录。
- queued Run 在创建事务中冻结不可变资源快照 F1；dispatch admission 重新读取权威 F2，若不一致，旧 Run 在 dispatch 前失败为 `RESOURCE_SNAPSHOT_STALE`，不得静默改写或以 F2 执行；用户必须显式重试/创建新 Run 才能冻结 F2。
- 同一 Session 同时最多一个活跃 Run。活跃 Run 中默认发送 steering；用户明确选择“稍后执行”时进入 follow-up 队列。
- follow-up 队列按 FIFO 执行；尚未执行的消息可编辑或撤回。P0 不提供手工拖拽排序。Pi steering 每次只 dispatch 一条；仍是 DB-only 的未派发 steering 可撤回而当前 Run 继续，文本只退回 UI 草稿；进入 dispatching/accepted 或 ACK/Turn 不确定后必须串行 `abort + clearQueue` 对账，边界明确则当前 Run `interrupted`，否则 `recovery_required`，同一 Run 不恢复。
- recovery inspection 不释放 hold：选择 `inspection_run` 只把 hold 置为 `inspecting`，仅 priority inspection Run 可绕过，旧 FIFO 继续停放；inspection terminal 后用户仍明确选择 `keep_queue` 或 `cancel_queue` 才解除 hold。
- worker crash 恢复分两支：已有有效 JSONL 时用 SQLite 保存的 exact path 精确 `open()`；缺失/零字节且没有 durable entry 时用持久 Pi ID 的 `create(...,{id})`，路径可更新但 ID 不变；非法非空文件进入 `recovery_required`。

证据：固定 commit `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b` 的中断与恢复测试位于 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:test/ai-chat-runner.test.mjs:273` 和 `:406`；固定 commit `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112` (`v0.84.1`) 的 Pi 原生 steering/follow-up 见 `refer/pi@53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/README.md:222-231`。

## 归档、删除与受管目录

- Task 和 Session 默认先归档，可从归档区恢复；归档/恢复是已采用默认。永久删除的对象与条件仍由 D-05 决定，D-05 未决前，执行过的 Task 或有历史引用的对象不进入永久删除实现承诺。
- Project 仍有关联的活跃或已归档 Task 时不能删除。
- 永久删除前展示影响范围并二次确认。
- 对 D-05 最终授权的永久删除，业务记录默认仍保留 Session Directory 或 Task Directory；若用户还要清除文件，作为独立选择“移入系统回收站”，不直接递归硬删除。D-05 未决前不开放执行过 Task 的永久删除。
- P0 不按时间自动删除 `work/` 或 `outputs/`；先提供占用空间和手工清理入口。
- daemon upload/copy 在落盘成功后写 provenance；Pi 工具或 shell 的写改删在 post-tool 与 post-Run reconciliation 中对账。扫描只产生 `discovered`/`external_edit`，不自动取得业务 ownership，也不把来源文件静默变成产出。

证据：固定 commit `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b` 的归档删除规则见 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b:server/database.mjs:1583-1604`，Project 非空时拒绝删除见同文件 `:785`。Pi Taskboard 的受管目录可能含用户产出，因此不照搬 dashi 对应用独占附件的级联删除。

## 本机服务、运行时与资源上限

- P0 是单用户、本机、loopback-only 产品，不开放 LAN、云端或多人协作入口。
- 每个活跃 Session 仍使用独立 worker；不同 Session 可以并发。默认最多同时运行 3 个 worker，超过后 FIFO 排队，设置中可调。
- worker 使用随应用锁定版本的 Pi SDK，避免行为随用户全局安装的 `pi` 命令漂移；主服务与 Pi runtime 继续隔进程，并保留 runtime adapter 边界。
- 只有在技术验证证明 SDK 无法覆盖必要能力时，才把 `pi --mode rpc` 作为替代实现；这不是用户需要理解或选择的产品选项。
- P0 只承诺普通本地磁盘路径。UNC、网络盘、逐目录大小写敏感和复杂 reparse/symlink 边界先明确拒绝并给出可理解错误，待真机矩阵通过后再扩大支持。
- P0 不实现强制 sandbox 或仿制 dashi/Codex 的三级权限；worker 继承当前本机用户权限，受管目录只是默认工作上下文。界面必须如实说明这一点，见 ADR-0019。
- P0 的系统浏览器版本同时正式支持 Windows 与 macOS；Linux 实验。未来桌面壳优先 Electron，但不进入 P0，见 ADR-0023、ADR-0024。

## 通知与暂缓能力

- P0 先实现应用内未读与状态提醒，重点覆盖“待验收、阻塞、失败/恢复需要处理”。浏览器或系统通知是后续可选增强。
- Session tree/fork/clone、终端模拟器、自动拉起独立 Pi TUI 窗口、复杂 provider 配置和 automation 不进入 P0。
- 模型与 reasoning effort 从锁版 Pi 的 catalog 读取，首版只提供基础选择。
- Project 资源的授权状态与 `reload_pending` hold 持久化；`reload_pending` 是 fingerprint 失配后的 derived UI 状态，daemon 重启不清除 hold，只有新 generation 提交新 fingerprint/checkpoint 后才恢复调度。D-04（仍待确认）仅决定 auth/models 作为凭据/模型来源及其他全局资源范围：`models.json` 只读，`auth.json` 写权限只由 D-06 决定。
- `runtime_start`、`run`、`runtime_shutdown` 的 Extension UI request 都持久化、可刷新并支持显式 Cancel；unsupported UI 永不自动确认。`run` scope 以 unsupported reason 保持等待，只能由显式 cancel 或 stop/cancel Run 退出；runtime scope 可取消/停止且不伪造 Run。

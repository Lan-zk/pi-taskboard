# 已采用的推荐默认项

| 项 | 值 |
|---|---|
| 状态 | 工作共识；后续同步到正式设计 |
| 日期 | 2026-08-11 |
| 依据 | 用户授权低风险分支采用推荐方案，并以 dashi-taskboard 的产品语义为基线 |

本文件只记录不会改变 Pi Taskboard 核心产品语义的默认项。会改变 P0 范围、安全承诺、平台范围或用户心智的事项仍放在[开放决策](./open-decisions.md)中逐项确认。

## Task 状态与验收

- 沿用 dashi-taskboard 的七个状态：`backlog`、`todo`、`in_progress`、`in_review`、`blocked`、`done`、`canceled`。
- Agent 完成一次成功执行后，Task 默认进入 `in_review`，界面显示为“待你确认”；只有用户明确验收后才进入 `done`。
- Run 的 `completed`、`failed` 或 `interrupted` 是执行事实，不直接等同于 Task 的业务状态。失败或中断不会静默把 Task 改成 `blocked`。
- 以上规则由服务端状态机保证，不只依赖 Agent 遵守提示词。

证据：dashi 的状态枚举位于 `E:\File\self\github\dashi-taskboard\shared\domain.mjs:1`；“待你确认”位于 `E:\File\self\github\dashi-taskboard\web\src\components\BoardColumn.tsx:16`；Agent 交付与用户验收规则位于 `E:\File\self\github\dashi-taskboard\skills\manage-taskboard\SKILL.md:14`。

## Run 停止、恢复与消息队列

- 停止操作只终止当前 Run，保留 Session、历史记录、工作目录和已产生的修改。
- 服务重启后先对账；遗留的 `running` Run 收敛为 `interrupted`。若无法确认某项有副作用的操作是否已经执行，标记 `recovery_required`，不得自动重放。
- 用户重试时创建新的 Run；旧 Run 保留为审计记录。
- 同一 Session 同时最多一个活跃 Run。活跃 Run 中默认发送 steering；用户明确选择“稍后执行”时进入 follow-up 队列。
- follow-up 队列按 FIFO 执行；尚未执行的消息可编辑或撤回。P0 不提供手工拖拽排序。

证据：dashi 的中断与恢复测试位于 `E:\File\self\github\dashi-taskboard\test\ai-chat-runner.test.mjs:273` 和 `:406`；Pi 原生区分 steering/follow-up，见 `D:\WorkLocal\HuanJ\nodejs\node_modules\@earendil-works\pi-coding-agent\README.md:222-231`。

## 归档、删除与受管目录

- Task 和 Session 默认先归档，可从归档区恢复；只有已归档对象才能永久删除记录。
- Project 仍有关联的活跃或已归档 Task 时不能删除。
- 永久删除前展示影响范围并二次确认。
- 删除业务记录默认保留 Session Directory 或 Task Directory。若用户还要清除文件，作为独立选择“移入系统回收站”，不直接递归硬删除。
- P0 不按时间自动删除 `work/` 或 `outputs/`；先提供占用空间和手工清理入口。

证据：dashi 仅允许永久删除已归档 Task，见 `E:\File\self\github\dashi-taskboard\server\database.mjs:1583-1604`；Project 非空时拒绝删除，见同文件 `:785`。Pi Taskboard 的受管目录可能含用户产出，因此不照搬 dashi 对应用独占附件的级联删除。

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

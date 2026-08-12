# ADR-0008：用户领域模型只保留 Project、Task、Session

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

Pi Taskboard 的主要界面只要求用户理解三个核心对象：

- `Project`：长期容器，配置一个主要目录和零到多个附加目录；
- `Task`：可跟踪目标，拥有状态、产出和执行历史；
- `Session`：普通 Pi 对话；未关联 Task 时显示为“临时会话”。

`Workspace` 和 `Development Context` 不作为用户需要创建、管理或理解的顶层对象。

## 内部实现

为记录工作上下文、路由和历史审计，系统仍需保存每次运行实际使用的主要目录、附加目录、分支/worktree 和上下文边界信息。该内部值称为 `Execution Context Snapshot`，不能因为 Project 配置后来变化而被改写；它不是安全访问控制，P0 的真实安全边界按 ADR-0019。

## 影响

- “临时会话”不是另一种 session type，而是从未以某个 Task 为上下文创建、当前也没有正式执行 Task 的用户界面状态。
- Session 与 Task 不是简单的 `Session.taskId` 一对一关系；完整关系见 ADR-0012。
- Task 相关正式产出绑定到按规则生成的 Task Directory。
- 无任务 Session 仍需受管的 Session Directory，作为默认工作上下文；从中创建 Task 后，既有文件按 ADR-0016 保留在来源 Session，需要时再复制到独立 Task Directory。

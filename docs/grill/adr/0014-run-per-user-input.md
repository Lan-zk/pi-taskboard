# ADR-0014：每次顶层用户请求产生一个 Run

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

当 Session 没有活跃 Run 时，用户提交一次新的顶层请求，Pi Taskboard 就为处理该请求创建一个 Run。

- Run 记录在服务端接受并持久化用户输入后创建，初始可以处于 `queued`；
- worker 真正开始处理该输入时，Run 进入 `running`；
- Run 在对应顶层输入已知结束、执行失败、被用户停止或进入恢复待处理时结束；
- Session 在 Run 结束后继续存在，并保留完整上下文；
- 当前 Run 已结束后提交的后续输入创建新的 Run，不复用旧 Run 的生命周期；
- 停止 Run 只停止当前执行，不等于关闭或删除 Session。

活跃 Run 期间提交的补充消息和后续消息由 ADR-0015 定义：补充消息加入当前 Run，后续消息排队创建下一个 Run。

## Turn 与 Run

`Turn` 是对话中的语义轮次：一次用户输入以及由它产生的 Pi 回复和活动。

`Run` 是从一个顶层请求开始、持续到 Agent 稳定结束的执行尝试。没有中途补充时，一个 Run 通常只包含一个用户 Turn；有 steering 补充时，一个 Run 可以包含多个 Turn。若未来支持对同一顶层请求重试，重试应创建新的 Run，并保留原 Run 的失败或中断记录；是否在界面上仍归入同一请求，后续结合重试交互决定。

## 与 Session Worker 的区别

Run 不等于 worker 进程生命周期：

- 一个持续存活的 worker 可以先后处理多个 Run；
- worker 可以在两个 Run 之间退出，并在恢复 Session 时重新创建；
- worker 崩溃会使当前 Run 失败或中断，但不会删除 Session 和已完成的 Run。

因此，不能仅依据进程 PID 判断 Run 的业务状态。

## 并发边界

首版中，同一个 Session 同一时刻最多有一个活跃 Run。用户在活跃 Run 期间再次发送消息时，按 ADR-0015 选择补充当前执行或排队成为后续 Run，不得静默启动第二个并发 Run。

## 持久化要求

每个 Run 至少记录：

- 所属 Session；
- 对应的用户输入或 Turn；
- 创建、开始和结束时间；
- `queued`、`running`、`completed`、`failed`、`interrupted` 等状态；
- 终止原因或错误摘要；
- 当时的 Task 执行关系与 Execution Context Snapshot；
- 产生的事件、工具活动和产出引用。

这些记录用于刷新恢复、停止、失败诊断和历史回放，不要求用户把 Run 当作第四个顶层对象管理。

Run 的技术终态与 Task 业务交付分开：只有正式产品设计定义的显式 Task outcome 在匹配成功 Run 后才能触发 `in_review`；裸 `completed` 不触发 Task 迁移。

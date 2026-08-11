# ADR-0012：Task 与 Session 采用多重关联和单一执行焦点

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

Pi Taskboard 采用与 dashi-taskboard 一致的核心产品关系：Task 与 Session 不是简单的一对一所有权。

- 一个 Task 可以关联多个 Session；例如来源会话、后续讨论会话和接力执行会话。
- 一个 Session 可以发现、创建、讨论或修改多个 Task，这些关系作为来源记录保留。
- 一个 Session 同一时刻最多正式执行一个 Task，避免任务状态、执行上下文和产出归属混杂。
- Session 结束当前执行焦点后，可以正式执行另一个 Task；它不会因曾经执行过某个 Task 而被永久锁定。
- 一个 Task 可以交由新的 Session 继续执行，历史 Session 和执行上下文不得被覆盖。

## 两类关系

### 来源关系

记录某个 Session 曾创建、讨论、评论或修改某个 Task。它用于历史追溯和“关联会话”入口，不表示独占，也不表示该 Session 当前正在执行 Task。

### 执行关系

记录某个 Session 在一段明确时间内正式执行某个 Task。执行开始和结束必须留痕，并绑定当时的 Execution Context Snapshot、运行记录和产出。

同一个 Task 能否被多个 Session 同时正式执行由 ADR-0013 补充：首版不允许，后续可重新评估显式并行能力。

## 与 dashi-taskboard 的对应

dashi-taskboard 有两套相关机制：

- 任务及评论分别记录最近修改它们的 Codex 会话，前端将多个来源汇总为关联对话；
- 本地 AI 会话创建时冻结来源 Project、目录和 Task，同一个 Task 可以拥有多个本地 AI 会话。

Pi Taskboard 保留这种用户体验和数量关系，但不直接照搬任务上的单个 `threadId`。内部必须分别保存来源关系与执行关系，避免把“谁修改过任务”误解为“谁拥有或正在执行任务”。

## 影响

- 不使用单个 `Session.taskId` 作为完整事实源。
- Task 详情可以展示多个关联 Session，并标明来源、执行中、已接力等不同含义。
- “临时会话”只是没有任务上下文或当前执行焦点的界面状态，不是另一种 Session 类型。
- 同一 Session 尝试同时启动第二个 Task 时必须被阻止，或先明确结束/移交当前执行。

# ADR-0021：Task 固定精确代码上下文

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

需要访问项目代码的 Task 必须持久绑定一个精确代码上下文。该上下文至少标识：

- Project；
- 实际主要工作目录；
- 用户明确加入的附加目录；
- 若适用，仓库、branch 和已有 worktree 的身份信息。

Task 后续执行不会静默跟随 Project 当前主要目录的变化。每次 Run 开始前，再从 Task 绑定生成不可变的 Execution Context Snapshot，记录本次实际使用的目录、版本事实和运行配置。

## 失效处理

当目录被移动、删除、解绑，或已不能确认它仍是原来的 checkout/worktree 时：

- 阻止新的 Run；
- 告诉用户哪一项上下文已经失效；
- 要求用户明确重新绑定、选择其他已有目录，或从新的上下文创建 Session；
- 不得自动回退到 Project 当前主目录。

已有 Run 和历史 Session 继续显示其原始快照，不改写历史事实。

## P0 worktree 范围

P0 可以选择和使用用户已经存在的 checkout 或 Git worktree，但不自动创建、删除、修复或迁移 worktree。自动 worktree 生命周期管理延后评估。

这保留了 dashi-taskboard “创建会话时冻结 Project、Task 与 workspace，映射变化后拒绝静默继续”的核心原则，同时避免把完整 Git 生命周期管理加入第一版。对应代码证据：`refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b (v0.2.2-17-g25f4896)/server/ai-chat.mjs:134,238`。

## 用户界面

`Execution Context Snapshot` 仍是内部事实记录，不新增第四个顶层概念。界面只在创建/执行 Task 时展示可理解的“代码位置”，并在需要时允许查看具体目录和 branch/worktree。

# ADR-0007：Project 是长期逻辑容器

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

Project 是用户长期管理工作的逻辑容器，用来聚合任务、会话和运行配置。它配置一个主要目录和零到多个附加目录：主要目录是默认命令运行位置，附加目录只扩大该 Project 的工作上下文范围。Project 不等同于任何单个目录；目录暂时不存在、设备发生变化或代码位置迁移时，Project 仍然存在。

这些目录是路由、执行和历史快照所需的工作上下文边界，不是安全访问控制；P0 不提供 sandbox，真实安全边界按 ADR-0019。

## 影响

- 不创建用户需要管理的 Workspace 实体；具体目录集合是 Project 配置。
- Project 的删除、归档和本地目录解绑必须是不同操作。
- 每次运行仍需在内部保存精确目录、分支/worktree 和工作上下文快照，防止 Project 配置变化后历史含义漂移。

## 参考事实

dashi-taskboard 的 `projects` 表分别保存 Project identity 与 `workspace_path`；Task 还可以保存 branch/worktree 类型的 `developmentContext`。对应固定证据为 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b (v0.2.2-17-g25f4896)/server/database.mjs`。Pi Taskboard 在内部保留这种执行事实，但不把它们提升为用户顶层概念。

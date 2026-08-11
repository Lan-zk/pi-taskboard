# ADR-0011：Task 最多属于一个 Project

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

Task 同一时刻只能处于以下一种状态：

- 不属于 Project，显示在 Inbox；
- 属于且只属于一个 Project。

Project 已支持一个主要目录和多个附加目录，因此不通过多 Project 归属表达多目录任务。

## 迁移与历史

Task 可以由用户移动到另一个 Project，但必须经过版本检查和目录权限重新确认。移动不会改写既有 Session、产出或 Execution Context Snapshot 的历史归属。

真正跨 Project 的工作应拆成可关联的多个 Task，而不是让一个 Task 同时拥有多个 Project 的目录和权限。


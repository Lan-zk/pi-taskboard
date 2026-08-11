# Pi Taskboard 设计文档

本目录包含 Pi Taskboard 当前可评审版本的产品设计与技术概要设计。

| 文档 | 说明 | 状态 |
|---|---|---|
| [产品设计](./product-design.md) | 产品边界、用户旅程、功能需求、验收标准和待决策项 | 独立评审中 |
| [技术概要设计](./high-level-design.md) | 架构、协议、数据模型、状态机、安全、迁移和交付门禁 | 独立评审中 |

## 评审顺序

1. 先评审产品设计中的产品语义、P0 边界和“待用户决策”。
2. 再评审技术概要设计中的运行时协议、数据迁移和失败恢复。
3. 所有 P0 门禁通过后，才能给出实现总工期承诺。

## 本版相对旧稿的关键变化

- 产品改为 Web-first：浏览器直接创建、恢复和控制 Taskboard-owned Pi Session，不再依赖 Pi TUI 接单或替换当前 session。
- 主架构改为 React/Vite SPA + 独立 Node daemon + SQLite + 每个活跃 Session 一个 Pi SDK worker。
- 删除 Open Request、TUI `newSession()`、bash 归因注入和 Web Chat=P2 等旧主流程。
- Task、Session、Run、来源关系和执行关系分开建模；同一 Task/Session 的执行互斥由数据库约束。
- HTTP 命令、SSE snapshot 对账和版本化 worker IPC 共同覆盖并发、幂等、断线和崩溃恢复。
- Pi 项目资源通过显式启用与 Web extension UI bridge 接入；任意 TUI widget/overlay 不进入 P0。
- Windows x64 与 macOS Apple silicon 同时作为正式平台门禁；未来桌面端复用同一 SPA 和 daemon 协议。
- 强制 sandbox、外部 Pi Session 接管、自动 worktree、终端和桌面安装包明确延期。

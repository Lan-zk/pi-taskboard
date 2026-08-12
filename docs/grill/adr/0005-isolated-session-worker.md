# ADR-0005：每个活跃会话使用独立 worker

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

每个活跃 Pi session 运行在独立受管进程中。Taskboard 主服务负责数据库、Web API、worker 监督和恢复。单个 session、工具或项目扩展崩溃不得拖垮 Taskboard 或其他会话。

worker 内使用锁版 Pi SDK；daemon 与 worker 的 versioned Node IPC 以及生命周期合同由 ADR-0024 确定。本 ADR 只决定每个活跃 Session 的进程隔离，不重复决定通信细节。

## 安全声明

进程分离首先解决故障隔离和生命周期管理。它本身不能抵御同一 OS 用户下主动读取文件或凭据的恶意代码。

# ADR-0020：P0 只管理 Taskboard 创建的 Pi Session

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

P0 的 Web 界面只新建、保存、恢复和控制由 Pi Taskboard 自己创建的 Pi Session。第一版不扫描、不接管、不继续执行用户通过 Pi CLI/TUI 或其他宿主创建的既有 Session。

每个 Taskboard Session 采用单一写入者原则：

- Session 活跃时只有对应的受管 worker 可以写入其 Pi 会话记录；
- Taskboard 使用自己的 Session 索引和存储边界，不把扫描 `~/.pi/agent/sessions` 作为业务发现机制；
- daemon/worker 重启必须通过数据库中保存的精确 Session 标识恢复，不能按最近文件或工作目录猜测；
- Pi CLI/TUI 在同一 Project 中启动的会话仍是独立会话，不会自动出现在 Taskboard 中。

“单一写入者”必须由持久 generation/lease fence 与每 Session JSONL 的 OS 排他锁证明，不能只依赖 daemon 内存或 PID。旧 lease/锁未释放时，新 generation 不得打开 JSONL；Windows/macOS 的完整进程树回收均属于 P0 真机门禁。

## 后续兼容方向

P0 之后可以评估两种显式能力：

1. 将外部 Pi Session 作为只读来源引用；
2. 把外部 Session 复制为新的 Taskboard-owned Session 后继续。

两种方式都不得在原外部 Session 仍可能被其他 Pi runtime 写入时直接接管。是否支持导入、可保留哪些历史和扩展状态，需要另行设计。

## 原因

Pi Session 使用追加写入的 JSONL 记录，当前没有可依赖的跨进程独占协议。让 Web 与外部 Pi 同时恢复并写入同一个 Session，可能造成重复执行、历史分叉或文件损坏。P0 已确定 Web-first、CLI/TUI 仅为辅助入口，因此不为兼容外部会话扩大首版范围。

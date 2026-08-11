# ADR-0016：创建 Task 时保留来源 Session 文件

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

从临时 Session 创建 Task 时，不移动、重命名或整体接管原 Session Directory。系统为 Task 分配独立的 Task Directory，来源 Session 中的既有文件保留原位。

- 来源 Session Directory 继续归属于 Session；
- 每个新 Task 都有自己的 Task Directory；
- 来源 Session 可以产生多个 Task，各 Task 之间不共享正式工作目录；
- 既有文件先作为“来源会话文件”关联到 Task，需要继续使用时再明确复制到该 Task 的目录；
- 创建 Task 时不得自动复制整个 Session Directory。

## 文件身份与产出归属

来源文件的关联记录至少保存来源 Session、原路径或文件标识、内容摘要和关联时间，使界面能够解释文件来自哪里。

文件仅被关联时：

- 仍属于来源 Session；
- 可以在 Task 中查看或选择；
- 不自动算作该 Task 的正式产出。

文件复制到 Task Directory 后：

- 副本归属于 Task；
- 后续修改不反向覆盖来源文件；
- 来源关系继续保留，便于追溯；
- 只有位于 Task `outputs/` 或被用户明确标记的副本才作为正式产出展示。

## 保留与清理

只要 Task 仍引用尚未复制的来源文件，系统就不能自动清理相应文件。用户删除 Session 或清理目录时，应先选择复制到 Task、解除引用或同时删除；不得留下静默失效的文件链接。

Task 删除、Session 删除和长期归档的完整保留策略后续单独决定。

## 理由

一个探索 Session 可能整理出多个 Task。若把整个 Session Directory 直接改成第一个 Task 的目录，其他 Task 会共享或失去来源文件，目录所有权也会变得含糊。保留来源并为每个 Task 建立独立目录，可以保持历史稳定，同时让正式产出有唯一归属。

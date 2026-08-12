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

## 保留、归档与清理

Task 与 Session 默认先归档，归档不删除来源文件、Task Directory 或 provenance，且应可恢复。P0 对有 Session link、Task Execution、Run 或文件 provenance 的 Task，或仍被引用的 Session，默认拒绝永久删除；是否允许执行过的 Task 在 P0 永久删除由正式设计 D-05 决定，D-05 未决前按该保守规则只归档。

永久删除业务记录与清除磁盘目录是两个独立动作；删除记录默认保留受管目录。用户另行选择清除时，必须显示引用与大小并经二次确认，再移入系统回收站/废纸篓，不递归硬删除。只要 Task 仍引用尚未复制的来源文件，系统就不能自动清理相应文件；用户删除 Session 或清理目录时，应先选择复制到 Task、解除引用或同时删除，不得留下静默失效的文件链接。

具体删除 API、tombstone 或可验证的数据擦除协议仍受 D-05 约束；在决定前不得由实现者默选级联删除。

## 理由

一个探索 Session 可能整理出多个 Task。若把整个 Session Directory 直接改成第一个 Task 的目录，其他 Task 会共享或失去来源文件，目录所有权也会变得含糊。保留来源并为每个 Task 建立独立目录，可以保持历史稳定，同时让正式产出有唯一归属。

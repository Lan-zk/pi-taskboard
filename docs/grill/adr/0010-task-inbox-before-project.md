# ADR-0010：Task 可以先进入 Inbox

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

创建 Task 时不强制选择 Project。未归属 Project 的 Task 进入明确的 Inbox，而不是一个隐藏的默认 Project。

Inbox Task 可以：

- 编辑目标、描述和验收标准；
- 关联探索 Session；
- 使用自身 Task Directory 的 `work/` 与 `outputs/` 生成非项目产出。

Inbox Task 在读取或修改项目代码前必须由用户选择 Project。Pi 不得自行猜测最近使用的 Project 或目录。

正式执行 Inbox Task 时，Execution Context Snapshot 使用 `task_directory_only`：只包含已验证的 Task/Session Directory、显式附加文件，并固定 `projectAccess=false`。Project/context 外键为空不等于没有 snapshot；访问 Project、Git 或代码目录的能力必须确定性拒绝。

## 理由

用户可能先捕捉一个模糊问题，尚不知道它属于哪个项目。允许 Inbox 可以降低记录阻力，同时把“访问代码目录”保留为明确授权边界。

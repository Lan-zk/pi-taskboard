# ADR-0018：受管工作目录默认放在 Documents

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

Pi Taskboard 的 Session Directory 和 Task Directory 默认放在当前设备用户的 Documents 已知目录下，并允许用户在设置中修改受管根目录。

默认结构参考 Codex 的可见产出方式：

```text
<Documents>/Pi Taskboard/<local-date>/<slug>-<short-id>/
  work/
  outputs/
```

Windows 使用系统 Known Folder API 解析 Documents；macOS 使用用户 Documents 目录；Linux 优先使用 XDG 用户目录配置。不能通过字符串拼接用户名猜测路径。系统无法取得 Documents 时，使用平台适合的可写用户目录并在首次启动时明确告知用户。

## 范围

该受管根目录只保存用户工作材料和产出。以下内容不得因本决策移入 Documents：

- Taskboard 数据库和事务日志；
- 鉴权密钥、capability 和其他秘密；
- daemon/worker 内部状态与诊断日志；
- 可从项目重新读取且未被用户选入的源码副本。

这些应用内部数据应留在平台应用数据目录，并使用更严格的权限。

## 可见性与安全提示

Documents 可能受 OneDrive、iCloud 或其他同步软件管理。设置页必须显示当前受管根目录，并说明其中可能包含项目片段、下载材料和模型产出。Pi Taskboard 不得仅因目录位于 Documents 就自动扩大 Agent 对其他 Documents 内容的访问范围。

用户改变根目录时：

- 新创建的 Session/Task 使用新根目录；
- 已分配或已创建的目录保持原路径；
- 系统不得在后台静默批量移动旧目录；
- 若未来提供迁移功能，必须显式预检冲突并可恢复。

## 日期与稳定性

日期分组使用实体创建时的设备本地日期，并作为路径分配结果持久化。跨时区、Task 改名、状态变化或后续执行都不会自动改变已分配路径。

slug 生成、短 ID 长度、保留期限和清理交互后续定义。

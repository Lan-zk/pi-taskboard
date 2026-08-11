# ADR-0006：无项目 Session 使用受管 Session Directory

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

没有选择 Project 的 Session 获得独立的受管 Session Directory，目录至少区分：

```text
<managed-root>/<date>/<slug>-<short-id>/
  work/
  outputs/
```

- `work/` 用于中间材料；
- `outputs/` 用于用户可见的正式产出；
- 默认把 Session Directory 作为工作目录；用户添加文件、选择 Project 或选择其他代码目录后，执行上下文可以包含这些位置；
- P0 不把该目录作为强制安全边界，Pi 进程仍继承本机用户权限，见 ADR-0019；
- 数据库保存任务、会话和目录关系，目录扫描不是业务事实源。

## 后续补充

该目录归属于 Session，并跨多个 Run 保留，因此不再称为 Run Directory。Session 产生 Task 时既有文件的处理由 ADR-0016 规定，默认受管根位置由 ADR-0018 规定，P0 的安全边界由 ADR-0019 修订。目录保留期限仍需后续访谈决定。

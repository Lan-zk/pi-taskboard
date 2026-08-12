# Pi Taskboard 产品访谈记录

| 项 | 值 |
|---|---|
| 状态 | 1.1-draft；整改完成，待第二次隔离复审 |
| 开始日期 | 2026-08-11 |
| 方式 | 一次只确认一个问题；事实先查证，产品决策由用户确认 |
| 当前阶段 | 1.1-draft 整改完成；待第二次隔离复审 |

## 目的

本目录记录 Pi Taskboard 的产品访谈、术语定义和已接受决策，是正式设计的决策契约。实现细节与完整验收以 `docs/design/` 中的正式产品设计和技术概设为准；新发现的高影响分叉记录在 `open-decisions.md`，确认后再形成 ADR。

## 已明确的产品方向

- `dashi-taskboard` 是产品哲学与用户体验的参照基线，但不能假设其依赖的 Codex 基座能力在 Pi 中天然存在。
- 目标是让核心概念、用户目标和最终结果保持一致；具体步骤可以针对 Pi 调整。
- Pi Taskboard 是 Web-first 产品，未来可以封装为桌面应用。
- Pi CLI/TUI 降为安装、启动、配置、诊断和兼容入口，不再承担主要交互流程。
- `pi-web` 用于研究 Pi session、Agent runtime 和 Browser/本机服务的实现方式，但 Pi Taskboard 不建立在其代码或页面框架之上。

以上是访谈输入方向；涉及范围、架构或安全边界的具体做法，仍以 ADR 的明确状态为准。当前 ADR 与正式设计处于 1.1-draft 整改后、第二次隔离复审前；原审查“不通过”结论是修订前快照，不是本轮复审结论。

## 审查与整改

- [原独立产品与系统架构审查（修订前历史快照）](../reviews/2026-08-11-independent-product-architecture-review.md)
- [2026-08-11 审查后整改报告](../reviews/2026-08-11-post-review-remediation-report.md)

## 文档

- [术语表](./glossary.md)
- [ADR-0001：双入口 Web 体验](./adr/0001-dual-entry-web-experience.md)
- [ADR-0002：从探索会话进入任务执行](./adr/0002-exploration-to-task-execution.md)
- [ADR-0003：与 dashi-taskboard 的一致性目标](./adr/0003-dashi-parity-goal.md)
- [ADR-0004：首个可用版本包含 Web 会话闭环](./adr/0004-web-session-in-first-release.md)
- [ADR-0005：每个活跃会话使用独立 worker](./adr/0005-isolated-session-worker.md)
- [ADR-0006：无项目 Session 使用受管 Session Directory](./adr/0006-restricted-run-directory.md)
- [ADR-0007：Project 是长期逻辑容器](./adr/0007-project-as-logical-container.md)
- [ADR-0008：用户领域模型只保留 Project、Task、Session](./adr/0008-three-user-facing-concepts.md)
- [ADR-0009：Task 需要用户明确创建](./adr/0009-explicit-task-creation.md)
- [ADR-0010：Task 可以先进入 Inbox](./adr/0010-task-inbox-before-project.md)
- [ADR-0011：Task 最多属于一个 Project](./adr/0011-task-has-at-most-one-project.md)
- [ADR-0012：Task 与 Session 采用多重关联和单一执行焦点](./adr/0012-task-session-relationship.md)
- [ADR-0013：首版每个 Task 只允许一个执行 Session](./adr/0013-single-active-session-per-task.md)
- [ADR-0014：每次顶层用户请求产生一个 Run](./adr/0014-run-per-user-input.md)
- [ADR-0015：活跃 Run 支持补充和后续消息](./adr/0015-active-run-message-delivery.md)
- [ADR-0016：创建 Task 时保留来源 Session 文件](./adr/0016-preserve-source-session-files.md)
- [ADR-0017：Task Directory 先分配路径再按需创建](./adr/0017-lazy-task-directory-materialization.md)
- [ADR-0018：受管工作目录默认放在 Documents](./adr/0018-managed-root-under-documents.md)
- [ADR-0019：P0 延后强制安全隔离](./adr/0019-defer-enforced-sandbox.md)
- [ADR-0020：P0 只管理 Taskboard 创建的 Pi Session](./adr/0020-taskboard-owned-sessions.md)
- [ADR-0021：Task 固定精确代码上下文](./adr/0021-pin-task-code-context.md)
- [ADR-0022：P0 支持常用 Pi 项目资源与标准 Web 交互](./adr/0022-project-resources-and-web-ui-bridge.md)
- [ADR-0023：P0 同时正式支持 Windows 和 macOS](./adr/0023-windows-and-macos-p0.md)
- [ADR-0024：采用 Vite SPA、独立 Node daemon 与 Pi Session Worker](./adr/0024-technical-architecture-baseline.md)
- [已采用的推荐默认项](./recommended-defaults.md)
- [剩余高影响决策](./open-decisions.md)

## 待决策 D-01～D-06

以下六项仍保持 pending；它们只限制各自的实现或发布区块，不得由实现者默选为全局默认。详情见[开放决策](./open-decisions.md)和[产品设计第 17 节](../design/product-design.md#17-仍待用户决策)。

- [D-01：P0 安装载体](../design/product-design.md#d-01p0-安装载体)
- [D-02：Windows 10 是否属于正式支持](../design/product-design.md#d-02windows-10-是否属于正式支持)
- [D-03：macOS Intel 是否与首发同步正式支持](../design/product-design.md#d-03macos-intel-是否与首发同步正式支持)
- [D-04：用户全局 Pi 资源的继承范围](../design/product-design.md#d-04用户全局-pi-资源的继承范围)
- [D-05：执行过的 Task 是否允许在 P0 永久删除](../design/product-design.md#d-05执行过的-task-是否允许在-p0-永久删除)
- [D-06：OAuth refresh 是否可写用户全局 `auth.json`](../design/product-design.md#d-06oauth-refresh-是否可写用户全局-authjson)

## 固定参考快照

四个本地 checkout 的锁定 URL、commit、ref 和证据角色见[`docs/references.lock.json`](../references.lock.json)。`refer/` 由本地 `.git/info/exclude` 排除，不要提交它；按 manifest 逐项 `git clone <url> <checkout>`、`git -C <checkout> fetch --tags --prune origin`、`git -C <checkout> cat-file -e <commit>^{commit}`、`git -C <checkout> checkout --detach <commit>`，再用 `git -C <checkout> rev-parse HEAD` 与 manifest commit 比对；有 `ref` 时再核对 `git -C <checkout> rev-parse <ref>^{commit}`。Pi 源代码主张必须使用 `git -C refer/pi show <commit>:<path>`，当前 `refer/pi` HEAD 即使更新也不是证据；完整示例和排除边界校验见[设计 README](../design/README.md#固定参考快照与可复现校验)。

## 当前访谈位置

P0 核心产品方向已经同步到 `docs/design/`。第一版采用 React/Vite Web、独立 Node daemon、SQLite 和每个活跃 Session 独立 Pi worker，并同时正式支持 Windows 与 macOS。安全隔离、外部 Pi Session 接管、自动 worktree 管理、完整 TUI 模拟、Linux 正式支持和桌面安装包均已明确延期。正式设计重写时发现的安装载体、兼容平台细分、全局 Pi 资源继承与历史 Task 删除问题仍待用户确认，见 `open-decisions.md`。

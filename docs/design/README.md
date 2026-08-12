# Pi Taskboard 设计文档

本目录包含 Pi Taskboard 当前产品契约与实现基线。

当前文档状态：产品设计为 **1.1-draft**；技术概要设计已重写为 **implementation baseline**。原独立审查保留修订前 1.0-draft 的历史“不通过”结论，本轮处置见[整改报告](../reviews/2026-08-11-post-review-remediation-report.md)。历史审查与整改报告用于追踪，不覆盖当前产品设计和 HLD。

| 文档 | 说明 | 状态 |
|---|---|---|
| [产品设计](./product-design.md) | 产品边界、用户旅程、FR-001～FR-059、验收标准和待决策项 | 1.1-draft；产品契约 |
| [技术概要设计](./high-level-design.md) | Module、数据约束、状态与恢复、HTTP/SSE/IPC、安全和 G0～G5 | implementation baseline；开发指向 |

## 审查与整改

- [原独立产品与系统架构审查（修订前历史快照）](../reviews/2026-08-11-independent-product-architecture-review.md)
- [2026-08-11 审查后整改报告](../reviews/2026-08-11-post-review-remediation-report.md)

## 评审顺序

1. 先读 [`docs/grill/README.md`](../grill/README.md) 和已接受 ADR，确认产品决策、术语和延期边界。
2. 再读 [产品设计](./product-design.md)，确认用户旅程、P0 范围、FR-001～FR-059、人工验收和 D-01～D-06。
3. 再读 [技术概要设计](./high-level-design.md)，把产品承诺映射到 HTTP/SSE/IPC、schema、状态机、恢复流程和 G0～G5 门禁。
4. 最后读[整改报告](../reviews/2026-08-11-post-review-remediation-report.md)和[原独立审查历史快照](../reviews/2026-08-11-independent-product-architecture-review.md)，用于追踪缺陷处置；`pi-web` 研究只能作为历史/非规范证据。

README 与整改报告不得替代产品设计/HLD；“文档基线可实施”也不等于 G0～G5 已通过。实现必须按 HLD 的门禁逐级提供可执行证据。

## 权威性与文档分类

| 类别 | 文档 | 用途与权威边界 |
|---|---|---|
| Normative／规范 | `product-design.md`、`high-level-design.md` | 当前产品承诺、FR、运行时合同、schema、状态机、恢复和发布门禁；实现必须满足二者 |
| Decision／决策 | `docs/grill/adr/*.md`、`recommended-defaults.md` | 已接受的产品/架构边界；与规范设计冲突时先修订 ADR 或记录明确的迁移，而不是实现者自行解释 |
| Pending／待决策 | 产品设计 §17、HLD §11.2、`open-decisions.md` | D-01～D-06 未决项；只限制对应区块，不得被默选为全局默认 |
| Evidence／证据 | `refer/` 固定 tag/commit、HLD 证据索引 | 用于验证 Pi/dashi 的实际行为；证据不能单独扩大产品范围或安全承诺 |
| Historical／历史 | [`pi-web-study.md`](./pi-web-study.md)、原独立审查 Sections 1–10 | 只用于追溯事实和审查时点；明确标注 non-normative，不得作为实现契约 |
| Traceability／追踪 | [整改报告](../reviews/2026-08-11-post-review-remediation-report.md)、本 README | 汇总缺陷到 FR/ADR/HLD/G0 的指向，不取代规范文档 |

规范优先级为：用户已确认的 ADR/产品决策 → 产品设计的用户语义与 FR → HLD 的协议/schema/实现门禁 → contracts、测试和实现。出现冲突时必须回到上层文档修订并保留迁移记录。

## 固定参考快照与可复现校验

四个本地证据 checkout 的机器清单见[`docs/references.lock.json`](../references.lock.json)。`refer/` 是刻意排除在版本控制之外的本地边界：仓库已经在 `.git/info/exclude` 保留 `refer/`，不要把它加入 Git、提交或用当前 `HEAD` 代替清单中的 commit。

按 manifest 的 `url`、`checkout` 和 `commit` 逐项执行以下流程；`ref` 仅用于额外核对标签，不是可替代的证据定位：

```sh
git clone <url> <checkout>
git -C <checkout> fetch --tags --prune origin
git -C <checkout> cat-file -e <commit>^{commit}
git -C <checkout> checkout --detach <commit>
test "$(git -C <checkout> rev-parse HEAD)" = "<commit>"
# 当 manifest 提供 ref 时，再核对标签/引用指向同一 commit：
test "$(git -C <checkout> rev-parse <ref>^{commit})" = "<commit>"
```

例如 Pi 的源代码主张必须按 pinned commit 解析：

```sh
git -C refer/pi show 53fa77ccd8a279eb87e92294ef3687b03ff80112:packages/coding-agent/docs/sdk.md
```

当前 `refer/pi` 的 `HEAD` 可能比锁定提交更新，更新的 `HEAD` 不属于证据；dashi、pi-web 和 oh-my-pi 也必须使用各自 manifest commit 的 `git -C <checkout> show <commit>:<path>` 定位。校验完成后用 `git check-ignore -v refer/pi`（以及其他 `refer/` checkout）确认本地排除边界仍在。

## dashi 参照与 Pi runtime 边界

- `dashi-taskboard` 只提供产品哲学、任务/反馈/验收的目标体验和可借鉴的数据关系；参照快照为 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b`。其 Codex CLI、sandbox、approval、thread resume、Unix 进程控制和桌面启动器不是 Pi Taskboard 的运行时事实。
- Pi runtime 的正式能力以 `refer/pi@v0.84.1`（commit `53fa77ccd8a279eb87e92294ef3687b03ff80112`）为准。Pi SDK 的 `prompt/steer/followUp/subscribe/abort/dispose`、SessionManager、extension lifecycle 和 JSONL 语义必须通过 adapter/contract suite 验证。
- Pi 没有内置 sandbox。Session/Task/Project 目录是工作上下文边界，不是安全访问控制；真实隔离按 ADR-0019 另行处理。不得把 dashi 的权限档位或 `pi-web` 的 allowed roots 文字移植为 P0 安全承诺。

## 开发前门禁

当前可以进入 **contracts + G0 spike harness**：先实现 HLD 中的单一 contracts registry 和 runtime validators，再验证 Pi worker create/prompt/steer/UI/abort/restore、private sessionDir 与 JSONL 对账、`DatabasePort`/SQLite WAL/backup/crash、两级 Session lock、Windows/macOS 进程树和资源过滤。任何 spike 失败都先修正 adapter 或设计。

G0 通过后按 G1～G3 实现业务纵向切片；生产迁移和发布候选版仍须完成 G4/G5。D-01～D-06 只阻塞各自表中列明的范围，不得被实现者暗选，也不得被用来阻塞无关 Module。

## 待用户决策与阻塞范围

| 决策 | 影响 |
|---|---|
| D-01 安装载体 | 不阻塞领域或 G0；阻塞安装、升级、签名和正式发布产物 |
| D-02 Windows 10 正式支持 | 不阻塞领域；阻塞 Windows 发布声明、平台 CI 和支持矩阵 |
| D-03 macOS Intel 正式支持 | 不阻塞领域；阻塞 macOS 发布产物、CI 和支持声明 |
| D-04 全局 Pi 资源继承 | 阻塞 ResourceLoader、worker composition root 和资源 manifest；未决前不得隐式继承 |
| D-05 执行过的 Task 永久删除 | 阻塞删除 API、schema、provenance 和 Trash 语义；未决前保守只归档 |
| D-06 OAuth refresh 写全局 `auth.json` | 阻塞 CredentialAdapter 和多 worker auth contract；未决前禁止写全局凭据 |

## 本版相对旧稿的关键变化

- 产品改为 Web-first：浏览器直接创建、恢复和控制 Taskboard-owned Pi Session，不再依赖 Pi TUI 接单或替换当前 session。
- 主架构改为 React/Vite SPA + 独立 Node daemon + SQLite + 每个活跃 Session 一个 Pi SDK worker。
- 删除 Open Request、TUI `newSession()`、bash 归因注入和 Web Chat=P2 等旧主流程。
- Task、Session、Run、来源关系和执行关系分开建模；同一 Task/Session 的执行互斥由数据库约束。
- HTTP 命令、SSE snapshot 对账和版本化 worker IPC 共同覆盖并发、幂等、断线和崩溃恢复。
- Pi 项目资源通过显式启用与 Web extension UI bridge 接入；任意 TUI widget/overlay 不进入 P0。
- Windows x64 与 macOS Apple silicon 同时作为正式平台门禁；未来桌面端复用同一 SPA 和 daemon 协议。
- 强制 sandbox、外部 Pi Session 接管、自动 worktree、终端和桌面安装包明确延期。

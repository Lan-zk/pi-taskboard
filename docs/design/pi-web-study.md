# pi-web 设计与实现对照研究（历史／非规范）

| 项 | 值 |
|---|---|
| 文档状态 | 历史研究附录；产品结论已被后续 ADR 与正式设计取代 |
| 文档性质 | **历史／非规范（HISTORICAL / NON-NORMATIVE）**；不得作为实现、发布或安全契约 |
| 更新日期 | 2026-08-11 |
| pi-web 基线 | `@agegr/pi-web@0.8.8-beta.1` / `d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666` |
| pi-web 的 Pi 依赖 | `@earendil-works/pi-*` 精确锁定 0.84.0 |
| Pi 官方对照 | 0.84.0 tag `a5f43bf8aff3c55752432655f7334e3dafd1e256`；必要的 P0 Extension 事实同时核对 0.84.1 |
| 产品设计 | [product-design.md](./product-design.md) |
| 技术概设 | [high-level-design.md](./high-level-design.md) |

> **WATERMARK — HISTORICAL / NON-NORMATIVE**：本文只记录对 `pi-web` 的历史事实追踪和可迁移性分析，不是 Pi Taskboard 的产品、架构、安全或发布依据。内部研究问题编号为 **PW-01..PW-05**，不得与正式产品的 **D-01..D-06** 混用。
>
> 注意：本文写于 Web-managed Session、每 Session worker 和 ADR-0024 技术基线确认之前。其中关于 Open Request、existing TUI、session replacement 和 Browser 不直接管理 Session 的结论已经失效，不得作为实现契约。pi-web 的源码路径、SSE/cold-start/shutdown 等事实证据仍可用于追溯；当前产品与架构以链接的两份正式设计及 `docs/grill/` 为准。

旧的 **Open Request → existing TUI** 接单、Browser 替换外部 Session，以及把 `pi-web` in-process registry 当作 Taskboard **P2 conversation runner** 的方案均已废弃。当前唯一规范来源是 [正式产品设计](./product-design.md)、[技术概要设计](./high-level-design.md) 和 [`docs/grill/` ADR](../grill/README.md)；本附录中的旧术语只为解释历史决策，不得据此新增接口或状态。

版本与依赖基线来自 [`package.json:1-18,40-49`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/package.json#L1-L18)；Pi 四个核心包均精确固定为 0.84.0，而不是跟随浮动版本。

## 1. 结论摘要

`pi-web` 最值得借鉴的不是页面结构，而是以下运行时纪律：

1. 把历史 session 的只读浏览与 live Agent runtime 分开；没有操作需求时不启动 Agent。
2. 同一 session 只有一个 runtime，cold start 使用 singleflight；受控关闭与直接 dispose 分开。
3. prompt 的“服务端已接受”和“Agent turn 已结束”是两个阶段；HTTP 结果不确定时先 reconcile，绝不自动重复 prompt。
4. 浏览器事件连接先建立订阅，再读取 snapshot；连接、snapshot、retry 都用 generation 隔离，SSE 不是持久事实源。
5. 项目资源在构造 AgentSession 前经过 Pi project trust gate。

这些经验曾用于 Taskboard 旧版 P2 conversation runner 的研究，不能作为当前架构契约。P0 可以吸收连接恢复、canonicalization 和上下文边界的原则，但不能照搬 `pi-web` 的 in-process registry、AgentSession、worktree 写操作或 Basic auth。

双方的历史语义不同：`pi-web` 的 Browser 直接拥有它创建/恢复的 AgentSession；旧版 Taskboard 草案曾让 Browser 创建持久 Open Request，再由已有 Pi TUI 取得 lease 并替换当前 session。该旧流程已废弃；当前 Taskboard 以 ADR-0024 的 Browser → daemon → 每 Session worker 为准，前者的进程内 singleflight 不能替代后者的跨进程 SQLite 状态机。

## 2. 实际运行模型与证据

### 2.1 Project/workspace 管理

#### 可借鉴：Git-aware project 聚合

`resolveProject()` 同时查询 Git common dir、git dir、top-level 和 branch。linked worktree 顶层会聚合到主仓库，普通 repo/worktree 的子目录仍保留实际 cwd 语义，适合 Project 侧边栏分组：

- 源码：[`lib/worktree.ts:85-128`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/worktree.ts#L85-L128)
- 基本行为测试：[`lib/worktree.test.mjs:20-50`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/worktree.test.mjs#L20-L50)

Taskboard 采用其“Git common-dir 用于聚合”的思路，但新增严格区分：

- `projectKey`：跨 worktree 展示聚合；
- `workspaceKey`：一个精确 Development Context 的执行 identity；
- `sessionCwd`：可以是 context 根的后代，需 daemon 做边界感知的 ancestor 解析。

#### 只可抽象借鉴：已知 session 的项目缓存

`SessionManager.listAll()` 读取全部 session，再并发解析 project；缓存用 TTL、共享 in-flight Promise 和 generation，避免失效前启动的旧查询把 stale result 再写回缓存：

- 源码：[`lib/session-reader.ts:17-82`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/session-reader.ts#L17-L82)

这种 cache invalidation 模式可用于 Taskboard 的派生只读列表，但 SQLite 和 canonical context 仍是权威源，缓存不得参与 lease 或路由判定。

#### 不直接复用：exact worktree lookup 与 worktree mutation

`findWorktreeByPath()` 对 worktree root 做 exact equality，不负责“session 在子目录中”的 longest-ancestor 路由；`addWorktree()`/`removeWorktree()` 直接运行 Git 命令，没有 server-side mutex、journal 或创建/删除崩溃恢复：

- exact lookup：[`lib/worktree.ts:181-187`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/worktree.ts#L181-L187)
- add/remove：[`lib/worktree.ts:193-244`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/worktree.ts#L193-L244)
- API dirty-worktree 分支：[`app/api/worktrees/route.ts:55-100`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/app/api/worktrees/route.ts#L55-L100)

现有测试只覆盖 main/linked 顶层分组和少量路径形态，没有覆盖 add/remove 并发、失败回滚、prune、脏状态竞态或进程崩溃。因此 Taskboard P0 只识别已有 worktree，不复制生命周期管理。

`resolveProject()` 还会捕获全部 Git/IO 错误并降级为普通目录。这适合“侧边栏尽量显示内容”的 UI，却会把 Git timeout、权限错误或仓库损坏误当成可执行 context：

- [`lib/worktree.ts:90-127`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/worktree.ts#L90-L127)

Taskboard canonicalizer 因此返回 `git-worktree/plain-directory/missing/permission-denied/git-timeout/git-corrupt/ambiguous` 等 typed result；只有前两类可以签发或刷新 key。

#### 安全边界：allowed root 不等于路由 authority

`pi-web` 的 path helper 使用边界感知 containment，并对存在路径和 roots 做 `realpath`：

- [`lib/path-security.ts:10-42`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/path-security.ts#L10-L42)
- Windows/UNC 字符串测试：[`lib/paths.test.mjs:11-58`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/paths.test.mjs#L11-L58)

但其文件 allowed roots 还会汇总历史 session cwd、project root、临时 cwd 和运行期附加 root：

- [`lib/file-access.ts:20-49`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/file-access.ts#L20-L49)

这个集合适合文件查看授权，不适合 Taskboard 的 Open Request 路由。Taskboard 只允许 daemon 从任务绑定的 Development Context 签发 `workspaceKey`，不因某目录可读就允许 Browser 向其派单。

`pi-web` 的 new-Agent route 只验证 Browser 提交的 cwd 存在且为目录，随后把它加入运行期文件 root；这符合“用户直接在 Web 创建 Agent”的产品语义，但不符合 Taskboard 的“任务绑定 context → 已有 Pi TUI”路由：

- [`app/api/agent/new/route.ts:22-107`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/app/api/agent/new/route.ts#L22-L107)

### 2.2 Session 创建、恢复与 Agent 进程

#### 关键事实：没有 Pi CLI Agent 子进程

`pi-web` 名为 `rpc-manager` 的模块实际直接 import Pi SDK，并依次调用 `createAgentSessionServices()` 与 `createAgentSessionFromServices()`；AgentSession、extension、provider 和 tools 都位于 Next.js Node 进程内：

- imports：[`lib/rpc-manager.ts:1-16`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L1-L16)
- runtime 构造：[`lib/rpc-manager.ts:1478-1605`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L1478-L1605)
- 源码契约测试：[`lib/rpc-manager.test.mjs:5-55`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.test.mjs#L5-L55)

官方 Pi 0.84.0 SDK 明确把 SDK 定义为同进程嵌入方式，并公开 `subscribe`、`prompt`、`abort`、`dispose`；RPC 则提供进程/语言隔离。runtime replacement 后旧 subscription 失效：

- [Pi 0.84.0 SDK 文档](https://github.com/earendil-works/pi/blob/a5f43bf8aff3c55752432655f7334e3dafd1e256/packages/coding-agent/docs/sdk.md)
- [public AgentSession services 实现](https://github.com/earendil-works/pi/blob/a5f43bf8aff3c55752432655f7334e3dafd1e256/packages/coding-agent/src/core/agent-session-services.ts)

因此 Taskboard P2 必须先在“in-process SDK”和“`pi --mode rpc` 子进程”之间做选型。NDJSON、child exit 只属于 RPC；`AgentSession.dispose()` 和直接 subscription 只属于 SDK。

`pi-web` 的 CLI 只以前台 parent 启动 Next server child，Next 退出时 CLI 一并退出；自动打开浏览器的 opener 才是 detached。它没有 Taskboard 所需的用户级后台 daemon 所有权或 descriptor 恢复协议：

- [`bin/pi-web.js:60-96`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/bin/pi-web.js#L60-L96)

#### 可借鉴：浏览与 live runtime 分开

历史 session 页面直接用 `SessionManager` 读取 JSONL，不会仅因浏览就创建 AgentSession：

- session API：[`app/api/sessions/[id]/route.ts:117-170`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/app/api/sessions/%5Bid%5D/route.ts#L117-L170)
- context 构造：[`lib/session-reader.ts:199-240`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/session-reader.ts#L199-L240)

需要交互时，已有 session 先复用 live wrapper，未命中才按 session file 恢复；新 session 则用随机临时 key，避免相同 cwd 的两个“新建”请求被 singleflight 合并：

- existing route：[`app/api/agent/[id]/route.ts:18-40`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/app/api/agent/%5Bid%5D/route.ts#L18-L40)
- new route：[`app/api/agent/new/route.ts:47-85`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/app/api/agent/new/route.ts#L47-L85)

#### 可借鉴：runtime registry、cold-start singleflight 与 graceful close

`globalThis.__piSessions` 保存 live wrapper，`__piStartLocks` 合并相同 key 的冷启动；启动 Promise 成败都会删除 lock：

- registry/locks：[`lib/rpc-manager.ts:1350-1396`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L1350-L1396)
- singleflight：[`lib/rpc-manager.ts:1488-1603`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L1488-L1603)

`shutdown()` 先发 extension `session_shutdown`，即使 extension 抛错也继续 `destroy()`；`destroy()` 幂等取消 bash、subscription、UI pending，dispose 并注销 registry：

- 源码：[`lib/rpc-manager.ts:755-797`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L755-L797)
- 行为测试：[`lib/rpc-manager-shutdown.test.mjs:237-303`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager-shutdown.test.mjs#L237-L303)

Taskboard P2 可采用“每 session 一个 runtime + start singleflight + graceful eviction”，但 registry 必须只是 cache。`globalThis` 不跨进程、不耐 daemon restart，不能取代 P0 lifecycle owner lock、SQLite lease 或持久 idempotency key。

#### 需要补强：session durability

Pi session ID 已产生不表示 JSONL 已经耐久。`pi-web` 对只有 bash、没有 assistant message 的 session 专门补写 header/entries：

- [`lib/rpc-manager.ts:353-370`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L353-L370)

Taskboard P2 因而把新 conversation 分为 `provisional` 与 `durable`，并把 create + first turn 作为一个 operation；在耐久前崩溃时标记 `recovery_required`，不能伪报可恢复。

### 2.3 Prompt 并发、状态与取消

`AgentSessionWrapper` 的 promise tail 只串行化 prompt preflight admission，不串行化完整 turn。已接受后，后续 prompt 可以按照 Pi 的 streaming behavior 排队；`pendingPromptCount` 覆盖 SDK flag 的切换窗口：

- 源码：[`lib/rpc-manager.ts:330-338`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L330-L338)、[`397-483`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L397-L483)
- preflight、异步失败和并发行为测试：[`lib/rpc-manager-shutdown.test.mjs:28-209`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager-shutdown.test.mjs#L28-L209)

这证明“accepted”和“settled”必须分开，但不是幂等机制。两个不同 prompt 都可能被执行；Taskboard 仍需持久 `runId + idempotencyKey`。

`pi-web` 的 abort 只针对当前 Agent/bash/compaction，没有持久 run generation：

- [`lib/rpc-manager.ts:486-488`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L486-L488)、[`704-747`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L704-L747)

Taskboard 的 cancel 必须携带 `expectedRunId`，避免迟到请求取消下一轮。

客户端明确不把 `agent_end` 当最终完成，而等待 wrapper 的 `prompt_done` 或真正 idle 的 `agent_settled`，并通过 GET state 恢复：

- 状态处理：[`hooks/useAgentSession.ts:1001-1080`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/hooks/useAgentSession.ts#L1001-L1080)
- 源码形态断言（证明实现显式区分这些分支，不是运行时行为证明）：[`hooks/useAgentSession.test.mjs:10-59`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/hooks/useAgentSession.test.mjs#L10-L59)

Taskboard 采用更严格的完成条件：`agent_end` 只更新阶段；已接受的 wrapper-owned prompt 先等待 promise settle，extension 后续活动再等待 idle，断线恢复最终由 snapshot 确认。

### 2.4 Browser 与本机服务：同步、重连和异常恢复

#### 服务端：subscribe-before-snapshot

SSE transport 先打开；session startup 完成后先订阅事件，在发 streaming snapshot 前到达的事件进入 buffer，随后依次发送 `connected`、snapshot 和 buffered events。request abort 与 stream cancel 共用 cleanup：

- 源码：[`lib/agent-event-stream.ts:19-131`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/agent-event-stream.ts#L19-L131)
- 慢启动、窗口事件、startup failure 和取消测试：[`lib/agent-event-stream.test.mjs:39-155`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/agent-event-stream.test.mjs#L39-L155)

Taskboard P0 不需要复制 Agent event buffer，但采用同一不变量：服务端先挂 subscriber，再发应用级 `stream.connected`；Browser/Extension 随后 GET SQLite snapshot。这样连接窗口内的变化要么落入 snapshot，要么成为后续 hint。

#### 客户端：连接 identity、ready handshake 与 generation

`AgentEventConnection` 同 session 共享一个 EventSource，等待应用级 `connected` 而非原生 `open`，对 startup error 和 transient close 采用不同策略，并用 generation 阻止旧连接和旧 retry 复活：

- 源码：[`lib/agent-event-connection.ts:47-201`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/agent-event-connection.ts#L47-L201)
- 行为测试：[`lib/agent-event-connection.test.mjs:62-193`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/agent-event-connection.test.mjs#L62-L193)

`useAgentSession` 还会在周期、页面重新可见和网络 online 时 GET state；响应应用前复核 session 和 `promptRunId`，防止迟到响应结束新 run：

- reconcile：[`hooks/useAgentSession.ts:931-995`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/hooks/useAgentSession.ts#L931-L995)
- prompt dispatch 歧义：[`hooks/useAgentSession.ts:1234-1328`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/hooks/useAgentSession.ts#L1234-L1328)
- Browser client 区分显式 rejection 与 transport failure：[`lib/agent-client.ts:10-53`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/agent-client.ts#L10-L53)、[`lib/agent-client.test.mjs:11-53`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/agent-client.test.mjs#L11-L53)

Taskboard 将 connection identity 扩展为 `{capabilityScope, bootId, instanceId?, generation}`，使用 capped exponential full jitter。Browser 连续失败后只在页面可见时低频 polling；Extension 在 worker runtime 存活期间持续低频 reconcile。SSE 仍只提示刷新，不能直接执行 Taskboard 状态转移或 Pi API；“Open Request”在此处仅指历史草案术语。

### 2.5 鉴权与本地安全边界

`pi-web` 有 Host/Origin/Sec-Fetch 检查和可选 Basic auth：

- request gate：[`proxy.ts:11-40`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/proxy.ts#L11-L40)
- same-origin/host：[`lib/request-security.ts:76-112`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/request-security.ts#L76-L112)
- Basic auth：[`lib/web-auth.ts:19-45`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/web-auth.ts#L19-L45)
- DNS rebinding、Origin 与 malformed Host 测试：[`lib/request-security.test.mjs:59-179`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/request-security.test.mjs#L59-L179)

但 `pi-web` 支持 LAN，并把 Basic auth 作为可选单用户门禁；它没有 user/agent/extension/admin 的能力分离。Taskboard 不复制该方案，继续采用 loopback-only、精确 Host/Origin 和四个 capability path。原生 EventSource 与浏览器顶层导航能够自然继承 path prefix，却不能可靠附加自定义 Authorization header。

### 2.6 Project trust

`pi-web` 在构造 AgentSession services 前调用 Pi 的 `hasTrustRequiringProjectResources` 与 `ProjectTrustStore`，避免仅打开未信任项目就执行 `.pi/extensions`：

- 实现：[`lib/project-trust.ts:1-48`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/project-trust.ts#L1-L48)
- 启动 gate：[`lib/rpc-manager.ts:1522-1531`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/rpc-manager.ts#L1522-L1531)
- marker extension 在 trust 前后是否执行的行为测试：[`lib/project-trust.test.mjs:34-75`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/project-trust.test.mjs#L34-L75)
- loaders、trust reload 和 runtime invalidation 的源码形态断言：[`lib/project-trust.test.mjs:77-116`](https://github.com/agegr/pi-web/blob/d9b534e1ad89c3fcae6a8e44380e97e0e7d5b666/lib/project-trust.test.mjs#L77-L116)

这只影响 Taskboard P2。P0 daemon 不应为了“验证 session”加载 AgentSession 或项目 extension；P2 若启用 project resources，则 trust gate 是强制安全边界，trust 变化必须 drain/close 受影响 runtime。

## 3. 可复用性判定

| pi-web 设计 | 判定 | Taskboard 落点 |
|---|---|---|
| Git common-dir 聚合 Project | 抽象借鉴 | `projectKey`，只用于展示聚合 |
| realpath + boundary-aware containment | 直接采用原则 | daemon-only canonicalizer；拒绝字符串前缀 |
| 文件 allowed roots | 不作为路由复用 | 与 Development Context authority 分离 |
| 只读 session reader 与 live runtime 分离 | 直接借鉴到 P2 | 浏览历史不启动 Agent |
| per-session runtime registry | 抽象借鉴到 P2 | 只作 cache，不作事实源 |
| cold-start singleflight | 抽象借鉴到 P2 | 同 session 合并；新 session 用随机 creation key |
| prompt accepted/settled 分离 | 直接借鉴到 P2 | 持久 run 状态与 `getState` reconcile |
| graceful shutdown → dispose | 直接借鉴到 P2 | close 与 crash recovery 分开 |
| subscribe-before-snapshot | 直接借鉴算法 | P0/P2 均使用；snapshot 仍为权威 |
| EventSource ready/generation | 直接借鉴算法 | scope/boot/instance/generation identity |
| project trust gate | 直接借鉴到 P2 | 未信任 context 不加载 project resources |
| `globalThis` registry/lock | 不直接复用 | 不跨进程，不替代 daemon lock/SQLite lease |
| 10 分钟 idle 常量 | 仅参考 | 配置化，并补 fake timer/busy 测试 |
| Browser 任意 cwd 创建 Agent | 不复用 | Browser 不能提交可信 path 或 key |
| worktree add/remove API | 不进入 P0 | 缺少并发/回滚/崩溃证据 |
| catch-all Git failure → 普通目录 | 不复用 | 执行路由必须保留 typed failure |
| LAN + 可选 Basic auth | 不复用 | 与 loopback capability scopes 语义冲突 |
| fork/delete/reparent | 当前不复用 | 竞态与文件一致性测试不足，且非当前产品需求 |

## 4. `pi-web` 不能证明的事项

1. **全局 daemon 单例。** `pi-web` 是前台 Next server；Agent registry 和 start lock 都在一个 Node 进程。它不能证明 Taskboard 可删除 lifecycle lock、HMAC proof 或跨进程发现协议。
2. **Open Request exactly/at-most-once。** `pi-web` 没有 Browser → existing TUI 的持久 lease/CAS；其 singleflight 只合并 runtime 构造，不阻止重复业务副作用。
3. **Taskboard 的 capability scope。** Basic auth 只有一个用户权限面，不能区分 human final `done`、Agent mutation、Extension lease 和 admin shutdown。
4. **任意 Windows 路径变体。** 字符串单测不能替代逐目录大小写敏感、UNC、network share、junction/reparse point 的真实文件系统验证。
5. **完整的 runner 故障覆盖。** start lock、10 分钟 idle、新 session 并发 key、fork 文件正确性、process restart 和 provisional session 尚缺行为级完整测试。

## 5. 已写入 Pi Taskboard 设计的调整

| 调整 | 状态 | 文档位置 |
|---|---|---|
| 分离 Project 与 Development Context | 推荐基线，待 PW-04 | 产品 PD-11、核心概念；概设第 10 节与 schema |
| daemon 是 workspace identity 唯一签发者 | 已定 | 概设 10.2/10.3 |
| P0 不管理 worktree 生命周期 | 推荐基线，待 PW-05 | 产品 PD-12/非目标；概设 10.2 |
| 缺失 linked worktree 不回退主 checkout | 推荐基线，待 PW-04 | 产品 J7/FR-10；概设 10.2、G-22 |
| SSE application-ready、generation 与 stale response 隔离 | 已定 | 产品 J6；概设第 13 节、G-21 |
| P2 SDK 与 RPC adapter 分离 | 已定为设计约束；默认 adapter 待决策（PW-02） | 概设 17.2；旧版 P2 runner 草案 |
| P2 runtime registry、run id、durability、trust 与 idle 门禁 | 已定为 P2 约束 | 概设 17.2、19.3 |
| daemon 查询通道是否简化 | 历史待确认问题（PW-01；不更新当前 P0 契约） | 旧版 Open Request 草案 |
| Windows 扩展路径矩阵 | 历史待确认问题（PW-03；不更新当前 P0 契约） | 旧版 P2 runner 草案 |

## 6. 待用户决策与推荐

### PW-01：独立 descriptor 查询通道（历史问题）

推荐 P0 暂时保留 UDS/named pipe，完成三平台 failure-injection spike 后再判断能否只保留 owner lock + atomic descriptor + HTTP proof。简化可减少平台代码，但 descriptor 丢失或 owner 卡死时的发现和诊断会变弱。

### PW-02：P2 runner transport（历史问题）

推荐 Node daemon 优先 in-process SDK，精确锁定 Pi 版本；若安全目标更重视 Agent/项目 extension 的崩溃隔离和独立升级，则选择 RPC child。该决定不影响 P0。

### PW-03：Windows 扩展路径语义（历史问题）

推荐 P0 只承诺默认大小写不敏感的本地路径。逐目录 case-sensitive、UNC、网络盘与复杂 reparse point 必须通过真机 spike 后再扩展支持矩阵。

### PW-04：精确 Development Context 路由（历史问题）

推荐 Project 只聚合展示，旧版 Open Request 必须固化精确 context，失效时不回退主 checkout。该建议仅保留为 PW-04 历史分析，当前路由以正式设计的 Task context 为准。

### PW-05：P0 worktree 生命周期（历史问题）

推荐 P0 只识别已有 worktree。若加入创建/删除，需要增加服务端互斥、operation journal、脏工作树工作上下文和崩溃恢复，不能直接复制 `pi-web` 的现有 API；该建议仅保留为 PW-05 历史分析。

## 7. 本次验证说明

本次不仅阅读 README，还追踪了 route、服务层、React hook 和测试。没有修改 `pi-web`，也没有安装依赖。

在无 `node_modules` 的 checkout 上，使用 Node 原生 test runner 执行了 60 个不安装依赖的目标测试，53 个通过。7 个失败中：

```powershell
node --experimental-strip-types --test hooks/useAgentSession.test.mjs components/SessionSidebar.test.mjs components/SessionSidebar.worktree.test.mjs app/api/agent/events-route.test.mjs lib/rpc-manager.test.mjs lib/request-security.test.mjs lib/web-auth.test.mjs lib/paths.test.mjs lib/session-path.test.mjs
```

- 4 个因缺少 `jiti`，无法装载 TypeScript helper；
- 3 个 `useAgentSession` 源码形态断言在 Windows CRLF checkout 中使用 LF-only 字符串切片而失败。

这些失败没有反证本文引用的行为，但意味着不能宣称 `pi-web` 全套测试绿色。本文把行为测试与仅做源码正则断言的测试分开表述；Taskboard 不把后者视作并发或恢复正确性的充分证明。

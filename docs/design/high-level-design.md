# Pi Taskboard 技术概设

| 项目 | 值 |
|---|---|
| 文档状态 | 可评审技术基线 |
| 版本 | 1.0-draft |
| 日期 | 2026-08-11 |
| 对应产品设计 | `docs/design/product-design.md` |
| 决策基线 | `docs/grill/` ADR-0001～ADR-0024 与已采用默认项 |
| Pi runtime | `@earendil-works/pi-coding-agent@0.84.1`，提交 `53fa77ccd8a279eb87e92294ef3687b03ff80112` |
| Node 基线 | Node.js 24.18.0 LTS；构建与发布产物锁定完整 patch |

> 本文定义 P0 的实现边界与可验证契约。旧版 Pi TUI Extension、Open Request、`ctx.newSession()` replacement、全局 Next.js/daemon 一体进程及“Web Chat=P2”均不再是主架构。

## 1. 目标、约束与设计原则

### 1.1 技术目标

1. 让浏览器成为 Project、Task、Session、Run 和人工验收的主交互面。
2. 让 SQLite 成为业务关系、队列、状态和恢复决策的单写者事实源。
3. 让每个活跃 Pi Session 运行于独立子进程，限制故障传播。
4. 让所有跨 Browser/daemon/worker 的状态变化可去重、可对账、可诊断。
5. 在不自动重放不确定副作用的前提下，恢复页面、daemon 和 worker。
6. 用同一领域层、协议和 Web UI 正式支持 Windows x64 与 macOS Apple silicon。
7. 保留未来 Electron 壳与 Pi runtime adapter 的演进边界，不把 P0 做成桌面专属或 Pi CLI 专属实现。

### 1.2 非目标

- P0 不提供恶意代码安全隔离；
- 不由 Browser 直接访问 SQLite、Pi JSONL 或 worker；
- 不让 worker 打开 Taskboard SQLite；
- 不用目录扫描、进程扫描或“最近 Session”推断业务关系；
- 不实现完整 event sourcing；
- 不在 P0 引入 WebSocket；
- 不接管外部 Pi CLI/TUI Session；
- 不创建或销毁 Git worktree；
- 不复刻 Pi TUI 的任意组件系统。

### 1.3 核心不变量

- daemon 是 Taskboard 数据库唯一写者；
- 一个 worker 在一个 generation 内只拥有一个 Session；
- 一个 Session 同时最多一个活跃 Run；
- 一个 Task 和一个 Session 同时各最多一个 open Task Execution；
- worker 接受命令之前，输入和 Run 必须已持久化；
- 不确定命令是否执行时绝不重发原命令；
- 历史 Run 的上下文、Project 资源版本和路径不会因后续配置变化而改写；
- SSE 连接和 daemon 内存不是持久事实源；
- Pi JSONL 只有对应 worker 写；恢复按精确文件和 Pi session ID，不按 cwd 猜测。

## 2. 版本与依赖基线

### 2.1 Node 与 SQLite

P0 开发、CI 和分发锁定 Node.js `24.18.0`，升级 patch 需通过完整双平台门禁。Node 24 是当前 LTS；官方版本页列出 24.x LTS，Node 24.18.0 为当前 LTS patch。内置 `node:sqlite` 在 24.18.0 仍为 Stability 1.2 / Release Candidate，因此必须封装在 `DatabasePort` 后，并将迁移、备份恢复、WAL、并发和双平台崩溃测试设为替换前提与发布门禁：

- [Node.js release status](https://nodejs.org/en/about/previous-releases)
- [Node.js 24.18.0 SQLite documentation](https://nodejs.org/download/release/v24.18.0/docs/api/sqlite.html#sqlite)（`v24.15.0` 起 RC；文档行 150-166）

采用同步 `DatabaseSync` 的前提是所有查询有索引和上限、事务短小、禁止在事务中等待 IPC/文件/网络。长备份、完整诊断和大批量维护在调度器空闲阶段执行。若 P95 或稳定性门禁失败，只替换 `DatabasePort` 实现，不改变领域与 API。

### 2.2 Pi 版本锁

锁定整个 Pi runtime 家族，而不只锁顶层包：

- `@earendil-works/pi-coding-agent@0.84.1`；
- 其 `@earendil-works/pi-ai`、`pi-agent-core`、`pi-tui`、`typebox` 等解析版本由 lockfile 与 overrides 固定；
- 发布产物记录 npm integrity、Pi git commit 与协议兼容版本；
- worker 启动握手报告实际包版本，不匹配即拒绝进入 ready。

官方包 `packages/coding-agent/package.json:1-4,100-106` 给出 0.84.1 与 Node `>=22.19.0` 约束。SDK 的 `prompt/steer/followUp/subscribe/abort/dispose` 见 `packages/coding-agent/docs/sdk.md:66-114`，services-first 构造见 `packages/coding-agent/src/core/agent-session-services.ts:135-220`。

### 2.3 建议依赖

| 能力 | 选择 | 约束 |
|---|---|---|
| Web | React + TypeScript + Vite | client-heavy SPA，不用 SSR/RSC |
| HTTP | Fastify | daemon 独立拥有生命周期；框架不进入 domain |
| Schema | TypeBox + 单一 contracts 包 | HTTP/SSE/IPC 共用运行时校验 |
| DB | `node:sqlite` behind `DatabasePort` | WAL、FK、busy timeout、STRICT tables |
| ID | UUIDv7/ULID 之一，最终实现统一 | 不从路径/时间反推关系 |
| Test | Node test runner + Vitest + Playwright | 协议/领域/浏览器分别覆盖 |
| Package | workspace monorepo | 不为缓存引入额外编排系统 |

Fastify、Vite、React、TypeBox 的精确版本在创建 lockfile 时确定并锁 patch；版本选择不是运行时用户选项。

## 3. 总体架构

```mermaid
flowchart TB
  B["System Browser<br/>React/Vite SPA"]
  C["CLI<br/>start/stop/status/config/doctor"]
  D["Taskboard daemon<br/>HTTP + SSE + Domain + Scheduler"]
  DB[("SQLite<br/>single writer")]
  FS["App data + managed files"]
  W1["Pi Session Worker A<br/>locked SDK"]
  W2["Pi Session Worker B<br/>locked SDK"]
  W3["Pi Session Worker C<br/>locked SDK"]
  P1["Pi JSONL A"]
  P2["Pi JSONL B"]
  P3["Pi JSONL C"]

  B -->|"versioned HTTP commands"| D
  D -->|"SSE hints + transient deltas"| B
  C -->|"owner discovery / local control"| D
  D --> DB
  D --> FS
  D <-->|"versioned child-process IPC"| W1
  D <-->|"versioned child-process IPC"| W2
  D <-->|"versioned child-process IPC"| W3
  W1 --> P1
  W2 --> P2
  W3 --> P3
```

### 3.1 进程职责

| 组件 | 必须负责 | 禁止负责 |
|---|---|---|
| Browser SPA | UI 状态、路由、草稿、命令提交、snapshot 对账、SSE 展示 | 直接读 DB/JSONL；决定最终并发；保存唯一事实 |
| CLI | daemon 生命周期、配置、浏览器启动、诊断、升级/卸载入口 | 承载 Agent runtime；写业务表 |
| daemon | API、鉴权、领域状态机、SQLite、调度、worker supervision、文件归属、恢复 | 承载 Pi SDK；依赖某个 Web framework lifecycle |
| worker | 单 Session Pi runtime、项目资源、SDK 事件、UI bridge adapter、Pi JSONL | 打开 Taskboard DB；监听 HTTP；承载多个 Session |
| SQLite | 业务状态、关系、队列、revision、幂等、恢复决策 | 保存模型流式连接或进程句柄 |
| Pi JSONL | Pi 对话树与完整消息历史 | 表达 Taskboard Task/Project 全部关系 |

### 3.2 为什么不是 Next.js 一体化

Pi Taskboard 没有 SEO、公开 SSR 或 React Server Components 需求。pi-web 的 Next 入口只启动一个 Next server（`E:\File\self\github\pi-web\bin\pi-web.js:60-69`），其 Session runtime 和 cold-start Map 位于同一 Node 进程（`lib\rpc-manager.ts:1350-1370,1478-1605`）。这适合 pi-web 的单服务模型，但会把 UI server、所有 Session 和扩展放进同一故障域。

可复用的是 pi-web 的命令 HTTP + SSE、cold-start 去重、订阅后 snapshot、被动重连和幂等 shutdown；不复用 Next 进程边界。其 SSE startup/snapshot 行为由 `lib/agent-event-stream.test.mjs:39-117` 验证，连接共享、超时和重连由 `lib/agent-event-connection.test.mjs:62-162` 验证。

## 4. Monorepo 与模块职责

```text
apps/
  web/                    React/Vite SPA
  daemon/                 composition root, HTTP/SSE, scheduler
  cli/                    start/stop/status/config/doctor
  desktop/                future Electron shell; P0 placeholder only

packages/
  domain/                 entities, state machines, policies, errors
  application/            use cases, transactions, scheduler/recovery services
  contracts/              TypeBox HTTP/SSE/IPC schemas + generated TS types
  database/               migrations, repositories, DatabasePort
  pi-worker/              worker entry, Pi 0.84.1 adapter, event normalization
  platform/               paths, process tree, browser, trash, owner discovery
  observability/          structured logs, metrics, redaction, diagnostics bundle
  testkit/                fake clock, fake worker, crash proxy, fixtures
  config/                 typed config, defaults, migration
```

依赖方向：

```text
web -> contracts
cli -> contracts + platform
daemon -> application -> domain
daemon -> contracts + database + platform + observability
pi-worker -> contracts + Pi SDK + observability
database/platform/pi-worker -X-> web
domain -X-> Fastify/React/Pi SDK/SQLite
```

所有边界 payload 先通过同一份运行时 schema 校验。禁止 Browser、daemon、worker 各维护一套相似枚举。

## 5. 本机启动、单例与 Browser 建连

### 5.1 应用数据布局

```text
<app-data>/Pi Taskboard/
  state/
    taskboard.sqlite
    backups/
    owner-lock.sqlite
  sessions/
    <session-id>.jsonl
  runtime/
    daemon.json
    owner.key
  logs/
  cache/
```

- Windows：应用数据根由 Known Folder API/平台库解析到 LocalAppData；
- macOS：`~/Library/Application Support/Pi Taskboard`；
- Documents 受管根只保存用户工作材料与产出。

### 5.2 daemon 单例

`DaemonOwnerLock` 使用单独的本地 `owner-lock.sqlite` 长事务取得 OS 文件锁：

1. 进程打开单独数据库并执行 `BEGIN IMMEDIATE`；
2. 成功者持有连接到退出；崩溃时 OS 自动释放；
3. 失败者不打开主业务库写连接，而是读取 `daemon.json` 并验证现有实例；
4. 该方案只用于已明确支持的本地应用数据磁盘；双平台故障注入不过门禁则替换为平台 owner-lock adapter。

`daemon.json` 原子写入临时文件后 rename，至少含：

```json
{
  "descriptorVersion": 1,
  "protocolVersion": 1,
  "bootId": "uuid",
  "pid": 1234,
  "host": "127.0.0.1",
  "port": 43127,
  "startedAt": "ISO-8601"
}
```

CLI 不仅凭 PID 或 `/health=200` 认领实例。它生成 nonce，请目标 `/api/v1/instance/proof` 返回 `HMAC(owner.key, nonce|bootId|port|protocolVersion)`，本地验证后才发送控制命令。陈旧 descriptor 指向其他服务时不会泄露 secret，也不会误停进程。

### 5.3 Browser bootstrap

原生 `EventSource` 不能设置自定义 Authorization header，顶层导航也不能附带该 header。因此：

1. CLI 读取 `owner.key`，生成短时、单次、绑定 `bootId` 的签名 bootstrap token；
2. 打开 `http://127.0.0.1:<port>/#bootstrap=<token>`；fragment 不进入 HTTP request；
3. SPA 读取 fragment，POST `/api/v1/auth/bootstrap`；
4. daemon 校验后设置随机、HttpOnly、SameSite=Strict、当前 origin cookie，并消费 nonce；
5. SPA 立即 `history.replaceState` 清除 fragment；
6. 所有 API/SSE 使用同源 cookie；写命令还需正确 Origin 与自定义 CSRF header。

静态 SPA 和 `/healthz` 可匿名；业务 API、SSE、日志和控制端点必须通过实例会话。此处是本机服务完整性，不宣称对同 OS 用户形成权限边界。

## 6. Browser → daemon：HTTP API

### 6.1 通用命令信封

```ts
type CommandEnvelope<T> = {
  requestId: string;
  idempotencyKey: string;
  expectedRevision?: number;
  payload: T;
};

type CommandResult<T> = {
  requestId: string;
  revision: number;
  result: T;
};

type ApiError = {
  requestId?: string;
  code: string;
  message: string;
  retryable: boolean;
  currentRevision?: number;
  details?: Record<string, unknown>;
};
```

规则：

- `requestId` 用于日志关联，不承担幂等；
- `idempotencyKey + route + actor` 唯一；请求 body hash 不同则返回 409；
- 成功响应和确定性业务错误可缓存；网络错误可用同 key 重试；
- `expectedRevision` 不匹配返回 409 `REVISION_CONFLICT` 和当前 revision；
- HTTP handler 不等待整个模型 Run，只等待事务提交或快速 worker admission；
- 所有时间为 UTC ISO-8601，路径为服务端规范化后的绝对路径或受管相对路径，不接受客户端注入执行 argv。

### 6.2 P0 端点

| 方法与路径 | 语义 |
|---|---|
| `GET /api/v1/bootstrap` | 当前实例、能力、版本、全局 revision |
| `GET /api/v1/snapshot?after=<r>` | Project/Task/Session 摘要和通知权威快照 |
| `GET /api/v1/projects/:id/snapshot` | Project、目录、资源状态、看板 |
| `POST/PATCH /api/v1/projects...` | Project 创建、编辑、归档、解绑、资源启用 |
| `POST/PATCH /api/v1/tasks...` | Task、状态、验收、归档、重绑 |
| `POST /api/v1/tasks/:id/materialize` | 实体化 Task Directory |
| `GET /api/v1/sessions/:id/snapshot` | transcript projection、Run、队列、UI request |
| `POST /api/v1/sessions` | 创建 Taskboard-owned Session |
| `POST /api/v1/sessions/:id/runs` | 创建顶层 Run/follow-up |
| `POST /api/v1/runs/:id/steering` | 持久化补充并请求交付 |
| `PATCH /api/v1/runs/:id` | 编辑/撤回尚未执行的 queued Run |
| `POST /api/v1/runs/:id/stop` | 幂等停止 |
| `POST /api/v1/runs/:id/retry` | 创建新 Run |
| `POST /api/v1/runs/:id/resolve-recovery` | 记录用户恢复选择 |
| `POST /api/v1/tasks/:id/handoff` | 原子转移执行焦点 |
| `POST /api/v1/ui-requests/:id/respond` | 回答一次 extension UI |
| `POST /api/v1/files/copy-to-task` | 显式复制并记录 provenance |
| `POST /api/v1/artifacts/:id/mark-output` | 标记正式产出 |
| `POST /api/v1/archive/... / delete / trash` | 分离归档、记录删除、文件移入回收站 |
| `GET /api/v1/diagnostics` | 脱敏运行状态 |

资源命名可在 OpenAPI 细化，但状态语义、幂等和 revision 规则不得漂移。


## 7. daemon → Browser：SSE 与 snapshot

### 7.1 事件类型

```ts
type SseEvent =
  | { type: "hello"; revision: number; bootId: string }
  | { type: "changed"; revision: number; scopes: string[]; ids: string[] }
  | { type: "run.delta"; sessionId: string; runId: string; generation: number; eventSeq: number; delta: unknown }
  | { type: "snapshot_required"; revision: number; reason: string }
  | { type: "heartbeat"; revision: number; serverTime: string };
```

- `changed` 是持久状态失效提示，revision 来自已提交事务；
- `run.delta` 是流式显示优化，不是可恢复事实；掉线后用 Session snapshot/Pi JSONL projection；
- heartbeat 默认 20～30 秒，并携带当前 revision，关闭“DB 已提交但 publish 前崩溃”的窗口；
- 持久状态 hint 的 SSE `id` 为 `r:<revision>`；瞬时 delta 为 `t:<sessionId>:<generation>:<eventSeq>`。客户端用独立的 `afterRevision` 恢复持久状态，`Last-Event-ID` 只用于同一 boot 内的尽力续接，不能替代 snapshot；
- daemon 可保留小型内存 hint ring；缺口或 bootId 改变就发 `snapshot_required`，不伪装为持久事件日志。

### 7.2 建连与竞态闭合

1. SPA 以本地已知 revision 打开 SSE；
2. daemon 立即发送 `hello(currentRevision)`；
3. SPA 拉取对应 snapshot；
4. snapshot 请求期间收到的 hints 合并为一个 dirty 标记；
5. 若 hint/hello revision 高于 snapshot revision，再补拉一次；
6. 高频 hints 采用“一个请求进行中 + 最多一个补刷”，避免刷新风暴；
7. 断线指数退避；页面关闭不停止 Run。

dashi 的 EventSource 只作为 refresh hint、GET snapshot 才是持久状态，见 `E:\File\self\github\dashi-taskboard\server\app.mjs:1898-1924`、`web\src\components\AiChat.tsx:1168-1250`，其竞态合并由 `test\ai-chat-state.test.mjs:229-251` 验证。Pi Taskboard 在此基础上增加全局 revision 与重连 gap 检测。

## 8. daemon → worker：版本化 IPC

### 8.1 传输与信封

daemon 使用 `child_process.fork()` 的专用 IPC channel；worker 不开放端口。消息只包含 JSON 可序列化数据并经 contracts schema 校验。

```ts
type IpcEnvelope<T> = {
  protocolVersion: 1;
  kind: string;
  sessionId: string;
  runId?: string;
  requestId: string;
  generation: number;
  sequence: number;
  sentAt: string;
  payload: T;
};
```

必需规则：

- generation 每次 worker 启动递增；非当前 generation 的事件全部丢弃并记诊断；
- daemon command sequence 与 worker event sequence 分开单调递增；
- 重复 event sequence 幂等忽略；发现 gap 时请求 `get_state`，不能自行猜测；
- `requestId` 在一个 generation 内唯一；worker 对已见 command 返回原 ACK；
- IPC 断开后 worker 立即进入 shutdown，不能作为孤儿继续接受本地输入；
- worker 不持久化 Taskboard 队列，重启后由 daemon 重建明确可重建的 idle 状态。

### 8.2 握手

```text
daemon spawn
  <- worker.hello(protocol range, sdk version, pid)
  -> worker.initialize(session descriptor, context epoch, resource policy, model)
  <- worker.ready(pi session id/file, durability, resource manifest, capabilities)
```

任一版本、session ID、JSONL header、cwd 或 resource fingerprint 不匹配即启动失败；daemon 不把 worker 标为 ready。

### 8.3 命令

| 命令 | 前置条件 | ACK 含义 |
|---|---|---|
| `initialize` | 新 generation | runtime 已构造并可接命令 |
| `start_run` | worker idle；run/context 匹配 | 已接纳该 request，不等于模型已完成 |
| `steer` | 同一 active run | 已进入 Pi steering 队列或明确拒绝 |
| `abort_run` | active run 匹配 | abort 请求已接纳 |
| `ui_response` | pending request 匹配 | 响应已交给等待中的 extension |
| `get_state` | 任意已初始化 | 返回当前 session/run/UI/sequence snapshot |
| `shutdown` | 任意 | 已开始优雅关闭 |

### 8.4 事件

| 事件 | 持久处理 |
|---|---|
| `command_ack/rejected` | 更新 admission；不推断最终执行 |
| `run_started` | `dispatching→running` |
| `pi_event` | 规范化为 message/tool/activity；批量投影 |
| `ui_request` | 插入 durable UI request，Run `waiting_for_user` |
| `ui_resumed` | request 完成，Run 回 `running` |
| `run_settled` | 校验 marker/session/generation 后进入终态 |
| `resource_diagnostic` | 记录资源清单或错误 |
| `heartbeat` | 更新 runtime lease，不改业务 revision |
| `fatal` / channel close | 触发 crash reconciliation |

### 8.5 start_run 时序与未知 ACK

```mermaid
sequenceDiagram
  participant B as Browser
  participant D as daemon
  participant DB as SQLite
  participant W as Session worker
  participant P as Pi SDK/JSONL

  B->>D: POST run (idempotency key)
  D->>DB: tx: input + queued Run + revision
  DB-->>D: committed
  D-->>B: 202 + runId + revision
  D->>DB: tx: lease + snapshot + dispatching
  D->>W: start_run(runId, requestId, generation)
  W->>P: append custom run-boundary marker (new Session may buffer)
  W-->>D: command_ack
  W->>P: session.prompt(input)
  P-->>W: events
  W-->>D: run_started / pi_event
  P-->>W: agent_settled (idle signal)
  P-->>W: session.prompt() resolves or rejects
  W->>P: append custom settled marker
  W-->>D: run_settled
  D->>DB: tx: terminal state + task transition + revision
```

若 daemon 在 send 后、ACK 前崩溃，它不能判断 worker 是否已附加 marker或开始工具调用。重启后该 Run 为 `recovery_required`，绝不重发。worker 的 command 去重只处理同一 generation 内的重复传输，不被当作跨崩溃 exactly-once 保证。

## 9. Pi worker 与 SDK adapter

### 9.1 构造流程

每个 worker：

1. 验证 initialize payload、Session 文件和 Execution Context；
2. 按 D-04 的推荐基线使用 Taskboard 私有 runtime profile；显式创建指向用户 Pi `auth.json/models.json` 的 ModelRuntime，不隐式继承全局 extensions/skills/prompts/settings；始终使用 Taskboard 私有 `sessionDir`；
3. 创建属于 Taskboard profile、带明确 `projectTrusted` 状态的 `SettingsManager`；
4. 用 `SessionManager.create(cwd, privateSessionDir)` 或 `SessionManager.open(exactPath, privateSessionDir, cwdOverride)` 创建/恢复；
5. 定义 `CreateAgentSessionRuntimeFactory`：在 factory 内调用 `createAgentSessionServices()` 构造 cwd-bound ModelRuntime、SettingsManager、ResourceLoader，再调用 `createAgentSessionFromServices()`；
6. 用 `createAgentSessionRuntime(factory, { cwd, agentDir, sessionManager })` 创建并持有官方 `AgentSessionRuntime`；
7. 对 `runtime.session` 恰好调用一次 `bindExtensions({ uiContext, mode: "rpc", ... })`，注入 Web UI bridge并触发 `session_start`；
8. 对 `runtime.session.subscribe()` 规范化事件；
9. ready 后才允许调度 Run；关闭只调用一次 `await runtime.dispose()`，由它发 `session_shutdown` 后释放 session。

证据：

- services-first API：官方 `packages/coding-agent/src/core/agent-session-services.ts:135-220`；
- runtime factory 与 lifecycle dispose：`packages/coding-agent/src/core/agent-session-runtime.ts:398-432`；官方 composition root 见 `packages/coding-agent/src/main.ts:715-849`；
- create/open：`packages/coding-agent/src/core/session-manager.ts:1514-1549`；
- UI binding：`packages/coding-agent/src/core/agent-session.ts:2237-2260,2315-2323`；
- subscribe/abort：同文件 `:815,1547-1561`。

不调用 Extension event context 的 `newSession()`。该 API 只属于命令上下文并替换当前 runtime，不会创建并行 Pi 进程；P0 的新 Session 由 daemon 新建 DB/JSONL/worker。

### 9.2 Run 边界 marker

Pi JSONL 与 SQLite 无法跨进程共享原子事务。为提高对账精度，worker 在调用 `prompt()` 前写：

```json
{"type":"custom","customType":"pi-taskboard.run-boundary","data":{"runId":"...","requestId":"...","generation":3,"contextHash":"..."}}
```

在该 Run 独占的 `await session.prompt()` resolve/reject 后，worker 才写带最终结果的 `pi-taskboard.run-settled` marker，再通知 daemon。Pi `SessionManager.appendCustomEntry()` 是公开方法（`packages/coding-agent/src/core/session-manager.ts:1122-1133`），普通 custom entry 不进入模型上下文（`sessionEntryToContextMessages` 在同文件 `:383-408` 只转换 message/custom_message/summary/compaction）。

重要限制：新 Pi Session 在出现首条 assistant message 前不会把任何 entry 写到文件；`_persist()` 会先缓存 user/custom entries，见 `packages/coding-agent/src/core/session-manager.ts:1015-1042`。因此新 Session 的 run-boundary marker 可能只在 worker 内存中，不能作为“prompt 尚未执行”的持久证明。它的用途是文件落盘后的相关性和对账，未知 ACK 时仍一律不自动重放。

marker 只增强恢复证据，不提供 exactly-once：

- durable Session 中有 boundary、无 user message：仍不自动重放；provisional Session 不能假设 boundary 已落盘；
- 有 assistant/tool 记录、无 settled marker：恢复 transcript，但 Run 为 `recovery_required`；
- 有匹配 settled marker、DB 未提交终态：对账器可恢复已知终态，但必须校验 marker 位于目标 branch、session ID 与 generation 一致。

### 9.3 Pi 事件映射

| Pi 事件/状态 | Taskboard 映射 |
|---|---|
| user `message_start/end` | Run 已开始、用户消息投影 |
| assistant `message_update` | 非持久 `run.delta` |
| assistant `message_end` | durable transcript projection |
| tool start/update/end | RunEvent + activity；结果可摘要 |
| retry/compaction | RunEvent，不结束 Run |
| extension UI call | durable UIRequest |
| `agent_end` | 记录一次 agent cycle，非 Run 终态 |
| `agent_settled` | 普通 agent cycle 的 idle 观测信号；无 `runId`、无成功/失败语义，单独不得结束 Run |
| extension error | resource/run diagnostic；按严重度失败或继续 |

worker 在一次 `start_run` 内保存唯一 `activeRunId`，先建立事件累加器，再 `await session.prompt()`。`agent_settled` 只更新累加器的 idle 状态；不得在事件回调内发送 `run_settled` 或启动下一次 prompt。Promise resolve/reject 后，worker依据最终 assistant `stopReason`、扩展处理结果、错误与 abort 标志归一化结果，附 `activeRunId` 与 generation 发给 daemon。普通 agent 路径的源码顺序是 `_runAgentPrompt()` 在 `finally` 中调用 `_emitAgentSettled()`，之后 `session.prompt()` 才返回；扩展命令或 input handler 完全处理输入时可以在未启动 agent cycle 的情况下返回（`packages/coding-agent/src/core/agent-session.ts:1063-1075,1116-1273`）。settled 事件结构本身无关联 ID（同文件 `:596-604`），因此不能作为 Run correlation 或唯一完成条件。

### 9.4 steering 与 follow-up

- active Run 的补充调用 Pi `steer(text)`，交付成功后更新 message delivery；
- Taskboard follow-up 保持为 daemon 的下一个 queued Run；当前 Run 的 `prompt()` Promise 结束且 `run_settled` 已被 daemon 提交后，才调用下一次 `prompt()`；
- P0 不直接调用 Pi `followUp()`，因为该队列没有 Taskboard runId，且 `agent_settled` 会跨 Pi 内部 continuation，难以机械划分上层 Run；
- 后续若 Pi 提供带 correlation ID 的 queue API，可通过 adapter capability 和 ADR 切换。

## 10. 项目资源与 Extension UI bridge

### 10.1 资源策略

`Project.resourcePolicy` 为：

- `disabled`：Taskboard 明确配置 ResourceLoader 禁用 project settings/extensions/skills/prompts/context discovery；
- `pending_confirmation`：检测到资源但尚未启用；
- `enabled`：使用 Taskboard DB 中的确认，不要求写用户全局 `trust.json`；
- `load_error`：启用但加载失败，Run 不自动降级为“无资源”。

Pi 默认 trust 不覆盖全部 context files：`AGENTS.override.md/AGENTS.md/CLAUDE.md` 在未关闭 context loading 时仍可加载（官方 `packages/coding-agent/docs/security.md:22-29`）。所以 `disabled` 必须传 `noExtensions/noSkills/noPromptTemplates/noContextFiles` 等明确 ResourceLoader options，而不是只设置 `projectTrusted=false`。

`SettingsManager.create(cwd, agentDir, { projectTrusted })` 与 ResourceLoader 的 `resolveProjectTrust` 路径可复用；Pi 主入口对应实现见 `packages/coding-agent/src/main.ts:715-790`。Taskboard 自己记录确认与 fingerprint，以避免隐式修改 Pi CLI 的 trust 行为。

### 10.2 资源 fingerprint 与并发 cold start

fingerprint 至少包含：

- canonical Project cwd；
- resource policy revision；
- 受保护文件路径、mtime、size 和内容 hash；
- project settings hash；
- Pi SDK/adapter version；
- enabled global/project package resolution。

同一 Project/fingerprint 第一次启动由 daemon 的 `ProjectResourceGate` 单飞：其他 worker 启动等待首个结果，防止多个 Session 同时安装/解析同一 package。首个 worker 失败时所有等待者得到同一可诊断错误，不自行各重试。

资源启用、禁用或文件变化不热切换 active Run：

1. 标记 Session `reload_pending`；
2. Run/待答 UI 结束后 graceful shutdown；
3. generation + 1，以新 fingerprint 重建；
4. 历史 Run 保留旧 fingerprint。

### 10.3 Extension UI bridge

worker 实现 `ExtensionUIContext`：

- `confirm/select/input/editor` 创建唯一 `uiRequestId`，发送 daemon 后返回 Promise；
- daemon 在同一事务插入 `ui_requests` 并把 Run 设为 `waiting_for_user`；
- Browser 响应使用 expected revision；只有 `pending` 可原子变 `answered/canceled`；
- daemon 把响应发给匹配 generation；worker resolve Promise 后发 `ui_resumed`；
- 浏览器断线不 resolve；daemon 重启会终止 worker，因此相关 Run 进入 `recovery_required`，原请求保留为历史而非自动重新询问；
- notify/status 转为非阻塞 activity；
- widget/overlay/custom factory 返回明确 unsupported error，使 Run 可见地暂停/失败，绝不自动选择。

Pi 标准 UI 方法类型见 `packages/coding-agent/src/core/extensions/types.ts:131-195`；RPC 文档也区分阻塞 dialog 与 fire-and-forget 方法（`packages/coding-agent/docs/rpc.md:1150-1169`）。Taskboard 通过 SDK binding 实现等价 bridge，不启动 `pi --mode rpc`。

## 11. 数据所有权与 SQLite 模型

### 11.1 双事实源边界

| 数据 | 权威来源 | 其他存储的角色 |
|---|---|---|
| Project/Task/关系/状态 | SQLite | 文件名和目录不能反推 |
| Run/队列/幂等/恢复决策 | SQLite | worker 内存只是执行态 |
| 完整 Pi 对话树与消息 | Pi JSONL | SQLite 保存可查询 projection 与关联 |
| streaming delta | worker/daemon 内存 | 非持久；重连从 snapshot 恢复 |
| 文件内容 | 文件系统 | SQLite 保存身份、归属、hash、provenance |
| UI request 决策 | SQLite | worker Promise 只承载当前 generation |

SQLite 与 Pi JSONL 不可能原子提交。系统使用先持久化命令、JSONL marker、单写 worker和恢复对账降低不确定性；任何无法证明的边界进入 `recovery_required`。

### 11.2 表与关键字段

下列是逻辑 schema；实现迁移需使用 `STRICT` tables、外键、CHECK 和索引，不得把所有领域对象塞进单一 JSON。

#### 元数据

```text
schema_migrations(
  version PK, name, checksum, applied_at, app_version
)

app_meta(
  singleton PK CHECK singleton=1,
  schema_version, global_revision, created_at, updated_at
)
```

`global_revision` 在每个会改变 Browser 可见持久状态的写事务中恰好递增一次。

#### Project

```text
projects(
  id PK, name, description,
  resource_policy CHECK disabled|pending_confirmation|enabled|load_error,
  resource_revision, resource_fingerprint, resource_error,
  archived_at, created_at, updated_at, row_version
)

project_directories(
  id PK, project_id FK,
  kind CHECK primary|additional,
  display_path, canonical_path, path_key, filesystem_identity,
  git_root, git_common_dir, worktree_git_dir,
  created_at, detached_at
)
```

约束：

- 每 Project 恰好一个未解绑 primary directory（partial unique）；
- 同 Project 未解绑 `path_key` 唯一；
- 目录解绑保留历史行，不删除 Run snapshot。

#### Task 与上下文

```text
tasks(
  id PK, identifier UNIQUE, project_id FK NULL,
  title, description, acceptance_criteria,
  status CHECK backlog|todo|in_progress|in_review|blocked|done|canceled,
  directory_path, directory_state CHECK allocated|materializing|ready|conflict,
  current_context_version_id FK NULL,
  archived_at, created_at, updated_at, row_version
)

task_context_versions(
  id PK, task_id FK, version_no,
  project_id FK, primary_path, primary_identity,
  repository_identity, git_common_dir, worktree_git_dir,
  branch_at_bind, head_at_bind,
  validation_state, invalid_reason,
  created_by, created_at,
  UNIQUE(task_id, version_no)
)

task_context_directories(
  context_version_id FK, ordinal, kind, canonical_path, filesystem_identity,
  PRIMARY KEY(context_version_id, ordinal)
)
```

Context version 一旦被 Run/Execution 引用即不可变。重新绑定创建新行并原子更新 Task 指针。

#### Session

```text
sessions(
  id PK, title,
  origin_kind CHECK temporary|project|task,
  origin_project_id FK NULL, origin_task_id FK NULL,
  pi_session_id UNIQUE,
  pi_session_file UNIQUE,
  pi_session_format_version,
  durability CHECK provisional|durable|missing|corrupt,
  initial_cwd, session_directory_path,
  archived_at, created_at, updated_at, row_version
)

session_context_epochs(
  id PK, session_id FK,
  project_id FK NULL, task_context_version_id FK NULL,
  cwd, resource_policy, resource_fingerprint,
  started_at, ended_at, end_reason
)
```

同 Session 最多一个 `ended_at IS NULL` epoch。

#### Task–Session 关系

```text
task_session_links(
  id PK, task_id FK, session_id FK,
  kind CHECK source|created_task|discussion|modified|handoff_source,
  source_run_id FK NULL, created_at,
  UNIQUE(task_id, session_id, kind, source_run_id)
)

task_executions(
  id PK, task_id FK, session_id FK,
  context_version_id FK,
  started_at, ended_at, end_reason,
  started_by, ended_by, handoff_from_execution_id FK NULL
)
```

partial unique indexes：

```sql
CREATE UNIQUE INDEX one_open_execution_per_task
ON task_executions(task_id) WHERE ended_at IS NULL;

CREATE UNIQUE INDEX one_open_execution_per_session
ON task_executions(session_id) WHERE ended_at IS NULL;
```

#### Run、消息与事件

```text
runs(
  id PK, session_id FK, task_execution_id FK NULL,
  retry_of_run_id FK NULL,
  status CHECK queued|dispatching|running|waiting_for_user|
               completed|failed|interrupted|recovery_required|canceled,
  queue_ordinal, prompt_message_id FK,
  context_snapshot_id FK NULL,
  worker_generation, dispatch_request_id,
  accepted_at, started_at, settled_at,
  stop_requested_at, terminal_reason,
  error_code, error_summary,
  recovery_resolution, created_at, updated_at, row_version
)

messages(
  id PK, session_id FK, run_id FK NULL,
  pi_entry_id, role, content_json,
  delivery_mode CHECK prompt|steering|projection|system,
  delivery_state CHECK draft|pending_delivery|delivered|canceled|projected,
  ordinal, created_at, delivered_at,
  UNIQUE(session_id, pi_entry_id)
)

execution_context_snapshots(
  id PK, run_id UNIQUE FK,
  context_version_id FK NULL, context_epoch_id FK,
  canonical_json, sha256, created_at
)

run_events(
  id PK, run_id FK, session_id FK,
  generation, event_seq, type, summary, payload_json,
  pi_entry_id, created_at,
  UNIQUE(session_id, generation, event_seq)
)
```

同一 Session active Run 的最终约束：

```sql
CREATE UNIQUE INDEX one_active_run_per_session
ON runs(session_id)
WHERE status IN ('dispatching','running','waiting_for_user');
```

`queued` 可以多个；`queue_ordinal` 由 daemon 在 Session 内单调分配。

#### UI、runtime 与幂等

```text
extension_ui_requests(
  id PK, session_id FK, run_id FK,
  generation, worker_request_id,
  method CHECK confirm|select|input|editor,
  request_json, status CHECK pending|answered|canceled|orphaned,
  response_json, created_at, answered_at,
  UNIQUE(session_id, generation, worker_request_id)
)

session_runtimes(
  session_id PK FK, generation, pid,
  state CHECK starting|ready|busy|waiting|stopping|crashed,
  protocol_version, sdk_version,
  last_command_seq, last_event_seq, last_heartbeat_at,
  resource_fingerprint, started_at, stopped_at
)

idempotency_records(
  actor_id, route_key, idempotency_key,
  request_hash, state CHECK in_progress|completed|failed,
  response_status, response_json, result_revision,
  created_at, expires_at,
  PRIMARY KEY(actor_id, route_key, idempotency_key)
)
```

runtime pid/heartbeat 是诊断投影，不是进程存在性的最终证明；daemon 重启不根据旧 pid 继续认领 worker。

#### 文件、活动与通知

```text
file_objects(
  id PK,
  owner_type CHECK session|task, owner_id,
  class CHECK work|output|source_reference,
  absolute_path, relative_path, path_key,
  size, sha256, modified_at, exists_state,
  created_at,
  UNIQUE(owner_type, owner_id, path_key)
)

file_provenance(
  id PK, source_file_id FK, target_file_id FK,
  action CHECK referenced|copied|marked_output,
  source_hash, actor, created_at
)

run_artifacts(
  run_id FK, file_id FK, relation CHECK created|modified|referenced|output,
  PRIMARY KEY(run_id, file_id, relation)
)

activities(
  id PK, revision, actor_type, actor_id,
  entity_type, entity_id, action, summary, metadata_json, created_at
)

notifications(
  id PK, kind, entity_type, entity_id,
  state CHECK unread|read|dismissed, created_at, read_at
)
```

多态 owner/entity 由 repository service 做存在性检查；若实现团队要求数据库级 FK，可拆成 task_files/session_files，不得放弃引用完整性。

### 11.3 Task 删除与 provenance

- Task/Session 归档只写 `archived_at`；
- 未归档、有 active Run/Execution/pending UI 的对象不能永久删除；
- Session 被任何 Task source link 或 file provenance 引用时，永久删除返回 `REFERENCE_EXISTS`；
- 在 D-05 决定前，Task 只要存在 Session link、Task Execution、Run snapshot 或 file provenance，也返回 `REFERENCE_EXISTS`，只能归档；
- 永久删除业务记录与将目录移入回收站是两个 use case；
- 删除 Project 前必须不存在任何活跃或归档 Task、Session origin/context epoch 或 Task context 历史引用；
- 文件移入回收站成功后才更新 `exists_state=trashed`；失败不删除记录。

## 12. revision、事务与幂等

### 12.1 revision 模型

不实现逐事件重放。每个可见写事务：

1. 校验 expected revision/row version；
2. 更新实体当前状态；
3. 插入 activity；
4. `global_revision = global_revision + 1`；
5. 将该 revision 写入 activity 与 response；
6. commit 后发布 `changed(revision)`。

若 commit 后进程在 publish 前崩溃，下一次 SSE hello/heartbeat 的较高 revision 触发 snapshot；因此不需要 transactional outbox 才能保证最终对账。若未来需要跨进程通知或云同步，再增加 outbox ADR。

### 12.2 幂等事务

写端点在同一事务插入 `idempotency_records(state=in_progress)` 与业务变化。SQLite 单写者下：

- 已 completed：返回缓存结果；
- 相同 key 不同 request hash：409；
- in_progress 不应跨事务长期存在；若崩溃遗留，startup 根据业务唯一键对账后 completed/failed；
- 缓存有 TTL，但关联 Run/Task 创建的 key 在实体存在期间保留最小结果映射；
- stop、archive、mark-read 等自然幂等 use case 仍接受 key。

### 12.3 乐观并发

- 表级 `row_version` 保护细粒度编辑；
- `global_revision` 保护跨实体命令和 snapshot；
- 看板拖动/状态变化使用 Task row version，失败返回当前 Task；
- handoff、context rebind、Project move 涉及多个实体，必须在单事务重查 active execution/queue；
- 前端乐观更新失败时回滚，并把服务端事实重新应用。

dashi 的任务移动使用乐观更新与失败回滚（`E:\File\self\github\dashi-taskboard\web\src\App.tsx:1799-1901`）；Pi Taskboard 增加 expected revision 和服务端 actor 状态规则。

## 13. 状态机

### 13.1 Run

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> dispatching: scheduler acquires slot
  queued --> canceled: user withdraws
  dispatching --> running: matching run_started
  dispatching --> recovery_required: ACK/outcome uncertain
  running --> waiting_for_user: blocking extension UI
  waiting_for_user --> running: response delivered
  waiting_for_user --> failed: extension/UI failure
  running --> completed: matching prompt completed successfully
  running --> failed: known failure settled
  running --> interrupted: confirmed user stop
  running --> recovery_required: worker/daemon outcome uncertain
  waiting_for_user --> interrupted: confirmed stop
  waiting_for_user --> recovery_required: runtime lost
```

禁止：

- `agent_end → completed`；
- `recovery_required → running` 原地恢复；
- 终态改写为另一终态；
- retry 复用原 Run ID。

用户处置 recovery 只写 `recovery_resolution` 和新活动；需要继续时创建新 Run。

### 13.2 Task

```mermaid
stateDiagram-v2
  backlog --> todo
  todo --> in_progress: first execution/user
  backlog --> in_progress: first execution/user
  in_progress --> in_review: Agent delivery
  in_review --> done: User accepts
  in_review --> in_progress: User requests changes
  in_progress --> blocked: User/confirmed action
  blocked --> in_progress
  backlog --> canceled
  todo --> canceled
  in_progress --> canceled
  in_review --> canceled
  done --> in_progress: explicit reopen
  canceled --> in_progress: explicit reopen
```

用户可在合理范围手工移动；但 actor policy 保证 Agent 不能直接 `done`。Run failed/interrupted 不改变 Task。

### 13.3 Task Execution

```text
none
  -- begin(task, session, contextVersion) --> open
open
  -- next Run / review feedback --> open
open
  -- handoff --> closed(handoff) + new open
open
  -- done/canceled/end/switch-task/project-move --> closed(reason)
```

Run 完成或停止不会自动关闭 Execution。Task move/rebind 和 Session 跨 Project epoch 必须先关闭。

### 13.4 Session runtime

```text
absent -> starting -> ready -> busy <-> waiting
ready -> stopping -> absent
busy/waiting -> stopping -> absent
starting/ready/busy/waiting -> crashed -> absent
```

Session domain object 独立于 runtime；runtime absent 时仍可浏览历史。

## 14. 调度、并发与资源上限

### 14.1 Scheduler

调度器只看 SQLite：

1. 找到 `queued` 且通过执行关系/上下文/资源校验的 Run；
2. 按 `created_at, queue_ordinal, id` 全局 FIFO；
3. 若 Session 有 ready idle worker，直接占用；
4. 若 worker 数达到上限，优先回收最久未使用的 idle worker；
5. 仍无槽位则保持 queued；
6. 在事务中创建 snapshot、更新 `dispatching`、分配 generation/requestId；
7. commit 后发送 IPC。

默认最多 3 个存在的 worker。starting、busy、waiting_for_user 和 ready-idle 都占槽；若 3 个均 idle，可为新 Session 回收 LRU。等待 extension UI 的 worker不能回收，用户可停止 Run 释放。

### 14.2 worker idle 回收

默认 10 分钟，设置可调。只有同时满足才 idle：

- 无 active Run；
- 无 pending UI；
- 无 pending steering；
- 当前 Session 无即将启动的 queued Run；
- 不在资源 reload/shutdown；
- Pi SDK 报告 idle/settled。

只读浏览和 snapshot 不续租；新 prompt、资源重建和有效运行事件续租。回收流程：

1. runtime `stopping`；
2. 调用一次 `await runtime.dispose()`；该官方 runtime 先发扩展 `session_shutdown`，再释放 session；
3. 等待 IPC shutdown ACK；
4. 超时由平台 supervisor 终止；
5. 清 session_runtimes，不删除 Session。

pi-web 采用 10 分钟 idle shutdown（`E:\File\self\github\pi-web\lib\rpc-manager.ts:340-350`）并测试 shutdown 幂等及扩展失败后仍 dispose（`lib\rpc-manager-shutdown.test.mjs:237-303`）。Taskboard 把策略移到 daemon 并受全局上限控制。

### 14.3 冷启动去重

每个 Session 同时最多一个 start Promise；每个 Project/fingerprint 同时最多一个资源 materialization。所有等待者复用结果，不为同一 Session 并发创建两个 worker。数据库 active runtime generation 与 daemon 内 start lock 双重保证。

## 15. 启动、停止、崩溃与恢复

### 15.1 daemon 启动顺序

1. 取得 owner lock；
2. 验证 app-data 权限与磁盘类型；
3. 备份（若 schema 将迁移）并执行 migrations；
4. 写 bootId，清理旧 runtime 投影；
5. 扫描非终态 Run、pending UI、provisional/durable Session；
6. 对每个精确 Pi JSONL 做有限对账，不启动 worker；
7. 将无法证明终态的 Run 收敛为 `recovery_required`；
8. queued Run 重新校验，但在 HTTP ready 前不 dispatch；
9. 监听 loopback，原子写 descriptor；
10. 标 ready，启动 scheduler 与 SSE heartbeat。

### 15.2 worker 启动

- daemon 先持久化新 generation；
- spawn 后必须在 startup timeout 内 hello；
- initialize 后检查 Pi SDK 版本、session header、cwd/context、resource manifest；
- worker ready 前 Run 仍 queued/dispatching，不发 prompt；
- startup failure 记录结构化诊断；Run 若从未 send 可安全回 queued，若 send 边界不确定则 recovery_required。

### 15.3 正常停止

Run stop：

1. DB 记录 stop request；
2. IPC `abort_run`；
3. `await session.abort()`；
4. 等当前 `prompt()` Promise 结束并由 worker 返回 abort ACK；普通 agent 路径同时应观察到 settled；
5. terminal transaction；
6. worker 可继续 ready。

daemon shutdown：

1. 停止接收新写命令；
2. SSE 通知 `server_draining`；
3. 对 active Run 发 abort，并有总超时；
4. 每 worker 执行 shutdown/dispose；
5. checkpoint WAL、关闭 DB；
6. 仅在 bootId 匹配时删除 descriptor，释放 owner lock。

### 15.4 异常矩阵

| 故障点 | 可证明事实 | 恢复动作 |
|---|---|---|
| Run 落库前 HTTP 断线 | 无 idempotency completed | 同 key 重试，由事务结果决定 |
| Run commit 后、未 dispatch | queued | 安全继续调度 |
| dispatching、send 前 daemon 崩溃 | 若有 persisted send flag 仍不能完全证明 | 无 boundary 时可由严格 WAL phase 判定；默认 recovery_required |
| send 后 ACK 丢失 | 未知 | recovery_required，不重发 |
| worker 接纳后、durable transcript 前崩溃 | 新 Session marker 也可能尚未落盘 | recovery_required |
| 模型/工具运行中 worker 崩溃 | 可能有副作用 | recovery_required；恢复 transcript projection |
| settled marker 后、DB commit 前崩溃 | JSONL 有可校验证据 | 对账恢复 terminal |
| Browser/SSE 断线 | daemon/worker仍运行 | 不停止；重连 snapshot |
| extension UI 等待时 Browser 断线 | DB pending，worker仍等待 | 重连继续回答 |
| extension UI 等待时 daemon 崩溃 | worker channel 断开并退出 | Run recovery_required；request orphaned |
| Pi JSONL durable 后缺失/损坏 | 数据不一致 | Session 标 missing/corrupt，禁止 Run，提供诊断/备份恢复 |
| daemon descriptor 陈旧 | HMAC proof 失败 | 不认领；以 owner lock 状态决定启动/诊断 |

### 15.5 Pi JSONL 对账

对账器按 Session 保存的精确路径：

1. 验证文件位于私有 session store；
2. 解析 header，校验 `pi_session_id`、format version、初始 cwd；
3. 从上次 projection offset/hash 增量读取；
4. upsert `messages/run_events`，Pi entry ID 唯一去重；
5. 解析 Taskboard boundary/settled markers；
6. 不修改 Pi JSONL，不按文件 mtime 选择“最新会话”；
7. 检测手工修改、截断或分支变化时停止自动对账并标 corrupt/recovery。

Pi Session 文件是树而非简单 transcript；P0 UI 只显示当前 branch，不暴露 tree 操作。恢复时记录 leaf identity，禁止对未预期 leaf 静默 append。

## 16. 路径、Git 与文件操作

### 16.1 PathIdentity

`PathIdentityService` 输出：

```ts
type PathIdentity = {
  displayPath: string;
  canonicalPath: string;       // realpath
  pathKey: string;             // platform comparison key
  device?: string;
  fileId?: string;
  kind: "directory" | "file";
  containsUnsupportedLink: boolean;
};
```

- 不用字符串前缀判断父子关系；
- 先 resolve/realpath，再按 path segment 比较；
- Windows pathKey 处理 drive/UNC 形式和默认大小写不敏感；macOS 以实际 volume 行为检测；
- P0 对 UNC、网络盘、复杂 reparse/symlink、逐目录 case-sensitive 返回明确 unsupported；
- 路径校验与最终文件动作之间仍可能 TOCTOU，受管目录创建采用父目录 handle/再次校验/原子 rename，并在冲突时停止。

### 16.2 Git 身份

只通过参数化 `git` 子进程调用：

```text
git -C <path> rev-parse --show-toplevel
git -C <path> rev-parse --git-common-dir
git -C <path> rev-parse --git-dir
git -C <path> rev-parse --abbrev-ref HEAD
git -C <path> rev-parse HEAD
git -C <path> worktree list --porcelain
```

不经过 shell，不拼接命令字符串。Task context 保存 canonical root、git common dir、worktree git dir；Run 前重新解析。branch/HEAD 变化可作为信息或策略错误：

- worktree/repository identity 变化：硬失败，需重绑；
- 同 worktree 正常 HEAD 前进：允许，并在 snapshot 记录；
- branch 改变：默认提示并要求确认一次，决策落活动；不自动切回；
- detached HEAD：允许但明确记录。

### 16.3 受管目录实体化

daemon 生成 `<local-date>/<slug>-<short-id>` 并在 Task/Session 创建事务中分配稳定绝对路径。实体化：

1. 查 DB allocation 与 managed root version；
2. 再验证 canonical parent；
3. 若目标不存在，在同父目录创建唯一 temp directory；
4. 创建 `work/`、`outputs/` 和 owner marker；
5. 原子 rename temp → target；
6. 若 target 已存在，只在 owner marker 与实体 ID 完全匹配时认领，否则 conflict；
7. DB 标 ready；崩溃遗留 temp 由 doctor 列出，不自动接管。

### 16.4 文件 provenance

复制操作使用 daemon：

- 读取源 identity/hash；
- 在 Task work/outputs 下选择不冲突目标；
- temp copy + fsync/close + atomic rename；
- 再事务写 file_objects/provenance；
- DB commit 失败时保留 orphan marker供 doctor 处理，不覆盖源；
- 目标修改不回写源。

## 17. Windows/macOS 平台适配

`PlatformPort` 至少包含：

```ts
interface PlatformPort {
  resolveDocuments(): Promise<string>;
  resolveAppData(): Promise<string>;
  canonicalizePath(path: string): Promise<PathIdentity>;
  openBrowser(url: string): Promise<void>;
  revealPath(path: string): Promise<void>;
  moveToTrash(path: string): Promise<void>;
  spawnWorker(spec: WorkerSpec): Promise<ManagedProcess>;
  gracefulStop(proc: ManagedProcess, timeoutMs: number): Promise<StopResult>;
  forceKillTree(proc: ManagedProcess): Promise<void>;
}
```

### 17.1 Windows

- 生产路径不用 `USERPROFILE\Documents` 字符串猜测；
- child worker 由 daemon 直接追踪 PID 和 IPC；
- 优雅 stop 先 IPC/Pi abort，再关闭 child；
- 强制回收调用系统 `taskkill.exe`（直接 argv、无 shell）`/PID <verified-worker-pid> /T /F`；只允许 supervisor 已登记且 parent/bootId 匹配的 PID；
- 长路径与 Unicode 用原生 Node path/fs API，不把路径交给 `cmd.exe`；
- 系统回收站通过受测平台实现，不用递归 `Remove-Item`。

Windows Job Object 可作为后续增强；若 `taskkill` 在真实工具子进程树门禁中不可靠，则 P0 发布前必须升级 supervisor，不得仅杀 worker 主 PID后宣称完成。

### 17.2 macOS

- worker 作为独立 process group；
- 优雅 `SIGTERM`，超时对已验证 PGID 发 `SIGKILL`；
- Documents、Application Support 和 Trash 使用平台 API/受测适配；
- 处理 App Nap/睡眠唤醒后的 SSE、heartbeat 和模型连接；
- Intel 只有真机/CI 门禁通过才正式支持。

### 17.3 共同测试

- worker 创建子/孙进程，分别测试正常 stop、worker crash、daemon crash；
- 验证不杀无关同名进程；
- 路径含中日韩字符、emoji、空格、括号、超过 240 字符；
- Git 普通 checkout、已有 worktree、detached HEAD；
- 浏览器关闭、系统睡眠、网络断开、daemon 重启。

dashi 当前进程控制依赖负 PID、Unix signal 与控制 fd（`E:\File\self\github\dashi-taskboard\server\ai-chat-process.mjs:335-370`、`server\ai-turn-owner.mjs:7-22`），其部分 AI 测试在 Windows 因 Unix shebang/symlink 失败，说明该实现不能直接复用。

## 18. 日志、诊断与可观测性

### 18.1 结构化日志

每条日志至少：

```text
timestamp, level, component, bootId, requestId,
sessionId?, runId?, generation?, eventSeq?,
code, message, durationMs?, metadata(redacted)
```

禁止默认记录：

- provider API key、cookie、bootstrap token、owner.key；
- 完整 prompt/assistant content；
- extension input/editor response；
- 文件正文；
- 用户 home 的无关绝对路径。

路径默认缩写到已知 Project/managed root；用户显式导出诊断包时再次确认。

### 18.2 指标

- HTTP latency/error by route/code；
- SQLite transaction duration/busy count/WAL size；
- queued Run 数与等待时间；
- worker starting/ready/busy/waiting/crashed；
- IPC ACK latency、sequence gap；
- SSE clients/reconnect/snapshot refresh；
- Run terminal reason；
- resource load duration/error；
- recovery_required 数。

P0 可先写本机诊断统计，不上传遥测。

### 18.3 `doctor`

`pi-taskboard doctor` 只读检查：

- app/Node/Pi SDK/protocol/schema 版本；
- owner lock、descriptor 与 HMAC proof；
- SQLite integrity、migration、WAL、最近备份；
- Session JSONL header/路径/projection offset；
- orphan worker/temp directory；
- Project/Task context path/Git identity；
- Documents/app-data 可写性与磁盘类型；
- SSE loopback smoke；
- 脱敏日志位置。

`doctor --repair` 不属于同一命令；任何修复必须逐项预览和确认。

## 19. 数据迁移、备份与兼容

### 19.1 migration

- migration 文件编号、不可修改，记录 checksum；
- daemon 打开业务 API 前运行；
- 每个 migration 在事务中执行；不在 migration 内等待网络/worker；
- 破坏性 schema 迁移先备份；
- app 只支持 `current` 与明确列出的最低旧 schema 升级路径；
- 新 schema 被旧 app 打开时只读失败退出，不继续写。

### 19.2 备份

- 使用 `sqlite.backup()` 或经门禁验证的等价机制，在 WAL 一致视图下生成；
- 保留最近 N 次按版本/时间命名备份，N 为实现配置默认值；
- 备份不包含 Pi JSONL/用户 outputs；诊断明确提示完整恢复还需要 session store；
- 升级前做 DB + session manifest，失败可恢复旧 DB 与旧 app；
- 恢复命令在离线/daemon 停止状态执行。

### 19.3 协议兼容

- HTTP path 带 `/v1`；
- SSE payload 含 `schemaVersion`（实现时加入 contracts）；
- IPC hello 协商 min/max protocol，P0 只运行同版本 daemon/worker；
- Electron 未来只作为另一个 Browser/CLI 宿主，不直接读取 DB；
- runtime adapter 暴露 capability，Pi 升级先跑 contract suite 再改锁版。

## 20. 测试策略

### 20.1 测试层级

| 层 | 覆盖 |
|---|---|
| Domain unit | Task/Run/Execution 状态机、actor policy、队列、删除规则 |
| Property/DB | 并发事务、partial unique、idempotency、revision 单调、migration |
| Contracts | 每个 HTTP/SSE/IPC schema 的正反例与版本兼容 |
| Pi adapter | create/open、private sessionDir、steer、abort、settled、markers、UI binding |
| Worker integration | handshake、sequence gap、crash、idle shutdown、resource load |
| Daemon integration | scheduler、snapshot/SSE race、recovery、file provenance |
| Browser E2E | 两条主旅程、刷新重连、队列、UI request、验收、归档 |
| Platform | Windows/macOS path/process/trash/browser/sleep |
| Upgrade | DB backup/migrate/rollback、旧 session 恢复 |

### 20.2 必做故障注入

- 在 Run transaction 各 commit 前后杀 daemon；
- 在 IPC send、ACK、boundary marker、prompt、tool event、settled marker各边界杀 worker/daemon；
- 丢弃/重复/乱序 worker event；
- 断开 Browser SSE、延迟 snapshot；
- 让 extension UI 在 Browser 断线时阻塞；
- Pi JSONL 缺失、截断、额外 branch、手工修改；
- Project 目录移动、worktree 更换、branch 改变；
- SQLite busy、磁盘满、WAL 恢复；
- 同时请求同 Task handoff/同 Session Run；
- 第 4 个 Session 排队与 idle worker 回收。

### 20.3 Pi 0.84.1 contract suite

升级 Pi 前必须验证：

1. `SessionManager.create/open` 使用自定义 sessionDir；
2. provisional 文件延迟创建行为；
3. custom entry 不进入模型上下文；
4. `bindExtensions` 触发一次正确 lifecycle；
5. `steer` 在安全点交付；
6. 普通 agent 路径中 `await abort()` 最终到 `agent_settled`，当前 `prompt()` Promise 随后结束；
7. retry/compaction 后 `agent_end` 不被误判终态，`agent_settled` 回调本身不触发下一 Run，扩展完整处理输入而不发 settled 时也不挂起；
8. UI confirm/select/input/editor 可阻塞与恢复；
9. resource disabled 时 project context/settings/extensions均未加载；
10. worker 只经 `AgentSessionRuntime.dispose()` 执行 shutdown，并验证幂等包装与超时终止路径。

## 21. 发布门禁

### G0：架构 spike（业务开发前）

- Pi 0.84.1 SDK 在独立 worker 完成 create → prompt → steer → UI → abort → restore；
- private sessionDir、run marker 和 JSONL 对账可复现；
- Node 24.18.0 `node:sqlite` 在 Windows/macOS 通过 WAL、backup、crash、migration；
- Windows/macOS worker 完整进程树可终止；
- Project resources disabled/enabled 的实际加载清单符合设计。

任何一项失败都先修正 adapter/设计，不绕过为“暂时测试问题”。

### G1：领域与持久化

- FR-001～FR-016 对应测试通过；
- partial unique/idempotency/revision/property tests 通过；
- 1 万 Task/1 千 Session 性能 fixture 达标；
- migration 从每个支持旧版本升级成功。

### G2：执行与恢复

- FR-017～FR-031 通过；
- 故障注入无静默自动重放；
- crash matrix 每一格有自动化断言；
- worker 隔离和全局上限通过。

### G3：资源、文件与 Web

- FR-032～FR-038 通过；
- extension UI 断线/重复响应通过；
- provenance 与 Trash 双平台通过；
- 两条主旅程 Playwright 通过。

### G4：双平台候选版

- Windows x64 与 macOS Apple silicon 独立真机 CI/发布检查通过；
- 安装、启动、停止、升级、卸载、数据保留通过；
- 签名/公证策略与最终安装载体已决；
- macOS Intel/Windows 10 按真实门禁结果标正式或实验；
- 诊断包完成秘密扫描。

### G5：独立审查

- P0/P1 架构审查缺陷关闭或有明确 owner/期限；
- 产品设计、HLD、ADR、OpenAPI/schema 与实现状态枚举一致；
- Pi 版本、git commit、Node patch、lockfile integrity 记录在 release manifest。

## 22. 实施顺序

1. 建 monorepo、contracts、domain state machines 和 DB migrations；
2. 完成 G0 Pi worker 与 platform spikes；
3. 实现 daemon owner/bootstrap、HTTP/SSE snapshot 和 CLI；
4. 完成 Project/Task/目录/上下文纵向切片；
5. 完成 Session create/restore、Run admission、streaming projection；
6. 完成 steering/follow-up、stop、crash recovery；
7. 完成 Task Execution、handoff、in_review/验收；
8. 完成项目资源和 extension UI bridge；
9. 完成文件 provenance、outputs、归档/Trash；
10. 完成双平台包装、升级、doctor 和发布门禁。

每一步都交付一个可运行 vertical slice；不得先造完整框架再延后验证 Pi lifecycle。

## 23. 仍待用户决策与技术验证

### 23.1 待用户决策

与产品设计一致：

| ID | 决策 | 推荐 | 最迟时间 |
|---|---|---|---|
| D-01 | P0 安装载体 | 自带锁版 Node runtime 的 CLI bundle | G4 前 |
| D-02 | Windows 10 正式支持 | 门禁通过再纳入；默认只承诺 Windows 11 x64 | 发布声明前 |
| D-03 | macOS Intel 同步正式支持 | 有真机/CI 门禁才纳入，否则实验 | 发布声明前 |
| D-04 | 用户全局 Pi 资源继承 | 私有 runtime profile；只显式读取 auth/models，不隐式加载全局资源 | worker composition root 前 |
| D-05 | 执行过的 Task 永久删除 | P0 保守阻止；tombstone/级联擦除以后实现 | schema 冻结前 |

D-01～D-03 不阻塞领域开发但阻塞正式发布；D-04 会改变 worker 资源组合；D-05 会改变外键与删除 API，均须在对应实现前确认。

### 23.2 需要 spike 决定、不是产品选择

- `node:sqlite` 是否通过 G0；失败则在 `DatabasePort` 后替换；
- owner-lock SQLite 长事务是否在双平台 crash/sleep 门禁中稳定；失败则换平台锁；
- Windows `taskkill /T` 是否能回收 Pi 工具完整树；失败则采用 Job Object helper；
- Pi project package 并发 materialization 是否可由 ProjectResourceGate 串行化；失败则预安装到版本化 cache；
- Pi JSONL branch/marker 对账是否覆盖所有 retry/compaction 顺序；失败则保持更保守的 recovery_required。

实现者可依据测试选择 adapter，但不得降低产品恢复语义或平台承诺。

## 24. ADR → 设计追踪

| ADR | 产品设计 | 技术概设 |
|---|---|---|
| ADR-0001 双入口 | 1、8、10 | 6、7 |
| ADR-0002 探索转执行 | 5.3、8.1 | 11、13、14 |
| ADR-0003 dashi 一致性 | 1、6、9 | 3、12～15、20 |
| ADR-0004 Web P0 | 3、8、10 | 3、6～9 |
| ADR-0005 独立 worker | 3、4、7 | 3、8、9、14、15 |
| ADR-0006 Session Directory | 4、12 | 5、11、16 |
| ADR-0007 Project 容器 | 4、5 | 11、16 |
| ADR-0008 三个用户概念 | 4 | 11 |
| ADR-0009 显式 Task | 8.1 | 6、11、12 |
| ADR-0010 Inbox | 3、8.2 | 11 |
| ADR-0011 单 Project | 4、5、8 | 11、13 |
| ADR-0012 多重关系 | 4、7、9 | 11、13 |
| ADR-0013 单执行 Session | 4、7、9 | 11、13、14 |
| ADR-0014 顶层输入=Run | 4、7 | 8、11、13 |
| ADR-0015 steering/follow-up | 7.4、9 | 8、9.4、14 |
| ADR-0016 来源文件 | 12 | 11.3、16.4 |
| ADR-0017 懒实体化 | 12 | 11、16.3 |
| ADR-0018 Documents | 12、13 | 5、16、17 |
| ADR-0019 延后 sandbox | 3.3、14 | 1.2、5.3、10、17 |
| ADR-0020 owned Session | 7.1 | 9、11、15.5 |
| ADR-0021 固定上下文 | 5.2、8、9 | 11、13、16.2 |
| ADR-0022 项目资源/UI | 11 | 9、10 |
| ADR-0023 Windows/macOS | 3、13 | 17、20、21 |
| ADR-0024 技术基线 | 3、13 | 2～24 |
| 推荐默认项 | 6、7、9、12、14 | 11～15、21 |

## 25. 关键事实证据索引

### Pi 0.84.1 官方源码与文档

根目录：`C:\Users\lzk\AppData\Local\Temp\pi-taskboard-review\pi-0.84.1`

| 结论 | 路径与行号 |
|---|---|
| SDK prompt/queue/subscribe/abort/dispose | `packages/coding-agent/docs/sdk.md:66-114,220-234` |
| services-first 构造 | `packages/coding-agent/src/core/agent-session-services.ts:135-220` |
| prompt/settled 顺序与 subscribe/abort | `packages/coding-agent/src/core/agent-session.ts:596-604,815,1063-1075,1116-1273,1547-1561` |
| runtime create/dispose lifecycle | `packages/coding-agent/src/core/agent-session-runtime.ts:398-432` |
| Extension UI binding | 同文件 `:2237-2260,2315-2323` |
| Session create/open 与持久化 | `packages/coding-agent/src/core/session-manager.ts:930-1030,1514-1549` |
| custom marker 与上下文过滤 | 同文件 `:383-408,1122-1133` |
| 项目资源和 trust | `packages/coding-agent/docs/security.md:5-37`、`docs/settings.md:12-22` |
| ResourceLoader 禁用项 | `packages/coding-agent/src/main.ts:715-790`、`src/core/resource-loader.ts:387-546` |
| 标准 extension UI 方法 | `packages/coding-agent/src/core/extensions/types.ts:131-195` |
| agent_end 非稳定终点 | `packages/coding-agent/docs/extensions.md:558-560` |
| Pi 无内置 sandbox | `packages/coding-agent/docs/security.md:31-53` |

### dashi-taskboard 实现与测试

根目录：`E:\File\self\github\dashi-taskboard`

| 可借鉴语义 | 路径与行号 |
|---|---|
| Task 七态与数据库约束 | `shared/domain.mjs:1-9`、`server/database.mjs:349-385` |
| Agent→review、用户→done | `skills/manage-taskboard/SKILL.md:14-19`、`web/src/components/TaskCard.tsx:414-428` |
| Session/Run/Event 与单 Run | `server/database.mjs:446-499` |
| 不同会话并发 | `test/ai-chat-runner.test.mjs:273-300` |
| stop 与 startup interrupted | `server/ai-chat.mjs:371-419`、`server/database.mjs:1176-1201` |
| snapshot + SSE hint | `server/app.mjs:1898-1924`、`test/ai-chat-server.test.mjs:341-374` |
| 冻结 workspace | `server/ai-chat.mjs:134-156,215-244`、`test/ai-chat-server.test.mjs:105-132` |
| 归档后删除 | `server/database.mjs:1524-1604`、`test/server.test.mjs:1782-1859` |

### 不直接复用的 dashi 实现

| 实现 | 原因 |
|---|---|
| `server/ai-chat-process.mjs:163-333` Codex CLI/JSONL | Pi 使用 SDK Session 与不同事件/lifecycle |
| `web/src/App.tsx:2068-2127` `codex://` | Taskboard 有自己的 Web route/daemon |
| `server/ai-chat-process.mjs:335-370` Unix 进程组 | Windows 不成立，需 PlatformPort |
| `src-tauri/src/main.rs:176-396` macOS launcher | P0 是系统浏览器，未来 Electron |
| Codex sandbox/approval 参数 | Pi 官方明确无等价内置 sandbox |

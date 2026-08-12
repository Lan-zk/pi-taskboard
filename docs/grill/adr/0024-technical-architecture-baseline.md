# ADR-0024：采用 Vite SPA、独立 Node daemon 与 Pi Session Worker

| 项 | 值 |
|---|---|
| 状态 | 已接受的技术基线 |
| 日期 | 2026-08-11 |

## 决策摘要

Pi Taskboard 不采用 Next.js 一体化架构。P0 采用：

- React + TypeScript + Vite 构建浏览器 SPA；
- 独立 Node.js/TypeScript daemon 提供静态资源、HTTP API、SSE、SQLite 和 worker supervision；
- 每个活跃 Pi Session 一个独立 Node worker，worker 内使用随 Taskboard 精确锁版的 Pi SDK；
- Windows 与 macOS 共用领域、协议、daemon、worker 和 Web UI，仅平台 adapter 不同；
- 未来桌面端优先采用 Electron 薄壳，复用同一 SPA 和 daemon 协议，不把业务逻辑搬进桌面 main process。

## 进程与通信边界

```text
System Browser / Electron Renderer（后续）
                    │
             HTTP commands + SSE
                    │
                    ▼
          Taskboard daemon (Node.js)
       API / SQLite / scheduler / recovery
                    │
             versioned Node IPC
          ┌─────────┼─────────┐
          ▼         ▼         ▼
      Pi worker  Pi worker  Pi worker
       Session A  Session B  Session C
```

- Browser 不直接连接 worker，也不直接读 SQLite 或 Pi JSONL；
- daemon 是 Task/Session/Run、队列和恢复状态的唯一持久事实源；
- worker 只承载 Pi runtime、项目资源和单个 Session，不打开 Taskboard 数据库；
- daemon 与 worker 使用版本化结构化 IPC，消息至少携带 `protocolVersion`、`sessionId`、`runId`、`requestId`、`generation` 与序号；
- 同一 Session 的命令串行处理，不同 Session 可在全局上限内并发。

## Web 与 API

- Web 是 client-heavy 本机应用，没有 SEO、公开 SSR 或 React Server Components 需求；
- daemon 在生产环境直接托管 Vite 的静态产物；开发环境由 Vite dev server 代理 API；
- 查询和命令使用版本化 JSON HTTP API；所有有副作用的命令支持 idempotency key 或 expected revision；
- 实时更新使用 SSE，浏览器通过普通 HTTP 提交 prompt、steering、follow-up 和扩展 UI 响应；
- SSE 提供实时增量与更新提示，但重连后必须拉取 SQLite 权威 snapshot，不把连接内存当作事实源；
- 不为此引入 WebSocket。若未来出现真正需要双向低延迟通道的能力，再通过独立 ADR 增加。

## daemon 与持久化

- daemon 推荐使用 Fastify 或同等级的小型 Node HTTP 框架；不得让 Web 框架拥有 daemon 生命周期；
- SQLite 启用 foreign keys、WAL、busy timeout 和显式迁移；只有 daemon 写数据库；
- P0 优先采用锁定 Node LTS 自带的 `node:sqlite`，置于 `DatabasePort`/repository 边界之后。由于官方当前仍将其标为 release candidate，版本锁定、备份恢复和双平台兼容测试是发布门禁；
- 不实现完整 event sourcing。一次事务同时更新当前状态、活动记录和单调递增 revision；SSE 只通知消费者重新对账；
- 数据库、内部日志和凭据位于系统应用数据目录，只有用户工作材料和产出进入 Documents 受管根。

## Session Worker

- daemon 使用跨平台 Node child-process IPC 启动 worker，不为每个 worker开放 HTTP 端口；
- worker 创建或精确恢复 Taskboard-owned Pi Session，加载已启用的项目资源，并把 Pi 事件规范化为 Taskboard 协议；
- 正常停止先请求 Pi abort/shutdown，超时后由平台 supervisor 终止完整进程树；
- worker 崩溃后 daemon 将 Run 收敛为 `interrupted` 或 `recovery_required`，不得自动重放未知是否已经产生副作用的请求；
- Windows 和 macOS 的进程树、信号与强制终止差异封装在 `PlatformProcessSupervisor`。

## 建议仓库结构

```text
apps/
  web/          React + TypeScript + Vite
  daemon/       Node HTTP/SSE service and supervisor
  cli/          start / stop / status / config / doctor
  desktop/      future Electron shell

packages/
  domain/       Project / Task / Session / Run rules
  contracts/    HTTP / SSE / worker IPC schemas
  database/     SQLite migrations and repositories
  pi-worker/    locked Pi SDK adapter and worker entry
  platform/     Windows/macOS paths and process control
  testkit/      crash, reconnect and worker fixtures
```

采用工作区式 monorepo，但不为构建缓存额外引入复杂编排系统。HTTP、SSE 和 IPC payload 使用同一份运行时可校验 schema，避免 Browser、daemon 与 worker 各自复制类型。

## 为什么不是 Next.js

`pi-web` 使用 Next.js 的主要收益是把 React UI 和本机 API 放进一个可发布 Node 包，而不是 SSR。其生产入口只启动一个 Next server，见 `refer/pi-web@a82cd54262e551e1153742938fd04a874a2a419d (v0.8.7-46-ga82cd54)/bin/pi-web.js:60-69`；活跃 Pi Session 和启动锁则保存在该进程的 `globalThis` Map 中，见 `refer/pi-web@a82cd54262e551e1153742938fd04a874a2a419d/lib/rpc-manager.ts:1350-1370`，Pi SDK runtime 也直接创建在同一进程，见同一固定 commit 的 `lib/rpc-manager.ts:1522-1555`。

这对 pi-web 的前台单服务运行模型成立，但与 Pi Taskboard 已确认的全局 daemon、SQLite 权威状态和每 Session 独立 worker 冲突。使用 Next API Routes 会把 daemon 生命周期绑到 UI 框架；使用 Next static export 又只得到一个更复杂的 SPA 构建。因此直接采用 Vite 更清晰。

值得复用的是 pi-web 的 HTTP command + SSE、同 Session cold-start 去重、订阅后 snapshot、被动重连和优雅 shutdown，而不是其 Next.js 进程边界。

## 桌面端方向

未来优先 Electron，而不是直接照搬 dashi-taskboard 的 Tauri launcher：

- Pi SDK、daemon 和 worker 都运行在 Node，Electron 与现有运行层更一致；
- renderer 继续使用同一 Vite SPA，Electron 只处理窗口、托盘、启动、系统路径和更新；
- Electron main 不成为数据库或领域状态事实源；
- 代价是安装体积与内存高于 Tauri。

dashi 的当前 Tauri 包仍需额外捆绑 Node sidecar，并且启动器包含 macOS/Unix 专属进程实现，见 `refer/dashi-taskboard@25f48966d77bb7e6b839d4b379b5fad0108c2c9b (v0.2.2-17-g25f4896)/scripts/prepare-tauri-app.mjs:114-139` 与 `src-tauri/src/main.rs:4-10`。它证明 Vite SPA 可以复用，但不能证明其桌面启动器可直接跨到 Windows。

Electron 只是后续首选，不进入 P0 交付范围；在实现桌面端前仍需单独完成安装体积、签名、公证、自动更新与 daemon 共存 spike。

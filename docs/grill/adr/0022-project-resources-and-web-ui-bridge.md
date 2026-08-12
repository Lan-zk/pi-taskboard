# ADR-0022：P0 支持常用 Pi 项目资源与标准 Web 交互

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

Pi Taskboard 的 P0 支持会实际影响 Agent 工作方式的常用 Pi 项目资源，包括：

- 项目指令和上下文文件；
- project skills 与 prompts；
- 与模型、工具和运行行为相关的项目设置；
- 注册工具、监听生命周期或处理事件，且不依赖 Pi TUI 专属组件的项目扩展。

主题、终端键位和其他只影响 Pi TUI 外观的设置不要求在 Web 中复刻。

## Web 交互桥

项目扩展发起以下标准交互时，由 Session Worker 转换为可恢复的 Web 请求：

- `confirm`：确认；
- `select`：单项选择；
- `input`：短文本输入；
- `editor`：多行编辑；
- 普通通知或状态信息：映射为 Web 提示和 Session 状态。

待响应请求必须具有稳定 ID、`runtime_start/run/runtime_shutdown` scope，并由 daemon 持久记录最小恢复状态。启动或关闭期请求可以没有 runId。浏览器断线后重新连接时，仍能看到并完成尚未回答的请求。timeout、AbortSignal、用户停止、channel close 与 daemon shutdown 必须收敛为唯一 durable 终态，且只能 resolve 一次。

## 明确不支持

P0 不模拟以下 TUI 专属能力：

- 任意 `widget` 布局；
- `overlay` 或自定义终端组件；
- 直接操作终端光标、按键绑定或屏幕区域；
- 把整个 Pi TUI 嵌入浏览器。

扩展调用不支持的 UI 能力时，worker 必须暂停相关执行并在 Web 中说明扩展名称、请求的能力和可选处理方式。不得静默同意、伪造返回值或无限等待。

## 项目资源启用与重载

添加 Project 不等于立即执行其中的扩展代码。Web 提供明确的“启用项目资源”动作；启用后加载上述资源。项目资源或相关设置改变时，等待 Session idle，再优雅关闭并重建 worker；不得在活跃 Run 中热替换 runtime。

该动作只是控制是否加载项目资源，不是 sandbox，也不会限制扩展的系统权限；P0 安全边界仍以 ADR-0019 为准。

## 实现依据

Pi RPC/extension UI 已区分会阻塞的 `select/confirm/input/editor` 请求和通知/状态类请求；锁版证据位于 `refer/pi@v0.84.1 (53fa77ccd8a279eb87e92294ef3687b03ff80112)/packages/coding-agent/docs/rpc.md` 与 `src/core/extensions/types.ts`。Pi Taskboard 可以借鉴其消息语义，但 Web 请求的持久化、重连和取消由 Taskboard 自己负责。

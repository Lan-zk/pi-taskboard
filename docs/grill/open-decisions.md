# 剩余高影响决策

| 项 | 值 |
|---|---|
| 状态 | 独立审查后复核，待逐项确认 |
| 日期 | 2026-08-11 |
| 证据快照 | `refer/pi` tag `v0.84.1` @ `53fa77ccd8a279eb87e92294ef3687b03ff80112`；`refer/dashi-taskboard` @ `25f48966d77bb7e6b839d4b379b5fad0108c2c9b` |

这里只保留会改变 P0 产品承诺、核心交互或跨平台范围的问题。访谈仍坚持一次只确认一题；表中推荐项只是待确认建议，不是已接受决策。

当前仍有以下高影响分叉；推荐项尚未被用户接受：

| ID | 问题 | 推荐方案 | 影响/最迟决策点 |
|---|---|---|---|
| D-01 | P0 安装载体 | 自带锁版 Node runtime 的 CLI bundle，而不是只发 npm 包 | 影响可复现安装与发布流水线；P0 打包门禁前 |
| D-02 | Windows 10 是否正式支持 | 首发先承诺 Windows 11 x64，真机全门禁通过后再纳入 Windows 10 | 影响平台承诺与测试设备；发布声明前 |
| D-03 | macOS Intel 是否同步正式支持 | 有 Intel 真机/CI 门禁才正式支持，否则实验 | 影响构建产物与支持承诺；发布声明前 |
| D-04 | 是否继承用户全局 Pi 资源 | 私有 runtime profile；只把 `auth.json`/`models.json` 作为凭据/模型来源，`models.json` 只读，`auth.json` 的任何写权限由 D-06 决定；不隐式加载全局 extensions/skills/prompts/settings | 影响 Pi CLI 一致性、扩展 UI 与可复现性；worker 实现前 |
| D-05 | 执行过的 Task 能否在 P0 永久删除 | 有历史引用时只允许归档；tombstone/级联擦除后续实现 | 影响外键、provenance 和隐私语义；schema 冻结前 |
| D-06 | OAuth refresh 是否可写用户全局 `auth.json` | 推荐：D-04 不预授权写入，仅允许锁版 Pi 在文件锁下更新对应 provider 的 OAuth refresh 结果，其他凭据仍不可写；备选：全局凭据只读，token 到期返回 `AUTH_REFRESH_REQUIRED`，用户回外部 Pi CLI 登录 | 影响 Pi CLI 共享数据所有权与长会话可用性；Credential adapter 冻结前 |

实现 spike 仍可能暴露版本、最低系统版本或打包约束；只有会改变已确认产品语义、数据所有权或平台承诺的问题才新增为用户决策。

## 已确认的事实

- Pi 官方明确说明没有内置 sandbox；文件工具、shell 和扩展都继承 Pi 进程权限。真实隔离需要 OS、虚拟机或容器边界：固定快照 `refer/pi` tag `v0.84.1` @ `53fa77ccd8a279eb87e92294ef3687b03ff80112` 的 `refer/pi/packages/coding-agent/docs/security.md:31-53`。
- Project Trust 只控制项目资源是否加载，不限制工具对文件系统的访问：同固定快照 `refer/pi/packages/coding-agent/docs/security.md:37`。
- dashi 的三级权限由 Codex sandbox 与 approval policy 实际承载，并且“完全访问”只对单次发送生效：固定快照 `refer/dashi-taskboard` @ `25f48966d77bb7e6b839d4b379b5fad0108c2c9b` 的 `refer/dashi-taskboard/server/ai-chat-process.mjs:163`、`refer/dashi-taskboard/web/src/components/AiChat.tsx:2601`。
- 用户已决定第一版暂不实现安全隔离。ADR-0019 明确记录该延期，并修订 ADR-0006 的目录语义。
- Pi 0.84.1 的 OAuth refresh 会持久化新凭据；`auth.json` 不能描述为天然只读，而 `models.json` 只作为只读模型来源。D-04 只决定来源范围，D-06 决定 auth refresh 是否有写权限；D-06 决定前 Taskboard adapter 必须禁止隐式写入。

## 明确延期的事项

- 强制 sandbox 与 dashi/Codex 等价权限语义；
- 接管外部 Pi CLI/TUI Session；
- 自动创建、迁移或删除 Git worktree；
- 完整模拟 Pi TUI widget、overlay 和任意自定义组件；
- Linux 正式支持；
- 桌面安装包与自动更新。

# ADR-0019：P0 延后强制安全隔离

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

第一版先完成 Web Taskboard、Pi Session 和 Task 执行闭环，不把 sandbox、操作系统级目录隔离或 dashi/Codex 三级权限的等价实现纳入 P0。

P0 中：

- Pi worker、Shell、工具和已加载扩展继承启动 Taskboard 的本机用户权限；
- Session Directory、Task Directory、Project 主目录和附加目录表示默认工作上下文，不构成安全边界；
- 独立 Session Worker 只承诺故障隔离和生命周期隔离，不承诺抵御恶意代码或阻止越界文件访问；
- UI 不得使用“沙箱”“只能访问这些目录”“完全隔离”等无法兑现的表述；
- P0 不仿制 dashi 的三级权限选择器，以免相同界面表达不同的安全含义。

仍可实现普通产品护栏，例如服务端解析工作目录、避免客户端注入启动参数、危险操作二次确认和 Project Trust；但这些都必须被描述为防误操作或资源加载控制，不得宣称为安全隔离。

## 对既有决策的修订

ADR-0006 中的 Session Directory 保留，但其含义从“强制受限目录”修订为“受管默认工作目录”。真正的安全隔离、权限档位及跨平台 sandbox 方案留到第一版闭环完成后重新评审。

## 已知影响

- 第一版的安全能力低于 dashi/Codex，不能把“只有 Coding Agent 不同”理解为权限保障也完全一致；
- 运行不可信仓库、无人值守任务或来源不明的项目扩展存在访问当前用户文件和凭据的风险；
- 用户若需要隔离，第一版只能自行在容器、虚拟机或受限系统账户中运行整个 Taskboard/worker。

Pi 官方明确说明没有内置 sandbox，真实隔离需要 OS、容器或虚拟化边界：`refer/pi@v0.84.1 (53fa77ccd8a279eb87e92294ef3687b03ff80112)/packages/coding-agent/docs/security.md:31-53`。

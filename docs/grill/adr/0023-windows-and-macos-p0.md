# ADR-0023：P0 同时正式支持 Windows 和 macOS

| 项 | 值 |
|---|---|
| 状态 | 已接受 |
| 日期 | 2026-08-11 |

## 决策

Pi Taskboard 第一版的本机服务、Session Worker、CLI 和系统浏览器 Web UI 同时正式支持 Windows 与 macOS。Linux 保持架构兼容和实验状态，不属于 P0 正式承诺。

“正式支持”至少要求：

- 安装、启动、停止、升级和卸载流程经过对应系统真机验证；
- Project/Task/Session 路径、Documents 与应用数据目录使用平台 API 解析；
- daemon 单例、worker 进程树、终止/崩溃恢复和日志定位在两套系统上都有自动化测试；
- Unicode、空格、长路径及常见 Git checkout/worktree 场景通过测试；
- CI 分别运行 Windows 与 macOS 的 package smoke、数据库迁移、worker 生命周期、SSE 重连和 Session 恢复测试；
- 不以在一个系统上交叉构建成功代替另一个系统的真机门禁。

P0 交付的是系统浏览器版本。未来桌面端仍是后续形态，不因本 ADR 自动进入 P0。

## 首版验证矩阵

- Windows x64：正式支持；
- macOS Apple silicon：正式支持；
- macOS Intel：使用同一 JavaScript/Node 包，纳入 CI 或发布前真机门禁后正式支持；若发布时缺少该门禁，必须明确标为实验而不能笼统宣称已验证；
- Windows ARM64 与 Linux：实验。

具体最低系统版本由实现期根据锁定的 Node、Pi SDK 和浏览器版本矩阵确定，不在产品概念访谈中猜测。

## 实现约束

平台差异必须收敛在独立 adapter 中，包括应用目录、Documents、进程监督、进程树终止、daemon owner lock、打开浏览器和系统回收站。业务服务不得散布 `process.platform` 分支。


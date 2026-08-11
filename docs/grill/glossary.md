# 领域术语表

本文记录已收敛的用户概念和内部术语。仍待确认的高影响问题见 `open-decisions.md`。

| 术语 | 推荐定义草案 | 状态 |
|---|---|---|
| Project（项目） | 用户长期管理工作的逻辑容器；配置一个主要目录和零到多个附加目录，聚合任务、会话和运行配置，但不等同于任何单个目录 | 已确认，见 ADR-0007、ADR-0008 |
| Task（任务） | 用户明确决定持续跟踪、执行或验收的一项工作；拥有状态、验收标准、活动记录和产出，不等同于任意 Prompt 或 Session；同一时刻处于 Inbox 或属于一个 Project；可以关联多个 Session，但首版同一时刻最多由一个 Session 正式执行 | 已确认，见 ADR-0009～ADR-0013 |
| Inbox（收件箱） | 暂未选择 Project 的 Task 集合；不是隐藏 Project。Inbox Task 可以整理需求和生成自身产出，但在访问项目代码前必须选择 Project | 已确认，见 ADR-0010 |
| Session（会话） | 用户与 Pi 的连续对话历史；可以讨论或关联多个 Task，但同一时刻最多正式执行一个 Task；没有任务上下文时可在界面中称为“临时会话”，底层仍是同一种对象；P0 只管理由 Taskboard 创建并单写者控制的 Session | 已确认，见 ADR-0008、ADR-0012、ADR-0020 |
| Turn（轮次） | 用户在 Session 中提交一次输入，以及由此产生的 Pi 回复和相关活动；顶层输入开始一个 Run，执行中的补充输入可以成为同一 Run 内的后续 Turn | 已确认，见 ADR-0014、ADR-0015 |
| Run（执行尝试） | Pi 从一个顶层用户请求开始、持续到 Agent 完成、失败或被停止的一次执行尝试；可以包含执行期间的补充 Turn。Session 跨多个 Run 持续存在，Run 也不等同于 worker 进程 | 已确认，见 ADR-0014、ADR-0015 |
| Session Worker | 承载一个活跃 Pi Session 的独立受管进程；崩溃不得拖垮 daemon 或其他会话，可在多个 Run 之间复用并在空闲时退出 | 已确认，见 ADR-0005、ADR-0014、ADR-0024 |
| Origin Session（来源会话） | 发现、讨论、创建或修改某个 Task 的来源会话；这是来源记录，不代表该 Session 被 Task 独占，也不保证它负责执行 | 已确认，见 ADR-0002、ADR-0012 |
| Execution Session（执行会话） | 在某段时间内正式为一个 Task 读取代码、调用工具和产生产出的 Session；首版中 Session 与 Task 在同一时刻都最多只有一个正式执行对象 | 已确认，见 ADR-0012、ADR-0013 |
| Session Directory（会话目录） | 为无 Project Session 提供并归属于该 Session 的受管默认工作目录，跨多个 Run 保留，至少包含 `work/` 与 `outputs/`；旧称 Run Directory，默认位于用户 Documents 下的 Pi Taskboard 受管根目录；P0 中它不是安全沙箱 | 已确认；命名细节和保留期限待确认，见 ADR-0006、ADR-0016、ADR-0018、ADR-0019 |
| Task Directory（任务目录） | 按规则为每个 Task 独立分配并绑定的受管目录，至少包含 `work/` 和 `outputs/`；Task 创建时确定稳定路径，第一次需要写文件时才在磁盘创建；不会整体接管来源 Session Directory，默认位于用户 Documents 下的 Pi Taskboard 受管根目录 | 归属、来源文件处理、创建时机及默认根目录已确认；命名细节和保留期限待确认，见 ADR-0016～ADR-0018 |
| `work/` | 中间文件、下载内容、临时脚本和其他工作材料；P0 不自动按时间清理 | 已确认，见 ADR-0006、ADR-0016、已采用默认项 |
| `outputs/` | 用户可见、默认保留并可在 Web UI 中查看的正式产出 | 已确认，见 ADR-0006、ADR-0016 |
| Execution Context Snapshot（执行上下文快照） | 内部记录某次运行实际使用的主要目录、附加目录、分支/worktree 和运行配置；由 Task 固定的精确代码上下文生成，不是用户管理的顶层对象 | 已确认，见 ADR-0008、ADR-0021 |
| Taskboard daemon | 持有任务数据库、Web API、scheduler、Session supervisor、鉴权和恢复状态的本机单写者服务；不承载 Pi runtime | 已确认，见 ADR-0024 |

## 建模约束

- 目录、进程、会话、任务和项目是不同对象，不得因为当前实现恰好一一对应就合并概念。
- 持久关系以数据库为事实源，不能通过扫描目录或进程列表反推完整业务状态。
- 对某个词达成共识后，应同时记录“它是什么”和“它不是什么”。

## dashi-taskboard 术语事实

当前 dashi-taskboard 的 `Project` 保存 `workspace_path`；任务另有 `developmentContext`，其类型为 branch 或 worktree。Pi Taskboard 保留这种运行事实，但把目录集合放入 Project 配置，把精确执行位置保存为内部快照，不要求用户管理额外顶层对象。

dashi-taskboard 中任务自身的单个 `threadId` 表示最近创建或修改任务本身的 Codex 会话，评论分别保存自己的会话来源；前端再把这些来源与绑定了该任务来源的本地 AI 会话汇总为多个“关联对话”。本地 AI 会话创建时冻结来源 Project、目录和 Task，但同一 Task 可以创建多个会话。Pi Taskboard 采用这一产品关系，同时显式区分“来源记录”和“正式执行”，不照搬容易混淆的单字段存储方式。

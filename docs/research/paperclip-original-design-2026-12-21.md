# Paperclip 最初想做什么？与我们的协作 Harness 对读

调研日期：2026-12-21。Paperclip 侧仅采用 [首次产品文档提交 `7d1427a`](https://github.com/paperclipai/paperclip/commit/7d1427aaec49cd3c74e81fa71ee129b42feb0e30) 中的两份文件，已逐行核对提交差异与该版本原文。对照本项目的[原始构想](../dreaming/000-original-idea.md)和[Dreaming 阶段共识](../project-log/2026-08-31-dreaming-phase-completion.md)。这是两个时点的产品认识比较，不是功能实测；Paperclip 后来的实现另见[现状调研](paperclip-2026-12-21.md)。

**两边都想让人不必盯着每个 Agent，但当人离开时，想让什么继续运转？** Paperclip 的答案是一家公司：员工知道向谁汇报，每项工作能解释怎样服务经营目标。我们的答案是一次协作：哪怕用户眼下只有一个模糊的问题，也有人负责组织探索、接手结果，在需要人决定时再来找人。

## 1. 两条起跑线

| 记录 | 原始时间 | 可以确认的事情 |
| --- | --- | --- |
| Paperclip [根提交 `481b3a4`](https://github.com/paperclipai/paperclip/commit/481b3a46db404d039dbf1ea5f884600a8869b7bc) | 2026-02-16 13:31:35 −06:00 | 建立工程骨架。换算为北京时间是 2 月 17 日 03:31:35 |
| Paperclip [紧接着的文档提交](https://github.com/paperclipai/paperclip/commit/7d1427aaec49cd3c74e81fa71ee129b42feb0e30) | 2026-02-16 13:31:42 −06:00 | 新增 `GOAL.md`（47 行）和 `PRODUCT.md`（89 行）。相隔 7 秒是提交间隔，不能据此推断撰写耗时 |
| 本项目 [根提交 `97e0976`](https://github.com/shallinta/agent-orchestration/commit/97e0976bc5575b34ba5625dab07ec5ef02284eca) | 2026-08-12 18:30:39 +08:00 | 首次提交已包含[立项记录](../project-log/2026-08-12-inception.md)、项目手记和协作规则。Dreaming 0 同样将最初构想记为这一天 |

按可核验的项目记录，我们在 **2026 年 8 月 12 日**开始，较 Paperclip 晚约半年。这里比较的是最早留存的记录，不是仓库首次对外开放的时间，也不是任何一方最早萌生想法的时间。

## 2. 还原 Paperclip 第一版设想

[GOAL.md 第 3–18 行](https://github.com/paperclipai/paperclip/blob/7d1427aaec49cd3c74e81fa71ee129b42feb0e30/GOAL.md#L3-L18)从一个假设出发：如果公司所有员工都是 Agent，现有待办清单能告诉经营者还有哪些事，却很难同时回答谁在做、为什么做、花了多少、有没有用。于是他们想把组织架构、工作状态、按员工分配的 token 预算、目标和共享知识放在一处。所谓“零人”限定的是员工构成；仍有人建立公司、设定目标、配置人员和预算。

[PRODUCT.md 的理想使用过程](https://github.com/paperclipai/paperclip/blob/7d1427aaec49cd3c74e81fa71ee129b42feb0e30/PRODUCT.md#L70-L82)很具体：用户建立公司、定经营目标、配置 CEO，再向下配置技术、营销、财务等负责人和团队，给出预算及首批战略任务，然后启动。一个实例可以容纳多家公司。文档拿一款笔记应用举例，目标包括三个月内达到指定的月度经常性收入。这里的营收与费用是公司经营信息，与调用模型花费多少不是同一件事。

有三个设计最能体现他们的初衷：

1. **身份和例行职责分开。** [员工定义](https://github.com/paperclipai/paperclip/blob/7d1427aaec49cd3c74e81fa71ee129b42feb0e30/PRODUCT.md#L18-L30)里，`SOUL.md` 写身份、使命、性格和行事原则，`HEARTBEAT.md` 写每次醒来要看的信息和要做的判断。例如 CEO 每轮检查下属进展和经营指标，再调整优先级。运行配置和汇报关系另列。
2. **每一项工作都能沿父任务回答“为什么”。** [原文示例](https://github.com/paperclipai/paperclip/blob/7d1427aaec49cd3c74e81fa71ee129b42feb0e30/PRODUCT.md#L41-L56)从调研竞品广告，逐层回到投放、拉新、周收入和公司总目标。它不只想把大任务切小，更想让最下游的执行者知道上游意图。
3. **不指定唯一的运行环境。** [目标文档](https://github.com/paperclipai/paperclip/blob/7d1427aaec49cd3c74e81fa71ee129b42feb0e30/GOAL.md#L20-L43)把 OpenClaw 列为初始适配目标，也接受自定义循环和能回调的运行环境。[产品文档](https://github.com/paperclipai/paperclip/blob/7d1427aaec49cd3c74e81fa71ee129b42feb0e30/PRODUCT.md#L32-L39)同时设想由平台启动并跟踪命令，或通过 API、Webhook 唤醒外部 Agent；默认接入设想已点名 Claude Code、Codex 和会话 ID。因此“编排与执行分开”不能读成“平台绝不启动子进程”。能发送唤醒请求，也不证明能可靠收回工作结果。

[文末的四个开放问题](https://github.com/paperclipai/paperclip/blob/7d1427aaec49cd3c74e81fa71ee129b42feb0e30/PRODUCT.md#L84-L89)分别是配置及接入深度、任务字段与流转、只通过任务交流还是允许直接发消息、收支数据怎么获得。不能把后来的任务锁、退改流转或预算执行机制倒推成初稿结论。

## 3. 把同一个问题交给两边

假如用户说：“最近试用用户流失得很快，帮我弄清楚原因，先别改产品。”

按 Paperclip 的理想流程，如果公司已有增长目标，负责人可以把这次调查挂在上游目标下，调查者能顺着任务链理解为什么值得做。若当前只有一个尚待求证的现象，初稿没有专门说明如何与真人共同形成或修订公司目标。不能据此断言它做不到探索。

按我们的共识，主管理员先提出初始意图，主持可以请数据角色核对口径、请研究角色检验其他解释。**调查本身可以是形成目标的过程。** “流失很快”可能只是统计口径变化；在主管理员确认前，不能把“提高留存”当成已获授权的改造目标。即使调查结束，原 thread 也可以保留，随后确认另一个目标。[初始意图](../dreaming/029-host-responsibility-starts-from-initial-intent.md) · [探索性协作](../dreaming/030-host-may-organize-exploration-before-goal-confirmation.md) · [目标与 thread 的生命周期](../dreaming/012-thread-outlives-authoritative-goals.md)

| 比较点 | Paperclip 早期设想 | 本项目当前共识 |
| --- | --- | --- |
| 希望让人省下什么 | 不必挨个检查员工、成本和目标对齐情况 | 不必在多个成熟 Agent 之间改写提示、搬运材料、催促反馈 |
| 谁在协作 | 公司员工全是 Agent，按职位和汇报关系组织 | 身份卡在 thread 内生成角色，真人和 Agent 都可参加；主持与主管理员是系统标签，不是职位 |
| 谁对下一步负责 | CEO 及各级负责人根据职责循环检查并分派；初稿没有完整的真人审批模型 | 主持组织推进，主管理员确认目标、变更及完成；thread 配置权另属具备权限的平台用户 |
| 如何解释工作 | 每项任务必须沿父链追溯到公司目标 | 发布者交代上下文、吸收结果；普通消息与委托分离，只有 Agent 之间产生委托，不预设一棵覆盖所有协作的任务树 |
| 谁负责持续运行 | 每名员工都有唤起后的工作说明；监测存活、空闲或卡住 | 主持有持续推进责任，不要求每个角色周期工作；定时任务与心跳检测有不同目的 |
| 哪些东西值得长期保留 | 公司知识、经营数据、员工工作与成本 | thread 内协作事实，以及可回查来源的快照和知识；跨项目经营管理不属于核心职责 |

对照依据：[Paperclip 五条原则](https://github.com/paperclipai/paperclip/blob/7d1427aaec49cd3c74e81fa71ee129b42feb0e30/PRODUCT.md#L58-L68)、本项目的[角色和治理](../dreaming/008-thread-creation-governance-and-goal.md)、[委托与消息](../dreaming/010-delegation-as-tracked-work-responsibility.md)、[Agent 委托边界](../dreaming/041-delegation-exists-only-between-agent-roles.md)、[定时与心跳](../dreaming/045-scheduled-tasks-do-work-heartbeats-decide-whether-to-act.md)、[知识检索层](../dreaming/015-maintained-thread-knowledge-retrieval-layer.md)。

## 4. 最值得带回来的问题

两边的相似处比“都支持多个 Agent”更具体：都希望复用不同执行环境，保留身份与上下文，给自主工作设置成本边界，让人不用守在每次调用旁边。差别在于判断一次协作是否顺利时，优先检查什么。

- **向上能否解释目的？** 这是 Paperclip 初稿最鲜明的要求。我们在[委托起步上下文](../dreaming/035-delegation-provides-starting-context-and-role-queries-as-needed.md)中也要求接手者理解相关性。可以借用它的追问方式：为什么现在要做这件事？目标还未确认时，答案可以是“要消除哪个疑问”，不必人为构造一个已确认目标。
- **向后能否找到结果的接手人？** 这是我们更强调的另一半。[发布者吸收结果](../dreaming/036-delegation-publisher-absorbs-results-and-syncs-host-when-relevant.md)要求有人读懂交付并据此继续行动。即便所有任务都能追溯到总目标，评审意见也可能留在任务板上无人处理。反过来，消息转发得再顺畅，执行者也可能不知道自己的工作在解决什么。

两问合起来，恰好可以检查一次交接：**接手的人能否解释为什么做，交付后是否有人负责决定接下来怎么办？** 这是可用于评审的观察角度，不是新增字段、强制任务层级或版本要求。

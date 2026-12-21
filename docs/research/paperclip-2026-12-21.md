# Paperclip 调研：让多个 Agent 接手工作，用户还需要转述什么？

调研日期：2026-12-21 · 类型：外部项目调研 · 结论性质：设计参考，未形成选型或产品决策

**最值得参考的是工作交接。** Paperclip 已经为“我把方案交给一名 Agent，请另一名 Agent 实现，再请人评审”提供了现成的任务、唤起、执行和评审机制。它把工作留在组织的任务系统里，让不同执行者先后接手。我们希望保留的是一次 thread 中角色之间的责任关系：谁委托、谁交付、谁听取意见并决定下一步。这一区别在评审退回时最明显。

证据基线：[仓库](https://github.com/paperclipai/paperclip)的 `master` 在调研时指向 [`c20a6606de18`](https://github.com/paperclipai/paperclip/commit/c20a6606de1809b27ed666a734a51f9f344b9060)（[MIT 许可](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/LICENSE)）。下文引用的源码与仓内说明均固定到该提交；官方在线文档用于解释产品用法，可能独立更新。本文只做静态阅读，未安装服务、调用真实 Agent 或重放故障，不把源码里存在的分支当成所有部署、适配器和版本都具备的保证。

## 1. 先看一轮真实的交接

假设用户已有方案，要求 Claude Code 实现，由 Codex 独立评审。评审发现测试漏了一种情况。**谁收到这条意见？谁有权决定返工？**

| 时刻 | Paperclip 的一种可配置走法 | 按本项目已有共识 |
| --- | --- | --- |
| 交代目标 | 用户可以直接创建任务，也可以在 Agent Chat 讨论方案，批准后交给执行任务。普通任务内批准计划，默认仍在原任务上推进 | 主管理员在 thread 中确认目标与完成依据。主持可以先探索，也可以接收现成方案 |
| 分派开发 | 指派一个任务，附方案，按策略唤起执行者。任务可继续拆分，是否必须等另一项完成由阻塞关系表达 | 主持向开发角色发出委托，给够起步上下文。能查历史不免除交代工作的责任 |
| 请求评审 | 若任务设置了评审策略，可在同一任务上让当前评审人作决定，必要时流转给下一个人 | 主持作为原发布者另发评审委托。评审者交付意见，不接管开发委托，也不替主持验收 |
| 要求补测 | 在上述策略下，请求修改通常把任务交回指定执行者；达到轮次上限且找到负责的真人时，可留在待审环节转给真人 | 主持吸收评审结果，决定追问、请开发者修改、亲自修复或不采纳，并处理原委托。已终结的委托不能重开 |
| 最终确认 | 当前任务获准完成，不足以说明组织目标已经实现 | 独立评审、委托验收和主管理员确认目标完成是三件事；目标完成后 thread 还可以保留 |

Paperclip 依据：[任务](https://docs.paperclip.ing/guides/day-to-day/issues/)、[分派及两种批准计划的区别](https://docs.paperclip.ing/guides/org/delegation/)、[父子与阻塞关系](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/skills/paperclip/SKILL.md#L307-L315)、[评审通过](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/issue-execution-policy.ts#L856-L897)、[退改与人工介入](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/issue-execution-policy.ts#L931-L970)。这是选用评审策略的例子，并非每个任务都必须按此流转，也不排除另开独立任务。

本项目依据：[委托起步上下文](../dreaming/035-delegation-provides-starting-context-and-role-queries-as-needed.md)、[结果吸收](../dreaming/036-delegation-publisher-absorbs-results-and-syncs-host-when-relevant.md)、[独立评审](../dreaming/037-independent-review-is-required-or-risk-driven-not-universal.md)、[终态](../dreaming/038-delegation-terminal-state-closes-responsibility-not-conversation.md)、[推进语义](../dreaming/039-progress-language-is-thread-local-not-a-harness-stage-model.md)。

**我的判断：** 如果用户接受任务板作为协作中心，Paperclip 值得作为直接使用的候选。若要保留本项目的责任关系，先让同一任务在开发者和评审者之间流转，再把它改名为“委托”，会把评审意见变成对原工作的处置权。更接近的对照是两项彼此关联的任务，以及一个负责吸收结果的发布者。

## 2. 一次协作里，有哪些东西各自延续？

Paperclip 的[产品概念](https://docs.paperclip.ing/guides/welcome/key-concepts/)和[服务端总图](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/README.md#L240-L317)以 Company 为长期组织边界，组织内有成员、汇报关系、目标、项目、任务、预算和治理。服务端保存工作事实、调度执行；Agent 通过适配器接入。对照时需要拆开几个看似相近的词：

| Paperclip | 它回答的问题 | 不能直接等同于 |
| --- | --- | --- |
| Company / Project | 谁在同一组织内、工作属于哪里？ | [thread](../dreaming/012-thread-outlives-authoritative-goals.md)。一次协作可跨多个目标，也不必覆盖整个项目 |
| Agent / 汇报关系 | 谁长期在岗、向谁汇报、用什么运行环境？ | [身份卡](../dreaming/052-identity-cards-are-external-resumes-and-do-not-auto-update-roles.md)或主持。卡可重复实例化，主持是 thread 内一个角色的系统标签 |
| Issue / Task | 谁对当前工作负责、处于什么状态？ | 委托。Paperclip 可指派用户或 Agent，也有从终态转出的处理路径；我们的委托仅限 Agent，终态冻结 |
| Wakeup / Run | 为什么唤起、哪次执行在处理？ | 一条消息或一项委托。多个触发可以指向一次运行，一件工作也可能跨多次运行 |
| Task Session | 此次执行能续用哪段原生会话？ | 角色本身，更不是整个 thread 的共同记录 |

源码定位：[任务中的负责人、运行及会话字段](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/packages/db/src/schema/issues.ts#L30-L63)、[终态转出分支](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/issues.ts#L14154-L14172)、[任务会话唯一键](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/packages/db/src/schema/agent_task_sessions.ts#L18-L45)。存在转出分支不代表任意人可以重开任意任务。

## 3. 顺着源码看，什么机制让人不用反复传话？

### 3.1 让接手者第一次看到工作时就能开始

[内置协作 Skill](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/skills/paperclip/SKILL.md#L32-L52)要求从 Chat 交接时，把已批准方案的相关部分随新任务一起提交，带上幂等键并核对任务上的方案文档。原因很具体：先建任务、稍后再补方案，接手者可能已经被唤起。[任务创建代码](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/issues.ts#L12904-L12911)在提供非空 `initialPlan` 时，用同一事务写入该任务的 `plan` 文档。

这里有两种不同强度的保证。程序可以把**已提交的方案**和任务一起保存；到底哪部分方案与此人有关、说明是否足够，仍由交接者判断。不能据此说所有任务都强制附带完整正确的方案。

对我们更实用的检验是：主持刚发出委托就暂时离线，开发角色能否知道要做什么、按哪个版本做、怎样交付、缺资料到哪里查？这不要求复制整个 thread。评审者还需要知道评的是哪一版成果，否则双方可能对着不同版本反复讨论。

### 3.2 多个触发可以少跑几次，不能少记几件事

[官方调度说明](https://docs.paperclip.ing/guides/projects-workflow/routines/)区分定时、指派或评论、主动唤起和自动化触发。Paperclip 的 heartbeat 常指一次被唤起的工作机会，不能直接翻译成我们所说的周期性“心跳检测”。

- **能否一起处理？** [唤起队列的一条合并路径](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/heartbeat/queue.ts#L6499-L6581)查找同一 Agent、同一任务范围内的运行。允许合并时更新上下文，另留一条标为 `coalesced`、指向该运行的唤起记录。手动用户唤起、需要另排后续工作的情形、不同聊天上下文冲突等有单独判断。
- **还有没有执行名额？** [调度器](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/heartbeat/queue.ts#L3664-L3680)根据 Agent 并发上限和正在运行的数量计算空位。没有空位不等于没有待办。
- **这一次能不能动这件工作？** [checkout](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/issues.ts#L14795-L14825)按预期状态、指派和执行锁等条件更新任务；[同一运行重复请求和冲突](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/issues.ts#L15010-L15030)分别处理。它约束任务的执行权，不保证外部操作只发生一次。

例如，开发者正执行时，主持补发两处修改要求。合并唤起能省一次调用，但数据库里的运行上下文更新了，不能证明已经启动的进程读到了第二条。对本项目，**消息已保存、已纳入哪次输入、角色已回应**值得分别核对。即使少启动一次 Agent，也不能吞掉第二条要求，或者把两项独立委托合成一份责任。

### 3.3 留住角色，不要求永远留住同一条 CLI 会话

[适配器说明](https://docs.paperclip.ing/reference/adapters/overview/)列出本地 CLI、进程、HTTP 和可扩展适配方式，也明确区分原生 Paperclip Runner 与已有直接适配器。因而只看到“支持 Codex / Claude Code”，还不知道实际走的是哪条运行路径。

[服务端适配器契约](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/packages/adapter-utils/src/types.ts#L508-L520)要求执行和环境检查；会话编解码、Skill 同步、恢复时刷新工具等是可选能力。[任务会话](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/packages/db/src/schema/agent_task_sessions.ts#L18-L45)按公司、Agent、适配器类型、任务键区分。[会话准备](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/heartbeat/session-preparation.ts#L85-L97)会考虑工具能否刷新；[后续选择](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/heartbeat/session-preparation.ts#L220-L262)还会考虑配置变化、历史内容删除和身份兼容性，并为部分新会话准备交接材料。

我们不宜照搬任务键作为角色边界。同一开发角色先写代码、后补测，可能跨两项委托，仍应认得前因后果；同一张身份卡再实例化为独立评审者，却不能顺手续上开发者的私有会话。**延续谁的工作，由角色关系决定；怎样恢复上下文，取决于接入能力。** 支持 HTTP 收到请求也不足以证明对方符合[可参与 Agent 的条件](../dreaming/051-participating-agents-need-programmatic-agent-level-boundaries.md)。

### 3.4 项目规则、操作方法、实际权限分开看

[Agent 指令包](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/agent-instructions.ts#L24-L46)以 `AGENTS.md` 为默认入口，有托管和外部模式；[公司 Skill 库](https://docs.paperclip.ing/guides/org/skills/)提供可按需加载的操作说明；[执行工作区](https://docs.paperclip.ing/guides/projects-workflow/workspaces/)可按配置隔离并行工作所用的目录和分支。

一个具体分界是：[Skill 提醒 Agent 遇到领取冲突就停止](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/skills/paperclip/SKILL.md#L125-L133)，真正能拒绝冲突的是服务端的条件更新。与[已有共享目录调研](shared-workspace-and-agent-guidance.md)对照，目录解决“去哪找”，说明解决“怎么做”，服务端解决“这次请求是否允许”。即便工作目录分离，两个角色仍可能操作同一个云端对象；不能把文件隔离宣传成所有外部操作都已隔离。

## 4. 人什么时候必须介入？

### 审批：先问批准的究竟是什么

[官方审批指南](https://docs.paperclip.ing/guides/day-to-day/approvals/)用策略、招聘等事项说明治理；源码中，[要求修改与重提](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/approvals.ts#L94-L143)和[招聘审批生效](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/approvals.ts#L206-L231)有各自处理。另有前述任务评审，以及[工具网关上的操作审批](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/README.md#L305)。它们决定的是不同对象。

对本项目，平台用户允许接入某个工具，不等于主管理员批准本次对外发布；评审通过也不等于可以上线。可借鉴的是把决定指向具体事项和版本，以及给反复退改提供人工介入的出口。是否需要轮次提醒仍待讨论，不建议让 Harness 因为消息往返了几次，就自行认定双方争执不下或改派委托。

### 预算：能拒绝下一次，不代表本次一定不会超支

[执行入口](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/heartbeat.ts#L3511-L3524)在派发前申请预算预留。[预留说明](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/budget-reservations.ts#L117-L129)和[额度判断](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/budget-reservations.ts#L235-L247)解释了并发场景：尚未结算的运行已占用部分额度，不能让后来者反复使用同一笔余额。预留不因超时就当作费用清零。

例如剩余 10 个单位，两次运行各预计消耗 7。若启用相应限额并按此估算预留，第一笔占用后第二笔应被拦下。但第一笔实际可能消耗 12。这个算例只解释机制，不是实测账单。

[用量契约](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/packages/adapter-utils/src/types.ts#L118-L145)区分单次和会话累计用量、报告价、估算价和未定价；[预算判断](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/budgets.ts#L423-L428)允许按策略处理未定价用量。[暂停与发出取消请求](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/budgets.ts#L625-L637)也不是同一动作。官方[成本页](https://docs.paperclip.ing/guides/day-to-day/costs/)和[仓库说明](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/README.md#L312)都值得一起读。我们要向用户说明能限制的是新调用、已记录消耗还是提供方实际收费，不能统一写成“硬预算”。

### 恢复：先确认上次做到了哪里

[适配器结果契约](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/packages/adapter-utils/src/types.ts#L102-L117)能表达“提供方工作尚未开始”，也能表达“工作已停止、会话保留、动作结果已核清”。[旧执行路径的判断](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/legacy-execution-recovery.ts#L65-L117)还检查取消回执、工作区恢复和重试次数等条件，另有特例。[进程丢失后的重试入口](https://github.com/paperclipai/paperclip/blob/c20a6606de1809b27ed666a734a51f9f344b9060/server/src/services/heartbeat/recovery.ts#L437-L452)明确跳过需要核对的情况；原生运行另有处理，不能把此处的规则推及所有接入方式。

对我们来说，开发者写完文件、回报前进程消失时，主持需要知道：进程是否仍在运行？目标文件或外部提交是否已产生？交付是否已经入账？即使确认进程已停，也不能推出“什么都没做”。应先核对已有成果和副作用，再决定补回报、续做或重试。

## 5. 留给本项目的三个核对场景

以下是对功能架构草稿的复查建议，不是新的需求、实验安排或版本范围。

| 场景 | 重点看什么 | 对应分区 |
| --- | --- | --- |
| 主持发完委托立即离线，开发者一接收就开工 | 第一份输入能否定位批准的方案和交付依据？复用同一身份卡的评审者能否独立拿到正确版本？ | A 角色、B 沟通与委托、F 接入 |
| 开发中连发两条补充，评审随后要求修改 | 用户能否查出每条补充是否进了某次输入，谁决定返工，谁还欠一次回复或交付？进展快照的说法能否回查原记录？ | B 沟通与委托、C 治理、E 记录与知识 |
| 两名角色同时申请最后一笔预算，其中一个写完文件却失联 | 能否区分预留、已花、未知，停止请求与实际停止，以及已发生的副作用？谁据此决定继续？ | C 治理、D 运行与控制、F 接入 |

**结论边界：** Paperclip 是本项目值得持续对照的同类产品，尤其值得参考交接、运行记录和故障核对。是否直接采用、二次开发或集成，不能靠这次阅读决定。若将来只做一次对比体验，建议用第一节的同一份方案走完“交付 → 独立评审 → 补测 → 再确认”，记下用户被迫复制材料、提醒下一位或核实未知结果的次数，并把这些动作与用户本就想保留的决策分开计数。

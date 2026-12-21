# 外部项目调研

本目录记录与 Agent Orchestration Harness 有对照价值的外部项目、框架、协议或产品调研。它用于理解现有方案解决了什么、没有解决什么，以及哪些经验值得后续借鉴。

这些记录：

- 不属于 `Stargazing N` 编号序列，不占用 Stargazing 编号；
- 不是已确认的产品需求、技术选型或架构决策；
- 可以对 Stargazing、产品设计或实现实验提供输入，但需要在对应阶段重新核实；
- 优先使用当前官方资料，并记录调研日期、证据范围、当前结论和明确限制。

## 2026-12-21：Paperclip 最初想做什么？

[原始设计对读](paperclip-original-design-2026-12-21.md)：回到首次提交的 `GOAL.md` 和 `PRODUCT.md`，比较一家公司和一次 thread 协作如何开始、工作为何发生、结果由谁接手，并核对两个项目最早的留存记录。

## 2026-12-21：Paperclip 的多 Agent 工作交接

[调研报告](paperclip-2026-12-21.md)：从开发、独立评审和补测出发，对照任务流转与委托责任。沿源码核对方案交接、唤起合并、执行权、会话恢复、审批和预算，区分产品说明、实际检查条件与尚未实测的保证。

## 2026-12-14：共享目录、项目约定与操作授权

[设计心得](shared-workspace-and-agent-guidance.md)：共享目录是可选的资料入口，`AGENTS.md` 指明去哪里查阅项目约定，可复用的 Skill 说明如何操作。服务平台收到请求时，按角色当时拥有的权限处理。

## 已有记录

- [AutoGen 与本项目的边界对照](autogen-comparison.md)
- [Microsoft Agent Framework 与本项目的边界对照](microsoft-agent-framework-comparison.md)

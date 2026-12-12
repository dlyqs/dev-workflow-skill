# 开发工作流 Skill 项目概览

本仓库以 Markdown 指令和按需引用运行。安装入口是 [SKILL.md](../SKILL.md)，[agents/openai.yaml](../agents/openai.yaml) 提供名称与摘要。[中文](../README.md)和[英文](../README.en.md)说明面向使用者。

| 要了解或修改的行为 | 入口 |
| --- | --- |
| 澄清、大小任务分流、生成计划、评审、执行范围与进度写回 | [SKILL.md](../SKILL.md) |
| 明确启用的高效执行、隔离分工与汇合 | [efficient-execution.md](../references/efficient-execution.md) |
| 已授权的跨对话交接、唯一写入者和中断恢复 | [conversation-relay.md](../references/conversation-relay.md) |
| Git 工作区收回、增量核对与目标侧验证 | [worktree-return.md](../references/worktree-return.md) |
| 交接协议的行为回归场景 | [relay-behavior-cases.md](../references/relay-behavior-cases.md) |

常规大任务以生成的计划为执行入口。目标区把原始要求对应到阶段和验法，主表保存依赖和阶段状态，详情保留证据。表后的执行排期说明启动条件、分工和汇合检查，不授予派工权限。共享行为变更后复验受影响的结果，回归时重开责任项。收尾和交接时依据交付目录的当前版本判断整体验收。

默认串行。实际派工或接力时共用一份交接记录，保存所有权、输入、恢复信息和目标侧收据。主对话核验隔离目录、身份与前置内容后才放行执行者，独占计划、收回和组合验收。目标区验过的前置可释放独立后续。接力前核清所有在途分配，再移交唯一协调权。修改规则后同步受影响的引用、示例和回归场景。

[升级计划](skill-upgrade-plan.md) 记录升级内容及其验收证据，当前能力以仓库实际入口为准。

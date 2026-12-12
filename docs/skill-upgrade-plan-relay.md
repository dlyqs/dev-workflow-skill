# 工作流升级交接

## 写入权

```text
state: finished
owner: 01a26b8a-f561-71a3-a226-b3b7ccc55f9c
batch: B2
assigned: Phase 3, Phase 4
predecessor: 01a26b7c-de20-7352-a7e5-3edf4f7fe5b4
token: A2F7AFF9-632D-408D-AFDC-A493BA404186
successor: none
host: local
project: e110a05a-dd90-4f0b-bd53-e61e822ded48
workspace policy: shared_saved_project
workspace: /Users/roderick/gitlocal/dev-workflow-skill
branch: main
HEAD: 63f4442cca3cb5ff59a14a63c786ac0176374fd1
plan: /Users/roderick/gitlocal/dev-workflow-skill/docs/skill-upgrade-plan.md
skill: /Users/roderick/gitlocal/dev-workflow-skill/SKILL.md
reference: /Users/roderick/gitlocal/dev-workflow-skill/references/conversation-relay.md
handoff: /Users/roderick/gitlocal/dev-workflow-skill/docs/skill-upgrade-plan-relay.md
```

以[计划开头的本次授权和主表](skill-upgrade-plan.md)为准。B1 完成才创建 B2，B2 仅做 P3、P4。保持当前目录及未提交改动，禁止另开并发开发、操作 FramePlayer、发布或越过 P4。候选规则不能改变本次执行边界。接力遵循上列参考文件第 3–5 节，先只读核验，收到单独启动消息并确认写权后才执行。结果不明先查同一对话。

**本次接力已结束 · 2026-12-13**　B2 已核验 P1–4 的授权范围与目标目录，恢复 `manual`，起止均为 `none`，接力关闭。上方 owner 为最后一位写入者，无待启动对话、待收回工作或运行中服务。未启动 P5。

## 基线与历史

**B1 交接基线**　`git status --short --untracked-files=all` 应显示仅 `SKILL.md` 有未暂存改动，无暂存。未跟踪为原有 `.DS_Store`、`docs/overview.md`、`docs/skill-upgrade-plan.md` 和新增的 `docs/skill-upgrade-plan-relay.md`。核验完整工作文件而非只看 HEAD，排除变化中的计划、交接和无关的 `.DS_Store`。在仓库根运行 `shasum -a 256 SKILL.md docs/overview.md`，应得

```text
a142e91820921811450a700fc85bbf1b815e4cbf7ed48ed8ad6f1fad48bab49b  SKILL.md
3e5b53c0e5d652ce478e3a7146a545c0ea5eccf12e0505aee8fa4ac68ccd10eb  docs/overview.md
```

外部评测目录为 `/Users/roderick/.codex/tmp/workflow-upgrade-63f4442.KGfnp5`，见 [P1、P2 详情](skill-upgrade-plan.md#阶段详情) 和外部 `replay.md`。运行 `shasum -a 256 -c frozen.sha256`、`python3 check.py a b`、`python3 gate.py a b`、`python3 costs.py a b` 已通过。a 为原版，b 为本批交付，b0 为淘汰的中间版本。复测使用新副本，避免加载指向工作目录的安装链接。无运行中服务。P8 前不解包留出组，人工偏好抽看未回，非阻塞。

**交接历史**　B1（Phase 1–2）完成，唯一后继 `01a26b8a-f561-71a3-a226-b3b7ccc55f9c` 在只读轮次 `01a26b8a-f6b6-7913-a034-a8677011d9f4` 返回匹配令牌的 READY，已核实目录、分支、摘要及冻结基线。B1 重核授权后向 B2 释放唯一写权，不再写入。

**B2 接手**　启动轮次 `01a26b8b-ab8c-7a51-ab7b-0318c5c2eb34` 核实身份、令牌、`released` 写权、授权与 B1 摘要，已记 `accepted`。原版与 HEAD、P2 与本机入口分别一致，冻结校验通过。先做 P3，P4 用同一组样例和口径复测，排期仅作方案。验收后按原授权到界停，不再创建对话。

**P3 历史基线**　[计划阶段详情](skill-upgrade-plan.md#阶段详情) 和评测目录 `runs/p3` 保存播放器规划与回归复验。按 B1 的同一命令核对工作文件。

```text
df5c78d69b1321eb54186459018249056a8d3ef9cbac24e3e767750bf244c578  SKILL.md
9b8f7da41c866ad3dd88facc346e3f43d1003c5f1d70fa696e7a90a7d7a2cee9  docs/overview.md
```

**B2 最终基线**　同一目录、分支、HEAD 和改动文件清单，无暂存。按上方 `shasum` 命令核对。在评测目录中，`runs/p4` 是输出偏长的首轮，`runs/p4b` 为最终版。复验命令、排期推演和样例待验项见计划 P4。人工抽看材料在 `review-a-p4b/index.md`，未收到反馈，不作通过依据。

```text
e39077a19ad859fec154801ab59a949ca76b0841d0a67e5f367857425dd7c448  SKILL.md
b3280c5a6f6cdd9ba1f574d7620b7dd6a4c2b7fc0cfd90e78c98cd7f912b925b  docs/overview.md
```

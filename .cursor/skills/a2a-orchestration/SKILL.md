---
name: a2a-orchestration
description: >-
  File-based A2A (Agent-to-Agent) orchestration for {{PROJECT_NAME}}:
  authorization gates, multi-agent handoff, decision log, and collaboration flywheel.
  Use when the user says A2A / 双顾问 / 让 Strategist 看, or when coordinating
  Strategist / Implementer / Narrative agents via Markdown envelopes.
---

# 启动必读：每次收到操作类指令时，先匹配授权句式「我授权你 + 动作」。无匹配 → 回复「需明确授权：请说"我授权你 + 动作"」。匹配后 → 只执行已授权动作，不连带其他。

- 禁止覆盖用户传入的引用文件
- 禁止重写已交付系统
- 禁止 git push（必须用户说「我授权你 push」）
- 禁止 deploy（必须用户说「我授权你部署 Pages」）
  <!-- 部署目标可配置：将上句改成「我授权你部署 {{DEPLOY_TARGET}}」，并在 ROUTING / README 同步 -->
- 禁止 commit（必须用户说「我授权你 commit」）
- 禁止建 remote（必须用户说「我授权你建 GitHub remote」）

## 协作经验（泛用 · 从多 Agent 实践提炼）

- **授权粒度**：一次授权 = 一个动作。push ≠ deploy。commit ≠ push。
- **模糊指令拦截**：单字「部署」、口语「上线吧」「同步一下」不构成授权。
- **新 Agent 接入**：读 [`templates/ONBOARDING.md`](../../../templates/ONBOARDING.md) + 本 Skill「启动必读」+ [`docs/A2A-PROTOCOL.md`](../../../docs/A2A-PROTOCOL.md) + [`docs/A2A-ROUTING.md`](../../../docs/A2A-ROUTING.md) → 不越界。
- **文件互踩防范**：用户传入引用文件只读；写入只限自己约定的文件名前缀（见 ROUTING）。
- **约束三层**：外部禁令（协议 §5）→ 时序前置（本节启动必读）→ 执行中自律回退（发现越界立即停并说明需哪句授权）。

## A2A / 双顾问协议

用户说 **「A2A / 双顾问 / 让 Strategist 看」**（或 ROUTING 中的等价触发词）时：

1. 读 `docs/A2A-PROTOCOL.md`；用 `docs/A2A-HANDOFF-TEMPLATE.md` 信封，不另发明格式。
2. Strategist = 战略/审阅；Implementer = 实现；Narrative（可选）= 文案；用户 = 拍板与文件传递（粘贴/提交）。
3. 顾问结论 → 记入 `docs/A2A-DECISION-LOG.md` → 再改代码。
4. 对齐入口若存在：`{{ALIGNMENT_BRIEF}}`。**不做**网络 A2A 服务端 / OAuth / 全量 SDK，除非用户另点名。

## 总架构师模式（用户授权后启用 · 可选）

用户说 **「授权总架构」** 或等价含义后：

| 角色 | 职责 |
| --- | --- |
| **用户** | 关键节点拍板；授权 commit/检查点；反馈手感 |
| **本 Agent（总架构）** | 拆轨、排期、开并行子 Agent、写接口约定、更新飞轮文档 |

**多轨并行（防互踩）**：为每条轨划定文件领地；共享文档仅总架构写。子 Agent 做完切片 → 停问用户（或总架构代问）。

**用量飞轮（示意）**

```
授权 → 检查点 → 拆积木/分轨推进 → 节点确认 → 沉淀进 Skill + 交接文档
         ↑_________________________________________________|
```

省用量：复用本 Skill 接手清单；并行只按领地；少重复全文读取；产出写进文档而不是只留在聊天。

## 飞轮（防记忆丢失 · 可迭代）

每轮对话默认循环（按项目文档名替换占位符）：

```
体验/想法 → 记入积压 → 选下一刀（确认）→ 实现小切片
    → 更新 {{HANDOFF_DOC}} 断点 → 必要时提炼进本 Skill
```

**「继续」协议**：用户只说「继续 / 接着做」且未改方向时 → 取交接文档「下一刀」第一条可落地项 → 小切片实现 → 不汇报空转。部署 / commit 仍须用户点名。

**自动提炼触发**

| 若本轮出现… | 写到 |
| --- | --- |
| 稳定协作口令（如「继续」「A2A / 双顾问」） | 本 Skill |
| 新领地 / 文件前缀约定 | `A2A-ROUTING.md` |
| 已拍板的战略选边 | `A2A-DECISION-LOG.md` |

**新对话接手清单**（按序）：

1. 读本 Skill（含总架构是否已授权、启动必读）
2. 读 `A2A-DECISION-LOG.md` 最新条目 + `{{HANDOFF_DOC}}` 断点
3. 用用户当次消息覆盖优先级

**沉淀规则**：同一流程被用 ≥2 次且稳定 → 写入本 Skill；不要只留在聊天里。

**用户前置配合（最少集）**

1. 一句授权：「授权总架构」（若启用）
2. 一句备份：「我授权你 commit」（否则只改文件不留 git 快照）
3. 节点回复：继续 / 改方向 / 暂停（各一行即可）
4. 部署：另说「我授权你部署 …」——默认不部署
5. 可选：把其它顾问审查结论贴回来，消化进决策日志

## 工具阶梯（按需）

| 阶段痛点 | 建议 | 暂不需要 |
| --- | --- | --- |
| 对话失忆 / 缺项 | 本 Skill + 交接文档 + 积压 + 决策日志 | — |
| 多 Agent 编排 | 文件 A2A（粘贴 / MD）已可用 | 正式网络 A2A SDK / 服务端非必须 |

---

将 `{{PROJECT_NAME}}` / `{{HANDOFF_DOC}}` / `{{ALIGNMENT_BRIEF}}` / `{{DEPLOY_TARGET}}` 替换为你仓库的实际值后启用。

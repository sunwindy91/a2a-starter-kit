# {{PROJECT_NAME}} · A2A 协议（文件交换 · 仓库原生）

> **性质**：Implementer ↔ Strategist（及未来顾问）之间的**轻量对等协议**，不是研究论文，也不是 Google A2A SDK。  
> **介质**：粘贴聊天 + 仓库内 Markdown 文件（当天即可跑）。  
> **相关**：[`A2A-HANDOFF-TEMPLATE.md`](A2A-HANDOFF-TEMPLATE.md) · [`A2A-DECISION-LOG.md`](A2A-DECISION-LOG.md) · [`A2A-ROUTING.md`](A2A-ROUTING.md)  
> **可选对齐入口**：`{{ALIGNMENT_BRIEF}}`（没有可删本行）

---

## 0. 这里的 A2A 是什么

| 是 | 不是 |
| --- | --- |
| 角色分工 + 固定消息信封 + 回合礼仪 | 网络服务器 / OAuth / 全量 Google A2A SDK |
| 用户粘贴 / 提交文件即可闭环 | 自动跨模型 RPC |
| 战略顾问 ↔ 实现者对等协作 | 单 Agent 包办一切 |

**日后映射（可选）**：信封字段可映射到正式 Agent Card / Task / Message；本周不实现。

---

## 1. 角色

> 表中「谁」可换成任意产品名（Cursor / Codex / Copilot / Claude / …）。以 **Strategist / Implementer / Narrative** 职责为准；见 [`A2A-ROUTING.md`](A2A-ROUTING.md)。

| 角色 | 谁（示例） | 职责 | 默认不做什么 |
| --- | --- | --- | --- |
| **Orchestrator** | 用户 | 定目标、拍板、授权 commit/deploy、把文件在两端之间传递 | 不必自己写协议正文 |
| **Implementer** | Cursor Agent（可改名） | 读协议落地代码/文档；更新交接与积压；按领地改文件 | 不擅自开源/部署；不重写已交付系统 |
| **Strategist / Reviewer** | Codex（或其它顾问） | 优先级、叙事选型、审阅切片；挑战假设 | 不直接改仓库（除非用户明确授权）；不重复交付清单 |
| **Narrative**（可选） | Copilot 等 | 对外文案、推广话术、案例叙事 | 不改实现代码；不擅自 commit |

**双轨 / 多轨领地**（若项目有）：以项目 Skill「总架构师 / 领地表」为准；共享文档仅 Orchestrator 或总架构写入。无双轨则可忽略本段。

---

## 2. 消息信封（每条回合必填）

复制下面块；缺一项就视为半成品，对端可拒收并只问缺项。

```text
A2A-MSG
from: Orchestrator | Implementer | Strategist | Narrative
to: Orchestrator | Implementer | Strategist | Narrative
goal: <一句话目标>
layer: 当下 | 中期 | 长远
constraints: <硬约束，分号分隔>
decision_asked: <需要对方拍板/选边的问题；无则写「无」>
artifacts: <相关路径，逗号分隔>
DoD: <怎样算本回合完成>
body: |
  <正文：立场 / 切片计划 / 审阅意见>
```

**字段说明**

- **layer**：必须与项目 Skill 的三层时间尺度一致；提案不得混层却不标明。  
- **decision_asked**：有决策时，对端回复须先答决策，再展开。  
- **artifacts**：优先仓库相对路径（如 `docs/{{ALIGNMENT_BRIEF}}`）。  
- **DoD**：可验收、可勾选；避免「再想想」。

---

## 3. 回合礼仪

1. **先读再写**：Strategist 先读对齐简报（若有）→ 交接断点 → 本协议；Implementer 先跑项目 Skill 的稳态仪式（若有）。
2. **一小刀**：每回合只推一个可验收切片或一组决策；禁止「整盘重做」。
3. **回传闭环**：顾问结论 → 用户确认（或授权总架构代收）→ 写入 [`A2A-DECISION-LOG.md`](A2A-DECISION-LOG.md) → Implementer 执行。
4. **冲突**：意见不一致时，写进决策日志「争议」栏；**用户拍板**；未拍板前 Implementer 不改代码。
5. **口令触发**（用户说下列任一，可按项目改名）：`A2A` / `双顾问` / `让 Strategist 看` → 各方按本协议 + 模板运转，不再即兴发明格式。

---

## 4. 冲突解决（短）

| 冲突 | 处理 |
| --- | --- |
| 战略 vs 已交付事实 | 以对齐简报「硬现状」与交接断点文档为准 |
| 当下交付 vs 中期调研 | 默认等调研/数据；用户点名「先改手感/先修 bug」才动大刀 |
| Implementer 与 Strategist 方案互斥 | 各写 3 行利弊 → 用户选边 → 记入决策日志 |
| 文件互踩 | 遵守领地表；共享文档合并冲突由 Orchestrator/总架构裁决 |

---

## 5. 明确禁止

- 重复交付：已封章节 / 已交付里程碑，勿再提案「从零重做」。  
- 重写整个产品 / 无必要引入重构建链 / 擅自换掉已定设计系统。  
- 未点名就 commit / push / deploy / 建 GitHub remote。  
- 用户传入的**引用文件默认只读**；需用户点名才可修改。  
- 顾问侧臆造「已实现」而未对照版本号 / 交接断点。

---

## 6. 最小闭环（3 步）

1. 用户打开 [`A2A-HANDOFF-TEMPLATE.md`](A2A-HANDOFF-TEMPLATE.md) 复制 **模板 A**，把对齐简报（若有）一并贴给 Strategist。
2. Strategist 用信封回复；用户把回复贴回 Implementer，或写入决策日志草稿。
3. Implementer 按 **模板 D** 记入 [`A2A-DECISION-LOG.md`](A2A-DECISION-LOG.md)，再按拍板结果执行。

---

## 7. 文件地图

| 路径 | 用途 |
| --- | --- |
| `docs/A2A-PROTOCOL.md` | 本协议（角色 / 信封 / 礼仪） |
| `docs/A2A-ROUTING.md` | 读写领地与触发词 |
| `docs/A2A-HANDOFF-TEMPLATE.md` | 可复制模板 A–D |
| `docs/A2A-DECISION-LOG.md` | 联合决策流水（真源；空栏/探测=通讯测试） |
| `{{HANDOFF_DOC}}` | 项目交接与当前断点（你方文档） |
| `.cursor/skills/a2a-orchestration/SKILL.md` | 启动必读 + 协作经验；口令「A2A / 双顾问」 |

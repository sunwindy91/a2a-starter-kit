# A2A · 多 Agent 协作路由约定

> 版本: v1.0 | 协议依据: [`A2A-PROTOCOL.md`](A2A-PROTOCOL.md)  
> 本文件定义各 Agent 的读写目录与触发词。新增 Agent 接入前必须读本文件。  
> **角色名可改**：表中 Cursor / Codex / Copilot 仅为常见映射；以 Strategist / Implementer / Narrative 职责为准。

---

## 角色与领地

| Agent（示例名） | 角色 | 读写目录 | 触发词（用户说任一句即激活） |
| --- | --- | --- | --- |
| **Strategist**（如 Codex） | Strategist / Reviewer | 读: 决策日志、`{{HANDOFF_DOC}}` 断点、Skill、关键反馈数据。写: `docs/I##-STRATEGIST-REVIEW.md`（或 `*-CODEX-REVIEW.md`） | 「Strategist 审 I##」/「让 Codex 看」/「审阅」 |
| **Implementer**（如 Cursor） | Implementer | 读: 审阅文件、决策日志、Skill、交接断点、本路由。写: 代码 + 执行后追加决策日志 | 「Implementer 读 I## 执行」/「按审阅执行」 |
| **Narrative**（如 Copilot） | Narrative / 文案 | 读: 决策日志、Strategist 审阅、反馈数据。写: 对外文案、推广话术、叙事文档 | 「写推广」/「写对外文案」/「提炼叙事」 |

可增删行；新增 Agent 时补齐「读 / 写 / 触发词」三列，避免文件互踩。

---

## 共享上下文（所有 Agent 启动时必读）

1. `docs/A2A-DECISION-LOG.md` — 当前断点、已拍板决策、触发条件  
2. `.cursor/skills/a2a-orchestration/SKILL.md`（或项目 Skill）— 启动必读区、禁止项、约束体系  
3. `docs/A2A-PROTOCOL.md` — 消息信封格式、冲突解决、授权粒度  

---

## 写入规范

- Strategist 审阅件：统一命名 `docs/I##-STRATEGIST-REVIEW.md`（项目可沿用 `I##-CODEX-REVIEW.md`），内含 A2A-MSG 信封 + verdict / MVP / 禁区 / DoD  
- Implementer 执行后：追加一条到决策日志——layer / 结果 / 未完成项 / 状态  
- Narrative 文案：落到工作目录或 `docs/` 下，文件名含日期与用途（如 `对外文案-产品发布-MMDD.md`）  
- 所有 Agent 写入后不 commit / push / deploy（必须等用户授权口令）

---

## 冲突规则（摘 A2A-PROTOCOL §4）

- 两 Agent 立场冲突 → 各写 3 行利弊 → 用户拍板 → 记入决策日志  
- 文件互踩 → 共享文档只允许自己约定的文件名前缀写入；用户传入的引用文件默认只读  
- Agent 越界 → 另一方引 A2A-PROTOCOL §5 叫停，记日志  

---

## 用户角色（Orchestrator）

用户只做 Agent 替不了的事（可按项目增删）：

1. 说授权口令：`我授权你 push` / `我授权你部署 Pages`（部署目标可改，见 Skill 注释）/ `我授权你 commit`  
2. 真人验收（设备 / 环境实测）  
3. 对外发布与社交推广（若需要）  
4. 判断「够了」——何时停、何时发、何时睡  
5. 拍板争议项  

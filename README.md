# A2A Starter Kit · 多 Agent 文件协作模板

**English (blurb):** A lightweight, file-based Agent-to-Agent (A2A) collaboration kit — roles, message envelope, handoff templates, decision log, and a Cursor skill for authorization gates. Copy into any repo. Not Google A2A SDK.

把 Cursor / Codex / Copilot（或任意模型）之间的协作，落成**可复制的 Markdown 协议**，而不是聊天即兴发明格式。

---

## 这是什么

| 是 | 不是 |
| --- | --- |
| 角色分工 + 固定消息信封 + 回合礼仪 | 网络服务器 / OAuth / 全量 Google A2A SDK |
| 用户粘贴 / 提交文件即可闭环 | 自动跨模型 RPC |
| 可嵌入任意 `{{PROJECT_NAME}}` 仓库 | 某一产品的业务文档 |

源协议提炼自真实多 Agent 项目实践；本 kit **已去掉产品专属内容**，只保留可复用结构。

---

## 何时使用

- 你同时用 ≥2 个 Agent（实现 / 战略审阅 / 文案叙事），需要统一交接格式
- 希望 **commit / push / deploy** 必须显式授权，防止 Agent 越界
- 需要「决策日志」作为断点续传的单一真相来源

## 不要塞进本 kit 的东西

- 产品功能说明、版本号、问卷 URL、UI 审美细则
- 完整项目历史决策（用空骨架 + 示例条目即可）
- 网络 A2A 服务端、Agent Card SDK（除非你另开仓库做）

---

## 安装（复制进任意仓库）

1. 把本目录下的 `docs/A2A-*.md` 复制到目标仓库的 `docs/`。
2. 把 `templates/ONBOARDING.md` 复制到目标仓库的 `templates/`（或 `docs/`）。
3. 把 `.cursor/skills/a2a-orchestration/` 复制到目标仓库的 `.cursor/skills/`（或合并进你已有的项目 Skill）。
4. 全局替换占位符：
   - `{{PROJECT_NAME}}` → 你的项目名
   - `{{HANDOFF_DOC}}` → 你的交接/断点文档路径（如 `docs/HANDOFF.md`）
   - `{{ALIGNMENT_BRIEF}}` → 顾问对齐入口（可选）
5. 在项目 Skill 或 README 里加一句口令：用户说 `A2A` / `双顾问` / `让 Strategist 看` 时按本协议运转。
6. （可选）按领地改 `docs/A2A-ROUTING.md` 里的读写目录与触发词。

---

## 文件关系

```
README.md                          ← 你在这里
docs/A2A-PROTOCOL.md               ← 协议真源：角色 / 信封 / 礼仪 / 禁止项
docs/A2A-ROUTING.md                ← 谁读谁写、触发词（Strategist / Implementer / Narrative）
docs/A2A-HANDOFF-TEMPLATE.md       ← 可复制信封模板 A–D
docs/A2A-DECISION-LOG.md           ← 联合决策流水（空骨架 + 示例）
templates/ONBOARDING.md            ← 新 Agent 接入检查清单
.cursor/skills/a2a-orchestration/
  SKILL.md                         ← 启动必读（授权）+ 协作经验（泛用）
```

**推荐阅读顺序（新 Agent 接入）**

1. `templates/ONBOARDING.md` 勾选清单
2. Skill「启动必读」
3. `A2A-PROTOCOL.md`
4. `A2A-ROUTING.md`
5. `A2A-DECISION-LOG.md` 文首约定 + 最新条目

**典型闭环**

1. 用户用 **模板 A** 问 Strategist  
2. Strategist 用信封回复 → 用户贴回 Implementer，或写入决策日志草稿  
3. Implementer 用 **模板 D** 记入决策日志 → 再按拍板改代码  
4. 需要 Narrative 时按 ROUTING 触发词激活

---

## 授权口令（可配置）

Skill 要求操作类指令先匹配：`我授权你 + 动作`。默认示例：

| 动作 | 默认口令 |
| --- | --- |
| git push | `我授权你 push` |
| 部署 | `我授权你部署 Pages` ← **示例**；可改成 `我授权你部署 {{DEPLOY_TARGET}}` |
| commit | `我授权你 commit` |
| 建 remote | `我授权你建 GitHub remote` |

一次授权 = 一个动作。`push ≠ deploy`，`commit ≠ push`。模糊词（「上线吧」「同步一下」）不构成授权。

---

## 许可与来源

结构提炼自个人开源作品集实践；放入你的仓库后按你项目的 LICENSE 管理即可。

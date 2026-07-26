# A2A 联合决策日志

> 流水账：Strategist ↔ Implementer ↔ 用户拍板。协议见 [`A2A-PROTOCOL.md`](A2A-PROTOCOL.md)。  
> **写法**：新条目置顶；状态三选一：开放 / 已拍板 / 已执行。  
> **通讯测试约定**：空栏、占位、「待确认」且无用户再确认、或明显为探测通道的条目 → **视为通讯测试，不当 backlog 执行**，除非用户书面重确认。  
> 本文件为决策流水**唯一真源**（不要另建 COMPLETE 副本当主文件）。

---

## 条目骨架（复制）

```text
### YYYY-MM-DD · <短标题>
- **layer**: 当下 | 中期 | 长远
- **问**：…
- **Strategist**：…
- **Implementer**：…
- **用户拍板**：…
- **后续动作**：…
- **状态**：开放 | 已拍板 | 已执行
```

可选字段（按需）：`依据` / `verdict` / `禁区` / `争议` / `通讯测试: 是`

---

## 示例条目（占位 · 非真实 backlog）

### 20XX-MM-DD · 示例：授权粒度（push ≠ deploy）

- **layer**: 当下
- **问**：用户说「我授权你 push」时，Agent 是否应连带部署？
- **Strategist**：应拆成独立禁令；一次授权 = 一个动作。
- **Implementer**：已确认 Skill「启动必读」将 push / deploy / commit 分列。
- **用户拍板**：同意；部署口令保持「我授权你部署 {{DEPLOY_TARGET}}」（示例原为 Pages）。
- **后续动作**：用「我授权你 push，不部署」做一轮通讯测试。
- **状态**：已拍板

### 20XX-MM-DD · 示例：切片审阅 → 执行

- **layer**: 当下
- **问**：I## 是否按 Strategist 审阅落地？
- **Strategist**：verdict = 通过 + N tweaks；禁区：…；DoD：…
- **Implementer**：按 tweaks 改 `path/to/file`；版本 / 里程碑：vX.Y.Z
- **用户拍板**：接受；**不** commit / push / deploy（未授权）
- **后续动作**：真人验收后把状态改为已执行
- **状态**：开放

---

<!-- 在此线下方追加真实项目条目；新条目置顶（插在本注释之上）。 -->

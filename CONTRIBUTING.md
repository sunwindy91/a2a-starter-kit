# 贡献指南（Contributing）

欢迎改进本 starter kit。本仓库是**可复制的通用 Markdown 协议模板**，请保持通用、可迁移。

## 如何提出改动

1. Fork 本仓库，或在本地 clone 后建分支。
2. 改动前先读：
   - [docs/A2A-PROTOCOL.md](docs/A2A-PROTOCOL.md) — 协议源（角色 / 信封 / 闸门）
   - [docs/A2A-ROUTING.md](docs/A2A-ROUTING.md) — 谁读谁写、触发词
3. 用清晰的 commit message 说明「为什么」；开 PR 时简述动机与影响面。

## 保持协议通用

- **不要**往 kit 里塞某一产品的专属内容（版本号、问卷 URL、UI 文案、业务数据 dump）。
- 示例与占位符用 `{{PROJECT_NAME}}`、`{{HANDOFF_DOC}}` 等；具体项目细节留在消费方仓库。
- 新增文档时优先补进 `docs/` 或 `templates/`，并更新 README 的文件树说明。

## PR 礼仪

- 一个 PR 尽量一件事（修错别字 / 补一节协议 / 改 skill 闸门文案，分开更好）。
- 说明是否改了授权闸门默认口令或路由表——这类改动会影响复制本 kit 的下游项目。
- 保持中英混排可读；正文以中文为主亦可，关键术语可保留英文。
- 讨论争议点时引用 PROTOCOL / ROUTING 对应段落，避免空口加规则。

## English (short)

Propose focused PRs; keep the kit product-agnostic; link changes to PROTOCOL / ROUTING. No product-specific dumps in this repo.

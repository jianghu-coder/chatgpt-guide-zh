# Agent Skills 教程：Codex / Claude Code Skills 配置指南（debug、github、docx、pptx、pdf）

本专题整理 Agent Skills 配置教程：debug、github、docx、pptx、pdf 等 27 个技能，适用于 Codex 与 Claude Code。文章陆续迁移，先看总览篇理清 Skills、Plugins、MCP 的区别。

## 文章列表

| 文章 | 解决的问题 |
|---|---|
| [Skills、Plugins、MCP 区别与配置教程：Codex / Claude Code 扩展指南](skills-plugins-mcp.md) | 三种扩展怎么选、怎么配 |
| [MCP 专题](../08-mcp/README.md) | 工具与数据连接怎么接 |
| [Plugins 专题](../10-plugins/README.md) | 插件怎么装、怎么管 |

## 常见问题

### Skills 是什么？
Skills 是给编程智能体的任务流程包，把某类任务的步骤、规范与经验固化下来，触发后按流程执行。

### Skills 和 MCP 能一起用吗？
能。Skills 管流程，MCP 管工具连接，叠加后智能体既懂怎么做、也能调外部数据。

### 用 Skills 需要什么模型配置？
先按 [Codex 配置教程](../02-codex/codex-custom-api-config.md) 跑通 API（示例 `https://llai.pro/v1`，模型 `gpt-6.3-astra`），再安装 Skills。

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回仓库首页](../README.md)

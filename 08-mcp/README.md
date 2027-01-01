# MCP 教程：Codex / Claude Code 接入 MCP 服务配置指南（Context7、Tavily、GitHub、Postgres）

本专题整理 MCP（Model Context Protocol）服务接入教程：Context7、Tavily、GitHub、Postgres、Grafana 等 27 个服务，适用于 Codex、Claude Code 等编程智能体。文章陆续迁移，先看总览篇。

## 文章列表

| 文章 | 解决的问题 |
|---|---|
| [Skills、Plugins、MCP 区别与配置教程：Codex / Claude Code 扩展指南](../09-skills/skills-plugins-mcp.md) | MCP 与 Skills、Plugins 怎么选 |
| [Codex 自定义 API 配置教程](../02-codex/codex-custom-api-config.md) | 先跑通 Codex 再加 MCP |
| [Claude Code 快速接入教程](../03-claude-code/claude-code-quick-access.md) | 先跑通 Claude Code 再加 MCP |

## 常见问题

### MCP 是什么？
MCP 是让 AI 智能体连接外部工具与数据源的开放协议，配置后 Codex / Claude Code 可以直接查文档、搜网页、读数据库。

### MCP 和 Skills 有什么区别？
MCP 提供工具与数据连接，Skills 提供任务流程与经验，两者可以叠加使用，详见总览篇。

### 接 MCP 需要额外 API 吗？
模型调用仍走原 API（本仓库示例 `https://llai.pro/v1`，模型 `gpt-6.3-astra`），部分 MCP 服务本身需要自己的 Key。

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回仓库首页](../README.md)

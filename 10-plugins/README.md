# AI 插件教程：Codex / Claude Code Plugins 安装、配置与推荐清单

本专题整理 AI 编程工具插件（Plugins）接入教程：安装、启用、更新与卸载，适用于 Codex、Claude Code。文章陆续迁移，先看总览篇理清 Plugins 与 Skills、MCP 的分工。

## 文章列表

| 文章 | 解决的问题 |
|---|---|
| [Skills、Plugins、MCP 区别与配置教程](../09-skills/skills-plugins-mcp.md) | 插件和技能、MCP 怎么选 |
| [Skills 专题](../09-skills/README.md) | 任务流程包怎么配 |
| [MCP 专题](../08-mcp/README.md) | 外部工具连接怎么接 |

## 常见问题

### Plugins 和 Skills 有什么区别？
Plugins 是打包分发的扩展单元，可包含 Skills、命令与 MCP 配置；Skills 是其中的任务流程。

### 装插件前要先配好什么？
先跑通模型 API：`base_url` 示例 `https://llai.pro/v1`，模型 `gpt-6.3-astra`，见 [Codex 配置教程](../02-codex/codex-custom-api-config.md)。

### 插件冲突怎么办？
逐个禁用排查，保留最小可用集，再逐个启用定位冲突项。

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回仓库首页](../README.md)

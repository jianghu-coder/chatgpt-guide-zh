# ChatGPT / Codex 实战教程：多代理协作、代码审查流水线与长会话管理复盘

本专题是实战长文：多代理协作、代码审查流水线、长会话管理等工作流复盘，适用于已跑通 ChatGPT / Codex 配置、想把 AI 编程用进真实项目的开发者。文章陆续迁移。

## 文章列表

| 文章 | 解决的问题 |
|---|---|
| [国内使用 ChatGPT / Codex 配置教程](../01-getting-started/china-chatgpt-api-codex-setup.md) | 实战前先把环境配好 |
| [Codex 自定义 API 配置教程](../02-codex/codex-custom-api-config.md) | 模型与接口配置基线 |
| [Skills、Plugins、MCP 配置教程](../09-skills/skills-plugins-mcp.md) | 实战扩展怎么搭 |

## 常见问题

### 多代理协作适合什么任务？
适合可拆分的大任务：一个代理写代码、一个做审查、一个跑测试，主代理汇总，关键是先定好分工与验收标准。

### 长会话上下文不够怎么办？
阶段性总结、把结论写入项目文档、新开会话时引用文档，避免把全部历史塞进一个会话。

### 实战示例用什么模型？
统一示例 `gpt-6.3-astra`，接口 `https://llai.pro/v1`，保证复盘可复现。

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回仓库首页](../README.md)

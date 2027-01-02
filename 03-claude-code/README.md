# Claude Code 教程：Claude Code 安装、供应商配置、CCS 一键导入与 ChatGPT/Codex 双工具配置

本专题整理 Claude Code 中文配置教程：安装、供应商（Provider）配置、CCS 一键导入、Skills 与 MCP。本仓库以 ChatGPT/Codex 为主线（`https://llai.pro/v1`，模型示例 `gpt-6.3-astra`），Claude Code 作为补充工具接入同一来啦API 账号。

## 文章列表

| 文章 | 解决的问题 |
|---|---|
| [先跑通 ChatGPT/Codex，再一键导入 Claude Code：国内最省事的 CCS 配置法](claude-code-ccs-one-click-import.md) | Claude Code 供应商怎么一键配置 |
| [ChatGPT 主线之外，快速接入 Claude Code 新手教程](claude-code-quick-access.md) | Claude Code 新手怎么快速接入 |
| [Claude Code 国内怎么安装配置？从装好到能对话保姆级教程](3-12-claude-code-claude-code-china-setup.md) | 国内安装配置全流程 ✅已发布 |

## 常见问题

### Claude Code 和 Codex 能共用一个 API 账号吗？
可以。先按 [Codex 配置教程](../02-codex/codex-custom-api-config.md) 跑通，再用 CCS 把供应商配置导入 Claude Code，两个工具共用同一账号与额度。

### Claude Code 配置报错先查什么？
先查供应商地址、API Key 与模型名是否与账号可用列表一致，再看[报错排查专题](../05-troubleshooting/README.md)。

### Skills、MCP 在哪里看？
见 [Skills 专题](../09-skills/README.md) 与 [MCP 专题](../08-mcp/README.md)。

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回仓库首页](../README.md)

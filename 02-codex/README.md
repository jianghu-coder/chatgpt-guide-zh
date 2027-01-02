# Codex 编程教程：Codex CLI 安装、自定义 API 配置与 ChatGPT 编程实战

本专题整理 Codex CLI / Codex 自定义 API 的中文配置教程，覆盖 `config.toml`、`base_url`、API Key、模型选择与常见报错，适合想用 ChatGPT 模型做代码生成、重构和自动化编程的开发者。

## 文章列表

| 文章 | 解决的问题 |
|---|---|
| [Codex 自定义 API 配置教程：config.toml、base_url 与模型设置](codex-custom-api-config.md) | Codex 怎么接第三方 API、配置文件怎么写 |
| [国内使用 ChatGPT / Codex 配置教程](../01-getting-started/china-chatgpt-api-codex-setup.md) | 国内网络下 ChatGPT 与 Codex 怎么配置 |
| [Codex API 报错排查教程](../05-troubleshooting/codex-api-troubleshooting.md) | 401、超时、模型不存在等报错怎么查 |
| [Codex 国内怎么用？安装、配置 API 到第一条指令保姆级完整教程](2-23-codex-codex-china-complete-guide.md) | 国内从安装到跑通第一条指令 ✅已发布 |

## 常见问题

### Codex 可以用自定义 base_url 吗？
可以。在 `~/.codex/config.toml` 里设置模型提供方与 `base_url = "https://llai.pro/v1"`，再填入 API Key 即可，完整写法见上面的配置教程。

### Codex 用哪个模型示例？
本仓库示例统一使用 `gpt-6.3-astra`，实际可用模型以接口返回的模型列表为准。

### Codex 配置后报错先查什么？
先查 API Key 是否有效、`base_url` 是否带 `/v1`、模型名是否写对，再看[报错排查教程](../05-troubleshooting/codex-api-troubleshooting.md)。

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回仓库首页](../README.md)

# ChatGPT API 接入教程：OpenAI 兼容接口、base_url、API Key 与模型调用配置

本专题整理 ChatGPT API / OpenAI 兼容接口的中文接入教程：`base_url` 怎么填、API Key 怎么配、模型名怎么写、Python / Node / curl 怎么调用。统一示例：`base_url = "https://llai.pro/v1"`，模型 `gpt-6.3-astra`。

## 文章列表

| 文章 | 解决的问题 |
|---|---|
| [OpenAI 兼容 API 接入教程：base_url、API Key 与模型调用示例](openai-compatible-api.md) | 兼容接口怎么接、代码怎么写 |
| [Codex 自定义 API 配置教程](../02-codex/codex-custom-api-config.md) | 编程工具里怎么填 API |
| [API 报错排查教程：401、429、超时与模型不存在](../05-troubleshooting/codex-api-troubleshooting.md) | 调用失败怎么定位 |

## 常见问题

### base_url 要不要带 /v1？
要。本仓库统一使用 `https://llai.pro/v1`，漏写 `/v1` 是最常见的 404 原因之一。

### 模型名写什么？
示例统一写 `gpt-6.3-astra`；实际以账号模型列表返回为准，写错会报模型不存在。

### API Key 放哪里？
放环境变量或工具的供应商配置里，不要硬编码进公开仓库。

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回仓库首页](../README.md)

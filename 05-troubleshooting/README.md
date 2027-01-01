# ChatGPT / Codex API 报错排查教程：401、429、超时、模型不存在与 base_url 配置错误

本专题按报错现象整理 ChatGPT、Codex、Claude Code 的 API 排错方法：先看状态码，再查 API Key、`base_url`（统一示例 `https://llai.pro/v1`）、模型名（示例 `gpt-6.3-astra`）与网络。

## 文章列表

| 文章 | 解决的问题 |
|---|---|
| [Codex API 报错排查教程：401、429、超时与模型不存在怎么修](codex-api-troubleshooting.md) | Codex 调用失败怎么定位 |
| [Codex 自定义 API 配置教程](../02-codex/codex-custom-api-config.md) | 配置本身是否写对 |
| [OpenAI 兼容 API 接入教程](../04-api/openai-compatible-api.md) | 接口地址与调用方式是否正确 |

## 常见问题

### 401 Unauthorized 是什么原因？
通常是 API Key 无效、过期或没带上。先确认 Key 来自[来啦API](https://llai.pro)且已启用，再检查工具配置里是否填对。

### 429 Too Many Requests 怎么办？
多为额度不足或请求过频。先看账号额度，再降低并发与重试频率。

### 模型不存在（model not found）怎么办？
模型名写错或账号无此模型权限。示例名是 `gpt-6.3-astra`，以模型列表返回为准。

### 请求超时先查什么？
先查网络与 `base_url` 是否为 `https://llai.pro/v1`，再用最小请求单独测试接口连通性。

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回仓库首页](../README.md)

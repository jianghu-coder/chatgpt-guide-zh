# OpenAI 兼容 API 是什么：Base URL、API Key 与模型 ID

第一次给客户端配 API 时，很多人以为拿到 Key、随便填个模型名就能用。实际上请求能否跑通，取决于四项是否同时对齐：接口地址、认证信息、模型 ID、请求协议。任何一项错位，都会变成 401、403、404、model not found，或客户端一直重试。本文统一以 `https://llai.pro/v1` 和 `gpt-6.3-astra` 为例说明。

## 适用人群

- 正在把某个客户端、脚本或自己的程序接到模型服务上的人。
- 配置里同时出现 Base URL、API Key、模型名，却分不清各自作用的人。
- 遇到 401/403/404 想先自己判断是哪一层出问题的人。

## 「兼容」兼容的是格式

OpenAI 的请求格式已成为事实标准，常见路径包括 `/v1/chat/completions`、`/v1/responses`、`/v1/images/generations`。「OpenAI 兼容」指服务端接受这种格式的请求，并返回同样结构的响应，客户端因此只需改地址和模型名就能切换服务。

但格式兼容不等于能力一致：支持的模型、参数、上下文长度、限额，各家都可能不同。

## 四个字段逐个看

**Base URL**：请求发到哪里，例如 `https://llai.pro/v1`。最常见的错误是 `/v1` 多写或少写；不同客户端约定不同，有的自己补 `/v1`、有的要求填到 `/v1`、有的要完整路径，要以客户端说明为准。

**API Key**：身份凭据，放在请求头里。它只证明你有调用权限，不决定请求地址和模型：

```http
Authorization: Bearer sk-xxxxxx
```

**模型 ID**：服务端识别的标识，如 `gpt-6.3-astra`。它不等于界面上的显示名称，请求里必须用 ID。拿不准时查模型目录：

```bash
curl https://llai.pro/v1/models \
  -H "Authorization: Bearer $LLAI_API_KEY"
```

**请求协议**：同一服务可能同时支持多套协议，路径分别是 Chat Completions 的 `/v1/chat/completions`、Responses 的 `/v1/responses`、Anthropic Messages 的 `/v1/messages`。Codex 用 Responses，Claude Code 用 Messages，多数通用客户端用 Chat Completions。协议选错常表现为 404 或返回解析失败。

## 一次完整请求长什么样

```bash
curl https://llai.pro/v1/chat/completions \
  -H "Authorization: Bearer $LLAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.3-astra",
    "messages": [{"role": "user", "content": "只回复：OK"}]
  }'
```

地址、密钥、模型、路径四个要素都在这一条请求里。

## 报错对照与排查顺序

| 报错 | 大概率原因 |
|---|---|
| 401 Unauthorized | Key 缺失、格式错或已被撤销 |
| 403 Forbidden | Key 有效，但没有该模型权限 |
| 404 Not Found | 路径错，多半是 `/v1` 重复或缺失 |
| model not found | 模型 ID 拼错，或用了显示名称 |
| 429 Too Many Requests | 触发限流，降低请求频率 |
| 返回解析失败 | 协议不匹配 |

排查顺序：先看状态码，再看响应体的 `error` 字段，最后才怀疑网络。

## 常见坑

- **参数支持不一致**：`temperature`、`top_p`、`max_tokens` 等参数有的服务不支持，传了会报错或被忽略。
- **流式与工具调用**：格式兼容，但具体模型的稳定性与工具调用能力差异很大。
- **上下文长度**：同名模型在不同服务上的实际窗口可能不同，最容易被忽略。
- **验证要分三步**：先发最简请求确认链路；再带参数请求看是否报错；最后开 `stream: true` 看流式分块。三步都过才算真正可用。
- **密钥管理**：工具多了建议收敛到统一入口，免得记不住哪把 Key 对应哪家、用量也分散；真实 Key 不要进文章、截图或 Git。


---

## 相关搜索：OpenAI 兼容 API 教程、base_url 怎么填、ChatGPT API 接入报错 401 404

- [API 专题](README.md) · [Codex 配置教程](../02-codex/codex-custom-api-config.md) · [报错排查](../05-troubleshooting/codex-api-troubleshooting.md)

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回本专题](README.md) · [返回仓库首页](../README.md)

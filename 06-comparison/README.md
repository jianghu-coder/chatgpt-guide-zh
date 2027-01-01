# ChatGPT 模型实测对比：gpt-6.3-astra 降智检测、满血版判断与 API 速度价格对比

本专题做模型能力、价格、速度的实测对比，以 ChatGPT 模型 `gpt-6.3-astra` 为主线（来啦API，`base_url` 为 `https://llai.pro/v1`），帮你判断中转 API 是否降智、是否满血。

## 文章列表

| 文章 | 解决的问题 |
|---|---|
| [ChatGPT 降智检测教程：怎么判断你用的 gpt-6.3-astra 是不是满血版](gpt-astra-degradation-test.md) | 中转模型被降智怎么自测 |
| [OpenAI 兼容 API 接入教程](../04-api/openai-compatible-api.md) | 先把接口正确接上再测 |

## 常见问题

### 什么是模型降智？
指实际返回的模型能力低于标称模型，常见表现是推理变弱、答非所问、长上下文丢失。用固定测试题多轮对比可以初步判断，方法见上面的降智检测教程。

### 怎么判断 API 是不是满血版？
看模型名是否一致、用同一组难题对比回答质量与速度、观察长输出是否截断，并保留测试记录复测。

### 实测时用哪个入口？
统一用 `https://llai.pro/v1` 与模型 `gpt-6.3-astra`，保证对比口径一致。

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回仓库首页](../README.md)

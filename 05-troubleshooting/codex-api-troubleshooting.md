# Codex API 接入排错：换了地址却不出字，先分开测两个接口

给 Codex 换了 API 地址后不回复，第一反应往往是反复改配置、甚至重装。更省时间的做法是先把问题切开：到底是地址与密钥不通，还是模型与协议对不上。两个接口分别测一遍，结论自然就出来了。本文统一用 `https://llai.pro/v1` 与模型 `gpt-6.3-astra` 举例。

## 适用人群

- Codex 已按自定义 API 配置好，但发消息没回复、报错或一直重试的人。
- 不确定问题出在网络、密钥、模型还是客户端配置的人。
- 希望用一条命令验证，而不是靠猜的人。

## 先确认当前生效的配置

排错前先看 Codex 实际读到的配置，而不是你以为写好的那份。`config.toml` 应类似：

```toml
model = "gpt-6.3-astra"
model_provider = "llai"

[model_providers.llai]
name = "llai"
base_url = "https://llai.pro/v1"
env_key = "LLAI_API_KEY"
wire_api = "responses"
```

再确认环境变量在当前终端里真的存在（只看长度或前几位，不要把完整密钥打印到日志或截图里）。改过配置后要完全退出旧的 Codex 与终端，新进程才会读新值。

## 第一步：测模型目录接口

先测最轻量的接口，它只验证地址与密钥：

```bash
curl https://llai.pro/v1/models \
  -H "Authorization: Bearer $LLAI_API_KEY"
```

返回模型列表，说明域名可达、密钥被接受；顺便确认列表里有 `gpt-6.3-astra` 这个 ID。若这里就 401，多半是密钥缺失、复制带空格或已被撤销；若连接超时或 DNS 失败，则是网络层问题，与 Codex 配置无关，先解决连通性。

## 第二步：测 Responses 接口

目录通了，再测 Codex 实际使用的协议端点：

```bash
curl https://llai.pro/v1/responses \
  -H "Authorization: Bearer $LLAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.3-astra",
    "input": "只回复：OK"
  }'
```

能返回文本，说明密钥有该模型权限、协议也对得上。此时 Codex 里仍不出字，问题就锁定在客户端一侧：配置没被读到、环境变量名与 `env_key` 不一致，或旧进程还在用旧配置。

## 按结果对号入座

| 现象 | 结论与处理 |
|---|---|
| `/models` 就 401 | 密钥问题：检查完整性、是否撤销、变量是否传进当前终端 |
| `/models` 通、`/responses` 403 | 密钥没有该模型权限，换有权限的密钥或模型 |
| `/responses` 404 | 路径拼错：`base_url` 只写到 `/v1`，不要重复或多加 `/responses` |
| model not found | 模型 ID 写错，用目录接口返回的 ID，不要用显示名称 |
| 两个接口都通、Codex 不通 | 客户端问题：重启终端与 Codex，核对 `env_key` 名称，跑 `codex doctor` |
| 429 | 触发限流，降低频率或稍后再试 |

## 常见坑

- **只在 Codex 里反复试**：客户端报错信息往往被包装过，分开测接口能拿到原始状态码和 `error` 字段。
- **改完配置不重启**：环境变量与配置文件都只在进程启动时读取。
- **把密钥写进配置文件或仓库**：密钥应只放在环境变量里，展示时用占位符。
- **协议写成 chat**：Codex 需要 `wire_api = "responses"`，写错可能部分能力调不到。
- **忽略元数据警告**：本地缺少模型参数表时的 metadata 警告不影响连通，不必当成故障。

最后用 `codex exec --skip-git-repo-check "请只回复：连接成功"` 做一次端到端确认，能回复即整条链路恢复。


---

## 相关搜索：Codex 报错 401、Codex model not found、ChatGPT API 超时排查教程

- [报错排查专题](README.md) · [Codex 配置教程](../02-codex/codex-custom-api-config.md) · [API 接入教程](../04-api/openai-compatible-api.md)

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回本专题](README.md) · [返回仓库首页](../README.md)

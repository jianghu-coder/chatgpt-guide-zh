# 国内怎么接入 ChatGPT API？Codex 为主线，Cursor 等工具这样配置

很多国内用户不是不想用 ChatGPT，而是卡在第一步：注册、支付、网络、配置，每一步都可能出问题。好消息是，现在不需要折腾复杂环境，用来啦API 的统一入口，就能把最新模型 `gpt-6.3-astra`（ChatGPT 6.3 Astra）接到 Codex 里写代码，也能接到 Cursor、Cherry Studio 等工具里日常使用。这篇以 ChatGPT/Codex 为主线讲清配置，其他工具附带说明。

## 提纲

- 为什么以 ChatGPT/Codex 为主线
- 准备：账号、Key、地址、模型
- Codex 配置（推荐）
- Cursor / Cherry Studio 附带配置
- 常见报错与排查
- 安全与成本建议

## 为什么以 ChatGPT/Codex 为主线

ChatGPT 的对话、推理和编程能力是目前最均衡的，Codex 又能直接在项目里读代码、改文件、跑命令。把这一条线跑通，日常问答、学习、写作和开发基本都覆盖了；其他模型和工具只是同一入口下的补充选项，不必一开始就全配。

## 准备工作

统一三项信息：

```text
Base URL：https://llai.pro/v1
API Key：sk-你的密钥
Model：gpt-6.3-astra
```

在来啦API 控制台「API 密钥」新建 Key，分组选择能调用 ChatGPT 的分组，复制保存。Key 只显示一次，不要发到公开渠道。

## Codex 配置（推荐）

### 方法一：一键导入 CCS

1. 安装 CC Switch。
2. 在控制台「API 密钥」页点「一键导入 CCS」，允许浏览器打开 CC Switch。
3. 确认导入的 ChatGPT/Codex 配置已启用，模型为 `gpt-6.3-astra`。
4. 打开 Codex，在项目目录里发第一条任务测试，例如「解释这个项目的目录结构」。

### 方法二：手动配置

在 Codex / CC Switch 的自定义供应商里填：

- 名称：来啦API
- Base URL：`https://llai.pro/v1`
- API Key：你的 Key
- 模型：`gpt-6.3-astra`

保存后重启 Codex 再测试。地址少写 `/v1` 是最常见的 404 原因。

## Cursor 附带配置

Cursor 里添加自定义模型时，同样填 Base URL `https://llai.pro/v1`、Key 和模型 `gpt-6.3-astra`。如果 Cursor 提示模型不可用，先确认 Key 分组和余额，再检查模型名是否完全一致。

## Cherry Studio 附带配置

在 Cherry Studio 的模型服务里添加 OpenAI 兼容服务，地址填 `https://llai.pro/v1`，填 Key 后添加模型 `gpt-6.3-astra`，即可开始对话。适合先体验 ChatGPT，再迁移到 Codex 写代码。

## 其他工具的通用原则

只要工具支持 OpenAI 兼容接口，配置逻辑都一样：地址、Key、模型三项。少数工具（如 Claude Code）使用 Anthropic 协议，地址规则不同，见本仓库 Claude Code 专题，不要把两种协议的地址混填。

## 常见报错与排查

| 现象 | 常见原因 | 处理 |
| --- | --- | --- |
| 401 | Key 填错或已删除 | 回控制台重新复制/新建 Key |
| 404 | 地址少 `/v1` 或多加路径 | 改为 `https://llai.pro/v1` |
| 模型不存在 | 模型名写错或分组不对 | 使用 `gpt-6.3-astra` 并确认分组 |
| 余额不足 | 账户额度用完 | 充值或换 Key 后重试 |
| 超时 | 网络波动或任务太长 | 先用短问题测试通路 |

排查顺序：先短问题测通路，再查地址、Key、模型、分组、余额，不要一上来就重装工具。

## 安全与成本建议

- Key 不要写进代码仓库、截图或公开文档。
- 不同工具用不同 Key，出问题好定位、好撤销。
- 长任务先让 ChatGPT 列计划，确认后再执行，省 token 也更可控。
- 定期在控制台看用量，避免异常消耗。

## 小结

国内接入 ChatGPT 的关键不是装多少工具，而是先把 Codex 这条主线跑通：`https://llai.pro/v1` + Key + `gpt-6.3-astra`。跑通后，Cursor、Cherry Studio 等工具都是同样的三项配置，照着填即可。


---

## 相关搜索：国内使用 ChatGPT、Codex 配置教程、Cursor 接入 ChatGPT API

- [ChatGPT 入门专题](README.md) · [Codex 自定义 API 配置](../02-codex/codex-custom-api-config.md) · [API 报错排查](../05-troubleshooting/codex-api-troubleshooting.md)

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回本专题](README.md) · [返回仓库首页](../README.md)

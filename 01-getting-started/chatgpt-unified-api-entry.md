# 国内怎么接入 ChatGPT？把 Codex、对话和 AI 生图统一到一个 API 入口

以前我用 AI 工具是这样的：写代码开一个工具，聊天开一个网页，做图再换一个平台，每个都要单独注册、单独充值、单独配 Key。后来我把常用工具统一到一个 API 入口，主线只用 ChatGPT/Codex，其他能力按需附带，管理起来简单很多。这篇分享这套配置思路。

## 提纲

- 为什么统一入口、以 ChatGPT 为主线
- 一套信息走天下：地址、Key、模型
- 主线场景：Codex 写代码 + ChatGPT 对话
- 附带场景：AI 生图与其他工具
- 成本与安全建议
- 适合谁、不适合谁

## 为什么统一入口

统一入口解决的是管理问题：一把 Key（或按工具分几把）、一个地址、一份账单。主线选 ChatGPT 是因为它的对话、推理、编程和生态最均衡，最新模型 `gpt-6.3-astra`（ChatGPT 6.3 Astra）能覆盖绝大多数日常任务；生图等能力在同一入口下按需调用，不必再维护多个平台账号。

## 一套信息

来啦API 统一入口：

```text
Base URL：https://llai.pro/v1
API Key：sk-你的密钥
ChatGPT 模型：gpt-6.3-astra
```

在控制台新建 Key 时按用途选分组。建议至少分两把：一把给 Codex 编程用，一把给对话/生图用，方便看用量和撤销。

## 主线场景一：Codex 写代码

1. 安装 CC Switch，在控制台「API 密钥」页点「一键导入 CCS」。
2. 确认 Codex 配置启用，模型 `gpt-6.3-astra`。
3. 在项目目录打开 Codex，让它读代码、改文件、跑测试。

手动配置时填 Base URL `https://llai.pro/v1`、Key、模型三项即可。

## 主线场景二：ChatGPT 对话与学习

Cherry Studio、Cursor 等支持 OpenAI 兼容接口的工具，填同样的地址、Key 和 `gpt-6.3-astra`。日常问答、写作、翻译、分析都走这一条线，不用再切换账号。

## 附带场景：AI 生图

生图走同一入口的图像接口，模型按控制台显示选择最新生图模型，提示词可以参考本仓库「生图提示词」专题的中英文模板。先用中文提示词验证构图，再用英文版微调细节；尺寸按用途选，竖图海报、方图头像、横图配图分别设置。

## 附带场景：其他工具与模型

Claude Code 等 Anthropic 协议工具也能接入同一平台，但地址规则与 ChatGPT 不同（见 Claude Code 专题），不要混填。把它们当作补充：主线任务用 ChatGPT/Codex，特殊场景再切其他工具。

## 成本与安全建议

- 先小额测试，确认工具和模型都跑通再长期使用。
- 按工具分 Key，定期看用量，异常及时撤销。
- Key 不进代码仓库、不发公开群、不出现在截图里。
- 长任务先让 ChatGPT 给计划，确认后再执行，避免无效消耗。

## 适合谁

适合同时用对话、编程、生图，又不想维护多个平台的人；也适合团队统一入口、统一结算。只偶尔聊几句的用户，用任意一个客户端填好三项信息就够了，不必全套配置。

## 小结

统一入口的核心就一句话：以 ChatGPT/Codex 为主线，`https://llai.pro/v1` 一个地址、Key 一把、模型 `gpt-6.3-astra`，对话、编程、生图都在同一套体系里。先跑通主线，再按需加附带场景，是最省事的顺序。


---

## 相关搜索：ChatGPT API 中转、一个 API 接入 Codex 和生图、OpenAI 兼容接口教程

- [ChatGPT 入门专题](README.md) · [OpenAI 兼容 API 接入](../04-api/openai-compatible-api.md) · [AI 生图提示词](../07-image-prompts/README.md)

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回本专题](README.md) · [返回仓库首页](../README.md)

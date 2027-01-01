# 先跑通 ChatGPT/Codex，再一键导入 Claude Code：国内最省事的 CCS 配置法

很多新手用 AI 改代码，卡住的不是模型，而是配置：环境变量、配置文件、地址写错一位就全线报错。我的建议是顺序别反——先把 ChatGPT/Codex 这条主线跑通（最新模型 `gpt-6.3-astra`），确认 Key 和入口没问题，再用 CC Switch（CCS）一键导入 Claude Code 作为补充工具。这样排查时能分清是账号问题还是工具问题。

## 提纲

- 为什么先 ChatGPT/Codex、后 Claude Code
- 准备：来啦API Key 与 CC Switch
- 第一步：跑通 Codex 主线
- 第二步：一键导入 Claude Code
- 第一次改代码测试
- 常见坑与排查

## 为什么这个顺序

ChatGPT/Codex 是目前生态最成熟、文档最全的一条线，`gpt-6.3-astra` 对话、推理、编程都均衡。先跑通它，等于先验证了账号、余额、Key 分组都正常；之后导入 Claude Code 时若报错，基本就是协议地址的问题，范围一下缩小。反过来一上来就配 Claude Code，地址多写 `/v1` 就 404，新手很难定位。

## 准备工作

1. 来啦API 账号，在控制台「API 密钥」新建 Key，按用途选分组。
2. 安装 CC Switch（CCS），它负责管理各工具的供应商配置。
3. 安装 Codex；需要时再装 Claude Code。

主线配置信息：

```text
Base URL：https://llai.pro/v1
API Key：sk-你的密钥
Model：gpt-6.3-astra
```

## 第一步：跑通 Codex 主线

在控制台「API 密钥」页点「一键导入 CCS」，浏览器拉起 CC Switch 后确认导入，并启用 ChatGPT/Codex 配置。打开 Codex 发一句短任务：

```text
请解释当前目录的项目结构。
```

能正常回复、能读文件，说明主线通了。手动配置时注意地址带 `/v1`：`https://llai.pro/v1`。

## 第二步：一键导入 Claude Code

1. 在 CC Switch 中切换到 Claude Code 页签。
2. 同样从控制台一键导入，或在 CCS 中新增供应商，填入来啦API 的 Key。
3. **关键区别**：Claude Code 走 Anthropic 协议，地址填根域名 `https://llai.pro`，**不要加 `/v1`**，加了会 404。这与 ChatGPT/Codex 的 `https://llai.pro/v1` 是两套规则，不要混填。
4. 模型按控制台显示选择最新可用模型，保存并启用。
5. 重启终端，运行 `claude` 进入交互界面测试。

## 第一次改代码测试

在任意小项目目录里，先让工具做只读任务：解释某个文件、找出潜在 bug；确认无误后再让它改代码，并要求它说明改了什么。无论 Codex 还是 Claude Code，都建议先看 diff 再接受修改。

## 常见坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| Codex 404 | 地址少 `/v1` | 改为 `https://llai.pro/v1` |
| Claude Code 404 | 地址多了 `/v1` | 改为 `https://llai.pro` |
| 401 | Key 错误 | 回控制台重新复制 |
| 导入没反应 | 浏览器拦截拉起 CCS | 允许打开 CC Switch 后重试 |
| 改了配置不生效 | 工具未重启 | 重启终端/工具再测 |

## 小结

顺序记住：先 ChatGPT/Codex 主线（`https://llai.pro/v1` + `gpt-6.3-astra`），再一键导入 Claude Code（根域名、不加 `/v1`）。用 CCS 统一管理配置，新手也能稳定用 AI 改代码，少走弯路。


---

## 相关搜索：Claude Code 配置教程、CC Switch 一键导入、Claude Code 404 报错

- [Claude Code 专题](README.md) · [Codex 配置教程](../02-codex/codex-custom-api-config.md) · [报错排查](../05-troubleshooting/codex-api-troubleshooting.md)

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回本专题](README.md) · [返回仓库首页](../README.md)

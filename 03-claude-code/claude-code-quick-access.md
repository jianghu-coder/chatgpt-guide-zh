# ChatGPT 主线之外，快速接入 Claude Code 新手教程

如果你已经用 ChatGPT/Codex（最新模型 `gpt-6.3-astra`，地址 `https://llai.pro/v1`）跑通了日常对话和编程，想再加一个 Claude Code 作为补充工具，这篇就是最短路径。Claude Code 适合在终端里读项目、改代码、跑命令；它和 ChatGPT 共用同一个来啦API 账号与 Key 体系，只是协议地址规则不同，搞清这一点就不会踩坑。

## 提纲

- 前提：先确认 ChatGPT 主线正常
- 准备 Key 与工具
- 方法一：一键导入 CCS
- 方法二：手动配置环境变量
- 验证与第一次任务
- 常见报错

## 前提：先确认主线正常

先用 Codex 或任意 ChatGPT 客户端发一条短消息，确认 `gpt-6.3-astra` 能正常回复。这一步能排除账号、余额、Key 分组问题，之后 Claude Code 若报错，基本只剩地址协议问题。

## 准备工作

- 来啦API 账号与一把可用的 Key（控制台「API 密钥」新建）。
- 已安装 Claude Code；推荐同时装 CC Switch 管理配置。
- 一个可以测试的小项目目录。

## 方法一：一键导入 CCS（推荐）

1. 在控制台「API 密钥」页点「一键导入 CCS」。
2. 在 CC Switch 中选择 Claude Code 页签，确认导入的供应商已启用。
3. 检查地址：Claude Code 用根域名 `https://llai.pro`，不要加 `/v1`。
4. 模型按控制台显示选最新可用模型，保存。
5. 重启终端，运行 `claude` 测试。

## 方法二：手动配置

不用 CCS 时，设置环境变量（以 macOS/Linux 为例）：

```bash
export ANTHROPIC_BASE_URL="https://llai.pro"
export ANTHROPIC_AUTH_TOKEN="sk-你的密钥"
claude
```

Windows PowerShell：

```powershell
$env:ANTHROPIC_BASE_URL="https://llai.pro"
$env:ANTHROPIC_AUTH_TOKEN="sk-你的密钥"
claude
```

再次强调：这里是 `https://llai.pro`（无 `/v1`）；而 ChatGPT/Codex 是 `https://llai.pro/v1`（带 `/v1`）。两套协议、两个地址，是新手最容易混淆的地方。

## 验证与第一次任务

进入 Claude Code 后先发：

```text
你好，请用一句话介绍你自己，并说明当前目录有哪些文件。
```

正常回复后，再给一个只读任务：解释某个文件的作用。确认它读得对，再让它改代码，并要求展示修改说明，自己看过 diff 再接受。

## 常见报错

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 404 | 地址加了 `/v1` | 改为 `https://llai.pro` |
| 401 | Key 错或分组不对 | 回控制台核对 Key 与分组 |
| 模型不可用 | 模型名与控制台不一致 | 按控制台显示填写 |
| 配置不生效 | 终端未重启 | 新开终端再运行 `claude` |
| 超时 | 网络波动 | 先短问题测试，再上长任务 |

## 使用建议

- 主线任务继续用 ChatGPT/Codex，Claude Code 作补充对照，哪个顺手用哪个。
- 不同工具分开用 Key，方便统计与撤销。
- 让 AI 改代码前先提交或备份，改后看 diff、跑测试。

## 小结

快速接入就三步：确认 ChatGPT 主线正常 → 一键导入或手动填根域名 `https://llai.pro` + Key → 运行 `claude` 验证。记住与 Codex 的地址区别，基本一次跑通。


---

## 相关搜索：Claude Code 新手教程、Claude Code 国内配置、ANTHROPIC_BASE_URL 怎么填

- [Claude Code 专题](README.md) · [CCS 一键导入](claude-code-ccs-one-click-import.md) · [ChatGPT 入门](../01-getting-started/README.md)

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回本专题](README.md) · [返回仓库首页](../README.md)

# Skills、Plugins 与 MCP：三个扩展机制怎么分工

用 Codex 一段时间后，会同时遇到三个词：Skills、MCP、Plugins。它们常被混在一起讲，其实解决的是三层不同的问题。分不清，就容易出现「想让 AI 按固定流程办事，却去装了个 MCP」这类错配。本文从轻到重拆开说明，并给出选择方法。

## 适用人群

- 已经在用 Codex，想扩展它的工作方式或外部能力的人。
- 听说过 Skills / MCP / Plugins，但不知道该先学哪个的人。
- 需要把一套工作流分享给团队、跨项目复用的人。

## 一张表先分清

| 名称 | 解决什么 | 典型形态 |
|---|---|---|
| Skills | AI 应该怎么做一类事 | 一段结构化的指令与流程 |
| MCP | AI 能接触什么外部能力 | 一个本地或远程运行的服务 |
| Plugins | 上面两样如何安装与分发 | 一个可安装的能力包 |

一句话记忆：Skills 教方法，MCP 给能力，Plugins 管分发。

## Skills：把流程固化下来

Skill 本质上是结构化的指令：遇到这类任务按哪几步走、注意哪些坑。它不增加外部能力，AI 还是那个 AI，只是拿到一份作业指导书。例如调试类 Skill 会写清：先复现、看完整报错、定位到具体行、给出修复、列排查清单。

值得写 Skill 的情况：同类任务反复出现、每次都要重新解释；任务有明确易踩的坑；希望团队按同一方式处理。它与提示词的区别在于：提示词是一次性的，Skill 写一次后长期可用。

## MCP：给 AI 接上外部世界

MCP 是运行在 AI 之外的服务，提供读文件、查数据库、搜网页、调 API 等具体工具。用 Codex 自带子命令管理：

```bash
codex mcp list
codex mcp add 名字 -- 启动命令
codex mcp get 名字
```

配置完成后，该服务提供的工具会出现在 AI 的可调用清单里。关键区别是：MCP 真的能做事，Skill 只是告诉它该怎么做。

## Plugins：把能力打包分发

Plugin 是可安装的包，里面可以同时包含 Skill、命令、配置，甚至 MCP 的声明。管理命令包括：

```bash
codex plugin list
codex plugin add 插件名
codex plugin marketplace
codex plugin remove 插件名
```

为什么需要这一层？一个完整能力往往同时包含「怎么做」和「用什么做」，拆开让用户分别安装体验太碎，打成一个包一次装完。尚未配置市场源时，`codex plugin list` 为空是正常初始状态，不是故障。

## 怎么选：三个判断

1. **行为还是能力**：按格式输出、按步骤排查、遵守规范，是行为，用 Skill；查实时数据、操作外部系统，是能力，用 MCP。
2. **一次性还是长期**：一次性任务直接写提示词最快；反复使用的才值得固化。
3. **自己用还是多人共享**：自己用写在项目里即可；要给团队或跨项目复用，再打包成 Plugin。

## 常见坑

- **把流程写成 MCP**：为了让 AI 按步骤做事去写服务，杀鸡用牛刀，还多一个进程要维护。
- **把能力当 Skill 写**：在 Skill 里写「请访问网址查资料」，但 AI 没有联网能力，写了也做不到，这类事必须靠 MCP。
- **装 Plugin 不看内容**：Plugin 可能带 MCP，意味着可能引入文件或网络访问。安装前看说明，装完用 `codex mcp list` 确认有没有多出服务。
- **风险分级**：Skill 只影响行为；MCP 直接带来外部能力，装前看它要什么凭据；Plugin 两者都可能带，只从可信源安装。

最后提醒：扩展机制与「用哪个模型」是两回事。模型配置仍是常规写法，例如 `base_url = "https://llai.pro/v1"`、模型 `gpt-6.3-astra`，密钥通过环境变量传入，不要写进文章或仓库。


---

## 相关搜索：Skills Plugins MCP 区别、Codex Skills 配置教程、Claude Code MCP 接入

- [Skills 专题](README.md) · [MCP 专题](../08-mcp/README.md) · [Plugins 专题](../10-plugins/README.md)

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回本专题](README.md) · [返回仓库首页](../README.md)

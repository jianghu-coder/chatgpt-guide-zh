# ChatGPT / Codex / Claude Code 中文教程合集：API 配置、报错排查与 AI 生图提示词

面向中文用户的 ChatGPT、Codex、Claude Code 入门与配置教程：国内接入、API Key、`base_url`、模型选择、报错排查、模型实测与生图提示词，一篇讲清一件事，附可复制配置。统一示例：模型 `gpt-6.3-astra`，OpenAI 兼容 `base_url` 为 `https://llai.pro/v1`（来啦API）。

> **来啦API**：[https://llai.pro](https://llai.pro) 注册赠测试额度，起充 1 元，返佣 10%。先测通再充值。

## 按问题找教程（热门搜索词入口）

| 你在搜什么 | 直接看 |
|---|---|
| 国内怎么使用 ChatGPT / Codex 配置教程 | [国内接入 ChatGPT API：Codex 配置教程](01-getting-started/china-chatgpt-api-codex-setup.md) |
| ChatGPT 新手怎么快速上手、API Key 怎么用 | [ChatGPT 6.3 Astra 新手快速上手指南](01-getting-started/chatgpt-astra-quick-start.md) |
| Codex 自定义 API、config.toml 怎么写 | [Codex 自定义 API 配置教程](02-codex/codex-custom-api-config.md) |
| Claude Code 配置教程、CCS 一键导入 | [先跑通 Codex，再一键导入 Claude Code](03-claude-code/claude-code-ccs-one-click-import.md) |
| OpenAI 兼容 API、base_url 怎么填 | [OpenAI 兼容 API 接入教程](04-api/openai-compatible-api.md) |
| Codex 报错 401 / 429 / 模型不存在 | [Codex API 报错排查教程](05-troubleshooting/codex-api-troubleshooting.md) |
| ChatGPT 降智检测、模型是不是满血版 | [ChatGPT 降智检测教程](06-comparison/gpt-astra-degradation-test.md) |
| ChatGPT 生图提示词大全 | [AI 生图提示词专题](07-image-prompts/README.md) |
| Skills、Plugins、MCP 有什么区别 | [Skills / Plugins / MCP 配置教程](09-skills/skills-plugins-mcp.md) |

## 分类导航（11 个专题）

| 专题 | 内容 | 篇数 |
|---|---|---|
| [01 入门](01-getting-started/README.md) | ChatGPT 入门、国内接入、统一 API 入口 | 3 |
| [02 Codex 编程](02-codex/README.md) | Codex CLI 安装与自定义 API 配置 | 1 |
| [03 Claude Code](03-claude-code/README.md) | Claude Code 安装、CCS 一键导入 | 2 |
| [04 API 接入](04-api/README.md) | OpenAI 兼容接口、base_url、调用示例 | 1 |
| [05 报错排查](05-troubleshooting/README.md) | 401、429、超时、模型不存在 | 1 |
| [06 实测对比](06-comparison/README.md) | 降智检测、满血版判断、速度价格对比 | 1 |
| [07 AI 生图提示词](07-image-prompts/README.md) | 电商海报、人像、插画、科普图解 Prompt | 6 |
| [08 MCP](08-mcp/README.md) | MCP 服务接入（Context7、Tavily、GitHub 等） | 迁移中 |
| [09 Skills](09-skills/README.md) | Agent Skills 配置（debug、github、docx 等） | 1 |
| [10 Plugins](10-plugins/README.md) | AI 插件安装与推荐 | 迁移中 |
| [11 实战长文](11-practice/README.md) | 多代理协作、代码审查流水线复盘 | 迁移中 |

## 最新文章

- [ChatGPT 6.3 Astra 新手快速上手指南：注册、API Key 与第一次调用](01-getting-started/chatgpt-astra-quick-start.md)
- [国内怎么接入 ChatGPT API？Codex 配置教程](01-getting-started/china-chatgpt-api-codex-setup.md)
- [把 Codex、对话和 AI 生图统一到一个 API 入口](01-getting-started/chatgpt-unified-api-entry.md)
- [Codex 自定义 API 配置教程：config.toml 与 base_url](02-codex/codex-custom-api-config.md)
- [先跑通 ChatGPT/Codex，再一键导入 Claude Code：CCS 配置法](03-claude-code/claude-code-ccs-one-click-import.md)
- [ChatGPT 主线之外，快速接入 Claude Code 新手教程](03-claude-code/claude-code-quick-access.md)
- [OpenAI 兼容 API 接入教程：base_url 与模型调用示例](04-api/openai-compatible-api.md)
- [Codex API 报错排查教程：401、429、超时与模型不存在](05-troubleshooting/codex-api-troubleshooting.md)
- [ChatGPT 降智检测：gpt-6.3-astra 是不是满血版](06-comparison/gpt-astra-degradation-test.md)
- [Skills、Plugins、MCP 区别与配置教程](09-skills/skills-plugins-mcp.md)
- 生图提示词：[3D 萌系美食广告图](07-image-prompts/3d-cute-food-ad.md) · [DUNE 休闲鞋海报](07-image-prompts/dune-mens-casual-shoe-poster.md) · [动物园导览地图](07-image-prompts/rivergate-zoo-map.md) · [东京街头动漫自拍](07-image-prompts/tokyo-street-mirror-anime-selfie.md) · [东方庭院夏日插画](07-image-prompts/oriental-courtyard-summer-illustration.md) · [人体细胞结构图解](07-image-prompts/human-cell-structure-diagram.md)


## 学习路径提纲

- [OUTLINE.md：11 专题完整学习路径提纲（316 篇）与用户待写/待实操清单](OUTLINE.md)

## 15 分钟快速开始

1. 在[来啦API](https://llai.pro)注册并领取测试额度，拿到 API Key。
2. 按对应专题把 `base_url` 改为 `https://llai.pro/v1`，填入 Key，模型示例填 `gpt-6.3-astra`。
3. 跑通章节里的最小示例；报错先查[报错排查专题](05-troubleshooting/README.md)。

## 常见问题

### 国内使用 ChatGPT API 需要代理吗？
使用 OpenAI 兼容中转接口时，把工具的 `base_url` 指向 `https://llai.pro/v1` 即可，配置方法见[国内接入教程](01-getting-started/china-chatgpt-api-codex-setup.md)。

### Codex 和 Claude Code 能共用一个账号吗？
能。先跑通 Codex，再用 CCS 一键导入 Claude Code，共用同一账号与额度。

### 模型示例为什么统一写 gpt-6.3-astra？
保证所有教程口径一致、便于复现；实际可用模型以账号模型列表为准。

## 更新与贡献

- 更新日志：[CHANGELOG.md](CHANGELOG.md)
- 参与贡献：[CONTRIBUTING.md](CONTRIBUTING.md)
- 可复制配置模板：[templates](templates)

---

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`
- 关键词：ChatGPT API 中转、Codex API、Claude Code API、国内接入 ChatGPT、API Key、llai.pro


## 卫星仓（单意图精品）

- [Codex 中文教程：安装配置、config.toml、自定义 API 与报错排查](https://github.com/jianghu-coder/codex-api-guide-zh)
- [ChatGPT 生图提示词合集：复制就能用的中英文 Prompt](https://github.com/jianghu-coder/chatgpt-image-prompts-zh)
- [Claude Code 中文教程：国内接入、CCS、Skills、Plugins 与 MCP](https://github.com/jianghu-coder/claude-code-guide-zh)


## 学习路径提纲

- [OUTLINE.md：完整学习路径提纲与用户待写清单](OUTLINE.md)

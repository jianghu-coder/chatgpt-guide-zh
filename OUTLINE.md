# chatgpt-guide-zh 完整学习路径提纲（OUTLINE）

> 模型口径：`gpt-6.3-astra`；API 地址：`llai.pro/v1`（base_url 填 `https://llai.pro/v1`）。本提纲先把全部要写的篇目一次列完：缺失篇目逐篇给长尾标题、一句话提纲、待补内容/截图清单，后续按状态逐篇迁移或新写。
> 路径设计参考（只学结构、不抄内容）：OpenAI/ChatGPT 官方文档「快速入门→基础概念→功能→配置→开发者→安全」、Claude Code 官方文档「安装配置→工作流→Skills/Plugins/MCP/Hooks 扩展→排错」、头部中文教程仓「路线图分阶段+每篇可复制命令/配置+报错索引」的组织方式。
> 状态：✅已发布｜🔄待迁移（源编号：csdn=CSDN推广55篇、接入=教程/接入教程57工具、生图=ai生图提示词52主题、推广=推广专题108选题，均出自私有素材仓 sub2_doc，本仓不改该仓）｜✍️待新写｜📸待实操截图（有源稿但须补真实界面截图后发布）。
> 本仓共 **316 篇**：✅已发布 20｜🔄待迁移 155｜✍️待新写 34｜📸待实操截图 107。卫星仓分工：codex-api-guide-zh（Codex 深挖）、chatgpt-image-prompts-zh（生图深挖）、claude-code-guide-zh（Claude Code 深挖），标题角度与本仓错开、不重复。

## 01 入门与国内接入（10篇：入门→配置→进阶→排错）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|1.1|ChatGPT 新手入门教程：国内怎么用 gpt-6.3-astra（小白版）|✅已发布|已发布，维护更新模型口径|
|1.2|ChatGPT 国内接入完整教程：注册、充值、API Key 一次讲清|✅已发布|已发布|
|1.3|一个 API Key 同时用 ChatGPT、Codex、Claude Code 怎么配置|✅已发布|已发布，统一入口总纲|
|1.4|[AI 编程新手入门：Codex 和 Claude Code 到底先学哪个](01-getting-started/1-4-ai-codex-claude-code.md)|🔄待迁移-csdn26|选型决策树+第一条命令；待补：两工具首屏对比图|
|1.5|[什么是 API、API Key、base_url：新手 5 分钟看懂概念](01-getting-started/1-5-api-api-key-base-url-5.md)|🔄待迁移-csdn35|概念图解+llai.pro/v1 填法；待补：概念关系图|
|1.6|[ChatGPT 国内直连接入教程：不用魔法也能用 gpt-6.3-astra](01-getting-started/1-6-chatgpt-gpt-6-3-astra.md)|🔄待迁移-csdn37|直连原理与步骤；待补：连通性自测结果截图|
|1.7|[Codex、Claude Code、ChatGPT 统一 API 入口配置指南](01-getting-started/1-7-codex-claude-code-chatgpt-api.md)|🔄待迁移-csdn38|三端共用 Key 的配置矩阵；待补：三端配置表|
|1.8|[LexAPI 一个 Key 接入 Codex/Claude Code/OpenAI 兼容工具](01-getting-started/1-8-lexapi-key-codex-claude-code-openai.md)|🔄待迁移-csdn43b|统一入口迁移改写；待补：与来啦API 口径对齐说明|
|1.9|[新手选工具决策树：聊天、生图、写代码分别用哪个入口](01-getting-started/1-9-article.md)|✍️待新写|按场景分流到 11 专题；待补：决策树图（可原创）|
|1.10|[API Key 安全与账号防封：Key 泄露、额度被盗怎么处理](01-getting-started/1-10-api-key-key.md)|✍️待新写|Key 保管/轮换/额度告警；待补：控制台 Key 管理截图|

## 02 Codex 专题（22篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|2.1|Codex 安装配置教程：config.toml 自定义 API 与 base_url|✅已发布|已发布|
|2.2|[Codex 国内接入保姆级教程：从安装到第一条指令](02-codex/2-2-codex.md)|🔄待迁移-csdn01|全流程迁移；待补：安装成功截图|
|2.3|[Codex config.toml 配置详解：model、base_url、wire_api 怎么填](02-codex/2-3-codex-config-toml-model-base-url.md)|🔄待迁移-csdn03|逐字段解释；待补：可复制模板|
|2.4|[Codex 桌面版 vs CLI 版怎么选：功能与适用场景对比](02-codex/2-4-codex-vs-cli.md)|🔄待迁移-csdn04|双版本对比；待补：界面对比图|
|2.5|[Codex 接入 gpt-6.3-astra 实测：速度、效果、成本记录](02-codex/2-5-codex-gpt-6-3-astra.md)|🔄待迁移-csdn06|实测数据迁移；待补：最新实测截图|
|2.6|[Codex 自定义 API 教程：换 base_url 不报错的正确姿势](02-codex/2-6-codex-api-base-url.md)|🔄待迁移-csdn08|自定义 provider 写法；待补：配置片段|
|2.7|[Codex 常用命令大全：/init、/model、/compact 用法](02-codex/2-7-codex-init-model-compact.md)|🔄待迁移-csdn09|命令速查表；待补：命令执行截图|
|2.8|[Codex AGENTS.md 写法：让 AI 按你的项目规范写代码](02-codex/2-8-codex-agents-md-ai.md)|🔄待迁移-csdn11|模板+示例；待补：真实项目 AGENTS.md|
|2.9|[Codex 权限与沙箱模式：approval、sandbox 怎么设置才安全](02-codex/2-9-codex-approval-sandbox.md)|🔄待迁移-csdn12|权限分级讲解；待补：权限弹窗截图|
|2.10|[Codex 上下文管理：上下文满了、变笨了怎么办](02-codex/2-10-codex.md)|🔄待迁移-csdn13|压缩/新会话策略；待补：上下文占用截图|
|2.11|[Codex 模型选择指南：gpt-6.3-astra 适合什么任务](02-codex/2-11-codex-gpt-6-3-astra.md)|🔄待迁移-csdn16|按任务选模型；待补：模型列表截图|
|2.12|[Codex 多 Agent 并行：子代理分工写代码教程](02-codex/2-12-codex-agent.md)|🔄待迁移-csdn17|并行任务拆分；待补：子代理运行截图|
|2.13|[Codex 代码审查工作流：让 AI 先 review 再提交](02-codex/2-13-codex-ai-review.md)|🔄待迁移-csdn18|review 提示词与流程；待补：review 输出截图|
|2.14|[Codex 接入已有项目：老项目如何让 AI 快速上手](02-codex/2-14-codex-ai.md)|🔄待迁移-csdn21|项目摸底流程；待补：目录分析截图|
|2.15|[Codex 写测试与修 Bug 实战：从报错到绿灯](02-codex/2-15-codex-bug.md)|🔄待迁移-csdn22|红绿循环实战；待补：测试通过截图|
|2.16|[Codex 额度与计费：Token 怎么算、怎么省额度](02-codex/2-16-codex-token.md)|🔄待迁移-csdn28|计费口径与省钱技巧；待补：用量面板截图|
|2.17|[Codex CLI 接入 llai.pro/v1 配置教程（终端版）](02-codex/2-17-codex-cli-llai-pro-v1.md)|📸待实操截图-接入01|安装→填 Key→验证；待补：终端全流程截图|
|2.18|[Codex 桌面版接入 llai.pro/v1 配置教程（图形版）](02-codex/2-18-codex-llai-pro-v1.md)|📸待实操截图-接入02|设置页填 base_url；待补：设置页/模型列表截图|
|2.19|[VS Code 里用 Codex：插件安装与 API 配置](02-codex/2-19-vs-code-codex-api.md)|📸待实操截图-接入04|插件配置迁移；待补：插件设置截图|
|2.20|[Codex 提示词写法：任务描述模板（目标/约束/验收）](02-codex/2-20-codex.md)|✍️待新写|可复制模板库；待补：好坏提示词对照例|
|2.21|[Codex 与 Git 工作流：分支、提交、PR 自动化](02-codex/2-21-codex-git-pr.md)|✍️待新写|git 协作流程；待补：PR 页面截图|
|2.22|[Codex 升级与版本迁移：配置不兼容怎么办](02-codex/2-22-codex.md)|✍️待新写|升级检查清单；待补：版本号截图|

## 03 Claude Code 专题（11篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|3.1|Claude Code 国内接入教程：CCS/CC Switch 一键导入|✅已发布|已发布|
|3.2|Claude Code Skills、Plugins、MCP 区别与配置总览|✅已发布|已发布|
|3.3|[Claude Code 安装配置保姆级教程：从零到第一条指令](03-claude-code/3-3-claude-code.md)|🔄待迁移-csdn23|全流程迁移；待补：安装截图|
|3.4|[Claude Code CLAUDE.md 写法：项目记忆与规范模板](03-claude-code/3-4-claude-code-claude-md.md)|🔄待迁移-csdn24|模板迁移；待补：真实 CLAUDE.md|
|3.5|[Claude Code 常用命令与快捷键速查表](03-claude-code/3-5-claude-code.md)|🔄待迁移-csdn25|命令速查；待补：/help 截图|
|3.6|[Claude Code CLI 接入 llai.pro/v1 配置教程](03-claude-code/3-6-claude-code-cli-llai-pro-v1.md)|📸待实操截图-接入03|环境变量/配置文件填法；待补：终端验证截图|
|3.7|[CC Switch 切换 Claude Code/Codex 供应商教程](03-claude-code/3-7-cc-switch-claude-code-codex.md)|📸待实操截图-接入49|一键导入与切换；待补：CC Switch 界面截图|
|3.8|[Claude Code 权限模式与 Hooks 入门：自动格式化/检查](03-claude-code/3-8-claude-code-hooks.md)|✍️待新写|hooks 配置示例；待补：hooks 执行截图|
|3.9|[Claude Code Subagents 子代理：分工与并行教程](03-claude-code/3-9-claude-code-subagents.md)|✍️待新写|子代理定义模板；待补：并行运行截图|
|3.10|[Claude Code 上下文与费用优化：/compact 与模型切换](03-claude-code/3-10-claude-code-compact.md)|✍️待新写|省额度策略；待补：用量截图|
|3.11|[Claude Code 常见报错速查：登录、模型、网络问题](03-claude-code/3-11-claude-code.md)|✍️待新写|报错索引页，链 05 专题；待补：报错原文截图|

## 04 API 接入与第三方工具（60篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|4.1|OpenAI 兼容 API 接入教程：base_url llai.pro/v1 通用填法|✅已发布|已发布|
|4.2|[第三方工具接入 gpt-6.3-astra 总览：57 个工具怎么选](04-api/4-2-gpt-6-3-astra-57.md)|🔄待迁移-csdn19|工具分类导航；待补：分类表|
|4.3|[API 接入避坑：base_url 多写 /v1、Key 填错等常见错误](04-api/4-3-api-base-url-v1-key.md)|🔄待迁移-csdn20|避坑清单；待补：错误对照表|
|4.4|[Python/Node 调用 gpt-6.3-astra：OpenAI SDK 代码示例](04-api/4-4-python-node-gpt-6-3-astra.md)|🔄待迁移-csdn34|双语言示例；待补：可运行代码|
|4.5|[API 额度、限流与并发：429 怎么预防和处理](04-api/4-5-api-429.md)|🔄待迁移-csdn39|限流策略；待补：429 截图|
|4.6|[DeepSeek Harness 接入 gpt-6.3-astra 配置教程](04-api/4-6-deepseek-harness-gpt-6-3-astra.md)|📸待实操截图-接入05|填 Key/base_url/模型→验证；待补：设置页+成功回复截图|
|4.7|[Trae 接入 gpt-6.3-astra 配置教程：自定义模型怎么填](04-api/4-7-trae-gpt-6-3-astra.md)|📸待实操截图-接入06|同上；待补：模型设置截图|
|4.8|[VS Code 接入 gpt-6.3-astra 配置教程（llai.pro/v1）](04-api/4-8-vs-code-gpt-6-3-astra.md)|📸待实操截图-接入07|同上；待补：扩展设置截图|
|4.9|[Cursor 接入 gpt-6.3-astra 配置教程：Override OpenAI Base URL](04-api/4-9-cursor-gpt-6-3-astra-override.md)|📸待实操截图-接入08|同上；待补：Cursor Models 页截图|
|4.10|[IntelliJ IDEA 接入 gpt-6.3-astra 配置教程](04-api/4-10-intellij-idea-gpt-6-3-astra.md)|📸待实操截图-接入09|同上；待补：AI Assistant 设置截图|
|4.11|[PyCharm 接入 gpt-6.3-astra 配置教程](04-api/4-11-pycharm-gpt-6-3-astra.md)|📸待实操截图-接入10|同上；待补：设置页截图|
|4.12|[Qoder 接入 gpt-6.3-astra 配置教程](04-api/4-12-qoder-gpt-6-3-astra.md)|📸待实操截图-接入11|同上；待补：设置页截图|
|4.13|[CodeBuddy IDE 接入 gpt-6.3-astra 配置教程](04-api/4-13-codebuddy-ide-gpt-6-3-astra.md)|📸待实操截图-接入12|同上；待补：设置页截图|
|4.14|[WebStorm 接入 gpt-6.3-astra 配置教程](04-api/4-14-webstorm-gpt-6-3-astra.md)|📸待实操截图-接入13|同上；待补：设置页截图|
|4.15|[GoLand 接入 gpt-6.3-astra 配置教程](04-api/4-15-goland-gpt-6-3-astra.md)|📸待实操截图-接入14|同上；待补：设置页截图|
|4.16|[CLion 接入 gpt-6.3-astra 配置教程](04-api/4-16-clion-gpt-6-3-astra.md)|📸待实操截图-接入15|同上；待补：设置页截图|
|4.17|[OpenCode Desktop 接入 gpt-6.3-astra 配置教程](04-api/4-17-opencode-desktop-gpt-6-3-astra.md)|📸待实操截图-接入16|同上；待补：供应商配置截图|
|4.18|[Zed 接入 gpt-6.3-astra 配置教程](04-api/4-18-zed-gpt-6-3-astra.md)|📸待实操截图-接入17|同上；待补：settings.json 截图|
|4.19|[ZCode 接入 gpt-6.3-astra 配置教程](04-api/4-19-zcode-gpt-6-3-astra.md)|📸待实操截图-接入18|同上；待补：设置页截图|
|4.20|[Magpie 接入 gpt-6.3-astra 配置教程](04-api/4-20-magpie-gpt-6-3-astra.md)|📸待实操截图-接入19|同上；待补：设置页截图|
|4.21|[Cherry Studio 接入 gpt-6.3-astra 配置教程（桌面版）](04-api/4-21-cherry-studio-gpt-6-3-astra.md)|📸待实操截图-接入20|同上；待补：模型服务页截图|
|4.22|[Chatbox 接入 gpt-6.3-astra 配置教程](04-api/4-22-chatbox-gpt-6-3-astra.md)|📸待实操截图-接入21|同上；待补：自定义供应商截图|
|4.23|[ChatWise 接入 gpt-6.3-astra 配置教程](04-api/4-23-chatwise-gpt-6-3-astra.md)|📸待实操截图-接入22|同上；待补：设置页截图|
|4.24|[DeepChat 接入 gpt-6.3-astra 配置教程](04-api/4-24-deepchat-gpt-6-3-astra.md)|📸待实操截图-接入23|同上；待补：设置页截图|
|4.25|[AnythingLLM Desktop 接入 gpt-6.3-astra 配置教程](04-api/4-25-anythingllm-desktop-gpt-6-3-astra.md)|📸待实操截图-接入24|同上；待补：LLM 设置截图|
|4.26|[Jan 接入 gpt-6.3-astra 配置教程](04-api/4-26-jan-gpt-6-3-astra.md)|📸待实操截图-接入25|同上；待补：模型设置截图|
|4.27|[T3 Code 接入 gpt-6.3-astra 配置教程](04-api/4-27-t3-code-gpt-6-3-astra.md)|📸待实操截图-接入26|同上；待补：设置页截图|
|4.28|[AionUi 接入 gpt-6.3-astra 配置教程](04-api/4-28-aionui-gpt-6-3-astra.md)|📸待实操截图-接入27|同上；待补：设置页截图|
|4.29|[CodePilot 接入 gpt-6.3-astra 配置教程](04-api/4-29-codepilot-gpt-6-3-astra.md)|📸待实操截图-接入28|同上；待补：设置页截图|
|4.30|[Hermes Agent 接入 gpt-6.3-astra 配置教程](04-api/4-30-hermes-agent-gpt-6-3-astra.md)|📸待实操截图-接入29|同上；待补：配置+运行截图|
|4.31|[OpenClaw 接入 gpt-6.3-astra 配置教程](04-api/4-31-openclaw-gpt-6-3-astra.md)|📸待实操截图-接入30|同上；待补：配置+运行截图|
|4.32|[Pi Coding Agent 接入 gpt-6.3-astra 配置教程](04-api/4-32-pi-coding-agent-gpt-6-3.md)|📸待实操截图-接入31|同上；待补：终端验证截图|
|4.33|[QwenPaw 接入 gpt-6.3-astra 配置教程](04-api/4-33-qwenpaw-gpt-6-3-astra.md)|📸待实操截图-接入32|同上；待补：设置页截图|
|4.34|[Goose Desktop 接入 gpt-6.3-astra 配置教程](04-api/4-34-goose-desktop-gpt-6-3-astra.md)|📸待实操截图-接入33|同上；待补：供应商设置截图|
|4.35|[nanobot 接入 gpt-6.3-astra 配置教程](04-api/4-35-nanobot-gpt-6-3-astra.md)|📸待实操截图-接入34|同上；待补：配置+运行截图|
|4.36|[Qwen Code 接入 gpt-6.3-astra 配置教程](04-api/4-36-qwen-code-gpt-6-3-astra.md)|📸待实操截图-接入35|同上；待补：终端验证截图|
|4.37|[Crush 接入 gpt-6.3-astra 配置教程](04-api/4-37-crush-gpt-6-3-astra.md)|📸待实操截图-接入36|同上；待补：终端验证截图|
|4.38|[Oh My Pi 接入 gpt-6.3-astra 配置教程](04-api/4-38-oh-my-pi-gpt-6-3.md)|📸待实操截图-接入37|同上；待补：配置截图|
|4.39|[Kimi Code CLI 接入 gpt-6.3-astra 配置教程](04-api/4-39-kimi-code-cli-gpt-6-3.md)|📸待实操截图-接入38|同上；待补：终端验证截图|
|4.40|[Factory Droid 接入 gpt-6.3-astra 配置教程](04-api/4-40-factory-droid-gpt-6-3-astra.md)|📸待实操截图-接入39|同上；待补：配置截图|
|4.41|[OpenHands 接入 gpt-6.3-astra 配置教程](04-api/4-41-openhands-gpt-6-3-astra.md)|📸待实操截图-接入40|同上；待补：设置页截图|
|4.42|[Dyad 接入 gpt-6.3-astra 配置教程](04-api/4-42-dyad-gpt-6-3-astra.md)|📸待实操截图-接入41|同上；待补：设置页截图|
|4.43|[bolt.diy 接入 gpt-6.3-astra 配置教程](04-api/4-43-bolt-diy-gpt-6-3-astra.md)|📸待实操截图-接入42|同上；待补：设置页截图|
|4.44|[Agent Zero 接入 gpt-6.3-astra 配置教程](04-api/4-44-agent-zero-gpt-6-3-astra.md)|📸待实操截图-接入43|同上；待补：设置页截图|
|4.45|[Cline 接入 gpt-6.3-astra 配置教程：VS Code 插件填法](04-api/4-45-cline-gpt-6-3-astra-vs.md)|📸待实操截图-接入44|同上；待补：Cline 设置截图|
|4.46|[Roo Code 接入 gpt-6.3-astra 配置教程](04-api/4-46-roo-code-gpt-6-3-astra.md)|📸待实操截图-接入45|同上；待补：供应商设置截图|
|4.47|[Kilo Code 接入 gpt-6.3-astra 配置教程](04-api/4-47-kilo-code-gpt-6-3-astra.md)|📸待实操截图-接入46|同上；待补：设置页截图|
|4.48|[Continue 接入 gpt-6.3-astra 配置教程：config.yaml 写法](04-api/4-48-continue-gpt-6-3-astra-config.md)|📸待实操截图-接入47|同上；待补：配置文件截图|
|4.49|[Aider 接入 gpt-6.3-astra 配置教程：命令行参数填法](04-api/4-49-aider-gpt-6-3-astra.md)|📸待实操截图-接入48|同上；待补：终端验证截图|
|4.50|[Open WebUI 接入 gpt-6.3-astra 配置教程（自托管）](04-api/4-50-open-webui-gpt-6-3-astra.md)|📸待实操截图-接入50|同上；待补：管理员设置截图|
|4.51|[Cherry Studio Mobile 接入 gpt-6.3-astra 配置教程](04-api/4-51-cherry-studio-mobile-gpt-6-3.md)|📸待实操截图-接入51|同上；待补：手机端设置截图|
|4.52|[RikkaHub 接入 gpt-6.3-astra 配置教程](04-api/4-52-rikkahub-gpt-6-3-astra.md)|📸待实操截图-接入52|同上；待补：手机端截图|
|4.53|[Kelivo 接入 gpt-6.3-astra 配置教程](04-api/4-53-kelivo-gpt-6-3-astra.md)|📸待实操截图-接入53|同上；待补：手机端截图|
|4.54|[NextChat 接入 gpt-6.3-astra 配置教程（网页版）](04-api/4-54-nextchat-gpt-6-3-astra.md)|📸待实操截图-接入54|同上；待补：设置页截图|
|4.55|[Dify 接入 gpt-6.3-astra 配置教程：模型供应商配置](04-api/4-55-dify-gpt-6-3-astra.md)|📸待实操截图-接入55|同上；待补：供应商页截图|
|4.56|[n8n 接入 gpt-6.3-astra 配置教程：AI 节点填法](04-api/4-56-n8n-gpt-6-3-astra-ai.md)|📸待实操截图-接入56|同上；待补：节点配置截图|
|4.57|[ChatGPT 6.3 安装与对接教程：LexAPI/来啦API 双口径说明](04-api/4-57-chatgpt-6-3-lexapi-api.md)|📸待实操截图-接入57|安装对接全流程；待补：对接成功截图|
|4.58|[curl 自测 API 连通性：一条命令验证 Key 与模型](04-api/4-58-curl-api-key.md)|✍️待新写|可复制命令+返回解读；待补：终端返回截图|
|4.59|[流式输出、JSON 模式、函数调用：API 进阶三件套](04-api/4-59-json-api.md)|✍️待新写|代码示例原创；待补：运行结果截图|
|4.60|[多 Key 轮换与故障切换：一个入口挂了自动切备用](04-api/4-60-key.md)|✍️待新写|容灾方案；待补：切换日志截图|

## 05 报错排查与降智检测（11篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|5.1|ChatGPT/Codex 报错排查总览：401/403/429/500 怎么查|✅已发布|已发布|
|5.2|[Codex 报错 model_not_found 怎么办：模型名写错排查](05-troubleshooting/5-2-codex-model-not-found.md)|🔄待迁移-csdn05|模型名口径核对；待补：报错截图|
|5.3|[Codex 429 Too Many Requests 怎么办：限流与额度排查](05-troubleshooting/5-3-codex-429-too-many-requests.md)|🔄待迁移-csdn07|限流/额度区分；待补：429 截图|
|5.4|[API 连接超时、SSL、代理问题排查：连不上 llai.pro 怎么办](05-troubleshooting/5-4-api-ssl-llai-pro.md)|🔄待迁移-csdn10|网络分层排查；待补：curl 诊断截图|
|5.5|[模型降智检测：怎么判断 gpt-6.3-astra 被降智/偷换](05-troubleshooting/5-5-gpt-6-3-astra.md)|🔄待迁移-csdn47|检测题库与方法；待补：检测结果截图|
|5.6|[401 Unauthorized 排查：Key 无效、过期、填错位置](05-troubleshooting/5-6-401-unauthorized-key.md)|✍️待新写|Key 三查法；待补：401 截图|
|5.7|[403 Forbidden 排查：地区、权限、模型未开通](05-troubleshooting/5-7-403-forbidden.md)|✍️待新写|权限核对清单；待补：403 截图|
|5.8|[404 与 base_url 写错排查：/v1 多写少写对照表](05-troubleshooting/5-8-404-base-url-v1.md)|✍️待新写|URL 对照表原创；待补：404 截图|
|5.9|[500/502/503 服务端错误：重试策略与备用入口切换](05-troubleshooting/5-9-500-502-503.md)|✍️待新写|退避重试代码；待补：错误截图|
|5.10|[上下文超限 context_length_exceeded 怎么处理](05-troubleshooting/5-10-context-length-exceeded.md)|✍️待新写|压缩/截断策略；待补：报错截图|
|5.11|[回复变慢、截断、乱码排查：流式与编码问题](05-troubleshooting/5-11-article.md)|✍️待新写|分症状排查表；待补：异常回复截图|

## 06 工具与模型对比选型（18篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|6.1|Codex vs Claude Code vs Cursor 怎么选（2027版）|✅已发布|已发布|
|6.2|[gpt-6.3-astra vs 其他大模型：编程能力实测对比](06-comparison/6-2-gpt-6-3-astra-vs.md)|🔄待迁移-csdn27|同题实测迁移；待补：实测表|
|6.3|[AI 编程工具价格对比：订阅 vs API 按量付费哪个划算](06-comparison/6-3-ai-vs-api.md)|🔄待迁移-csdn30|成本模型；待补：价格表（注明日期）|
|6.4|[国内 AI 编程工具横评：Trae/Qoder/CodeBuddy 怎么选](06-comparison/6-4-ai-trae-qoder-codebuddy.md)|🔄待迁移-csdn31|国产工具对比；待补：界面图|
|6.5|[ChatGPT Plus vs API：普通用户到底买哪个](06-comparison/6-5-chatgpt-plus-vs-api.md)|🔄待迁移-csdn36|场景化建议；待补：对比表|
|6.6|[Cursor vs Windsurf vs Trae：AI IDE 三选一指南](06-comparison/6-6-cursor-vs-windsurf-vs-trae-ai.md)|🔄待迁移-csdn40|IDE 对比迁移；待补：三家界面图|
|6.7|[Cline vs Roo Code vs Kilo Code：VS Code 插件对比](06-comparison/6-7-cline-vs-roo-code-vs-kilo.md)|🔄待迁移-csdn41|插件对比；待补：设置页图|
|6.8|[Cherry Studio vs Chatbox vs NextChat：聊天客户端对比](06-comparison/6-8-cherry-studio-vs-chatbox-vs-nextchat.md)|🔄待迁移-csdn42|客户端对比；待补：界面图|
|6.9|[OpenClaw vs Hermes Agent：个人 Agent 框架对比](06-comparison/6-9-openclaw-vs-hermes-agent-agent.md)|🔄待迁移-csdn44|Agent 框架对比；待补：运行图|
|6.10|[Dify vs n8n：AI 工作流平台怎么选](06-comparison/6-10-dify-vs-n8n-ai.md)|🔄待迁移-csdn45|工作流对比；待补：画布截图|
|6.11|[Claude Code vs Codex 深度对比：工作流差异实测](06-comparison/6-11-claude-code-vs-codex.md)|🔄待迁移-csdn46|同任务双跑；待补：耗时/效果表|
|6.12|[AI 工具订阅省钱方案：一个 API 入口替代多个订阅](06-comparison/6-12-ai-api.md)|🔄待迁移-csdn48|省钱账本；待补：费用对比表|
|6.13|[Superpowers vs 原生 Skills：要不要装增强包](06-comparison/6-13-superpowers-vs-skills.md)|🔄待迁移-csdn59|增强包取舍；待补：效果对比|
|6.14|[RTK 等 Token 优化工具对比：真的省额度吗](06-comparison/6-14-rtk-token.md)|🔄待迁移-csdn60|实测省量；待补：用量对比图|
|6.15|[国产模型 vs gpt-6.3-astra 写代码：差距在哪](06-comparison/6-15-vs-gpt-6-3-astra.md)|🔄待迁移-csdn67|同题对比；待补：代码质量表|
|6.16|[免费 AI 编程工具盘点：免费额度与限制说清](06-comparison/6-16-ai.md)|🔄待迁移-csdn68|免费清单；待补：额度表（注明日期）|
|6.17|[按预算选方案：0元/10元/100元每月怎么配 AI 工具](06-comparison/6-17-0-10-100-ai.md)|✍️待新写|三档方案原创；待补：配置清单|
|6.18|[团队选型指南：多人共用 API 的权限与成本分摊](06-comparison/6-18-api.md)|✍️待新写|团队治理；待补：用量分摊表|

## 07 AI 生图提示词（59篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|7.1|[ChatGPT 生图提示词入门：中英文 Prompt 怎么写才出好图](07-image-prompts/7-1-chatgpt-prompt.md)|🔄待迁移-csdn02|提示词结构教学；待补：好坏对照图|
|7.2|[AI 生图进阶：构图、光影、风格词组合公式](07-image-prompts/7-2-ai.md)|🔄待迁移-csdn33|公式拆解；待补：同题多风格图|
|7.3|[生图提示词避坑：手指崩坏、文字乱码怎么修](07-image-prompts/7-3-article.md)|🔄待迁移-csdn43a|翻车修复法；待补：翻车/修复对照图|
|7.4|[3D 萌系美食广告图提示词：中英文 Prompt 复制版](07-image-prompts/7-4-3d-prompt.md)|✅已发布|构图/光影/风格拆解+变体；待补：成图|
|7.5|品牌男士休闲鞋海报提示词（DUNE 风）|✅已发布|已发布（海报类）|
|7.6|动物园导览地图提示词：信息图式地图怎么画|✅已发布|已发布（地图类）|
|7.7|[东京街头后视镜动漫自拍提示词](07-image-prompts/7-7-article.md)|✅已发布|同上；待补：成图|
|7.8|[东方庭院夏日插画提示词](07-image-prompts/7-8-article.md)|✅已发布|同上；待补：成图|
|7.9|人体细胞结构图解提示词：科普信息图画法|✅已发布|已发布（科普图类）|
|7.10|[优雅人像写真提示词：光影与质感词库](07-image-prompts/7-10-article.md)|🔄待迁移-生图07|同上；待补：成图|
|7.11|[伦敦地标手绘等距地图插画提示词](07-image-prompts/7-11-article.md)|🔄待迁移-生图08|已发布（地图类）|
|7.12|[冬日蕾丝裙动漫少女插画提示词](07-image-prompts/7-12-article.md)|🔄待迁移-生图09|同上；待补：成图|
|7.13|[动漫风海边小镇漫步提示词](07-image-prompts/7-13-article.md)|🔄待迁移-生图10|同上；待补：成图|
|7.14|[动漫风蒲公英少女提示词](07-image-prompts/7-14-article.md)|🔄待迁移-生图11|同上；待补：成图|
|7.15|[华山游览导览图提示词：景区地图画法](07-image-prompts/7-15-article.md)|🔄待迁移-生图12|已发布（导览图类）|
|7.16|[南亚青年花田写真提示词](07-image-prompts/7-16-article.md)|🔄待迁移-生图13|同上；待补：成图|
|7.17|[双色西装时尚人像提示词](07-image-prompts/7-17-article.md)|🔄待迁移-生图14|同上；待补：成图|
|7.18|[哥特风悬浮面具大厅提示词](07-image-prompts/7-18-article.md)|🔄待迁移-生图15|同上；待补：成图|
|7.19|[手绘风数字插画提示词](07-image-prompts/7-19-article.md)|🔄待迁移-生图16|同上；待补：成图|
|7.20|[故障风暴巨龙提示词：故障艺术风格](07-image-prompts/7-20-article.md)|🔄待迁移-生图17|同上；待补：成图|
|7.21|[新中式城市海报提示词](07-image-prompts/7-21-article.md)|🔄待迁移-生图18|同上；待补：成图|
|7.22|[日式极简客厅建筑渲染提示词](07-image-prompts/7-22-article.md)|🔄待迁移-生图19|同上；待补：成图|
|7.23|[日系职场人像写真提示词](07-image-prompts/7-23-article.md)|🔄待迁移-生图20|同上；待补：成图|
|7.24|[旧金山湾浪漫主义风景油画提示词](07-image-prompts/7-24-article.md)|🔄待迁移-生图21|同上；待补：成图|
|7.25|[星形夜灯人像写真提示词](07-image-prompts/7-25-article.md)|🔄待迁移-生图22|同上；待补：成图|
|7.26|[星空下雄狮仰望肖像提示词](07-image-prompts/7-26-article.md)|🔄待迁移-生图23|同上；待补：成图|
|7.27|[期货概念教学插图提示词：金融科普图](07-image-prompts/7-27-article.md)|🔄待迁移-生图24|同上；待补：成图|
|7.28|[毛毡风青蛙池塘场景提示词](07-image-prompts/7-28-article.md)|🔄待迁移-生图25|同上；待补：成图|
|7.29|[毛绒质感 3D 角色提示词](07-image-prompts/7-29-3d.md)|🔄待迁移-生图26|同上；待补：成图|
|7.30|[水墨孤舟写意画提示词](07-image-prompts/7-30-article.md)|🔄待迁移-生图27|同上；待补：成图|
|7.31|[水彩双重曝光人像提示词](07-image-prompts/7-31-article.md)|🔄待迁移-生图28|同上；待补：成图|
|7.32|[水彩风咖啡厅女仆角色提示词](07-image-prompts/7-32-article.md)|🔄待迁移-生图29|同上；待补：成图|
|7.33|[水彩风魔法花园插画提示词](07-image-prompts/7-33-article.md)|🔄待迁移-生图30|同上；待补：成图|
|7.34|[涩谷雨夜机能风街拍提示词](07-image-prompts/7-34-article.md)|🔄待迁移-生图31|同上；待补：成图|
|7.35|[炸鸡块电商主图提示词：食品主图画法](07-image-prompts/7-35-article.md)|🔄待迁移-生图32|同上；待补：成图|
|7.36|[炸鸡汉堡产品主图提示词](07-image-prompts/7-36-article.md)|🔄待迁移-生图33|同上；待补：成图|
|7.37|[电商眼镜主图提示词：产品图光影](07-image-prompts/7-37-article.md)|🔄待迁移-生图34|同上；待补：成图|
|7.38|[电影感人像写真提示词](07-image-prompts/7-38-article.md)|🔄待迁移-生图35|同上；待补：成图|
|7.39|[电影感夜景人像写真提示词](07-image-prompts/7-39-article.md)|🔄待迁移-生图36|同上；待补：成图|
|7.40|[皮克斯风格 3D 角色肖像提示词](07-image-prompts/7-40-3d.md)|🔄待迁移-生图37|同上；待补：成图|
|7.41|[科幻小说封面提示词：封面排版与标题字](07-image-prompts/7-41-article.md)|🔄待迁移-生图38|同上；待补：成图|
|7.42|[立体丝线刺绣花鸟插画提示词](07-image-prompts/7-42-article.md)|🔄待迁移-生图39|同上；待补：成图|
|7.43|[立体贺卡房屋场景提示词](07-image-prompts/7-43-article.md)|🔄待迁移-生图40|同上；待补：成图|
|7.44|[童话风拟人昆虫角色提示词](07-image-prompts/7-44-article.md)|🔄待迁移-生图41|同上；待补：成图|
|7.45|[精品香水晚间梳妆台静物提示词](07-image-prompts/7-45-article.md)|🔄待迁移-生图42|同上；待补：成图|
|7.46|[蓝闪蝶微观结构科普信息图提示词](07-image-prompts/7-46-article.md)|🔄待迁移-生图43|已发布（科普图类）|
|7.47|[西游记主题艺术海报提示词](07-image-prompts/7-47-article.md)|🔄待迁移-生图44|同上；待补：成图|
|7.48|[豪华汽车品牌海报提示词](07-image-prompts/7-48-article.md)|🔄待迁移-生图45|同上；待补：成图|
|7.49|[赛博朋克夜街人像提示词](07-image-prompts/7-49-article.md)|🔄待迁移-生图46|同上；待补：成图|
|7.50|[重庆山城雨夜海报提示词](07-image-prompts/7-50-article.md)|🔄待迁移-生图47|同上；待补：成图|
|7.51|[阳光厨房情侣手冲咖啡提示词](07-image-prompts/7-51-article.md)|🔄待迁移-生图48|同上；待补：成图|
|7.52|[食物技术注解图提示词：爆炸图/标注图画法](07-image-prompts/7-52-article.md)|🔄待迁移-生图49|同上；待补：成图|
|7.53|[高端男士人像写真提示词](07-image-prompts/7-53-article.md)|🔄待迁移-生图50|同上；待补：成图|
|7.54|[高端酸奶海报提示词：食品广告图](07-image-prompts/7-54-article.md)|🔄待迁移-生图51|同上；待补：成图|
|7.55|[鸡尾酒微缩城市海报提示词](07-image-prompts/7-55-article.md)|🔄待迁移-生图52|同上；待补：成图|
|7.56|[生图尺寸与比例指南：海报/头像/壁纸/小红书封面](07-image-prompts/7-56-article.md)|✍️待新写|尺寸表原创；待补：比例示意图|
|7.57|[图生图与局部重绘：改图不改脸的提示词技巧](07-image-prompts/7-57-article.md)|✍️待新写|改图流程；待补：改前改后图|
|7.58|[批量生图工作流：用 API 一次生成一组风格图](07-image-prompts/7-58-api.md)|✍️待新写|脚本示例；待补：批量结果图|
|7.59|[生图版权与商用注意：哪些图能商用、怎么标注 AI](07-image-prompts/7-59-ai.md)|✍️待新写|合规清单；待补：无（纯文字可先发）|

## 08 MCP 专题（31篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|8.1|[MCP 是什么：新手看懂 Model Context Protocol 与接入方法](08-mcp/8-1-mcp-model-context-protocol.md)|🔄待迁移-csdn14|概念+第一个 MCP 配置；待补：架构图|
|8.2|[MCP 服务器精选清单：常用 MCP 怎么选、怎么装](08-mcp/8-2-mcp-mcp.md)|🔄待迁移-csdn50|清单导航；待补：分类表|
|8.3|[Context7 MCP 接入教程：让 AI 实时查官方文档不写过期代码](08-mcp/8-3-context7-mcp-ai.md)|🔄待迁移-推广MCP01|解决什么→配置→实测；待补：调用截图|
|8.4|[Time MCP 接入教程：跨时区/夏令时不用手算](08-mcp/8-4-time-mcp.md)|🔄待迁移-推广MCP02|同上；待补：调用截图|
|8.5|[Tavily MCP 接入教程：给 AI 接面向模型的搜索](08-mcp/8-5-tavily-mcp-ai.md)|🔄待迁移-推广MCP03|同上；待补：搜索结果截图|
|8.6|[n8n MCP 接入教程：对话里管工作流与执行历史](08-mcp/8-6-n8n-mcp.md)|🔄待迁移-推广MCP04|同上；待补：工作流截图|
|8.7|[Bifrost MCP/网关接入：多 provider 路由与降级](08-mcp/8-7-bifrost-mcp-provider.md)|🔄待迁移-推广MCP05|同上；待补：路由配置截图|
|8.8|[OpenSpec MCP 接入教程：提案→规范→实现流程](08-mcp/8-8-openspec-mcp.md)|🔄待迁移-推广MCP06|同上；待补：规范文件截图|
|8.9|[Steel Browser MCP 接入：抓渲染后网页与截图](08-mcp/8-9-steel-browser-mcp.md)|🔄待迁移-推广MCP07|同上；待补：抓取结果截图|
|8.10|[Apify MCP 接入教程：现成爬虫直接给 AI 用](08-mcp/8-10-apify-mcp-ai.md)|🔄待迁移-推广MCP08|同上；待补：Actor 调用截图|
|8.11|[MCP Containers 教程：容器化绕开 MCP 依赖地狱](08-mcp/8-11-mcp-containers-mcp.md)|🔄待迁移-推广MCP09|同上；待补：容器启动截图|
|8.12|[Next.js MCP Server 接入：直连 dev server 读运行态](08-mcp/8-12-next-js-mcp-server-dev-server.md)|🔄待迁移-推广MCP10|同上；待补：运行态截图|
|8.13|[WordPress MCP Adapter 接入：AI 写稿走草稿流程](08-mcp/8-13-wordpress-mcp-adapter-ai.md)|🔄待迁移-推广MCP11|同上；待补：草稿截图|
|8.14|[shadcn/ui MCP 接入：读源码避免组件 API 漂移](08-mcp/8-14-shadcn-ui-mcp-api.md)|🔄待迁移-推广MCP12|同上；待补：组件源码截图|
|8.15|[Sentry MCP 接入教程：让 AI 读报错与 trace](08-mcp/8-15-sentry-mcp-ai-trace.md)|🔄待迁移-推广MCP13|同上；待补：issue 分析截图|
|8.16|[GSuite MCP 接入教程：邮件与日历只读三件套](08-mcp/8-16-gsuite-mcp.md)|🔄待迁移-推广MCP14|同上；待补：授权截图（打码）|
|8.17|[Phoenix MCP 接入：LLM 实验可观测与对齐](08-mcp/8-17-phoenix-mcp-llm.md)|🔄待迁移-推广MCP15|同上；待补：trace 面板截图|
|8.18|[Postgres MCP 接入教程：慢查询执行计划分析](08-mcp/8-18-postgres-mcp.md)|🔄待迁移-推广MCP16|同上；待补：EXPLAIN 截图|
|8.19|[Grafana MCP 接入教程：指标日志告警跨源关联](08-mcp/8-19-grafana-mcp.md)|🔄待迁移-推广MCP17|同上；待补：面板截图|
|8.20|[Trigger.dev MCP 接入：长周期任务编排与重试](08-mcp/8-20-trigger-dev-mcp.md)|🔄待迁移-推广MCP18|同上；待补：任务面板截图|
|8.21|[Microsandbox MCP 接入：隔离沙箱默认断网](08-mcp/8-21-microsandbox-mcp.md)|🔄待迁移-推广MCP19|同上；待补：沙箱运行截图|
|8.22|[Mobile Next MCP 接入：原生 App 自动化实战](08-mcp/8-22-mobile-next-mcp-app.md)|🔄待迁移-推广MCP20|同上；待补：设备操作截图|
|8.23|[Google Search Console MCP 接入：SEO 数据分析](08-mcp/8-23-google-search-console-mcp-seo.md)|🔄待迁移-推广MCP21|同上；待补：数据面板截图|
|8.24|[Atlassian MCP 接入教程：Jira/Confluence 给 AI 读](08-mcp/8-24-atlassian-mcp-jira-confluence-ai.md)|🔄待迁移-推广MCP22|同上；待补：issue 读取截图|
|8.25|[Genkit MCP 接入教程：胶水代码收进框架](08-mcp/8-25-genkit-mcp.md)|🔄待迁移-推广MCP23|同上；待补：代码截图|
|8.26|[GitHub MCP Server 接入教程（官方版）](08-mcp/8-26-github-mcp-server.md)|🔄待迁移-推广MCP24|同上；待补：仓库操作截图|
|8.27|[Bright Data MCP 接入：结构化抓取实战](08-mcp/8-27-bright-data-mcp.md)|🔄待迁移-推广MCP25|同上；待补：抓取结果截图|
|8.28|[PPTAgent MCP 接入：文档转 PPT 完整链路](08-mcp/8-28-pptagent-mcp-ppt.md)|🔄待迁移-推广MCP26|同上；待补：生成 PPT 截图|
|8.29|[FreeCAD MCP 接入教程：自然语言建模](08-mcp/8-29-freecad-mcp.md)|🔄待迁移-推广MCP27|同上；待补：建模结果截图|
|8.30|[MCP 配置文件写法大全：stdio/HTTP 两种传输怎么选](08-mcp/8-30-mcp-stdio-http.md)|✍️待新写|配置模板原创；待补：配置片段|
|8.31|[MCP 安全与权限：哪些 MCP 不能给写权限](08-mcp/8-31-mcp-mcp.md)|✍️待新写|权限分级清单；待补：授权弹窗截图|

## 09 Skills 专题（32篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|9.1|Skills、Plugins、MCP 区别总览：到底装哪个|✅已发布|已发布（与 3.2 同篇互链）|
|9.2|[Agent Skills 入门：什么是 Skill、怎么安装与调用](09-skills/9-2-agent-skills-skill.md)|🔄待迁移-csdn15|概念+安装；待补：调用截图|
|9.3|[好用的 Skills 精选清单：按场景分类推荐](09-skills/9-3-skills.md)|🔄待迁移-csdn49|清单导航；待补：分类表|
|9.4|[debug Skill 配置教程：强制先复现再定位后修](09-skills/9-4-debug-skill.md)|🔄待迁移-推广skill01|技能行为要求+配置+实测；待补：调试过程截图|
|9.5|[weather Skill 配置教程：免 Key 查天气](09-skills/9-5-weather-skill-key.md)|🔄待迁移-推广skill02|同上；待补：天气结果截图|
|9.6|[github Skill 配置教程：gh CLI 操作仓库不编造 CI](09-skills/9-6-github-skill-gh-cli-ci.md)|🔄待迁移-推广skill03|同上；待补：gh 输出截图|
|9.7|[langgraph Skill 配置教程：Agent 流程写成图](09-skills/9-7-langgraph-skill-agent.md)|🔄待迁移-推广skill04|同上；待补：流程图|
|9.8|[generate-release-notes Skill：commit 自动生成更新日志](09-skills/9-8-generate-release-notes-skill-commit.md)|🔄待迁移-推广skill05|同上；待补：日志截图|
|9.9|[distributed-tracing Skill：区分慢和等](09-skills/9-9-distributed-tracing-skill.md)|🔄待迁移-推广skill06|同上；待补：trace 截图|
|9.10|[docs Skill 配置教程：先读代码再写示例](09-skills/9-10-docs-skill.md)|🔄待迁移-推广skill07|同上；待补：文档生成截图|
|9.11|[add-uint-support Skill：PyTorch 无符号类型语义验证](09-skills/9-11-add-uint-support-skill-pytorch.md)|🔄待迁移-推广skill08|同上；待补：验证截图|
|9.12|[diffdock Skill 配置教程：分子对接置信度解读](09-skills/9-12-diffdock-skill.md)|🔄待迁移-推广skill09|同上；待补：结果截图|
|9.13|[chembl-database Skill：化合物检索指标单位](09-skills/9-13-chembl-database-skill.md)|🔄待迁移-推广skill10|同上；待补：检索截图|
|9.14|[biopython Skill 配置教程：生信格式避坑](09-skills/9-14-biopython-skill.md)|🔄待迁移-推广skill11|同上；待补：运行截图|
|9.15|[zarr-python Skill：超大数组分块与访问模式](09-skills/9-15-zarr-python-skill.md)|🔄待迁移-推广skill12|同上；待补：性能截图|
|9.16|[performance-analysis Skill：多 Agent 瓶颈分析](09-skills/9-16-performance-analysis-skill-agent.md)|🔄待迁移-推广skill13|同上；待补：耗时表|
|9.17|[openai-whisper Skill：离线语音转写教程](09-skills/9-17-openai-whisper-skill.md)|🔄待迁移-推广skill14|同上；待补：转写结果截图|
|9.18|[writing-dev-server-tests Skill：热更新测试写法](09-skills/9-18-writing-dev-server-tests-skill.md)|🔄待迁移-推广skill15|同上；待补：测试截图|
|9.19|[retrieving-developer-knowledge Skill：查 Google 官方文档](09-skills/9-19-retrieving-developer-knowledge-skill-google.md)|🔄待迁移-推广skill16|同上；待补：查询截图|
|9.20|[rdkit Skill 配置教程：分子性质计算避坑](09-skills/9-20-rdkit-skill.md)|🔄待迁移-推广skill17|同上；待补：结果截图|
|9.21|[docx Skill 配置教程：Word 文档样式化生成](09-skills/9-21-docx-skill-word.md)|🔄待迁移-推广skill18|同上；待补：文档截图|
|9.22|[pptx Skill 配置教程：PPT 与演讲者备注生成](09-skills/9-22-pptx-skill-ppt.md)|🔄待迁移-推广skill19|同上；待补：PPT 截图|
|9.23|[ui-ux-pro-max Skill：设计体系化决策](09-skills/9-23-ui-ux-pro-max-skill.md)|🔄待迁移-推广skill20|同上；待补：设计稿截图|
|9.24|[webapp-testing Skill：条件等待替代 sleep](09-skills/9-24-webapp-testing-skill-sleep.md)|🔄待迁移-推广skill21|同上；待补：测试截图|
|9.25|[create-skill-file Skill：自己写 Skill 的描述写法](09-skills/9-25-create-skill-file-skill-skill.md)|🔄待迁移-推广skill22|同上；待补：SKILL.md 截图|
|9.26|[pdf-processing-pro Skill：PDF 处理与验证机制](09-skills/9-26-pdf-processing-pro-skill-pdf.md)|🔄待迁移-推广skill23|同上；待补：处理结果截图|
|9.27|[custom-agents Skill：子代理分级与工具权限](09-skills/9-27-custom-agents-skill.md)|🔄待迁移-推广skill24|同上；待补：配置截图|
|9.28|[cirq Skill 配置教程：量子电路拓扑与噪声](09-skills/9-28-cirq-skill.md)|🔄待迁移-推广skill25|同上；待补：运行截图|
|9.29|[rust-testing Skill：断言强度决定测试价值](09-skills/9-29-rust-testing-skill.md)|🔄待迁移-推广skill26|同上；待补：测试截图|
|9.30|[diff-intake Skill：上游技能结构化输出](09-skills/9-30-diff-intake-skill.md)|🔄待迁移-推广skill27|同上；待补：输出截图|
|9.31|[自己写第一个 Skill：SKILL.md 模板与发布清单](09-skills/9-31-skill-skill-md.md)|✍️待新写|模板原创可先发；待补：目录结构图|
|9.32|[Skills 装多了哪个生效：遮蔽规则与排查顺序](09-skills/9-32-skills.md)|✍️待新写|排查流程；待补：技能列表截图|

## 10 Plugins 插件专题（31篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|10.1|[GitNexus 插件教程：代码知识图谱让 AI 读懂大仓库](10-plugins/10-1-gitnexus-ai.md)|📸待实操截图-csdn61|安装→建图→提问；待补：图谱界面截图|
|10.2|[Superpowers 插件安装教程：Claude Code/Codex 双端](10-plugins/10-2-superpowers-claude-code-codex.md)|📸待实操截图-推广插件01|解决什么→安装→验证；待补：安装+技能列表截图|
|10.3|[context-mode 插件教程：大输出走文件系统省上下文](10-plugins/10-3-context-mode.md)|📸待实操截图-推广插件02|同上；待补：上下文对比截图|
|10.4|[claude-mem 插件教程：跨会话记忆与可审计注入](10-plugins/10-4-claude-mem.md)|📸待实操截图-推广插件03|同上；待补：记忆面板截图|
|10.5|[claude-hud 插件教程：状态栏看上下文与费用](10-plugins/10-5-claude-hud.md)|📸待实操截图-推广插件04|同上；待补：状态栏截图|
|10.6|[gstack 插件教程：浏览器 QA 闭环与分工评审](10-plugins/10-6-gstack-qa.md)|📸待实操截图-推广插件05|同上；待补：QA 报告截图|
|10.7|[codegraph 插件教程：本地代码图谱与调用关系](10-plugins/10-7-codegraph.md)|📸待实操截图-推广插件06|同上；待补：图谱截图|
|10.8|[code-review-graph 插件：增量评审带预算](10-plugins/10-8-code-review-graph.md)|📸待实操截图-推广插件07|同上；待补：评审截图|
|10.9|[ecc 插件教程：上下文工程装配与预算](10-plugins/10-9-ecc.md)|📸待实操截图-推广插件08|同上；待补：配置截图|
|10.10|[compound-engineering 插件：工作单元拆分教程](10-plugins/10-10-compound-engineering.md)|📸待实操截图-推广插件09|同上；待补：拆分结果截图|
|10.11|[spec-kit 插件教程：先写规格再让 AI 实现](10-plugins/10-11-spec-kit-ai.md)|📸待实操截图-推广插件10|同上；待补：规格文件截图|
|10.12|[bmad-method 插件教程：多角色规划不跳步](10-plugins/10-12-bmad-method.md)|📸待实操截图-推广插件11|同上；待补：规划文档截图|
|10.13|[openspec 插件教程：变更提案与规格增量](10-plugins/10-13-openspec.md)|📸待实操截图-推广插件12|同上；待补：提案截图|
|10.14|[wshobson-agents 插件：子代理套件选装指南](10-plugins/10-14-wshobson-agents.md)|📸待实操截图-推广插件13|同上；待补：代理列表截图|
|10.15|[voltagent-subagents 插件：子代理目录与权限](10-plugins/10-15-voltagent-subagents.md)|📸待实操截图-推广插件14|同上；待补：目录截图|
|10.16|[oh-my-claudecode 插件教程：编排模式与分工](10-plugins/10-16-oh-my-claudecode.md)|📸待实操截图-推广插件15|同上；待补：编排截图|
|10.17|[oh-my-codex 插件教程：Codex 侧编排与复核](10-plugins/10-17-oh-my-codex-codex.md)|📸待实操截图-推广插件16|同上；待补：运行截图|
|10.18|[claude-code-templates 插件：模板先行改配置](10-plugins/10-18-claude-code-templates.md)|📸待实操截图-推广插件17|同上；待补：模板截图|
|10.19|[anthropic-cookbooks 插件：官方配方改造成自己的](10-plugins/10-19-anthropic-cookbooks.md)|📸待实操截图-推广插件18|同上；待补：配方运行截图|
|10.20|[openai-cookbook 插件教程：官方示例跑通与改造](10-plugins/10-20-openai-cookbook.md)|📸待实操截图-推广插件19|同上；待补：示例运行截图|
|10.21|[ccstatusline 插件教程：状态栏自定义配置](10-plugins/10-21-ccstatusline.md)|📸待实操截图-推广插件20|同上；待补：状态栏截图|
|10.22|[agent-skills 插件教程：技能包安装与触发](10-plugins/10-22-agent-skills.md)|📸待实操截图-推广插件21|同上；待补：触发截图|
|10.23|[skills 插件包教程：官方技能集选装](10-plugins/10-23-skills.md)|📸待实操截图-推广插件22|同上；待补：技能列表截图|
|10.24|[codex-plugin-cc 插件教程：双 Agent 互审](10-plugins/10-24-codex-plugin-cc-agent.md)|📸待实操截图-推广插件23|同上；待补：互审截图|
|10.25|[chrome-devtools-mcp 插件：浏览器性能与网络排障](10-plugins/10-25-chrome-devtools-mcp.md)|📸待实操截图-推广插件24|同上；待补：性能面板截图|
|10.26|[playwright 插件教程：真实浏览器回归测试](10-plugins/10-26-playwright.md)|📸待实操截图-推广插件25|同上；待补：测试报告截图|
|10.27|[claude-plugins-official 插件市场：官方插件怎么挑](10-plugins/10-27-claude-plugins-official.md)|📸待实操截图-推广插件26|同上；待补：市场界面截图|
|10.28|[claude-code-best-practice 插件：最佳实践落地清单](10-plugins/10-28-claude-code-best-practice.md)|📸待实操截图-推广插件27|同上；待补：清单截图|
|10.29|[插件安装通用教程：市场添加、启用、禁用、卸载](10-plugins/10-29-article.md)|✍️待新写|通用流程原创；待补：插件管理截图|
|10.30|[插件冲突排查：装多了变慢、重复触发怎么办](10-plugins/10-30-article.md)|✍️待新写|冲突排查表；待补：禁用对比截图|
|10.31|[插件安全审查：装第三方插件前看什么](10-plugins/10-31-article.md)|✍️待新写|审查清单；待补：权限声明截图|

## 11 实战项目专题（31篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|11.1|[用 AI 做一个完整小项目：从需求到上线全流程](11-practice/11-1-ai.md)|📸待实操截图-csdn29|项目复盘迁移；待补：上线页面截图|
|11.2|[实战：AI 写一个待办事项 Web 应用（前后端）](11-practice/11-2-ai-web.md)|📸待实操截图-推广实战01|需求→生成→调试→部署；待补：成品+关键报错截图|
|11.3|[实战：AI 抓取并整理网页数据成表格](11-practice/11-3-ai.md)|📸待实操截图-推广实战02|同上；待补：数据表截图|
|11.4|[实战：AI 批量处理 Excel/CSV 数据清洗](11-practice/11-4-ai-excel-csv.md)|📸待实操截图-推广实战03|同上；待补：处理前后对比|
|11.5|[实战：AI 写爬虫抓公开数据并入库](11-practice/11-5-ai.md)|📸待实操截图-推广实战04|同上；待补：入库截图|
|11.6|[实战：AI 做一个微信小程序原型](11-practice/11-6-ai.md)|📸待实操截图-推广实战05|同上；待补：小程序截图|
|11.7|[实战：AI 写自动化脚本解放重复劳动](11-practice/11-7-ai.md)|📸待实操截图-推广实战06|同上；待补：脚本运行截图|
|11.8|[实战：AI 搭建个人博客并部署上线](11-practice/11-8-ai.md)|📸待实操截图-推广实战07|同上；待补：博客首页截图|
|11.9|[实战：AI 做数据可视化仪表盘](11-practice/11-9-ai.md)|📸待实操截图-推广实战08|同上；待补：仪表盘截图|
|11.10|[实战：AI 写单元测试把覆盖率拉满](11-practice/11-10-ai.md)|📸待实操截图-推广实战09|同上；待补：覆盖率报告截图|
|11.11|[实战：AI 重构老项目屎山代码](11-practice/11-11-ai.md)|📸待实操截图-推广实战10|同上；待补：重构前后对比|
|11.12|[实战：AI 接入支付/登录等第三方 SDK](11-practice/11-12-ai-sdk.md)|📸待实操截图-推广实战11|同上；待补：联调截图（打码）|
|11.13|[实战：AI 做一个聊天机器人客服](11-practice/11-13-ai.md)|📸待实操截图-推广实战12|同上；待补：对话截图|
|11.14|[实战：AI 生成并维护接口文档](11-practice/11-14-ai.md)|📸待实操截图-推广实战13|同上；待补：文档页截图|
|11.15|[实战：AI 做图片批量处理流水线](11-practice/11-15-ai.md)|📸待实操截图-推广实战14|同上；待补：批处理结果图|
|11.16|[实战：AI 写浏览器插件](11-practice/11-16-ai.md)|📸待实操截图-推广实战15|同上；待补：插件界面截图|
|11.17|[实战：AI 做命令行小工具并发布](11-practice/11-17-ai.md)|📸待实操截图-推广实战16|同上；待补：发布页截图|
|11.18|[实战：AI 分析日志定位线上故障](11-practice/11-18-ai.md)|📸待实操截图-推广实战17|同上；待补：日志分析截图|
|11.19|[实战：AI 做多语言翻译与本地化](11-practice/11-19-ai.md)|📸待实操截图-推广实战18|同上；待补：译文对照截图|
|11.20|[实战：AI 写 SQL 优化慢查询](11-practice/11-20-ai-sql.md)|📸待实操截图-推广实战19|同上；待补：执行计划截图|
|11.21|[实战：AI 做短视频脚本与分镜表](11-practice/11-21-ai.md)|📸待实操截图-推广实战20|同上；待补：分镜表截图|
|11.22|[实战：AI 整理会议纪要成待办清单](11-practice/11-22-ai.md)|📸待实操截图-推广实战21|同上；待补：纪要截图（脱敏）|
|11.23|[实战：AI 做竞品调研报告](11-practice/11-23-ai.md)|📸待实操截图-推广实战22|同上；待补：报告截图|
|11.24|[实战：AI 写简历与面试题库](11-practice/11-24-ai.md)|📸待实操截图-推广实战23|同上；待补：简历截图（脱敏）|
|11.25|[实战：AI 做学习计划与错题本](11-practice/11-25-ai.md)|📸待实操截图-推广实战24|同上；待补：计划表截图|
|11.26|[实战：AI 搭建知识库问答（RAG 入门）](11-practice/11-26-ai-rag.md)|📸待实操截图-推广实战25|同上；待补：问答截图|
|11.27|[实战：AI 做自动化日报/周报机器人](11-practice/11-27-ai.md)|📸待实操截图-推广实战26|同上；待补：推送截图|
|11.28|[实战：AI 全流程做一个开源项目并发布 GitHub](11-practice/11-28-ai-github.md)|📸待实操截图-推广实战27|同上；待补：仓库首页截图|
|11.29|[实战选题库：30 个适合新手练手的 AI 项目清单](11-practice/11-29-30-ai.md)|✍️待新写|选题分级原创；待补：难度表|
|11.30|[AI 项目复盘模板：成本、耗时、踩坑怎么记](11-practice/11-30-ai.md)|✍️待新写|复盘模板；待补：示例复盘表|
|11.31|[从教程到变现：AI 技能接单与副业路径（合规版）](11-practice/11-31-ai.md)|✍️待新写|路径与合规提醒；待补：无（纯文字）|

## 用户待写 / 待实操汇总清单（单独汇总，照此逐项补）
> ✍️待新写 34 篇（可原创、无源稿）：1.9、1.10、2.20、2.21、2.22、3.8、3.9、3.10、3.11、4.58、4.59、4.60、5.6、5.7、5.8、5.9、5.10、5.11、6.17、6.18、7.56、7.57、7.58、7.59、8.30、8.31、9.31、9.32、10.29、10.30、10.31、11.29、11.30、11.31。每篇待补内容已写在对应行「待补」列。
> 📸待实操截图 111 篇：02 专题 2.17-2.19（3）、03 专题 3.6-3.7（2）、04 专题 4.6-4.57（52 个工具接入）、10 专题 10.1-10.28（28 个插件）、11 专题 11.1-11.28（28 个实战）。每篇截图清单：①设置/安装界面 ②关键字段填写（Key 打码）③成功验证结果，逐篇明细见对应行。
> 🔄待迁移 155 篇：按源编号从 sub2_doc 对应目录取稿改写（csdn55 已全部分配到 01-11 专题；接入57 中 52 篇在 04、其余 5 篇在 02/03 且为📸；生图52 在 07；推广108 分别在 08/09/10/11），迁移时统一模型口径 gpt-6.3-astra、地址 llai.pro/v1。
> 优先级建议：先补 04 接入截图（搜索量最大）→05 排错新写→07 生图迁移→08/09/10 扩展→11 实战复盘。


---

# 全局修订版（2027-01-01，权威口径，覆盖上方旧排序）

> 依据：头部中文教程仓结构（AI-Coding-Guide-Zh 38篇任务制、claude-howto-zh-cn 路径制、awesome-chatgpt-zh 资源制、hello-agents 16章原理到实战、纽智 llm-api-setup-guides 搜索意图制、4sapi-docs 331篇仅2星=堆量无效）、官方文档（ChatGPT/Codex/Claude Code）、CSDN 热门（Codex配置7.1万、国内使用3.3万/1.1万、Claude Code国内1.9万、报错401/429/404系列）、llai.blog 已有方向（账号/付款/401/Plus vs API/RAG/JSON/提示词/团队Key）、Google 搜索同类仓 SEO（痛点长尾+配置/报错/工作流/替代方案+漏斗引流）。只学选题结构，不抄内容。sub2_doc 素材有无不决定选题，用户搜索需求决定选题。

## 评估结论（过重/过轻）
- 过重（素材带偏）：04 工具接入60篇（57工具逐个接入）、07 生图59篇（52单图主题）、08 MCP/09 Skills/10 Plugins 各约31篇单点、11 泛实战31篇。合计约212篇占2/3，却是低搜索量长尾；且与3卫星仓（Codex35/生图62/Claude约35篇）大面积重复。
- 过轻（高搜索量）：01 入门国内仅10篇、03 Claude仅11篇、05 报错仅11篇、06 对比省钱18篇。CSDN/Google 验证的最高流量恰是：国内使用、保姆级配置、报错码、免费/低价、对比避坑——原提纲最薄。
- 缺失：ChatGPT 本体使用（注册登录验证码、Plus付款、免费vs Plus、手机App、写作办公、文件分析、深度研究/GPTs、账号风控）、报错码逐个页、RAG/智能客服/团队Key/JSON结构化输出、工具兼容矩阵总表、中转站避坑。
- 顺序问题：原序 04工具-05报错-06对比-07生图-08MCP 打断编程学习路径；报错应紧跟配置随查，选型省钱应在工具接入前，生图是独立支线不应插在编程进阶前。

## 修订后学习路径（顺序）
01 入门国内 -> 02 Codex / 03 Claude（二选一先学）-> 05 报错（随查索引）-> 06 对比选型省钱 -> 04 工具接入 -> 11 实战应用 -> 07 生图（独立支线）-> 08 MCP -> 09 Skills -> 10 Plugins/Hooks/Subagent（进阶）

## 每专题目标篇数与优先级（活跃写作口径）
|专题|原篇数|目标篇数|优先级|说明|
|---|---|---|---|---|
|01 入门与国内接入|10|18|S|补ChatGPT本体+账号付款免费|
|02 Codex|22|24|S|补保姆级总纲+额度，深挖归卫星仓|
|03 Claude Code|11|20|S|补国内配置/命令/报错/省钱|
|04 API工具接入|60|24|A|只留头部工具+兼容矩阵，长尾降级|
|05 报错排查|11|24|S|报错码逐个页，CSDN验证最高频|
|06 对比选型省钱|18|20|S|补中转避坑+免费低价真相|
|07 AI生图|59|16|A|主仓只做总纲分类，单图归卫星仓|
|08 MCP|31|14|A|只留头部Server+实操|
|09 Skills|31|14|A|只留头部Skill+安全安装|
|10 Plugins/Hooks/Subagent|31|12|B|进阶最后写|
|11 实战应用|31|20|A|补RAG/客服/团队Key/提示词模板|
活跃目标合计206篇，每天10篇约21天写完S+A主体；其余旧选题降级/已砍（见下），文件不删。

## 已砍/降级清单（已砍：不再写，提纲标注、占位文件保留不删）
- 已砍（主仓）：07 单图主题逐个成篇约43篇（归 chatgpt-image-prompts-zh 卫星仓，主仓只留总纲/分类/参数/避坑16篇）。
- 已砍（主仓）：04 冷门工具逐个接入约36篇（只留 Cursor/VS Code/Cline/Cherry Studio/Continue/OpenCode/Trae/Aider/Windsurf/Roo Code 等头部+兼容矩阵；其余合并进矩阵表一行，不单独成篇）。
- 降级B（最后写或合并）：08 MCP 单点约17篇、09 Skills 单点约17篇、10 Plugins/Hooks/Subagent 单点约19篇、11 泛实战约11篇——只保留有搜索量/可实操截图者，其余合并为索引表。
- 降级（去重）：与卫星仓重复的 Codex/Claude/生图深挖选题，主仓只写总纲hub并链卫星仓，不重复写正文。
- 原则：没有真实截图/实操记录的选题不硬凑篇数；堆量仓（331篇2星）已证明无效。

## S级清单前20篇（每天10篇，照此实操+截图，2天写完）
Day1：S1 Codex国内完整教程保姆级总纲（截图：安装成功+第一条指令）；S2 Claude Code国内安装配置保姆级（截图：版本+首问成功）；S3 ChatGPT注册登录验证码全流程（截图：登录成功页，打码）；S4 ChatGPT Plus付款失败/付了还是Free（截图：订阅状态页）；S5 免费版够不够：免费vs Plus vs API（截图：三者额度/价格对照表）；S6 401 Incorrect API key 报错（截图：报错原文+改对后成功）；S7 429限流 vs 额度用完怎么分（截图：429原文+用量面板）；S8 404 model not found 模型名填错（截图：模型列表+改对）；S9 base_url少/v1多/v1报错（截图：错误与正确配置对照）；S10 中转站怎么选避坑：倍率/降智/跑路信号（截图：降智检测结果）。
Day2：S11 Codex额度与5小时限额、Plus够不够（截图：额度面板）；S12 Claude Code settings.json配base_url（截图：配置文件+成功回复）；S13 Codex config.toml不生效排查（截图：config+生效验证）；S14 ChatGPT手机App国内下载登录（截图：App登录页）；S15 403/地区不支持/账号风控避坑（截图：报错页）；S16 500/502/503与超时ECONNRESET（截图：报错+重试成功）；S17 免费API/低价套餐真相（截图：价格与限制对照）；S18 Cursor/Cline/Cherry Studio三选一（截图：三工具设置页）；S19 工具兼容矩阵总表（截图：矩阵表+任一工具跑通）；S20 一个Key三端复用实操复盘（截图：三端同Key成功）。
每篇固定结构：搜索问题原话标题-3步结论-实操步骤-截图-报错对照-下一步链接-llai.pro入口（自然植入，不硬广）。

## 新增选题（占位由workflow自动生成，不覆盖已写文件）

## 01 入门与国内接入（新增）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|1.11|[ChatGPT 注册登录验证码教程 chatgpt-signup-login-code](01-getting-started/1-11-chatgpt-chatgpt-signup-login-code.md)|✅已发布|S级；截图：登录成功页打码|
|1.12|[ChatGPT Plus 付款失败付了还是 Free 怎么办 chatgpt-plus-payment-failed](01-getting-started/1-12-chatgpt-plus-free-chatgpt-plus-payment.md)|✅已发布|S级；截图：订阅状态|
|1.13|[ChatGPT 免费版够不够 免费 vs Plus vs API 对比 chatgpt-free-vs-plus-vs-api](01-getting-started/1-13-chatgpt-vs-plus-vs-api-chatgpt.md)|📸待实操截图|S级；额度价格对照表|
|1.14|[ChatGPT 手机 App 国内下载登录教程 chatgpt-mobile-app-login](01-getting-started/1-14-chatgpt-app-chatgpt-mobile-app-login.md)|📸待实操截图|S级；App截图|
|1.15|[ChatGPT 写作办公提示词入门 chatgpt-writing-office-prompts](01-getting-started/1-15-chatgpt-chatgpt-writing-office-prompts.md)|✍️待新写|周报/邮件/总结模板|
|1.16|[ChatGPT 分析 PDF Excel 文件教程 chatgpt-file-pdf-excel-analysis](01-getting-started/1-16-chatgpt-pdf-excel-chatgpt-file-pdf.md)|📸待实操截图|上传分析截图|
|1.17|[ChatGPT 深度研究联网搜索 GPTs 用法 chatgpt-deep-research-gpts](01-getting-started/1-17-chatgpt-gpts-chatgpt-deep-research-gpts.md)|📸待实操截图|功能入口截图|
|1.18|[ChatGPT 账号被封风控避坑 chatgpt-account-ban-risk](01-getting-started/1-18-chatgpt-chatgpt-account-ban-risk.md)|✍️待新写|合规使用边界|

## 02 Codex 专题（新增）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|2.23|[Codex 国内完整教程保姆级总纲 codex-china-complete-guide](02-codex/2-23-codex-codex-china-complete-guide.md)|✅已发布|S级hub；安装到第一条指令|
|2.24|[Codex 额度 5 小时限额 Plus 够不够 codex-quota-limit-plus](02-codex/2-24-codex-5-plus-codex-quota-limit.md)|📸待实操截图|S级；额度面板截图|

## 03 Claude Code 专题（新增）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|3.12|[Claude Code 国内安装配置保姆级 claude-code-china-setup-guide](03-claude-code/3-12-claude-code-claude-code-china-setup.md)|✅已发布|S级hub|
|3.13|[Claude Code settings.json 配 base_url claude-code-settings-base-url](03-claude-code/3-13-claude-code-settings-json-base-url.md)|📸待实操截图|S级；配置截图|
|3.14|[Claude Code 上下文满了 compact 怎么办 claude-code-context-compact](03-claude-code/3-14-claude-code-compact-claude-code-context.md)|📸待实操截图|上下文占用截图|
|3.15|[Claude Code 权限模式怎么选 claude-code-permission-modes](03-claude-code/3-15-claude-code-claude-code-permission-modes.md)|✍️待新写|权限弹窗截图|
|3.16|[Claude Code vs Codex 实测对比 claude-code-vs-codex](03-claude-code/3-16-claude-code-vs-codex-claude-code.md)|📸待实操截图|同任务对照|
|3.17|[Claude Code 401 403 报错排查 claude-code-401-403-error](03-claude-code/3-17-claude-code-401-403-claude-code.md)|📸待实操截图|报错原文|
|3.18|[Claude Code 省钱模型分流 claude-code-cost-saving-models](03-claude-code/3-18-claude-code-claude-code-cost-saving.md)|✍️待新写|大小模型分工|
|3.19|[Claude Code Hooks 自动检查实操 claude-code-hooks-automation](03-claude-code/3-19-claude-code-hooks-claude-code-hooks.md)|📸待实操截图|hooks运行截图|
|3.20|[Claude Code 桌面版与 VS Code 插件 claude-code-desktop-vscode](03-claude-code/3-20-claude-code-vs-code-claude-code.md)|📸待实操截图|界面截图|

## 04 API工具接入（新增）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|4.61|[AI 工具兼容矩阵总表 哪个工具支持哪种协议 ai-tools-compatibility-matrix](04-api/4-61-ai-ai-tools-compatibility-matrix.md)|📸待实操截图|S级hub；矩阵表|
|4.62|[Cursor Cline Cherry Studio 三选一 cursor-cline-cherry-studio-compare](04-api/4-62-cursor-cline-cherry-studio-cursor-cline.md)|📸待实操截图|S级；三工具设置页|

## 05 报错排查（新增）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|5.12|[401 Incorrect API key 报错怎么办 error-401-incorrect-api-key](05-troubleshooting/5-12-401-incorrect-api-key-error-401.md)|📸待实操截图|S级|
|5.13|[403 Forbidden 地区不支持报错 error-403-forbidden-region](05-troubleshooting/5-13-403-forbidden-error-403-forbidden-region.md)|📸待实操截图|S级|
|5.14|[404 model not found 模型不存在 error-404-model-not-found](05-troubleshooting/5-14-404-model-not-found-error-404.md)|📸待实操截图|S级|
|5.15|[429 限流还是额度用完怎么分 error-429-rate-limit-quota](05-troubleshooting/5-15-429-error-429-rate-limit-quota.md)|📸待实操截图|S级|
|5.16|[500 502 503 服务错误重试 error-500-502-503-retry](05-troubleshooting/5-16-500-502-503-error-500-502.md)|📸待实操截图|S级|
|5.17|[请求超时 ECONNRESET 连接重置 error-timeout-econnreset](05-troubleshooting/5-17-econnreset-error-timeout-econnreset.md)|📸待实操截图|S级|
|5.18|[流式输出中断 stream 断开 error-stream-interrupted](05-troubleshooting/5-18-stream-error-stream-interrupted.md)|✍️待新写|中断截图|
|5.19|[JSON 解析失败结构化输出报错 error-json-parse-structured-output](05-troubleshooting/5-19-json-error-json-parse-structured-output.md)|✍️待新写|JSON示例|
|5.20|[base_url 少 v1 多 v1 填错报错 error-base-url-v1-wrong](05-troubleshooting/5-20-base-url-v1-v1-error-base.md)|📸待实操截图|S级|
|5.21|[config.toml 不生效配置没加载 error-config-toml-not-loaded](05-troubleshooting/5-21-config-toml-error-config-toml-not.md)|📸待实操截图|S级|
|5.22|[Windows 安装 Node Git 报错 error-windows-node-git-install](05-troubleshooting/5-22-windows-node-git-error-windows-node.md)|📸待实操截图|报错截图|
|5.23|[Mac 权限与命令找不到报错 error-mac-permission-command-not-found](05-troubleshooting/5-23-mac-error-mac-permission-command-not.md)|✍️待新写|终端截图|
|5.24|[登录验证码收不到怎么办 error-login-code-not-received](05-troubleshooting/5-24-error-login-code-not-received.md)|✍️待新写|排查清单|

## 06 对比选型省钱（新增）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|6.19|[API 中转站怎么选避坑 倍率降智跑路 api-relay-choose-avoid-pitfalls](06-comparison/6-19-api-api-relay-choose-avoid-pitfalls.md)|📸待实操截图|S级；降智检测|
|6.20|[免费 API 低价套餐真相 free-api-cheap-plan-truth](06-comparison/6-20-api-free-api-cheap-plan-truth.md)|✍️待新写|S级；限制对照|

## 08 MCP 专题（新增）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|8.32|[Playwright MCP 浏览器自动化实操 playwright-mcp-browser-automation](08-mcp/8-32-playwright-mcp-playwright-mcp-browser-automation.md)|📸待实操截图|运行截图|

## 09 Skills 专题（新增）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|9.32|[Skills 安装来源安全避坑 skills-install-safety](09-skills/9-32-skills-skills-install-safety.md)|✍️待新写|来源检查清单|

## 11 实战应用（新增）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|11.32|[RAG 知识库最小闭环实操 rag-knowledge-base-minimal](11-practice/11-32-rag-rag-knowledge-base-minimal.md)|📸待实操截图|问答截图|
|11.33|[智能客服架构与成本估算 ai-customer-service-architecture-cost](11-practice/11-33-ai-customer-service-architecture-cost.md)|✍️待新写|架构图+成本表|
|11.34|[团队一人一 Key 限额分账 team-api-key-quota-billing](11-practice/11-34-key-team-api-key-quota-billing.md)|📸待实操截图|控制台截图|
|11.35|[提示词模板 12 个可复制 prompt-templates-12-copyable](11-practice/11-35-12-prompt-templates-12-copyable.md)|✍️待新写|模板库引流页|
# 每日写作规则（2027-01-01 全局评估沉淀，流量大粘度高优先）

## 定调
只搞流量大、粘度高的。S级=高搜索量（报错/配置/国内使用/对比避坑）+高粘度（系列连载、工具模板可收藏、持续更新清单/价格/模型页、社区承接）；低流量低粘度的素材型选题降级或砍。素材（sub2_doc）有无不决定选题，用户搜索需求决定。

## 流量/粘度依据（每类）
- 报错码页：流量高（CSDN 401/429/404系列、配置7.1万），粘度中（收藏随查、系列索引回访）-> S
- 国内配置保姆级：流量高（国内使用3.3万/1.1万、Claude国内1.9万），粘度高（连载路径、跟做）-> S
- 对比避坑/免费低价：流量高（选型搜索），粘度中高（价格/模型页持续更新、回访查价）-> S
- 工具模板/提示词/命令速查：流量中，粘度高（可收藏复制、awesome类资源仓证明）-> S/A
- 系列连载/学习路径：流量中，粘度高（追更、Star、社区承接）-> S/A
- 头部工具接入：流量中，粘度中 -> A；冷门工具逐个接入：流量低粘度低 -> 砍/合并矩阵
- 单图主题：流量分散，粘度低（看完即走），归卫星仓 -> 主仓砍
- MCP/Skills/Plugins单点：流量低，粘度中（进阶收藏）-> B，头部才写
- 泛实战/素材迁移：无搜索原话、无截图 -> 降级，不硬凑（堆量331篇2星为证）

## 选题原则
1. 先问用户会搜什么原话，再决定写什么；一个问题一篇（报错码逐个页），长尾合并矩阵/索引。
2. 主仓总纲hub+高频页，深挖归卫星仓互链不重复。
3. 每天10篇全部能实操截图；每篇漏斗：问题-解决-下一步-llai.pro入口，不硬广。
4. 粘度设计：每专题有连载序、模板/清单可收藏、价格模型页标注更新日期、文末社区/下一篇承接。

## 标题公式
配置：[工具]国内[安装/配置]教程保姆级：从[起点]到[跑通]（年份最新版）；报错：[码+原文]怎么办：[原因]+[改法]；对比：[A]vs[B]怎么选：价格额度效果实测；省钱：[免费/低价/够不够]真相；避坑：[中转/账号]怎么选避坑：信号清单。含搜索原话，不自嗨。

## 路径设计
01入门 -> 02 Codex/03 Claude二选一 -> 05报错随查 -> 06对比省钱 -> 04工具 -> 11实战 -> 07生图支线 -> 08 MCP -> 09 Skills -> 10进阶。先跑通再排错再选型后进阶。

## 优先级依据
S先写、A次写、B最后或合并；判断=CSDN阅读量+Google结果密度+llai.blog流量方向+可截图+不与卫星仓重复+可收藏/可更新/可连载。

## 每篇固定结构
搜索原话标题 -> 3步结论 -> 实操 -> 截图打码 -> 报错对照 -> 下一步/社区承接 -> llai.pro入口。

> 文末《全局修订版》：206篇活跃目标、专题目标/SAB、已砍降级、S级前20篇2天清单、新增42篇。以修订版为准，旧316为库存。






> 【顶部规则·流量大粘度高】S级=高搜索量(报错/配置/国内/对比避坑)+高粘度(连载/模板收藏/清单价格模型页持续更新/社区承接)；低流量低粘度素材型降级或砍。完整打法(选题原则/标题公式/路径/优先级/流量粘度依据)见文末《每日写作规则》与《全局修订版》，每日照此执行。

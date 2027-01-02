# Claude Code 国内怎么安装配置？从装好到能对话保姆级教程

> 上一篇讲 Codex，这一篇讲 Claude Code：安装命令、环境变量、第一次启动验证，一次走完。模型口径：`gpt-6.3-astra`；接口地址：`https://llai.pro/v1`。

## 3 步结论

1. 先装 Node.js LTS 并确认 `node -v`、`npm -v` 有输出，再全局安装 Claude Code，不要在没装 Node 的机器上硬试。
2. 配置靠三个环境变量：`ANTHROPIC_BASE_URL=https://llai.pro/v1`、`ANTHROPIC_AUTH_TOKEN` 放你的 Key、`ANTHROPIC_MODEL=gpt-6.3-astra`。
3. 在项目目录启动后先问只读问题验证，能正确说出项目结构再让它改代码；改配置后必须新开终端。

## 实操步骤

### 第 1 步：检查 Node 与 Git

```bash
node -v
npm -v
git --version
```

三条都有版本号再继续。没有 Node 就从 Node.js 官网装 LTS 版；装完关掉所有终端重开，再查一次。版本太旧时安装可能直接报错，先升级 Node，不要去改安装包本身。

### 第 2 步：安装 Claude Code

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

能输出版本号说明安装成功、命令进了 PATH。若报权限错误，先分清是 npm 全局目录权限还是网络问题；若报包不存在或版本冲突，先核对你当前版本的官方安装说明，包名和命令名以官方为准，不要运行来路不明的“一键脚本”。

### 第 3 步：准备 Key

到来啦API（https://llai.pro）注册，在控制台创建 API Key 并复制保存。Key 只放本机环境变量，不写进项目仓库、不发到群聊、不截图外发。

### 第 4 步：设置环境变量

Windows PowerShell（当前窗口临时生效，先验证再考虑写进系统环境变量）：

```powershell
$env:ANTHROPIC_BASE_URL = "https://llai.pro/v1"
$env:ANTHROPIC_AUTH_TOKEN = "把你的Key粘贴到这里"
$env:ANTHROPIC_MODEL = "gpt-6.3-astra"
```

macOS / Linux：

```bash
export ANTHROPIC_BASE_URL="https://llai.pro/v1"
export ANTHROPIC_AUTH_TOKEN="把你的Key粘贴到这里"
export ANTHROPIC_MODEL="gpt-6.3-astra"
```

检查是否写进去（只看地址和模型，Key 只看长度）：

```powershell
# Windows
echo $env:ANTHROPIC_BASE_URL
echo $env:ANTHROPIC_MODEL
echo $env:ANTHROPIC_AUTH_TOKEN.Length
```

```bash
# macOS / Linux
echo $ANTHROPIC_BASE_URL
echo $ANTHROPIC_MODEL
echo ${#ANTHROPIC_AUTH_TOKEN}
```

Key 长度为 0 就说明没写进去，常见原因是换了终端窗口——临时变量只在当前窗口有效。长期使用可把三行写进系统环境变量或 shell 配置文件，写完同样要新开终端。注意：同一台电脑上如果之前配过别的 `ANTHROPIC_BASE_URL`，旧值会覆盖你的预期，排查时先把三个变量的值打印出来核对（Key 只看长度）。

### 第 5 步：在项目里第一次启动

```bash
cd 你的项目目录
claude # 在项目目录启动 Claude Code
```

第一次启动可能询问主题、是否信任当前目录等，按提示选择即可；信任目录只对你自己的项目选“是”。进去后先发只读指令：

```text
先不要修改任何文件。请看一下这个项目，告诉我主要目录、入口文件和启动命令分别是什么。
```

回答与项目实际结构对得上，说明安装、地址、Key、模型都通了。之后再给小任务，并要求它说明改了哪些文件、如何验证；用 Git 管理的项目先确认工作区干净，方便对比 diff。

【待实操截图：终端 `claude --version` 输出；三个环境变量的检查输出（Key 只显示长度、不要露出原文，用户名打码）；Claude Code 回答只读指令、列出项目结构的成功画面。】

## 报错 / 翻车对照表

| 现象 | 先查什么 | 怎么处理 |
|---|---|---|
| `claude` 不是内部或外部命令 | npm 全局目录是否在 PATH | 重开终端；查 `npm config get prefix` 对应目录是否加入 PATH |
| 启动后一直要求登录 | 环境变量是否在当前窗口生效 | 在同一窗口打印三个变量核对，Key 长度不能为 0 |
| 401 / 403 | Key 是否完整、模型名是否写对 | 核对 `ANTHROPIC_MODEL=gpt-6.3-astra`，到来啦API控制台确认 Key 状态 |
| 404 / model not found | 地址是否多加路径 | `ANTHROPIC_BASE_URL` 只写 `https://llai.pro/v1` |
| 改了配置没生效 | 是否还在用旧终端/旧进程 | 关掉终端新开，在新窗口重新设置或确认系统变量 |
| 它改了不该改的文件 | 指令没写边界、没看 diff | 任务里写清范围；改完先 `git diff` 再决定是否保留 |

## 下一步

上一篇 S1 是 [Codex 国内完整教程总纲](../02-codex/2-23-codex-codex-china-complete-guide.md)，两个工具的思路一致：环境、安装、配置、只读验证。Claude Code 的深挖内容在卫星仓 [claude-code-guide-zh](https://github.com/jianghu-coder/claude-code-guide-zh)：先看 [CLAUDE.md 模板库](https://github.com/jianghu-coder/claude-code-guide-zh/blob/main/docs/a07-claude-md-templates.md) 让它按你的项目规矩干活，再看 [Claude Code 命令速查](https://github.com/jianghu-coder/claude-code-guide-zh/blob/main/docs/a08-claude-code-cheatsheet.md)。下一篇 S3 讲 ChatGPT 注册登录验证码怎么排查。

---

> **来啦API**：https://llai.pro ｜ OpenAI 兼容 `base_url`：`https://llai.pro/v1` ｜ 模型示例：`gpt-6.3-astra`
> 注册赠测试额度，起充 1 元，邀请返佣 10%；加 QQ 群 13909619 送 3 刀。API Key 只放在本机环境变量里，不要提交到仓库、不要发到群里。

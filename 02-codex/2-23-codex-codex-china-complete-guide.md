# Codex 国内怎么用？安装、配置 API 到第一条指令保姆级完整教程

> 适合第一次在国内电脑上用 Codex 的人：先装好，再把接口地址、Key、模型三件事配对，最后用一条只读指令验证。模型口径：`gpt-6.3-astra`；接口地址：`https://llai.pro/v1`。

## 3 步结论

1. 先确认本机有 Node.js 和 Git，终端能运行 `node -v`、`git --version`，再安装 Codex，不要跳过版本检查。
2. 配置只改三处：`base_url = "https://llai.pro/v1"`、环境变量里的 API Key、`model = "gpt-6.3-astra"`；Key 不要写进仓库文件。
3. 第一次只让它读项目、列文件、解释结构，确认能正常回复和读文件后，再让它改代码。

## 实操步骤

### 第 1 步：检查环境

Windows 用 PowerShell，macOS / Linux 用终端，逐条运行：

```bash
node -v
npm -v
git --version
```

三条都能输出版本号再继续。`node` 报错就先从 Node.js 官网装 LTS 版，装完关掉终端重开再查；`git` 报错就先装 Git。不要在旧终端窗口里反复试，PATH 往往还没刷新。

### 第 2 步：安装 Codex

```bash
npm install -g @openai/codex
codex --version
```

能看到版本号说明命令已进 PATH。若提示权限错误，先看报错里是 npm 全局目录权限还是网络问题，不要直接把来路不明的安装脚本粘进终端。安装方式以你当前版本官方说明为准，命令名或包名有变化时先核对再装。

### 第 3 步：准备 Key 并写入环境变量

到[来啦API](https://llai.pro)注册后在控制台创建 API Key，只复制一次并妥善保存。把 Key 放进环境变量，而不是写进 `config.toml` 提交到仓库：

```powershell
# Windows PowerShell（当前窗口临时生效）
$env:LLAI_API_KEY = "把你的Key粘贴到这里"
```

```bash
# macOS / Linux（当前终端临时生效）
export LLAI_API_KEY="把你的Key粘贴到这里"
```

确认能读到（只看前几位，不要把完整 Key 发给任何人）：Windows 运行 `echo $env:LLAI_API_KEY.Length` 看长度是否为 0；macOS / Linux 运行 `echo ${#LLAI_API_KEY}`。长度为 0 就是没写进去，先解决这一步再往下走。

### 第 4 步：写配置文件

Codex 的用户级配置一般在 `~/.codex/config.toml`（Windows 为 `C:\Users\你的用户名\.codex\config.toml`）。没有这个文件就新建，写入：

```toml
model = "gpt-6.3-astra"
model_provider = "llai"

[model_providers.llai]
name = "llai"
base_url = "https://llai.pro/v1"
env_key = "LLAI_API_KEY"
wire_api = "responses"
```

注意三点：`base_url` 结尾不要多加 `/chat/completions`；`env_key` 写的是环境变量名，不是 Key 本身；改完配置要新开终端再启动 Codex，旧进程不会自动重读。不同版本字段名可能略有差异，若启动时报配置字段错误，按报错提示对照你当前版本的配置说明调整，不要删掉 `base_url` 和 `env_key` 两行乱试。

### 第 5 步：进项目跑第一条指令

```bash
cd 你的项目目录
codex
```

进入交互界面后先发一条只读指令：

```text
先不要修改任何文件。请列出这个项目的主要目录，说明每个目录大概负责什么，并指出入口文件在哪里。
```

能正常回复、且说的文件和目录与你项目对得上，说明安装、Key、地址、模型四件事都通了。第二次再给小任务，并要求它改完列出改了哪些文件、怎么验证。

【待实操截图：终端里 `codex --version` 输出版本号的画面；`~/.codex/config.toml` 里 model、base_url、env_key 三行配置（Key 本身不在文件里，无需打码，但用户名可打码）；Codex 回答只读指令、列出项目目录的成功画面。】

## 报错 / 翻车对照表

| 现象 | 先查什么 | 怎么处理 |
|---|---|---|
| `codex` 不是内部或外部命令 | npm 全局目录是否在 PATH | 重开终端再试；仍不行就查 `npm config get prefix` 对应目录是否加入 PATH |
| 401 / Unauthorized | 环境变量是否为空、Key 是否复制完整 | 先查变量长度，再到来啦API控制台确认 Key 状态，必要时重新创建 |
| 403 / Forbidden | Key 权限、模型名是否写对 | 核对 `model = "gpt-6.3-astra"`，并确认该 Key 可用 |
| 404 / model not found | `base_url` 是否多加了路径、模型名拼写 | 地址只写 `https://llai.pro/v1`，模型名逐字核对 |
| 一直转圈无回复 | 网络、代理、终端是否走了旧配置 | 新开终端重试；先用浏览器打开 https://llai.pro 确认能访问 |
| 它直接改了文件 | 指令里没写边界 | 任务里明确写“先不要修改，只分析”，并用 Git 看 diff 后再决定保留 |

## 下一步

这篇是总纲：环境、安装、配置、验证四关都过了，再按问题去深挖。配置字段逐项解释和更多客户端接法，见卫星仓 [codex-api-guide-zh](https://github.com/jianghu-coder/codex-api-guide-zh)；任务怎么写才不翻车，看同仓 [Codex 任务提示词模板](https://github.com/jianghu-coder/codex-api-guide-zh/blob/main/b-advanced/b12-codex.md)；遇到 401/403，看 [Codex 401/403 排查](https://github.com/jianghu-coder/codex-api-guide-zh/blob/main/c-troubleshooting/c7-codex-401-403-key.md)。下一篇（S2）是 Claude Code 国内安装配置总纲，思路相同、配置位置不同。主仓内可继续看 [完整学习路径提纲](../OUTLINE.md)。

---

> **来啦API**：https://llai.pro ｜ OpenAI 兼容 `base_url`：`https://llai.pro/v1` ｜ 模型示例：`gpt-6.3-astra`
> 注册赠测试额度，起充 1 元，邀请返佣 10%；加 QQ 群 13909619 送 3 刀。API Key 只放在本机环境变量里，不要提交到仓库、不要发到群里。

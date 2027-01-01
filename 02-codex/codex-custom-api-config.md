# Codex CLI 自定义 API 配置

把 Codex CLI 接到 OpenAI 兼容的模型服务上，本质上只需要对齐四件事：请求地址、密钥、模型 ID、接口协议。本文以统一地址 `https://llai.pro/v1` 和模型 `gpt-6.3-astra` 为例，按顺序走完配置与验证。

## 适用人群

- 已安装 Codex CLI（终端执行 `codex --version` 有输出），想换用第三方模型服务的人。
- 在 Windows 上配置为主，macOS / Linux 步骤相同，仅路径与环境变量写法不同。
- 已经拿到一把 API Key，并确认它有目标模型的调用权限。

## 步骤一：准备配置目录

Codex 的用户级配置位于 `.codex` 目录：Windows 是 `%USERPROFILE%\.codex\config.toml`，macOS / Linux 是 `~/.codex/config.toml`。目录不存在先创建：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex" | Out-Null
```

```bash
mkdir -p ~/.codex
```

如果以前配过其他服务，先备份原有的 `config.toml` 与 `auth.json`，改坏了可以直接还原。

## 步骤二：写入模型配置

把下面内容写进 `config.toml`：

```toml
model = "gpt-6.3-astra"
model_provider = "llai"

[model_providers.llai]
name = "llai"
base_url = "https://llai.pro/v1"
env_key = "LLAI_API_KEY"
wire_api = "responses"
```

要点：`model_provider` 的值要与方括号中的名称一致；`base_url` 只写到 `/v1`，Codex 会自行追加 `/responses`；`env_key` 填的是环境变量名，不是密钥本身；`wire_api` 保持 `responses`。

## 步骤三：通过环境变量传入密钥

```powershell
$env:LLAI_API_KEY = "sk-你的密钥"
```

```bash
# macOS / Linux
export LLAI_API_KEY="sk-你的密钥"
```

上面写法只对当前终端有效。Windows 想长期生效，可写入用户环境变量，之后新开终端窗口再使用：

```powershell
[Environment]::SetEnvironmentVariable("LLAI_API_KEY", "sk-你的密钥", "User")
```

## 步骤四：启动并做最小验证

先进入项目目录，用严格模式启动一次，字段写错会直接报错，比静默忽略好排查：

```bash
codex --strict-config
```

进入界面后先发一个只读任务，例如「概括这个项目的目录结构，先不要改文件」。能正常回复，说明地址、密钥、模型与协议都已打通。也可以用非交互命令快速连通测试：

```bash
codex exec --skip-git-repo-check "请只回复：连接成功"
```

若提示本地缺少该模型的元数据（model metadata not found），这是本地参数表没有该模型，Codex 会用默认值继续请求，不影响使用。

## 常见坑

- **401 / 403**：密钥复制不完整、带了空格，或环境变量名与 `env_key` 不一致；也可能是密钥没有该模型权限。
- **模型不存在**：`model` 要写服务端真实的模型 ID（如 `gpt-6.3-astra`），不要写界面上的显示名称。
- **404**：多半是 `base_url` 重复拼了 `/v1` 或多加了 `/responses`。正确值就是 `https://llai.pro/v1`。
- **改完不生效**：旧进程不会重读配置，完全退出 Codex 与终端后重开。
- **文件存错名**：Windows 记事本容易存成 `config.toml.txt`，注意显示扩展名确认。
- **密钥泄露**：真实 Key 不要进 Git、README 或截图，展示时用 `sk-xxxxxx` 占位。

仍定位不了时运行 `codex doctor`，它会检查安装、配置、认证、沙箱与网络，比反复重装省时间。


---

## 相关搜索：Codex 配置教程、Codex 自定义 API、config.toml 怎么写、Codex 报错排查

- [Codex 专题](README.md) · [国内使用 ChatGPT / Codex](../01-getting-started/china-chatgpt-api-codex-setup.md) · [Codex API 报错排查](../05-troubleshooting/codex-api-troubleshooting.md)

## 来啦API：ChatGPT / Codex API 中转入口

- 官网注册：[https://llai.pro](https://llai.pro)（注册赠测试额度，起充 1 元，返佣 10%）
- OpenAI 兼容 `base_url`：`https://llai.pro/v1`
- 模型示例：`gpt-6.3-astra`

[← 返回本专题](README.md) · [返回仓库首页](../README.md)

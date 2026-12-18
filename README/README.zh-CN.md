# 🖥️ ASUS Display Control

![CLI](https://img.shields.io/badge/CLI-Windows%20%7C%20macOS-blue)
![MCP](https://img.shields.io/badge/MCP-dwc%20mcp-purple)
![License](https://img.shields.io/badge/license-Apache%202.0-green)

> 🌐 **语言**: [English](../README.md) · [繁體中文](./README.zh-TW.md) · **简体中文** · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md)

ASUS Display Control 让您通过脚本和 AI Agent 查询和更改 ASUS 显示器的设置。此存储库包含：

- 用于脚本和自动化的 [CLI](#cli)（`dwc`）；
- CLI 内置的 [MCP](#mcp)（`dwc mcp`），Claude、Codex、GitHub Copilot、Antigravity 等 AI Agent 可以直接调用；
- 供可在您电脑上运行 Shell 命令的 Agent 使用的 [Agent Skill](#agent-skill)；
- 可一次将以上三项安装到 AI Agent 的 [Agent Plugin](#agent-plugin)。

如果您偏好使用图形界面（GUI），可前往 ASUS 官方网站下载 [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/)。

## 📋 概述

| 目标用户 | 解决方案 | 功能说明 |
| --- | --- | --- |
| 企业 IT 管理员 | [CLI](#cli) + IT 工具 | 远程脚本、部署、审计，以及跨企业工作站的标准化显示器配置。 |
| 开发者 | [CLI](#cli) + 脚本 | 通过命令提示符、PowerShell 或脚本进行显示器控制自动化。 |
| AI Agent 用户 | [Agent Plugin](#agent-plugin)、[MCP](#mcp) 或 [Agent Skill](#agent-skill) | 通过 AI 助理以自然语言控制显示器。 |

## 🏢 企业 IT 管理

<img src="../image/IMG_DWC_CLI_Enterprise.png" alt="Enterprise IT Management" width="700">

使用 ASUS Display Control CLI 进行远程 IT 管理，并跨企业工作站统一标准化显示器配置。

### 典型用例

- 配置亮度、颜色预设、输入源、电源行为或 OSD 相关设置。
- 运行启动脚本、计划任务或企业管理工作流。
- 审计显示器设置和功能，用于库存盘点、合规检查或故障排除。
- 在新部署、替换设备或整个部门间标准化显示器配置。

### 企业部署

- 对于大规模部署，ASUS Display Control CLI 可通过现有的企业端点管理基础设施进行分发和执行，例如 Microsoft Intune、Microsoft Configuration Manager（SCCM）、PowerShell Remoting、SSH 或类似的企业管理工具。
- 请注意，ASUS Display Control CLI 仅提供各工作站的本地显示器控制。

## ⚙️ 系统要求

- CLI：Windows 10/11，或 macOS 13 及更高版本（Apple 芯片或 Intel）。
- plugin：Windows 10/11（x64），或 macOS 13 及更高版本（Apple 芯片或 Intel）。
- 支持 DDC/CI 的 ASUS 显示器。
- 在显示器 OSD 菜单中启用 DDC/CI。
- 支持 DDC/CI 传输的显示连接，例如 DisplayPort 或 HDMI。
- 自行添加 MCP 时：CLI 0.3.0 或更高版本。
- 使用 AI Agent 时：在连接显示器的那台电脑上运行的 Agent。请参阅[兼容 Agent](#-兼容-agent)。

## 📦 安装

共有四种安装方式：供 AI Agent 使用的三种方式，以及供脚本和 IT 工具使用的 CLI。使用 AI Agent 时请优先安装 plugin；如果您的 Agent 无法安装 plugin，再改用 MCP 或 Agent Skill。

| 您想做的事 | 安装方式 | 安装内容 |
| --- | --- | --- |
| 通过 plugin 方式安装到 AI Agent | [Agent Plugin](#agent-plugin)（推荐） | 一次安装 CLI、MCP 和 Agent Skill。 |
| 通过本地 MCP 方式安装到 AI Agent | [MCP](#mcp) | 只有 MCP。您需要先安装 CLI。 |
| 通过 Agent Skill 方式安装到 AI Agent | [Agent Skill](#agent-skill) | 只有 Agent Skill。Agent 会替您安装 CLI。 |
| 运行命令或脚本，或通过 IT 工具部署 | [CLI](#cli) | `dwc` 命令行工具。 |

> **重要：** MCP（`dwc mcp`）和 `dwc` 命令都必须在连接显示器的那台电脑上运行。只在云端运行的 Agent 无法连接到您的显示器。请参阅[兼容 Agent](#-兼容-agent)。

### Agent Plugin

这是 AI Agent 的推荐安装方式。plugin 已包含 CLI、MCP 和 Agent Skill，无需先安装 CLI。Agent 可以使用 MCP，也可以使用 Skill。支持 Windows x64 和 macOS（Apple 芯片和 Intel）。

请点击您使用的 Agent 以查看步骤。标有「通过 Agent Plugins」的 Agent 使用开放的 [Agent Plugins 1.0](https://agent-plugins.org) 格式；Claude 使用自己的 plugin 格式。

<details>
<summary><b>Claude Code</b>（终端）</summary>

```
/plugin install asus-display-control --marketplace ASUS-Display/asus-display-control
```

</details>

<details>
<summary><b>Claude Desktop、claude.ai 与 VS Code 扩展</b></summary>

1. 打开 plugin 管理界面：
   - Claude Desktop 与 claude.ai：打开 **Plugins**。
   - VS Code 扩展：输入 `/plugin`。
2. 添加 marketplace `ASUS-Display/asus-display-control`，然后安装 `asus-display-control`。在 Claude Desktop 与 claude.ai 中也可以下载 [asus-display-control-plugin.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/asus-display-control-plugin.zip)，然后选择 **Upload plugin** 上传。
3. 要在 Claude Desktop 或 claude.ai 的对话中使用 plugin，请让 Claude Desktop 在连接显示器的那台电脑上保持运行。然后在对话中点击 **+** → **Devices** → **Run tasks on**，并选择那台电脑。

</details>

<details>
<summary><b>OpenAI Codex</b>（通过 Agent Plugins）</summary>

```
codex plugin marketplace add ASUS-Display/asus-display-control
codex plugin add asus-display-control@asus-display
```

</details>

<details>
<summary><b>GitHub Copilot</b>（VS Code 与 Copilot CLI，通过 Agent Plugins）</summary>

Copilot CLI：

```
copilot plugin install ASUS-Display/asus-display-control:plugins/asus-display-control
```

VS Code：打开 **Customizations** → **Plugins** → **+**，输入 `https://github.com/ASUS-Display/asus-display-control`。

</details>

<details>
<summary><b>Google Antigravity CLI</b>（通过 Agent Plugins）</summary>

```
agy plugin install https://github.com/ASUS-Display/asus-display-control/tree/main/plugins/asus-display-control
```

</details>

更新或移除 plugin：

| Agent | 更新 | 移除 |
| --- | --- | --- |
| Claude Code | `claude plugin update asus-display-control@asus-display` | `claude plugin uninstall asus-display-control@asus-display` |
| OpenAI Codex | `codex plugin marketplace upgrade asus-display` | `codex plugin remove asus-display-control@asus-display` |

其他 Agent 请在各自的 plugin 设置中更新或移除。

### MCP

如果 Agent 无法安装 plugin，请自行添加 MCP。Agent 必须支持本地 MCP。

1. 安装 [CLI](#cli) 0.3.0 或更高版本。
2. 找出 `dwc.exe`（Windows）或 `dwc`（macOS）的完整路径：在 PowerShell 中运行 `(Get-Command dwc.exe).Source`，或在终端中运行 `command -v dwc`。
3. 在 Agent 中添加运行 `dwc mcp` 的本地 MCP。请将 `<dwc>` 替换为该完整路径。

   | Agent | 命令 |
   | --- | --- |
   | Claude Code | `claude mcp add --scope user asus-display -- "<dwc>" mcp` |
   | OpenAI Codex | `codex mcp add asus-display -- "<dwc>" mcp` |
   | GitHub Copilot CLI | `copilot mcp add asus-display -- "<dwc>" mcp` |
   | Google Antigravity | `agy mcp add asus-display "<dwc>" mcp` |

   其他 Agent 请将以下内容添加到它们的 MCP 配置文件中：

   ```json
   {
     "mcpServers": {
       "asus-display": {
         "type": "stdio",
         "command": "<dwc>",
         "args": ["mcp"]
       }
     }
   }
   ```

### Agent Skill

如果 Agent 无法安装 plugin，请自行添加 Skill。Agent 必须能直接在您的电脑上运行 Shell 命令。

将 [SKILL.md](../plugins/asus-display-control/skills/asus-display-control/SKILL.md) 复制到 `~/.claude/skills/asus-display-control/SKILL.md`（Claude Code），或 `~/.agents/skills/asus-display-control/SKILL.md`（Codex、Copilot CLI 等）。Agent 会自行安装 CLI，并替您运行 `dwc` 命令。

### CLI

适用于脚本、自动化和 IT 工具。

1. 从 [Releases](https://github.com/ASUS-Display/asus-display-control/releases/latest) 下载最新版本，然后解压。

   | 平台 | 下载 | 可执行文件 |
   | --- | --- | --- |
   | Windows | [dwc_win.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_win.zip) | `dwc.exe` |
   | macOS | [dwc_mac.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_mac.zip) | `dwc` |

2. 运行解压后文件夹中的安装脚本。安装后即可在任何目录运行 CLI，无需指定完整路径。

   | 平台 | 脚本 | 更新项目 |
   | --- | --- | --- |
   | Windows | `dwc\install.bat`(自动选择 `win-x64` 或 `win-x32`) | Windows 环境变量中的 `PATH` |
   | macOS | `macOS/install.sh` | 将 `dwc` 链接到 `/usr/local/bin`（默认）或 `~/.local/bin`（`--user`） |

3. 运行 [CLI 命令](#cli-命令)，确认 CLI 可以正常运行。

**注意**：在 Windows 上以默认方式（当前用户）安装后，请勿移动或删除该文件夹——若文件夹被移动或删除，CLI 将无法正常运行。`dwc\install.bat /system` 则会为所有用户安装，并将 CLI 复制到 `%ProgramFiles%\ASUS\DisplayControlAPI\`。在 macOS 上，`install.sh` 会复制 CLI，因此安装后可以删除该文件夹。

**卸载**：在 Windows 上，从用户 `PATH` 中移除 CLI 文件夹，再删除该文件夹。若是以 `/system` 安装，则改为从系统 `PATH` 中移除 `%ProgramFiles%\ASUS\DisplayControlAPI`，并删除该文件夹。在 macOS 上，在解压后的文件夹中运行 `sh macOS/uninstall.sh`；若已删除该文件夹，请重新下载并解压 `dwc_mac.zip`。

## 🚀 使用方法

### CLI 命令

打开**命令提示符**（Windows）或**终端**（macOS）并尝试以下命令：

| Windows | macOS | 说明 |
| --- | --- | --- |
| `dwc.exe help` | `dwc help` | 显示可用命令和语法 |
| `dwc.exe list` | `dwc list` | 列出所有已连接的 ASUS 显示器 |
| `dwc.exe info` | `dwc info` | 显示已连接显示器的详细信息 |
| `dwc.exe get brightness` | `dwc get brightness` | 读取当前亮度值 |
| `dwc.exe set brightness 60` | `dwc set brightness 60` | 将亮度设置为 60 |

如需命令语法、支持的属性及示例，请参阅 [CLI_REFERENCE.md](../docs/CLI_REFERENCE.zh-CN.md)。

<img src="../image/IMG_DWC_CLI_Example.png" alt="CLI Example" width="700">

### AI Agent 提示词

用自然语言请 AI 助理帮您控制显示器：

- 💬「调低显示器 2 的亮度。」
- 💬「显示当前输入源。」
- 💬「将所有显示器的亮度设置为 50。」
- 💬「查看这台显示器支持哪些设置。」

Agent 可以通过两种方式控制显示器：CLI 内置的 MCP（Model Context Protocol，`dwc mcp`），或运行 `dwc` 命令的 Agent Skill。

## 🤖 兼容 Agent

MCP 和 Agent Skill 都必须在您自己的电脑上运行，因为显示器的 DDC/CI 连接在那台电脑上。要使用 MCP，Agent 必须支持本地 MCP。

**✅ 可用**：

- Claude Code（Desktop App、CLI、VS Code）：MCP 或 Skill
- Claude Desktop 与 claude.ai 对话：仅限 MCP。条件是 Claude App 在该电脑上运行，并且对话指定在该电脑上运行任务
- Google Antigravity（Desktop App、CLI）：MCP 或 Skill
- OpenAI Codex（Desktop App、CLI）：MCP 或 Skill
- GitHub Copilot（VS Code、CLI）：MCP 或 Skill
- Cursor（Desktop App、CLI）：MCP 或 Skill
- OpenClaw、Hermes Agent：MCP 或 Skill

**❌ 不可用**（云端运行）：

- Cursor Cloud Agents
- GitHub Copilot Cloud Agents
- Google Jules
- Microsoft 365 Copilot
- OpenAI Codex Cloud

以上列表并不完整。如果不确定某个 Agent 是否可用，请确认它能否在您自己的电脑上运行本地 MCP 或本地 Shell 命令。

## 📚 文档

- [CLI 参考手册](../docs/CLI_REFERENCE.zh-CN.md)
- [Plugin](../plugins/asus-display-control/README.md)
- [AI Agent Skill](../plugins/asus-display-control/skills/asus-display-control/SKILL.md)
- [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/)

## 📄 许可证

本项目采用 Apache License 2.0 许可证。详情请参阅 [LICENSE](../LICENSE)。

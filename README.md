# 🖥️ ASUS Display Control

![CLI](https://img.shields.io/badge/CLI-Windows%20%7C%20macOS-blue)
![MCP](https://img.shields.io/badge/MCP-dwc%20mcp-purple)
![License](https://img.shields.io/badge/license-Apache%202.0-green)

🌐 **Language**: **English** · [繁體中文](./README/README.zh-TW.md) · [简体中文](./README/README.zh-CN.md) · [日本語](./README/README.ja.md) · [한국어](./README/README.ko.md) · [Español](./README/README.es.md)

ASUS Display Control lets you query and change ASUS monitor settings from scripts and AI agents. This repository includes:

- a [CLI](#cli) (`dwc`) for scripting and automation;
- [MCP](#mcp) built into the CLI (`dwc mcp`), which AI agents such as Claude, Codex, GitHub Copilot, and Antigravity can call directly;
- an [Agent Skill](#agent-skill) for agents that run shell commands on your computer;
- an [agent plugin](#agent-plugin) that installs all three in your AI agent in one step.

For users who prefer a GUI (Graphical User Interface), [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/) is available from the official ASUS site.

## 📋 Overview

| Target users | Solution | What it enables |
| --- | --- | --- |
| Enterprise IT managers | [CLI](#cli) + IT tools | Remote scripting, deployment, auditing, and standardized monitor configuration across corporate workstations. |
| Developers | [CLI](#cli) + Scripts | Monitor-control automation from Command Prompt, PowerShell, or scripts. |
| AI Agent users | [Agent plugin](#agent-plugin), [MCP](#mcp), or [Agent Skill](#agent-skill) | Natural-language monitor control through an AI assistant. |

## 🏢 Enterprise IT Management

<img src="image/IMG_DWC_CLI_Enterprise.png" alt="Enterprise IT Management" width="700">

Use ASUS Display Control CLI for remote IT management and standardized monitor configuration across corporate workstations.

### Typical Use Cases

- Configure brightness, color presets, input source, power behavior, or OSD-related settings.
- Run startup scripts, scheduled tasks, or enterprise management workflows.
- Audit monitor settings and capabilities for inventory, compliance, or troubleshooting purposes.
- Standardize monitor configurations across new deployments, replacement devices, or entire departments.

### Enterprise Deployment

- For large-scale deployments, ASUS Display Control CLI can be distributed and executed through existing corporate endpoint-management infrastructure, such as Microsoft Intune, Microsoft Configuration Manager (SCCM), PowerShell Remoting, SSH, or similar enterprise management tools.
- Note that ASUS Display Control CLI provides local monitor control on individual workstations only.

## ⚙️ Requirements

- CLI: Windows 10/11, or macOS 13 or later (Apple silicon or Intel).
- Plugin: Windows 10/11 (x64), or macOS 13 or later (Apple silicon or Intel).
- An ASUS monitor with DDC/CI support.
- DDC/CI enabled in the monitor OSD menu.
- A display connection that passes DDC/CI, such as DisplayPort or HDMI.
- To add MCP by hand: CLI 0.3.0 or later.
- For AI agents: an agent that runs on the computer that the monitor is plugged into. See [Compatible Agents](#-compatible-agents).

## 📦 Installation

There are four ways to install: three options for AI agents, and the CLI for scripts and IT tools. For an AI agent, install the plugin. If your agent cannot install it, use MCP or the Agent Skill.

| I want to... | Install | What you get |
| --- | --- | --- |
| Install in an AI agent as a plugin | [Agent Plugin](#agent-plugin) (recommended) | The CLI, MCP, and the Agent Skill, in one step. |
| Install in an AI agent as a local MCP | [MCP](#mcp) | MCP only. You install the CLI first. |
| Install in an AI agent as an Agent Skill | [Agent Skill](#agent-skill) | The Agent Skill only. The agent installs the CLI for you. |
| Run commands or scripts, or deploy with IT tools | [CLI](#cli) | The `dwc` command-line tool. |

> **Important:** MCP (`dwc mcp`) and the `dwc` commands must run on the computer that the monitor is plugged into. Agents that run only in the cloud cannot reach your monitor. See [Compatible Agents](#-compatible-agents).

### Agent Plugin

Recommended for AI agents. The plugin includes the CLI, MCP, and the Agent Skill, so you do not need to install the CLI first. Your agent can use either MCP or the skill. It works on Windows x64 and on macOS (Apple silicon and Intel).

Select your agent to see the steps. Agents marked "via Agent Plugins" use the open [Agent Plugins 1.0](https://agent-plugins.org) format; Claude uses its own plugin format.

<details>
<summary><b>Claude Code</b> (terminal)</summary>

```
/plugin install asus-display-control --marketplace ASUS-Display/asus-display-control
```

</details>

<details>
<summary><b>Claude Desktop, claude.ai, and the VS Code extension</b></summary>

1. Open the plugin manager:
   - Claude Desktop and claude.ai: open **Plugins**.
   - VS Code extension: type `/plugin`.
2. Add the marketplace `ASUS-Display/asus-display-control`, then install `asus-display-control`. In Claude Desktop and claude.ai, you can also download [asus-display-control-plugin.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/asus-display-control-plugin.zip) and upload it with **Upload plugin**.
3. To use the plugin in a Claude Desktop or claude.ai chat, keep Claude Desktop running on the computer that the monitor is plugged into. Then, in the chat, click **+** → **Devices** → **Run tasks on**, and select that computer.

</details>

<details>
<summary><b>OpenAI Codex</b> (via Agent Plugins)</summary>

```
codex plugin marketplace add ASUS-Display/asus-display-control
codex plugin add asus-display-control@asus-display
```

</details>

<details>
<summary><b>GitHub Copilot</b> (VS Code and Copilot CLI, via Agent Plugins)</summary>

Copilot CLI:

```
copilot plugin install ASUS-Display/asus-display-control:plugins/asus-display-control
```

VS Code: open **Customizations** → **Plugins** → **+**, and enter `https://github.com/ASUS-Display/asus-display-control`.

</details>

<details>
<summary><b>Google Antigravity CLI</b> (via Agent Plugins)</summary>

```
agy plugin install https://github.com/ASUS-Display/asus-display-control/tree/main/plugins/asus-display-control
```

</details>

To update or remove the plugin:

| Agent | Update | Remove |
| --- | --- | --- |
| Claude Code | `claude plugin update asus-display-control@asus-display` | `claude plugin uninstall asus-display-control@asus-display` |
| OpenAI Codex | `codex plugin marketplace upgrade asus-display` | `codex plugin remove asus-display-control@asus-display` |

In other agents, update or remove the plugin in their plugin settings.

### MCP

Add MCP yourself if your agent cannot install the plugin. The agent must support local MCP.

1. Install the [CLI](#cli), version 0.3.0 or later.
2. Find the full path of `dwc.exe` (Windows) or `dwc` (macOS): run `(Get-Command dwc.exe).Source` in PowerShell or `command -v dwc` in Terminal.
3. Add `dwc mcp` to your agent as a local MCP. Replace `<dwc>` with the full path.

   | Agent | Command |
   | --- | --- |
   | Claude Code | `claude mcp add --scope user asus-display -- "<dwc>" mcp` |
   | OpenAI Codex | `codex mcp add asus-display -- "<dwc>" mcp` |
   | GitHub Copilot CLI | `copilot mcp add asus-display -- "<dwc>" mcp` |
   | Google Antigravity | `agy mcp add asus-display "<dwc>" mcp` |

   For other agents, add this to their MCP configuration file:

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

Add the skill yourself if your agent cannot install the plugin. The agent must be able to run shell commands directly on your computer.

Copy [SKILL.md](plugins/asus-display-control/skills/asus-display-control/SKILL.md) to `~/.claude/skills/asus-display-control/SKILL.md` (Claude Code) or `~/.agents/skills/asus-display-control/SKILL.md` (Codex, Copilot CLI, and others). The agent installs the CLI and runs `dwc` commands for you.

### CLI

For scripts, automation, and IT tools.

1. Download the latest version from [Releases](https://github.com/ASUS-Display/asus-display-control/releases/latest), then unzip it.

   | Platform | Download | Executable |
   | --- | --- | --- |
   | Windows | [dwc_win.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_win.zip) | `dwc.exe` |
   | macOS | [dwc_mac.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_mac.zip) | `dwc` |

2. Run the install script in the unzipped folder. This allows you to run the CLI from any directory without specifying its full path.

   | Platform | Script | Updates |
   | --- | --- | --- |
   | Windows | `dwc\install.bat` (picks `win-x64` or `win-x32` automatically) | `PATH` in Windows Environment Variables |
   | macOS | `macOS/install.sh` | Links `dwc` into `/usr/local/bin` (default) or `~/.local/bin` (`--user`) |

3. Check that it works with the [CLI commands](#cli-commands).

**Note**: On Windows, do not move or delete the folder after a default (current-user) installation — the CLI will stop working if the folder is moved or removed. `dwc\install.bat /system` installs for all users and copies the CLI to `%ProgramFiles%\ASUS\DisplayControlAPI\` instead. On macOS, `install.sh` copies the CLI, so the folder can be deleted afterwards.

**Uninstall**: On Windows, remove the CLI folder from your user `PATH`, then delete the folder. After a `/system` install, remove `%ProgramFiles%\ASUS\DisplayControlAPI` from the system `PATH` and delete that folder instead. On macOS, run `sh macOS/uninstall.sh` in the unzipped folder; if you deleted the folder, download and unzip `dwc_mac.zip` again.

## 🚀 Usage

### CLI Commands

Open **Command Prompt** (Windows) or **Terminal** (macOS) and try:

| Windows | macOS | Description |
| --- | --- | --- |
| `dwc.exe help` | `dwc help` | Show available commands and syntax |
| `dwc.exe list` | `dwc list` | List all connected ASUS monitors |
| `dwc.exe info` | `dwc info` | Show detailed info for connected monitors |
| `dwc.exe get brightness` | `dwc get brightness` | Read current brightness value |
| `dwc.exe set brightness 60` | `dwc set brightness 60` | Set brightness to 60 |

For command syntax, supported properties, and examples, see [CLI_REFERENCE.md](docs/CLI_REFERENCE.md).

<img src="image/IMG_DWC_CLI_Example.png" alt="CLI Example" width="700">

### AI Agent Prompts

Ask an AI assistant to control your monitor in plain language:

- 💬 "Lower the brightness on monitor 2."
- 💬 "Show me the current input source."
- 💬 "Set all monitors to brightness 50."
- 💬 "Check what settings this monitor supports."

Your agent controls the monitor in one of two ways: through MCP (Model Context Protocol), which is built into the CLI (`dwc mcp`), or through an Agent Skill that runs `dwc` commands.

## 🤖 Compatible Agents

MCP and the Agent Skill must both run on your own computer, because that is where the monitor's DDC/CI connection is. To use MCP, the agent must support local MCP.

**✅ Works**:

- Claude Code (Desktop App, CLI, VS Code): MCP or skill
- Claude Desktop and claude.ai chat: MCP only, when the Claude app runs on the computer and the chat runs tasks on that computer
- Google Antigravity (Desktop App, CLI): MCP or skill
- OpenAI Codex (Desktop App, CLI): MCP or skill
- GitHub Copilot (VS Code, CLI): MCP or skill
- Cursor (Desktop App, CLI): MCP or skill
- OpenClaw, Hermes Agent: MCP or skill

**❌ Doesn't work** (cloud execution):

- Cursor Cloud Agents
- GitHub Copilot Cloud Agents
- Google Jules
- Microsoft 365 Copilot
- OpenAI Codex Cloud

This list isn't exhaustive. If you're unsure about a specific agent, check whether it can run local MCP or local shell commands on your own computer.

## 📚 Documentation

- [CLI Reference](docs/CLI_REFERENCE.md)
- [Plugin](plugins/asus-display-control/README.md)
- [AI Agent Skill](plugins/asus-display-control/skills/asus-display-control/SKILL.md)
- [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/)

## 📄 License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.

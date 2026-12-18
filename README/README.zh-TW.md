# 🖥️ ASUS Display Control

![CLI](https://img.shields.io/badge/CLI-Windows%20%7C%20macOS-blue)
![MCP](https://img.shields.io/badge/MCP-dwc%20mcp-purple)
![License](https://img.shields.io/badge/license-Apache%202.0-green)

> 🌐 **語言**: [English](../README.md) · **繁體中文** · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md)

ASUS Display Control 讓您透過腳本與 AI Agent 查詢和變更 ASUS 螢幕的設定。此儲存庫包含：

- 用於腳本與自動化的 [CLI](#cli)（`dwc`）；
- CLI 內建的 [MCP](#mcp)（`dwc mcp`），讓 Claude、Codex、GitHub Copilot、Antigravity 等 AI Agent 可以直接呼叫；
- 給可在您電腦上執行 Shell 指令的 Agent 使用的 [Agent Skill](#agent-skill)；
- 可一次將以上三項安裝到 AI Agent 的 [Agent Plugin](#agent-plugin)。

如果您偏好使用圖形介面（GUI），可前往 ASUS 官方網站下載 [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/)。

## 📋 概覽

| 目標使用者 | 解決方案 | 功能說明 |
| --- | --- | --- |
| 企業 IT 管理員 | [CLI](#cli) + IT 工具 | 遠端腳本、部署、稽核，以及跨企業工作站的標準化螢幕設定。 |
| 開發者 | [CLI](#cli) + 腳本 | 透過命令提示字元、PowerShell 或腳本進行螢幕控制自動化。 |
| AI Agent 使用者 | [Agent Plugin](#agent-plugin)、[MCP](#mcp) 或 [Agent Skill](#agent-skill) | 透過 AI 助理以自然語言控制螢幕。 |

## 🏢 企業 IT 管理

<img src="../image/IMG_DWC_CLI_Enterprise.png" alt="Enterprise IT Management" width="700">

使用 ASUS Display Control CLI 進行遠端 IT 管理，並跨企業工作站統一標準化螢幕設定。

### 典型使用情境

- 設定亮度、色彩預設、輸入來源、電源行為或 OSD 相關設定。
- 執行啟動腳本、排程任務或企業管理工作流程。
- 稽核螢幕設定與功能，用於庫存盤點、合規查核或故障排除。
- 在新部署、替換設備或整個部門間標準化螢幕設定。

### 企業部署

- 對於大規模部署，ASUS Display Control CLI 可透過現有的企業端點管理基礎設施進行發佈與執行，例如 Microsoft Intune、Microsoft Configuration Manager（SCCM）、PowerShell Remoting、SSH 或類似的企業管理工具。
- 請注意，ASUS Display Control CLI 僅提供個別工作站的本機螢幕控制。

## ⚙️ 系統需求

- CLI：Windows 10/11，或 macOS 13 以上版本（Apple 晶片或 Intel）。
- plugin：Windows 10/11（x64），或 macOS 13 以上版本（Apple 晶片或 Intel）。
- 支援 DDC/CI 的 ASUS 螢幕。
- 在螢幕 OSD 選單中啟用 DDC/CI。
- 支援 DDC/CI 傳輸的顯示連接，例如 DisplayPort 或 HDMI。
- 自行加入 MCP 時：CLI 0.3.0 以上版本。
- 使用 AI Agent 時：在接著螢幕的那台電腦上執行的 Agent。請參閱[相容 Agent](#-相容-agent)。

## 📦 安裝

共有四種安裝方式：供 AI Agent 使用的三種方式，以及供腳本與 IT 工具使用的 CLI。使用 AI Agent 時請優先安裝 plugin；如果您的 Agent 無法安裝 plugin，再改用 MCP 或 Agent Skill。

| 您想做的事 | 安裝方式 | 安裝內容 |
| --- | --- | --- |
| 透過 plugin 方式安裝到 AI Agent | [Agent Plugin](#agent-plugin)（建議） | 一次安裝 CLI、MCP 與 Agent Skill。 |
| 透過本機 MCP 方式安裝到 AI Agent | [MCP](#mcp) | 只有 MCP。您需要先安裝 CLI。 |
| 透過 Agent Skill 方式安裝到 AI Agent | [Agent Skill](#agent-skill) | 只有 Agent Skill。Agent 會替您安裝 CLI。 |
| 執行指令或腳本，或透過 IT 工具部署 | [CLI](#cli) | `dwc` 命令列工具。 |

> **重要：** MCP（`dwc mcp`）和 `dwc` 指令都必須在接著螢幕的那台電腦上執行。只在雲端執行的 Agent 無法連到您的螢幕。請參閱[相容 Agent](#-相容-agent)。

### Agent Plugin

這是 AI Agent 的建議安裝方式。plugin 已內含 CLI、MCP 與 Agent Skill，不需要先安裝 CLI。Agent 可以使用 MCP，也可以使用 Skill。支援 Windows x64 與 macOS（Apple 晶片與 Intel）。

請點選您使用的 Agent 以查看步驟。標示「透過 Agent Plugins」的 Agent 使用開放的 [Agent Plugins 1.0](https://agent-plugins.org) 格式；Claude 使用自己的 plugin 格式。

<details>
<summary><b>Claude Code</b>（終端機）</summary>

```
/plugin install asus-display-control --marketplace ASUS-Display/asus-display-control
```

</details>

<details>
<summary><b>Claude Desktop、claude.ai 與 VS Code 擴充套件</b></summary>

1. 開啟 plugin 管理介面：
   - Claude Desktop 與 claude.ai：開啟 **外掛程式**。
   - VS Code 擴充套件：輸入 `/plugin`。
2. 加入 marketplace `ASUS-Display/asus-display-control`，再安裝 `asus-display-control`。在 Claude Desktop 與 claude.ai 也可以下載 [asus-display-control-plugin.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/asus-display-control-plugin.zip)，再選擇 **Upload plugin** 上傳。
3. 要在 Claude Desktop 或 claude.ai 的對話中使用 plugin，請讓 Claude Desktop 在接著螢幕的那台電腦上保持執行。然後在對話中點選 **+** → **Devices** → **Run tasks on**，並選擇那台電腦。

</details>

<details>
<summary><b>OpenAI Codex</b>（透過 Agent Plugins）</summary>

```
codex plugin marketplace add ASUS-Display/asus-display-control
codex plugin add asus-display-control@asus-display
```

</details>

<details>
<summary><b>GitHub Copilot</b>（VS Code 與 Copilot CLI，透過 Agent Plugins）</summary>

Copilot CLI：

```
copilot plugin install ASUS-Display/asus-display-control:plugins/asus-display-control
```

VS Code：開啟 **Customizations** → **Plugins** → **+**，輸入 `https://github.com/ASUS-Display/asus-display-control`。

</details>

<details>
<summary><b>Google Antigravity CLI</b>（透過 Agent Plugins）</summary>

```
agy plugin install https://github.com/ASUS-Display/asus-display-control/tree/main/plugins/asus-display-control
```

</details>

更新或移除 plugin：

| Agent | 更新 | 移除 |
| --- | --- | --- |
| Claude Code | `claude plugin update asus-display-control@asus-display` | `claude plugin uninstall asus-display-control@asus-display` |
| OpenAI Codex | `codex plugin marketplace upgrade asus-display` | `codex plugin remove asus-display-control@asus-display` |

其他 Agent 請在各自的 plugin 設定中更新或移除。

### MCP

如果 Agent 無法安裝 plugin，請自行加入 MCP。Agent 必須支援本機 MCP。

1. 安裝 [CLI](#cli) 0.3.0 以上版本。
2. 找出 `dwc.exe`（Windows）或 `dwc`（macOS）的完整路徑：在 PowerShell 執行 `(Get-Command dwc.exe).Source`，或在終端機執行 `command -v dwc`。
3. 在 Agent 中加入執行 `dwc mcp` 的本機 MCP。請把 `<dwc>` 換成該完整路徑。

   | Agent | 指令 |
   | --- | --- |
   | Claude Code | `claude mcp add --scope user asus-display -- "<dwc>" mcp` |
   | OpenAI Codex | `codex mcp add asus-display -- "<dwc>" mcp` |
   | GitHub Copilot CLI | `copilot mcp add asus-display -- "<dwc>" mcp` |
   | Google Antigravity | `agy mcp add asus-display "<dwc>" mcp` |

   其他 Agent 請把以下內容加入它們的 MCP 設定檔：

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

如果 Agent 無法安裝 plugin，請自行加入 Skill。Agent 必須能直接在您的電腦上執行 Shell 指令。

把 [SKILL.md](../plugins/asus-display-control/skills/asus-display-control/SKILL.md) 複製到 `~/.claude/skills/asus-display-control/SKILL.md`（Claude Code），或 `~/.agents/skills/asus-display-control/SKILL.md`（Codex、Copilot CLI 等）。Agent 會自行安裝 CLI，並替您執行 `dwc` 指令。

### CLI

適用於腳本、自動化與 IT 工具。

1. 從 [Releases](https://github.com/ASUS-Display/asus-display-control/releases/latest) 下載最新版本，然後解壓縮。

   | 平台 | 下載 | 執行檔 |
   | --- | --- | --- |
   | Windows | [dwc_win.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_win.zip) | `dwc.exe` |
   | macOS | [dwc_mac.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_mac.zip) | `dwc` |

2. 執行解壓縮後資料夾中的安裝腳本。安裝後即可在任何目錄執行 CLI，無需指定完整路徑。

   | 平台 | 腳本 | 更新項目 |
   | --- | --- | --- |
   | Windows | `dwc\install.bat`(自動選擇 `win-x64` 或 `win-x32`) | Windows 環境變數中的 `PATH` |
   | macOS | `macOS/install.sh` | 把 `dwc` 連結到 `/usr/local/bin`（預設）或 `~/.local/bin`（`--user`） |

3. 執行 [CLI 指令](#cli-指令)，確認 CLI 可以正常運作。

**注意**：在 Windows 上以預設方式（目前使用者）安裝後，請勿移動或刪除該資料夾——若資料夾被移動或刪除，CLI 將無法正常運作。`dwc\install.bat /system` 則會為所有使用者安裝，並將 CLI 複製到 `%ProgramFiles%\ASUS\DisplayControlAPI\`。在 macOS 上，`install.sh` 會複製 CLI，因此安裝後可以刪除該資料夾。

**解除安裝**：在 Windows 上，從使用者 `PATH` 移除 CLI 資料夾，再刪除該資料夾。若是以 `/system` 安裝，則改為從系統 `PATH` 移除 `%ProgramFiles%\ASUS\DisplayControlAPI`，並刪除該資料夾。在 macOS 上，於解壓縮後的資料夾中執行 `sh macOS/uninstall.sh`；若已刪除該資料夾，請重新下載並解壓縮 `dwc_mac.zip`。

## 🚀 使用方式

### CLI 指令

開啟**命令提示字元**（Windows）或**終端機**（macOS）並嘗試以下指令：

| Windows | macOS | 說明 |
| --- | --- | --- |
| `dwc.exe help` | `dwc help` | 顯示可用指令與語法 |
| `dwc.exe list` | `dwc list` | 列出所有已連接的 ASUS 螢幕 |
| `dwc.exe info` | `dwc info` | 顯示已連接螢幕的詳細資訊 |
| `dwc.exe get brightness` | `dwc get brightness` | 讀取目前亮度值 |
| `dwc.exe set brightness 60` | `dwc set brightness 60` | 將亮度設為 60 |

如需指令語法、支援的屬性及範例，請參閱 [CLI_REFERENCE.md](../docs/CLI_REFERENCE.zh-TW.md)。

<img src="../image/IMG_DWC_CLI_Example.png" alt="CLI Example" width="700">

### AI Agent 提示詞

用自然語言請 AI 助理幫您控制螢幕：

- 💬「將螢幕 2 的亮度調低。」
- 💬「顯示目前的輸入來源。」
- 💬「將所有螢幕的亮度設為 50。」
- 💬「查看這台螢幕支援哪些設定。」

Agent 可以用兩種方式控制螢幕：CLI 內建的 MCP（Model Context Protocol，`dwc mcp`），或是執行 `dwc` 指令的 Agent Skill。

## 🤖 相容 Agent

MCP 與 Agent Skill 都必須在您自己的電腦上執行，因為螢幕的 DDC/CI 連線在那台電腦上。要使用 MCP，Agent 必須支援本機 MCP。

**✅ 可用**：

- Claude Code（Desktop App、CLI、VS Code）：MCP 或 Skill
- Claude Desktop 與 claude.ai 對話：僅限 MCP。條件是 Claude App 在該電腦上執行，而且對話指定在該電腦上執行任務
- Google Antigravity（Desktop App、CLI）：MCP 或 Skill
- OpenAI Codex（Desktop App、CLI）：MCP 或 Skill
- GitHub Copilot（VS Code、CLI）：MCP 或 Skill
- Cursor（Desktop App、CLI）：MCP 或 Skill
- OpenClaw、Hermes Agent：MCP 或 Skill

**❌ 不可用**（雲端執行）：

- Cursor Cloud Agents
- GitHub Copilot Cloud Agents
- Google Jules
- Microsoft 365 Copilot
- OpenAI Codex Cloud

以上清單並非完整列表。如果不確定某個 Agent 是否可用，請確認它能否在您自己的電腦上執行本機 MCP 或本機 Shell 指令。

## 📚 文件

- [CLI 參考手冊](../docs/CLI_REFERENCE.zh-TW.md)
- [Plugin](../plugins/asus-display-control/README.md)
- [AI Agent Skill](../plugins/asus-display-control/skills/asus-display-control/SKILL.md)
- [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/)

## 📄 授權

本專案採用 Apache License 2.0 授權。詳情請參閱 [LICENSE](../LICENSE)。

# 🖥️ ASUS Display Control

![CLI](https://img.shields.io/badge/CLI-Windows%20%7C%20macOS-blue)
![MCP](https://img.shields.io/badge/MCP-dwc%20mcp-purple)
![License](https://img.shields.io/badge/license-Apache%202.0-green)

> 🌐 **언어**: [English](../README.md) · [繁體中文](./README.zh-TW.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · **한국어** · [Español](./README.es.md)

ASUS Display Control을 사용하면 스크립트와 AI Agent에서 ASUS 모니터 설정을 조회하고 변경할 수 있습니다. 이 저장소에는 다음이 포함되어 있습니다:

- 스크립팅 및 자동화를 위한 [CLI](#cli)(`dwc`)
- Claude, Codex, GitHub Copilot, Antigravity 등의 AI Agent가 직접 호출할 수 있는 CLI 내장 [MCP](#mcp)(`dwc mcp`)
- 사용자의 컴퓨터에서 셸 명령을 실행하는 Agent를 위한 [Agent Skill](#agent-skill)
- 위 세 가지를 AI Agent에 한 번에 설치하는 [Agent Plugin](#agent-plugin)

GUI(그래픽 사용자 인터페이스)를 선호하는 경우, ASUS 공식 사이트에서 [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/)를 다운로드할 수 있습니다.

## 📋 개요

| 대상 사용자 | 솔루션 | 기능 |
| --- | --- | --- |
| 기업 IT 관리자 | [CLI](#cli) + IT 도구 | 기업 워크스테이션 전반의 원격 스크립팅, 배포, 감사 및 표준화된 모니터 구성. |
| 개발자 | [CLI](#cli) + 스크립트 | 명령 프롬프트, PowerShell 또는 스크립트를 통한 모니터 제어 자동화. |
| AI Agent 사용자 | [Agent Plugin](#agent-plugin), [MCP](#mcp) 또는 [Agent Skill](#agent-skill) | AI 어시스턴트를 통한 자연어 모니터 제어. |

## 🏢 기업 IT 관리

<img src="../image/IMG_DWC_CLI_Enterprise.png" alt="Enterprise IT Management" width="700">

ASUS Display Control CLI를 사용하여 원격 IT 관리와 기업 워크스테이션 전반의 표준화된 모니터 구성을 실현합니다.

### 주요 사용 사례

- 밝기, 색상 프리셋, 입력 소스, 전원 동작 또는 OSD 관련 설정을 구성합니다.
- 시작 스크립트, 예약된 작업 또는 기업 관리 워크플로를 실행합니다.
- 인벤토리 관리, 규정 준수 확인 또는 문제 해결을 위해 모니터 설정과 기능을 감사합니다.
- 신규 배포, 교체 장치 또는 전체 부서의 모니터 설정을 표준화합니다.

### 기업 배포

- 대규모 배포의 경우, ASUS Display Control CLI를 기존 기업 엔드포인트 관리 인프라(Microsoft Intune, Microsoft Configuration Manager(SCCM), PowerShell Remoting, SSH 등)를 통해 배포하고 실행할 수 있습니다.
- ASUS Display Control CLI는 개별 워크스테이션의 로컬 모니터 제어만 제공합니다.

## ⚙️ 요구 사항

- CLI: Windows 10/11 또는 macOS 13 이상(Apple 실리콘 또는 Intel).
- plugin: Windows 10/11(x64) 또는 macOS 13 이상(Apple 실리콘 또는 Intel).
- DDC/CI를 지원하는 ASUS 모니터.
- 모니터 OSD 메뉴에서 DDC/CI 활성화.
- DisplayPort 또는 HDMI와 같이 DDC/CI를 지원하는 디스플레이 연결.
- MCP를 직접 추가하는 경우: CLI 0.3.0 이상.
- AI Agent를 사용하는 경우: 모니터가 연결된 컴퓨터에서 실행되는 Agent. [호환 Agent](#-호환-agent)를 참조하십시오.

## 📦 설치

설치 방법은 네 가지입니다. AI Agent를 위한 세 가지 방법, 그리고 스크립트와 IT 도구를 위한 CLI가 있습니다. AI Agent에서 사용하려면 plugin을 설치하십시오. 사용 중인 Agent가 plugin을 설치할 수 없으면 MCP 또는 Agent Skill을 사용하십시오.

| 하려는 작업 | 설치 방법 | 설치되는 항목 |
| --- | --- | --- |
| plugin으로 AI Agent에 설치 | [Agent Plugin](#agent-plugin)(권장) | CLI, MCP, Agent Skill을 한 번에 설치합니다. |
| 로컬 MCP로 AI Agent에 설치 | [MCP](#mcp) | MCP만 설치됩니다. CLI를 먼저 설치해야 합니다. |
| Agent Skill로 AI Agent에 설치 | [Agent Skill](#agent-skill) | Agent Skill만 설치됩니다. CLI는 Agent가 설치합니다. |
| 명령어나 스크립트를 실행하거나 IT 도구로 배포 | [CLI](#cli) | `dwc` 명령줄 도구. |

> **중요:** MCP(`dwc mcp`)와 `dwc` 명령은 모두 모니터가 연결된 컴퓨터에서 실행되어야 합니다. 클라우드에서만 실행되는 Agent는 사용자의 모니터에 연결할 수 없습니다. [호환 Agent](#-호환-agent)를 참조하십시오.

### Agent Plugin

AI Agent에 권장하는 방법입니다. plugin에는 CLI, MCP, Agent Skill이 포함되어 있으므로 CLI를 먼저 설치할 필요가 없습니다. Agent는 MCP와 Skill 중 어느 쪽이든 사용할 수 있습니다. Windows x64와 macOS(Apple 실리콘 및 Intel)를 지원합니다.

사용 중인 Agent를 선택하면 단계가 표시됩니다. "Agent Plugins 방식"으로 표시된 Agent는 개방형 [Agent Plugins 1.0](https://agent-plugins.org) 형식을 사용합니다. Claude는 자체 plugin 형식을 사용합니다.

<details>
<summary><b>Claude Code</b>(터미널)</summary>

```
/plugin install asus-display-control --marketplace ASUS-Display/asus-display-control
```

</details>

<details>
<summary><b>Claude Desktop, claude.ai 및 VS Code 확장 프로그램</b></summary>

1. plugin 관리 화면을 엽니다:
   - Claude Desktop 및 claude.ai: **Plugins**를 엽니다.
   - VS Code 확장 프로그램: `/plugin`을 입력합니다.
2. marketplace `ASUS-Display/asus-display-control`를 추가한 다음 `asus-display-control`을 설치합니다. Claude Desktop 및 claude.ai에서는 [asus-display-control-plugin.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/asus-display-control-plugin.zip)을 다운로드한 다음 **Upload plugin**으로 업로드할 수도 있습니다.
3. Claude Desktop 또는 claude.ai 채팅에서 plugin을 사용하려면 모니터가 연결된 컴퓨터에서 Claude Desktop을 계속 실행해 둡니다. 그런 다음 채팅에서 **+** → **Devices** → **Run tasks on**을 클릭하고 해당 컴퓨터를 선택합니다.

</details>

<details>
<summary><b>OpenAI Codex</b>(Agent Plugins 방식)</summary>

```
codex plugin marketplace add ASUS-Display/asus-display-control
codex plugin add asus-display-control@asus-display
```

</details>

<details>
<summary><b>GitHub Copilot</b>(VS Code 및 Copilot CLI, Agent Plugins 방식)</summary>

Copilot CLI:

```
copilot plugin install ASUS-Display/asus-display-control:plugins/asus-display-control
```

VS Code: **Customizations** → **Plugins** → **+**를 열고 `https://github.com/ASUS-Display/asus-display-control`를 입력합니다.

</details>

<details>
<summary><b>Google Antigravity CLI</b>(Agent Plugins 방식)</summary>

```
agy plugin install https://github.com/ASUS-Display/asus-display-control/tree/main/plugins/asus-display-control
```

</details>

plugin 업데이트 및 제거:

| Agent | 업데이트 | 제거 |
| --- | --- | --- |
| Claude Code | `claude plugin update asus-display-control@asus-display` | `claude plugin uninstall asus-display-control@asus-display` |
| OpenAI Codex | `codex plugin marketplace upgrade asus-display` | `codex plugin remove asus-display-control@asus-display` |

다른 Agent에서는 각 Agent의 plugin 설정에서 업데이트하거나 제거하십시오.

### MCP

Agent가 plugin을 설치할 수 없는 경우 MCP를 직접 추가하십시오. Agent는 로컬 MCP를 지원해야 합니다.

1. [CLI](#cli) 0.3.0 이상을 설치합니다.
2. `dwc.exe`(Windows) 또는 `dwc`(macOS)의 전체 경로를 확인합니다. PowerShell에서는 `(Get-Command dwc.exe).Source`를, 터미널에서는 `command -v dwc`를 실행합니다.
3. `dwc mcp`를 실행하는 로컬 MCP를 Agent에 추가합니다. `<dwc>`는 해당 전체 경로로 바꾸십시오.

   | Agent | 명령어 |
   | --- | --- |
   | Claude Code | `claude mcp add --scope user asus-display -- "<dwc>" mcp` |
   | OpenAI Codex | `codex mcp add asus-display -- "<dwc>" mcp` |
   | GitHub Copilot CLI | `copilot mcp add asus-display -- "<dwc>" mcp` |
   | Google Antigravity | `agy mcp add asus-display "<dwc>" mcp` |

   다른 Agent의 경우 MCP 구성 파일에 다음 내용을 추가하십시오:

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

Agent가 plugin을 설치할 수 없는 경우 Skill을 직접 추가하십시오. Agent는 사용자의 컴퓨터에서 직접 셸 명령을 실행할 수 있어야 합니다.

[SKILL.md](../plugins/asus-display-control/skills/asus-display-control/SKILL.md)를 `~/.claude/skills/asus-display-control/SKILL.md`(Claude Code) 또는 `~/.agents/skills/asus-display-control/SKILL.md`(Codex, Copilot CLI 등)에 복사하십시오. Agent가 CLI를 설치하고 `dwc` 명령을 대신 실행합니다.

### CLI

스크립트, 자동화, IT 도구용입니다.

1. [Releases](https://github.com/ASUS-Display/asus-display-control/releases/latest)에서 최신 버전을 다운로드한 다음 압축을 풉니다.

   | 플랫폼 | 다운로드 | 실행 파일 |
   | --- | --- | --- |
   | Windows | [dwc_win.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_win.zip) | `dwc.exe` |
   | macOS | [dwc_mac.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_mac.zip) | `dwc` |

2. 압축을 푼 폴더에 있는 설치 스크립트를 실행합니다. 설치 후에는 전체 경로를 지정하지 않고 모든 디렉터리에서 CLI를 실행할 수 있습니다.

   | 플랫폼 | 스크립트 | 업데이트 항목 |
   | --- | --- | --- |
   | Windows | `dwc\install.bat` (`win-x64` 또는 `win-x32` 자동 선택) | Windows 환경 변수의 `PATH` |
   | macOS | `macOS/install.sh` | `dwc`를 `/usr/local/bin`(기본) 또는 `~/.local/bin`(`--user`)에 연결 |

3. [CLI 명령어](#cli-명령어)로 정상적으로 작동하는지 확인합니다.

**참고**: Windows에서 기본(현재 사용자) 설치를 한 후에는 폴더를 이동하거나 삭제하지 마십시오 — 폴더가 이동되거나 삭제되면 CLI가 작동하지 않습니다. `dwc\install.bat /system`은 모든 사용자용으로 설치하며 CLI를 `%ProgramFiles%\ASUS\DisplayControlAPI\`에 복사합니다. macOS에서는 `install.sh`가 CLI를 복사하므로 설치 후 폴더를 삭제해도 됩니다.

**제거**: Windows에서는 사용자 `PATH`에서 CLI 폴더를 제거한 다음 폴더를 삭제하십시오. `/system`으로 설치한 경우에는 대신 시스템 `PATH`에서 `%ProgramFiles%\ASUS\DisplayControlAPI`를 제거하고 해당 폴더를 삭제하십시오. macOS에서는 압축을 푼 폴더에서 `sh macOS/uninstall.sh`를 실행하십시오. 폴더를 이미 삭제했다면 `dwc_mac.zip`을 다시 다운로드하여 압축을 푸십시오.

## 🚀 사용 방법

### CLI 명령어

**명령 프롬프트**(Windows) 또는 **터미널**(macOS)을 열고 시도해 보세요:

| Windows | macOS | 설명 |
| --- | --- | --- |
| `dwc.exe help` | `dwc help` | 사용 가능한 명령어 및 구문 표시 |
| `dwc.exe list` | `dwc list` | 연결된 ASUS 모니터 목록 표시 |
| `dwc.exe info` | `dwc info` | 연결된 모니터의 상세 정보 표시 |
| `dwc.exe get brightness` | `dwc get brightness` | 현재 밝기 값 읽기 |
| `dwc.exe set brightness 60` | `dwc set brightness 60` | 밝기를 60으로 설정 |

명령어 구문, 지원되는 속성 및 예제는 [CLI_REFERENCE.md](../docs/CLI_REFERENCE.ko.md)를 참조하십시오.

<img src="../image/IMG_DWC_CLI_Example.png" alt="CLI Example" width="700">

### AI Agent 프롬프트

AI 어시스턴트에게 자연어로 모니터 제어를 요청할 수 있습니다:

- 💬 "모니터 2의 밝기를 낮춰 주세요."
- 💬 "현재 입력 소스를 보여 주세요."
- 💬 "모든 모니터의 밝기를 50으로 설정해 주세요."
- 💬 "이 모니터가 지원하는 설정을 확인해 주세요."

Agent는 CLI에 내장된 MCP(Model Context Protocol, `dwc mcp`) 또는 `dwc` 명령을 실행하는 Agent Skill 중 하나를 통해 모니터를 제어합니다.

## 🤖 호환 Agent

MCP와 Agent Skill은 모두 사용자 본인의 컴퓨터에서 실행되어야 합니다. 모니터의 DDC/CI 연결이 그 컴퓨터에 있기 때문입니다. MCP를 사용하려면 Agent가 로컬 MCP를 지원해야 합니다.

**✅ 사용 가능**:

- Claude Code(Desktop App, CLI, VS Code): MCP 또는 Skill
- Claude Desktop 및 claude.ai 채팅: MCP만 가능. Claude 앱이 해당 컴퓨터에서 실행 중이고, 채팅이 해당 컴퓨터에서 작업을 실행하는 경우에 한합니다
- Google Antigravity(Desktop App, CLI): MCP 또는 Skill
- OpenAI Codex(Desktop App, CLI): MCP 또는 Skill
- GitHub Copilot(VS Code, CLI): MCP 또는 Skill
- Cursor(Desktop App, CLI): MCP 또는 Skill
- OpenClaw, Hermes Agent: MCP 또는 Skill

**❌ 사용 불가**(클라우드 실행):

- Cursor Cloud Agents
- GitHub Copilot Cloud Agents
- Google Jules
- Microsoft 365 Copilot
- OpenAI Codex Cloud

위 목록은 전체 목록이 아닙니다. 특정 Agent를 사용할 수 있는지 확실하지 않다면, 해당 Agent가 본인 컴퓨터에서 로컬 MCP나 로컬 셸 명령을 실행할 수 있는지 확인하세요.

## 📚 문서

- [CLI 참조 문서](../docs/CLI_REFERENCE.ko.md)
- [Plugin](../plugins/asus-display-control/README.md)
- [AI Agent Skill](../plugins/asus-display-control/skills/asus-display-control/SKILL.md)
- [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/)

## 📄 라이선스

Apache License 2.0에 따라 라이선스가 부여됩니다. 자세한 내용은 [LICENSE](../LICENSE)를 참조하십시오.

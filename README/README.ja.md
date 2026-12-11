# 🖥️ ASUS Display Control

![CLI](https://img.shields.io/badge/CLI-Windows%20%7C%20macOS-blue)
![MCP](https://img.shields.io/badge/MCP-dwc%20mcp-purple)
![License](https://img.shields.io/badge/license-Apache%202.0-green)

> 🌐 **言語**: [English](../README.md) · [繁體中文](./README.zh-TW.md) · [简体中文](./README.zh-CN.md) · **日本語** · [한국어](./README.ko.md) · [Español](./README.es.md)

ASUS Display Control を使うと、スクリプトや AI Agent から ASUS モニターの設定を照会・変更できます。このリポジトリには次のものが含まれています：

- スクリプトや自動化のための [CLI](#-cli-クイックスタート)（`dwc`）
- Claude、Codex、GitHub Copilot、Antigravity などの AI Agent から直接呼び出せる、CLI 内蔵の [MCP](#-ai-agent)（`dwc mcp`）
- お使いのコンピューター上でシェルコマンドを実行する Agent 向けの [Agent Skill](#またはagent-skill-を手動で追加する)

GUI（グラフィカルユーザーインターフェース）をご希望の方は、ASUS 公式サイトから [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/) をダウンロードできます。

## 📋 概要

| 対象ユーザー | ソリューション | できること |
| --- | --- | --- |
| 企業 IT 管理者 | [CLI](#-cli-クイックスタート) + IT ツール | 企業ワークステーション全体のリモートスクリプト、デプロイ、監査、および標準化されたモニター設定。 |
| 開発者 | [CLI](#-cli-クイックスタート) + スクリプト | コマンドプロンプト、PowerShell、またはスクリプトからのモニター制御の自動化。 |
| AI Agent ユーザー | [MCP](#-ai-agent) または [Agent Skill](#またはagent-skill-を手動で追加する) | AI アシスタントを通じた自然言語によるモニター制御。 |

## 🏢 企業 IT 管理

<img src="../image/IMG_DWC_CLI_Enterprise.png" alt="Enterprise IT Management" width="700">

ASUS Display Control CLI を使用して、リモート IT 管理と企業ワークステーション全体の標準化されたモニター設定を実現します。

### 主なユースケース

- 輝度、カラープリセット、入力ソース、電源動作、または OSD 関連設定を構成する。
- スタートアップスクリプト、スケジュールタスク、または企業管理ワークフローを実行する。
- インベントリ管理、コンプライアンス確認、またはトラブルシューティングのためにモニター設定と機能を監査する。
- 新規デプロイ、交換デバイス、または部門全体のモニター設定を標準化する。

### 企業展開

- 大規模展開では、ASUS Display Control CLI を既存の企業エンドポイント管理インフラ（Microsoft Intune、Microsoft Configuration Manager（SCCM）、PowerShell Remoting、SSH など）を通じて配布・実行できます。
- ASUS Display Control CLI は、個々のワークステーション上のローカルモニター制御のみを提供することに注意してください。

## 🚀 CLI クイックスタート

### CLI ダウンロード

最新版は [Releases](https://github.com/ASUS-Display/asus-display-control/releases/latest) からダウンロードしてください：

| プラットフォーム | ダウンロード | 実行ファイル |
| --- | --- | --- |
| Windows | [dwc_win.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_win.zip) | `dwc.exe` |
| macOS | [dwc_mac.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_mac.zip) | `dwc` |

### CLI インストール

インストール後は、フルパスを指定せずに任意のディレクトリから CLI を実行できます。
インストールスクリプトは解凍したフォルダーに含まれています。

| プラットフォーム | スクリプト | 更新内容 |
| --- | --- | --- |
| Windows | `dwc\install.bat`(`win-x64` / `win-x32` を自動選択) | Windows 環境変数の `PATH` |
| macOS | `macOS/install.sh` | `dwc` を `/usr/local/bin`(既定)または `~/.local/bin`(`--user`)にリンク |

**注意**: Windows で既定（現在のユーザー）のインストールを行った後は、フォルダーを移動または削除しないでください — フォルダーが移動または削除されると CLI は動作しなくなります。`dwc\install.bat /system` を使うとすべてのユーザー向けにインストールされ、CLI は `%ProgramFiles%\ASUS\DisplayControlAPI\` にコピーされます。macOS では `install.sh` が CLI をコピーするため、インストール後はフォルダーを削除できます。

**アンインストール**: Windows では、ユーザーの `PATH` から CLI のフォルダーを外してから、そのフォルダーを削除します。`/system` でインストールした場合は、代わりにシステムの `PATH` から `%ProgramFiles%\ASUS\DisplayControlAPI` を外し、そのフォルダーを削除します。macOS では、展開したフォルダーで `sh macOS/uninstall.sh` を実行します。フォルダーを削除済みの場合は、`dwc_mac.zip` をもう一度ダウンロードして展開してください。

### CLI コマンド

**コマンドプロンプト**（Windows）または**ターミナル**（macOS）を開いて試してみてください：

| Windows | macOS | 説明 |
| --- | --- | --- |
| `dwc.exe help` | `dwc help` | 利用可能なコマンドと構文を表示 |
| `dwc.exe list` | `dwc list` | 接続中の ASUS モニターを一覧表示 |
| `dwc.exe info` | `dwc info` | 接続中のモニターの詳細情報を表示 |
| `dwc.exe get brightness` | `dwc get brightness` | 現在の輝度値を読み取る |
| `dwc.exe set brightness 60` | `dwc set brightness 60` | 輝度を 60 に設定する |

コマンド構文、サポートされているプロパティ、および使用例については、[CLI_REFERENCE.md](../docs/CLI_REFERENCE.ja.md) を参照してください。

<img src="../image/IMG_DWC_CLI_Example.png" alt="CLI Example" width="700">

## 🤖 AI Agent

AI アシスタントに、自然な言葉でモニターの操作を頼めます：

- 💬「モニター 2 の輝度を下げてください。」
- 💬「現在の入力ソースを表示してください。」
- 💬「すべてのモニターの輝度を 50 に設定してください。」
- 💬「このモニターがサポートしている設定を確認してください。」

Agent は、CLI に内蔵された MCP（Model Context Protocol、`dwc mcp`）、または `dwc` コマンドを実行する Agent Skill のどちらかを通じてモニターを制御します。

> **重要：** MCP（`dwc mcp`）と `dwc` コマンドは、どちらもモニターが接続されているコンピューター上で実行する必要があります。クラウド上だけで動作する Agent は、お使いのモニターに接続できません。

### Agent plugin のインストール

plugin には CLI、MCP、Agent Skill が含まれているため、先に CLI をインストールする必要はありません。Agent は MCP と Skill のどちらでも使用できます。Windows x64 と macOS（Apple シリコンと Intel）に対応しています。「Agent Plugins 経由」と表示されている Agent は、オープンな [Agent Plugins 1.0](https://agent-plugins.org) 形式を使用します。Claude は独自の plugin 形式を使用します。

<details>
<summary><b>Claude Code</b></summary>

```
/plugin install asus-display-control --marketplace ASUS-Display/asus-display-control
```

</details>

<details>
<summary><b>Claude Desktop と claude.ai</b></summary>

1. Claude Desktop で **Customize** → **Plugins** を開き、marketplace `ASUS-Display/asus-display-control` を追加してから、`asus-display-control` をインストールします。[asus-display-control-plugin.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/asus-display-control-plugin.zip) をダウンロードし、**Upload plugin** からアップロードすることもできます。
2. モニターが接続されているコンピューターで、Claude Desktop を起動したままにします。
3. チャットで **+** → **Devices** → **Run tasks on** をクリックし、そのコンピューターを選択します。

</details>

<details>
<summary><b>OpenAI Codex</b>（Agent Plugins 経由）</summary>

```
codex plugin marketplace add ASUS-Display/asus-display-control
codex plugin add asus-display-control@asus-display
```

</details>

<details>
<summary><b>GitHub Copilot</b>（VS Code と Copilot CLI、Agent Plugins 経由）</summary>

Copilot CLI：

```
copilot plugin install ASUS-Display/asus-display-control:plugins/asus-display-control
```

VS Code：**Customizations** → **Plugins** → **+** を開き、`https://github.com/ASUS-Display/asus-display-control` を入力します。

</details>

<details>
<summary><b>Google Antigravity CLI</b>（Agent Plugins 経由）</summary>

```
agy plugin install https://github.com/ASUS-Display/asus-display-control/tree/main/plugins/asus-display-control
```

</details>

plugin の更新と削除:

| Agent | 更新 | 削除 |
| --- | --- | --- |
| Claude Code | `claude plugin update asus-display-control@asus-display` | `claude plugin uninstall asus-display-control@asus-display` |
| OpenAI Codex | `codex plugin marketplace upgrade asus-display` | `codex plugin remove asus-display-control@asus-display` |

その他の Agent では、それぞれの plugin 設定で更新または削除してください。

### または、MCP を手動で追加する

[CLI](#-cli-クイックスタート) 0.3.0 以降をインストールしてから、`dwc mcp` を実行するローカル（stdio）MCP を Agent に追加します。`<dwc>` は、`dwc.exe`（Windows）または `dwc`（macOS）のフルパスに置き換えてください。パスを調べるには、PowerShell で `(Get-Command dwc.exe).Source` を、ターミナルで `command -v dwc` を実行します。

| Agent | コマンド |
| --- | --- |
| Claude Code | `claude mcp add --scope user asus-display -- "<dwc>" mcp` |
| OpenAI Codex | `codex mcp add asus-display -- "<dwc>" mcp` |
| GitHub Copilot CLI | `copilot mcp add asus-display -- "<dwc>" mcp` |
| Google Antigravity | `agy mcp add asus-display "<dwc>" mcp` |

その他の Agent では、次の内容を MCP 設定ファイルに追加してください：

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

### または、Agent Skill を手動で追加する

Agent が plugin をインストールできない場合は、Skill を手動で追加してください。Agent は、お使いのコンピューター上で直接シェルコマンドを実行できる必要があります。

[SKILL.md](../plugins/asus-display-control/skills/asus-display-control/SKILL.md) を `~/.claude/skills/asus-display-control/SKILL.md`（Claude Code）、または `~/.agents/skills/asus-display-control/SKILL.md`（Codex、Copilot CLI など）にコピーしてください。Agent が CLI をインストールし、代わりに `dwc` コマンドを実行します。

### 互換性のある Agent

どちらの方法も、お使いのコンピューター上で実行する必要があります。モニターの DDC/CI 接続は、そのコンピューターにあるためです。MCP を使用するには、Agent がローカル（stdio）MCP に対応している必要があります。

**✅ 利用可能**：

- Claude Code（Desktop App、CLI）：MCP または Skill
- Claude Desktop と claude.ai のチャット：MCP のみ。Claude アプリがそのコンピューターで動作し、チャットがそのコンピューターでタスクを実行する場合に限ります
- Google Antigravity（Desktop App、CLI）：MCP または Skill
- OpenAI Codex（Desktop App、CLI）：MCP または Skill
- GitHub Copilot（VS Code、CLI）：MCP または Skill
- Cursor（Desktop App、CLI）：MCP または Skill
- OpenClaw、Hermes Agent：MCP または Skill

**❌ 利用不可**（クラウド実行）：

- Cursor Cloud Agents
- GitHub Copilot Cloud Agents
- Google Jules
- Microsoft 365 Copilot
- OpenAI Codex Cloud

このリストは網羅的ではありません。特定の Agent が使えるか不明な場合は、その Agent がお使いのコンピューター上でローカル MCP またはローカルのシェルコマンドを実行できるかを確認してください。

## ⚙️ 必要環境

- CLI：Windows 10/11、または macOS 13 以降（Apple シリコンまたは Intel 搭載の Mac）。
- plugin：Windows 10/11（x64）、または macOS 13 以降（Apple シリコンまたは Intel 搭載の Mac）。
- DDC/CI をサポートする ASUS モニター。
- モニターの OSD メニューで DDC/CI が有効になっていること。
- DisplayPort または HDMI など、DDC/CI を通過するディスプレイ接続。
- MCP を手動で追加する場合：CLI 0.3.0 以降。

## 📚 ドキュメント

- [CLI リファレンス](../docs/CLI_REFERENCE.ja.md)
- [Plugin](../plugins/asus-display-control/README.md)
- [AI Agent Skill](../plugins/asus-display-control/skills/asus-display-control/SKILL.md)
- [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/)

## 📄 ライセンス

Apache License 2.0 の下でライセンスされています。詳細については [LICENSE](../LICENSE) を参照してください。

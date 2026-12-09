> 🌐 **言語**: [English](CLI_REFERENCE.md) · [繁體中文](CLI_REFERENCE.zh-TW.md) · [简体中文](CLI_REFERENCE.zh-CN.md) · **日本語** · [한국어](CLI_REFERENCE.ko.md) · [Español](CLI_REFERENCE.es.md)

# ASUS Display Control CLI リファレンス

このドキュメントでは、ASUS Display Control CLI のコマンド構文について説明します。

対象バージョン: `0.3.0`

ダウンロードとインストール手順については、[README.md](../../README/README.ja.md#-cli-クイックスタート) を参照してください。

## 使用方法

### Windows

```powershell
dwc.exe <command> [options]
```

### macOS

```bash
dwc <command> [options]
```

## グローバルオプション

| オプション | 説明 |
| --- | --- |
| `-h`, `--help` | ヘルプ情報を表示します。 |
| `-v`, `--version` | CLI バージョンを表示します。 |
| `-id`, `--id <id>` | 特定のモニターを ID で指定します。 |
| `<id>` | `--id <id>` の省略形。例: `dwc.exe info 1`。 |
| `--all` | すべてのモニターに適用します。これがデフォルトの対象です。 |

コマンド名と、ヘルプおよびバージョンのフラグでは、大文字と小文字は区別されません（`dwc.exe HELP`、`dwc.exe -V`）。

モニター選択に関する注意事項:

- コマンドはデフォルトで検出されたすべてのモニターを対象とします。
- 特定の 1 台を対象にするには `--id <id>` を使用します。
- `--all` と `--id` を同時に指定しないでください。
- `--id` を使用する前に `dwc.exe list` を実行してモニター ID を確認してください。
- モニター ID はモニターのデバイス ID の順に割り当てられるため、モニターの接続方法が変わらない限り、ID は変わりません。

## コマンド

| コマンド | 構文 | 説明 |
| --- | --- | --- |
| `help` | `dwc.exe help [<command>]` | ヘルプ情報、または 1 つのコマンドのヘルプを表示します（`dwc.exe <command> --help` と同じ）。 |
| `list` | `dwc.exe list` | 検出されたすべてのモニターと ID を一覧表示します。 |
| `info` | `dwc.exe info [options]` | モデル、シリアル番号、ファームウェアなどのモニター情報を表示します。 |
| `get` | `dwc.exe get <prop> [options]` | プロパティの現在の値を取得します。 |
| `set` | `dwc.exe set <prop> <value> [options]` | プロパティを指定した値に設定します。 |
| `reset-all` | `dwc.exe reset-all [options]` | すべての設定を工場出荷時の状態にリセットします。 |
| `reset-color` | `dwc.exe reset-color [options]` | カラー設定を工場出荷時の状態にリセットします。 |
| `reset-mode` | `dwc.exe reset-mode [options]` | 現在のモードを工場出荷時の状態にリセットします。 |
| `getcaps` | `dwc.exe getcaps [options]` | 生の VCP 機能文字列を取得します。 |
| `getvcp` | `dwc.exe getvcp <code> [options]` | 生の VCP コードの値を取得します。 |
| `setvcp` | `dwc.exe setvcp <code> <value> [options]` | 生の VCP コードの値を設定します。 |
| `mcp` | `dwc.exe mcp` | AI エージェント向けに、stdin/stdout 上の MCP サーバーとして実行します。[MCP サーバーモード](#mcp-サーバーモード) を参照してください。 |

### VCP コード

`getvcp` と `setvcp` の `<code>` は `0x00` から `0xFF` までの VCP コードで、`0x10` のように `0x` に続けて 1～2 桁の 16 進数で記述します。「VCP 10」は通常 `0x10` を意味するため、`0x` プレフィックスのないコードは終了コード `2` で拒否されます。VCP `0x10` には `0x10` と、10 進数の 10 には `0x0A` と記述してください。`setvcp` の `<value>` には 10 進数または `0x` 付きの 16 進数を指定できます。

### すべてのモニターでの出力

`--id` を指定しない `get <prop>` と `getvcp <code>` は、モニターごとに 1 行を出力します。読み取りに失敗した場合はそのモニターの行で報告され、コマンドは `1` で終了します:

```text
Monitor 1: 80
Monitor 2: Failed (code: 30) Unsupported VCP code
```

## 使用例

```powershell
dwc.exe list
dwc.exe info
dwc.exe info --id 1
dwc.exe help getvcp

dwc.exe get Brightness
dwc.exe set Brightness 80
dwc.exe get Brightness --id 1
dwc.exe set Brightness 80 --id 1

dwc.exe set InputSource 17 --id 1
dwc.exe set Crosshair 11 --id 1
dwc.exe set FPS 1 --id 1

dwc.exe getcaps --id 1
dwc.exe getvcp 0x10 --id 1
dwc.exe setvcp 0x10 80 --id 1

dwc.exe reset-all --id 1
```

## プロパティリファレンス

サポートされるプロパティは、ASUS モニターのモデル、ファームウェア、入力モード、接続経路によって異なります。プロパティがサポートされていない場合は、`dwc.exe --help`、`dwc.exe getcaps`、またはモデル固有のドキュメントで対応状況を確認してください。

### 画像とカラー

| プロパティ | 値 |
| --- | --- |
| `Brightness` | 輝度レベル、`0-100`。 |
| `BlueLightFilter` | ブルーライトフィルターレベル、`0:OFF`、`1-Max`。 |
| `Contrast` | コントラストレベル、`0-100`。 |
| `ColorTemp` | `3:4000K`、`4:5000K`、`5:6500K`、`6:7500K`、`7:8200K`、`8:9300K`、`9:10000K`、`11:User`。 |
| `Gamma` | ガンマカーブ、`1.8`、`2.0`、`2.2`、`2.4`、`2.6`。これ以外の小数点付きの値は拒否されます。 |
| `Hue` | 色相、`0-100`。 |
| `Saturation` | 彩度、`0-100`。 |
| `Sharpness` | OSD に表示されるシャープネス、`0-100`。[OSD 値](#osd-値) を参照してください。 |
| `RedGain`、`GreenGain`、`BlueGain` | RGB ゲイン、`0-100`。 |
| `RedOffset`、`GreenOffset`、`BlueOffset` | RGB オフセット、`0-100`。 |
| `Overdrive` | OSD に表示される応答速度の改善 / Trace Free、`0:OFF` から OSD の最大値まで（例: `0-100`）。[OSD 値](#osd-値) を参照してください。 |
| `BlackLevel` | ProArt のみ: OSD に表示される Black Level Signal（例: `0-240`、10 刻み）。[OSD 値](#osd-値) および [VCP 0xF2](#vcp-0xf2-の意味はシリーズによって異なる) を参照してください。 |
| `ShadowBoost` | シャドウブースト、`0:OFF`、`1-Max`。 |
| `FrameRateBoost` | デュアルモードフレームレートブースト、`0:OFF`、`1:ON`。 |
| `DynamicDimming` | ダイナミックディミング、`0:OFF`、`1-Max`。 |
| `ASCR` | ASUS スマートコントラスト比、`0:OFF`、`1:ON`。 |
| `Uniformity` | ユニフォーミティ補正、`0:OFF`、`1:ON`。 |
| `ColorAugmentationRed`、`ColorAugmentationGreen`、`ColorAugmentationYellow`、`ColorAugmentationBlue` | OSD に表示される Eye Care Color Augmentation、`0` から Max × 10 まで、10 刻み。 |

#### OSD 値

`Sharpness`、`Overdrive`、`BlackLevel` および `ColorAugmentation` 系のプロパティは、モニターのオンスクリーンメニュー（OSD）に表示される数値を使用します。`get` はその数値を出力し、`set` はその数値を受け取ります。多くのモニターではこの数値が生の VCP 値と異なるため、CLI はモニターが報告する最大値に基づいて変換します:

| プロパティ | VCP | 変換 |
| --- | --- | --- |
| `Sharpness` | `0x87` | モニターが報告する最大値が 10 以下の場合は ×10、それ以外は 1:1。 |
| `Overdrive` | `0xE0` | 最大値 10 では ×10、最大値 5 では ×20、それ以外は 1:1。 |
| `BlackLevel` | `0xF2` | ProArt のみ: 最大値が 100 未満の場合は ×10、それ以外は 1:1。 |
| `ColorAugmentationRed`、`Green`、`Yellow`、`Blue` | `0x59`、`0x5B`、`0x5A`、`0x5D` | 常に ×10。 |

OSD のステップ単位に一致しない値は終了コード `2` で拒否され、何も書き込まれません。たとえば、最大値 5（20 刻み）のモニターで `dwc.exe set Overdrive 50` を実行すると拒否されます。生の VCP 値を扱うには `getvcp` と `setvcp` を使用してください。

### 表示モード

| プロパティ | 値 |
| --- | --- |
| `Splendid` | ZenScreen およびビジネス向けプリセット: `1:Theater`、`2:Scenery`、`3:sRGB`、`4:Standard`、`5:Game`、`6:Night View`、`7:Reading`、`8:Darkroom`。 |
| `GameVisual` | ROG/TUF ゲーミング向けプリセット: `1:Cinema`、`2:Scenery`、`3:sRGB`、`4:User`、`5:Racing`、`6:RTS/RPG`、`7:FPS`、`8:MOBA`、`9:Night Vision`、`10:sRGB Calibration`。 |
| `ProArtPreset` | ProArt プリセット: `0:Native`、`1:sRGB`、`2:AdobeRGB`、`3:Rec.2020`、`4:DCI-P3`、`5:DICOM`、`6:Rec.709`。 |
| `InputRange` | `0:Auto`、`1:Full`、`2:Limited 16-235`、`3:Limited 16-254`、`4:SDI Full`。 |
| `DualDisplay` | ZenScreen（Portable）のみ、デュアルディスプレイモード: `1:Mirroring`、`2:Expansion`、`3:Sequence`、`4:Alone USB-C-1 & USB-C-2`、`5:Alone USB-C-1 & HDMI`、`6:Alone USB-C-2 & HDMI`。[VCP 0xF2](#vcp-0xf2-の意味はシリーズによって異なる) を参照してください。 |
| `PxPMode` | PIP/PBP モード: `0:OFF`、`1:PIP Top-Right`、`2:PIP Top-Left`、`3:PIP Bottom-Right`、`4:PIP Bottom-Left`、`5:PBP Left/Right Equal`、`6:PBP Left Large`、`7:PBP Right Large`、`8:Frame x4 (2x2)`、`9:Frame x3 (Left Large, Right Top, Right Bottom)`、`10:Frame x3 (Right Large, Left Top, Left Bottom)`。 |
| `PIPSize` | PIP サイズ、`0:OFF`、`1:Small`、`2:Medium`、`3:Large`。 |

### システム設定

| プロパティ | 値 |
| --- | --- |
| `AudioVolume` | スピーカー音量、`0-100`。 |
| `PowerSaving` | 電源モード、`0:Standard/Performance`、`1:PowerSaving`。 |
| `UsageTime` | 総使用時間（時間単位）、読み取り専用。 |
| `PowerIndicator` | 電源 LED インジケーター、`0:OFF`、`1:ON`。 |
| `PowerKeyLock` | 電源キーロック、`0:OFF`、`1:ON`。 |
| `KeyLock` | キーロック、`0:OFF`、`1:ON`。 |
| `SoundMute` | サウンドミュート、`0:OFF`、`1:ON`。 |
| `InputDetection` | 入力自動検出、`0:OFF`、`1:ON`。 |
| `InputSource` | 映像入力: `1:VGA`、`15:DP-1`、`16:DP-2`、`17:HDMI-1`、`18:HDMI-2`、`19:HDMI-3`、`21:TB-1`、`22:TB-2`、`26:USBC-1`、`27:USBC-2`、`30:SDI-1`、`31:SDI-2`。`get` は現在の入力のみを出力します。VCP 値全体を確認するには `dwc.exe getvcp 0x60` を使用してください。 |
| `OSDTransparency` | OSD 透明度、`0-Max`。 |
| `OSDTimeout` | OSD タイムアウト（秒）、`0-Max`。 |
| `OSDLanguage` | `1:ChineseTraditional`、`2:English`、`3:French`、`4:German`、`5:Italian`、`6:Japanese`、`7:Korean`、`8:Portuguese`、`9:Russian`、`10:Spanish`、`12:Turkish`、`13:ChineseSimplified`、`17:Croatian`、`18:Czech`、`20:Dutch`、`26:Hungarian`、`30:Polish`、`31:Romanian`、`35:Thai`、`36:Ukrainian`、`37:Vietnamese`、`38:Persian`、`39:Indonesian`。 |
| `EZOSD` | 簡易 OSD メニュー操作: `0:Close Menu`、`1:Show Menu`、`2:Up`、`3:Down`、`4:Right`、`5:Left`、`6:Enter`、`7:Back`。 |

### GamePlus と QuickFit

| プロパティ | 値 |
| --- | --- |
| `FPS` | FPS カウンター、`0:OFF`、`1:Numerical`、`2:Bar Graph`。 |
| `Timer` | タイマーオーバーレイ、`0:OFF`、`1:30s`、`2:40s`、`3:50s`、`4:60s`、`5:90s`。 |
| `Crosshair` | クロスヘアオーバーレイ: `0:OFF`、`7:Blue dot`、`8:Green dot`、`9:Blue target`、`10:Green target`、`11:Blue crosshair`、`12:Green crosshair`。 |
| `DisplayAlignment` | ディスプレイアライメント、`0:OFF`、`1:ON`。 |

### Gaming AI とリフレッシュ

| プロパティ | 値 |
| --- | --- |
| `AIGameVisual` | Gaming: AI GameVisual、`0:OFF`、`1:ON`。 |
| `AIMOBAMapHelper` | Gaming: AI MOBA Map Helper、`0:OFF`、`1:ON`。 |
| `RapidRendering` | Rapid Rendering / ComfortRate: `0:OFF`、`16:Native`、`17:FreeSync Premium Pro`、`18:Up to 240Hz`、`19:Up to 120Hz`。MainStream の ComfortRate: `0:OFF`、`1-Max`。CLI は、モニターのファームウェアが使用する VCP コード（`0xC5` または `0xB3`）を選択します。 |

### OSD ショートカットキー

`Shortcut1` と `Shortcut2` は、各 OSD ショートカットキーに割り当てる機能を設定します。同じ VCP コードを共有しますが、互いに影響せず個別に設定できます。`0` はすべてのシリーズで「Not set」（未設定）を意味し、それ以外の値はシリーズによって異なります:

| 値 | Gaming | ProArt | MainStream | Portable |
| --- | --- | --- | --- | --- |
| `1` | GamePlus | User 1 | QuickFit | OSD Auto Rotation |
| `2` | GameVisual | User 2 | Splendid | Splendid |
| `3` | Brightness | Brightness | Brightness | Brightness |
| `4` | Mute | Energy Saving | Energy Saving | - |
| `5` | Shadow Boost | Motion Sync | Rest Reminder | Display Settings (Dual Display) |
| `6` | Contrast | Contrast | Contrast | Contrast |
| `7` | Input Select | Input Select | Input Select | Input Select |
| `8` | HDR Setting | HDR Setting | - | - |
| `9` | Blue Light Filter | Blue Light Filter | Blue Light Filter | Blue Light Filter |
| `10` | Color Temp. | Color Temp. | Color Temp. | Color Temp. |
| `11` | Volume | Volume | Volume | Volume |
| `12` | KVM | ProArt Preset | Color Augmentation | - |
| `13` | Smart KVM | - | Nano-ion | - |
| `14` | Frame Rate Boost | PIP/PBP | PIP/PBP | - |
| `15` | Pixel Cleaning | User 3 | - | - |
| `16` | Customized Settings-1 | EOTF (Gamma) | - | - |
| `17` | Customized Settings-2 | - | - | - |
| `21` | Saturation | - | - | - |

### Aura ライティング（Gaming）

これらのプロパティは Gaming モニター専用です。[VCP 0xF2](#vcp-0xf2-の意味はシリーズによって異なる) を参照してください。

| プロパティ | 値 |
| --- | --- |
| `AuraColor` | Aura カラー: `0:OFF`、`1:Red`、`2:Green`、`3:Blue`、`4:Cyan`、`5:Magenta`、`6:Yellow`。 |
| `AuraMode` | Aura モード: `0:OFF`、`1:Aura Sync (Armoury Crate)`、`2:Aura RGB - Rainbow`、`3:Aura RGB - Color Cycle`、`4:Aura RGB - Static`、`5:Aura RGB - Breathing`、`6:Aura RGB - Strobing`。 |

#### VCP 0xF2 の意味はシリーズによって異なる

VCP `0xF2` はシリーズごとに異なる設定を制御しますが、CLI はシリーズを確認しません。誤ったシリーズでプロパティを使用すると、別の設定を読み書きしてしまいます。たとえば、Gaming モニターで `dwc.exe set BlackLevel 0` を実行すると、Aura ライティングが変更されます。

| シリーズ | VCP `0xF2` | プロパティ |
| --- | --- | --- |
| Gaming | Aura ライティング | `AuraMode`、`AuraColor` |
| Portable（ZenScreen） | デュアルディスプレイ | `DualDisplay` |
| ProArt | Black Level Signal | `BlackLevel` |

### 近接センサー（Gaming、ProArt）

`ProximityDistance` と `ProximityScreenOffTime` は同じ VCP コードを共有しますが、互いに影響せず個別に設定できます。

| プロパティ | 値 |
| --- | --- |
| `ProximityDistance` | 検出距離: `0:OFF`、`1:Max 120 cm`、`2:Max 90 cm`、`3:Max 60 cm`、`255:Tailored`。 |
| `ProximityScreenOffTime` | 画面オフまでの時間（分）、`0:OFF`、`1-255`。 |

### ProArt セルフキャリブレーション

| プロパティ | 値 |
| --- | --- |
| `SelfCalStart` | セルフキャリブレーション実行方法: `0:OFF`、`1:Start with warm up`、`2:Start without warm up`。 |
| `SelfCalTarget` | セルフキャリブレーション対象（ビットマスク）。対象とする項目の値を合計して指定します: `0x01:sRGB`、`0x02:Adobe RGB`、`0x04:Rec.2020`、`0x08:DCI-P3`、`0x10:DICOM`、`0x20:Rec.709`、`0x40:HDR_PQ`、`0x80:HDR_HLG`（例: `0x48` = DCI-P3 + HDR_PQ）。 |
| `SelfCalRoutine` | セルフキャリブレーション繰り返しモード: `0:Off`、`1:Single`、`2:Daily`、`3:Every 7 days`、`4:Every 14 days`、`5:Every 28 days`。 |
| `SelfCalSystemDate` | セルフキャリブレーションシステム日付（ビット単位）: `[4:0]:Day`、`[8:5]:Month`、`[15:9]:Years since 2000`。 |
| `SelfCalSystemClock` | セルフキャリブレーションシステム時刻（ビット単位）: `[5:0]:Minute`、`[10:6]:Hour`。 |
| `SelfCalApptDate` | セルフキャリブレーション予約日付（ビット単位）: `[4:0]:Day`、`[8:5]:Month`、`[15:9]:Years since 2000`。 |
| `SelfCalApptClock` | セルフキャリブレーション予約時刻（ビット単位）: `[5:0]:Minute`、`[10:6]:Hour`。 |
| `SelfCalFWVersion` | セルフキャリブレーション MCU ファームウェアバージョン、読み取り専用。 |

### ProArt KVM と M-Model

`KVMUpstream1Source` と `KVMUpstream2Source` は同じ VCP コードを共有しますが、互いに影響せず個別に設定できます。

| プロパティ | 値 |
| --- | --- |
| `KVMUpstream1Source` | KVM アップストリーム 1 のソース: `0:Auto`、それ以外は `InputSource` の値（例: `15:DP-1`、`17:HDMI-1`、`21:TB-1`）。 |
| `KVMUpstream2Source` | KVM アップストリーム 2 のソース: `0:Auto`、それ以外は `InputSource` の値。 |
| `MModelColorData` | M-Model カラーデータ、上位バイトがシリーズ、下位バイトがモデル: `0x0100:MacBook Default`、`0x0101-0x0105:MacBook Pro M1-M5`、`0x0200:iPhone Default`、`0x0201-0x0203:iPhone 16-18`、`0x0300:iPad Default`。 |

### OLED 機能

| プロパティ | 値 |
| --- | --- |
| `OledAntiFlicker` | OLED アンチフリッカーレベル、`0:OFF`、`1:ON`。 |
| `OledScreenMove` | OLED 画面移動、`0-Max`。 |
| `OledWarningTimer` | OLED ピクセルクリーニングリマインダー（時間単位）、`0-Max`。 |
| `OledPixelClean` | OLED ピクセルクリーニング、`0:Stop`、`1:Start`。 |
| `OledDisplaySaver` | OLED ディスプレイセーバー、`0:OFF`、`1:ON`。 |
| `OledScreenDimming` | OLED スクリーンセーバーの画面減光、`0:OFF`、`1:ON`。 |
| `OledUniformBrightness` | OLED 均一輝度、`0:OFF`、`1:ON`。 |
| `OledOuterDimming` | OLED スクリーンセーバーの外周減光、`0:OFF`、`1:ON`。 |
| `OledGlobalDimming` | OLED スクリーンセーバーの全体減光、`0:OFF`、`1:ON`。 |
| `OledLogoDetection` | OLED 自動ロゴ輝度のロゴ検出、`0:OFF`、`1:ON`。 |
| `OledTaskbarDetection` | OLED 自動ロゴ輝度のタスクバー検出、`0:OFF`、`1:ON`。 |
| `OledBoundaryDetection` | OLED 自動ロゴ輝度の境界検出、`0:OFF`、`1:ON`。 |

## MCP サーバーモード

`dwc.exe mcp` は CLI を stdin/stdout 上の [MCP](https://modelcontextprotocol.io)（Model Context Protocol）サーバーとして実行し、AI エージェントがモニターを一覧表示したり、その設定を読み取り・変更したりできるようにします。他のランタイムは不要です。エージェントの設定で CLI 自体を指定してください。

```json
{
  "mcpServers": {
    "asus-display": {
      "command": "C:\\Users\\<you>\\Tools\\dwc\\win-x64\\dwc.exe",
      "args": ["mcp"]
    }
  }
}
```

macOS では、`command` に `/usr/local/bin/dwc` などの `dwc` のパスを指定します。

### ツール

| ツール | 引数 | 対応するコマンド |
| --- | --- | --- |
| `list_monitors` | なし | `dwc.exe list`（シリアル番号は含みません）。以降の呼び出しで使用するモニター ID を確定します。 |
| `get_monitor_info` | `id`（省略可） | `dwc.exe info` |
| `get_property` | `property`、`id`（省略可） | `dwc.exe get` |
| `set_property` | `property`、`value`、`id`（省略可） | `dwc.exe set` |
| `get_capabilities` | `id`（省略可） | `dwc.exe getcaps` |
| `get_vcp` | `code`、`id`（省略可） | `dwc.exe getvcp`。`code` は `"0x10"` のような文字列です。 |
| `set_vcp` | `code`、`value`、`id`（省略可） | `dwc.exe setvcp` |
| `reset_settings` | `scope`（`all`、`color` または `mode`）、`id`（省略可） | `dwc.exe reset-all`、`reset-color`、`reset-mode` |
| `get_cli_help` | なし | `dwc.exe help` |
| `diagnose` | なし | トラブルシューティング用に、CLI バージョン、OS とアーキテクチャ、検出されたモニター数を返します。 |

注意事項:

- ツールは、同じコマンドを実行したときに CLI が出力するテキストを返します。0 以外の終了コードで終了するコマンドは、エラー結果として返されます。
- `id` を指定しない場合、読み取り系のツールはすべてのモニターを対象とします。`set_property`、`set_vcp`、`reset_settings` は、`id` を指定しない場合、接続されているモニターがちょうど 1 台のときにのみ実行されます。
- `list_monitors` の後にモニター構成が変わった場合、その ID にもう存在しないモニターを対象とする呼び出しは失敗し、`list_monitors` を再度呼び出すよう求めます。
- モニター操作は一度に 1 つだけ実行されます。30 秒を超える操作にはエラーが返されます。
- stdin が閉じられると、サーバーは終了コード `0` で終了します。

## 終了コード

| コード | 意味 |
| --- | --- |
| `0` | 成功。 |
| `1` | 少なくとも 1 台の対象モニターで操作が失敗しました（例: サポートされていない VCP コード、DDC/CI 通信の失敗）。 |
| `2` | 無効な引数: 不明なコマンドまたはプロパティ、無効な値またはモニター ID、またはモニター設定が受け付けない値（例: OSD のステップ単位に一致しない値）。 |
| `3` | モニターが見つかりません。 |

- すべてのモニターを対象に実行したコマンドは、すべてのモニターで実行されますが、いずれか 1 台で失敗した場合は失敗となります。
- コマンドラインはモニターの検出前に検証されるため、モニターが接続されていなくても、無効な引数の場合は `2` で終了します。
- スクリプトでは、出力を解析するのではなく、終了コードを確認してください。

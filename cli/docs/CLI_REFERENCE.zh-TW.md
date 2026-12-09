> 🌐 **語言**: [English](CLI_REFERENCE.md) · **繁體中文** · [简体中文](CLI_REFERENCE.zh-CN.md) · [日本語](CLI_REFERENCE.ja.md) · [한국어](CLI_REFERENCE.ko.md) · [Español](CLI_REFERENCE.es.md)

# ASUS Display Control CLI 參考手冊

本文件說明 ASUS Display Control CLI 的指令語法。

適用版本：`0.3.0`

如需下載與安裝說明，請參閱 [README.md](../../README/README.zh-TW.md#-cli-快速開始)。

## 使用方式

### Windows

```powershell
dwc.exe <command> [options]
```

### macOS

```bash
dwc <command> [options]
```

## 全域選項

| 選項 | 說明 |
| --- | --- |
| `-h`, `--help` | 顯示說明資訊。 |
| `-v`, `--version` | 顯示 CLI 版本。 |
| `-id`, `--id <id>` | 指定目標螢幕的 ID。 |
| `<id>` | `--id <id>` 的簡寫形式，例如 `dwc.exe info 1`。 |
| `--all` | 套用至所有螢幕。此為預設目標。 |

指令名稱以及說明與版本旗標皆不區分大小寫（`dwc.exe HELP`、`dwc.exe -V`）。

螢幕選取注意事項：

- 指令預設會套用至所有偵測到的螢幕。
- 使用 `--id <id>` 可指定單一螢幕為目標。
- 請勿同時使用 `--all` 與 `--id`。
- 使用 `--id` 前，請先執行 `dwc.exe list` 以查詢螢幕 ID。
- 螢幕 ID 依螢幕裝置 ID 的順序編排，因此只要螢幕的連接方式不變，ID 就會維持相同。

## 指令

| 指令 | 語法 | 說明 |
| --- | --- | --- |
| `help` | `dwc.exe help [<command>]` | 顯示說明資訊，或單一指令的說明（等同於 `dwc.exe <command> --help`）。 |
| `list` | `dwc.exe list` | 列出所有偵測到的螢幕及其 ID。 |
| `info` | `dwc.exe info [options]` | 顯示螢幕資訊，例如型號、序號與韌體版本。 |
| `get` | `dwc.exe get <prop> [options]` | 取得屬性的目前值。 |
| `set` | `dwc.exe set <prop> <value> [options]` | 將屬性設定為指定值。 |
| `reset-all` | `dwc.exe reset-all [options]` | 將所有設定重設為出廠預設值。 |
| `reset-color` | `dwc.exe reset-color [options]` | 將色彩設定重設為出廠預設值。 |
| `reset-mode` | `dwc.exe reset-mode [options]` | 將目前模式重設為出廠預設值。 |
| `getcaps` | `dwc.exe getcaps [options]` | 取得原始 VCP 功能字串。 |
| `getvcp` | `dwc.exe getvcp <code> [options]` | 取得原始 VCP 代碼的值。 |
| `setvcp` | `dwc.exe setvcp <code> <value> [options]` | 設定原始 VCP 代碼的值。 |
| `mcp` | `dwc.exe mcp` | 以 MCP 伺服器的形式在 stdin/stdout 上執行，供 AI 代理程式使用。請參閱 [MCP 伺服器模式](#mcp-伺服器模式)。 |

### VCP 代碼

`getvcp` 與 `setvcp` 的 `<code>` 是 `0x00` 至 `0xFF` 的 VCP 代碼，寫法為 `0x` 加上 1-2 位十六進位數字，例如 `0x10`。未加 `0x` 前置詞的代碼會遭拒絕並以結束代碼 `2` 結束，因為「VCP 10」通常指的是 `0x10`：VCP `0x10` 請寫成 `0x10`，十進位的 10 則請寫成 `0x0A`。`setvcp` 的 `<value>` 接受十進位或 `0x` 十六進位。

### 所有螢幕的輸出

未指定 `--id` 時，`get <prop>` 與 `getvcp <code>` 會為每台螢幕各印出一行。讀取失敗會顯示在該螢幕的那一行，且指令會以 `1` 結束：

```text
Monitor 1: 80
Monitor 2: Failed (code: 30) Unsupported VCP code
```

## 常見範例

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

## 屬性參考

支援的屬性會因 ASUS 螢幕型號、韌體、輸入模式與連接方式而異。若屬性不受支援，請使用 `dwc.exe --help`、`dwc.exe getcaps` 或型號專屬文件以確認可用性。

### 影像與色彩

| 屬性 | 數值 |
| --- | --- |
| `Brightness` | 亮度等級，`0-100`。 |
| `BlueLightFilter` | 藍光過濾等級，`0:OFF`、`1-Max`。 |
| `Contrast` | 對比等級，`0-100`。 |
| `ColorTemp` | `3:4000K`、`4:5000K`、`5:6500K`、`6:7500K`、`7:8200K`、`8:9300K`、`9:10000K`、`11:User`。 |
| `Gamma` | Gamma 曲線，`1.8`、`2.0`、`2.2`、`2.4`、`2.6`。其他含小數點的值會遭拒絕。 |
| `Hue` | 色相，`0-100`。 |
| `Saturation` | 飽和度，`0-100`。 |
| `Sharpness` | OSD 上顯示的銳利度，`0-100`。請參閱 [OSD 數值](#osd-數值)。 |
| `RedGain`、`GreenGain`、`BlueGain` | RGB 增益，`0-100`。 |
| `RedOffset`、`GreenOffset`、`BlueOffset` | RGB 偏移，`0-100`。 |
| `Overdrive` | OSD 上顯示的改善反應時間 / Trace Free，`0:OFF` 至 OSD 最大值（例如 `0-100`）。請參閱 [OSD 數值](#osd-數值)。 |
| `BlackLevel` | 僅限 ProArt：OSD 上顯示的黑階訊號（Black Level Signal）（例如 `0-240`，以 10 為級距）。請參閱 [OSD 數值](#osd-數值) 與 [VCP 0xF2](#vcp-0xf2-依系列而異)。 |
| `ShadowBoost` | 暗部增強，`0:OFF`、`1-Max`。 |
| `FrameRateBoost` | 雙模式更新率增強，`0:OFF`、`1:ON`。 |
| `DynamicDimming` | 動態調光，`0:OFF`、`1-Max`。 |
| `ASCR` | ASUS 智慧對比比例，`0:OFF`、`1:ON`。 |
| `Uniformity` | 均勻度補償，`0:OFF`、`1:ON`。 |
| `ColorAugmentationRed`、`ColorAugmentationGreen`、`ColorAugmentationYellow`、`ColorAugmentationBlue` | OSD 上顯示的護眼色彩增強（Eye Care Color Augmentation），`0` 至 Max × 10，以 10 為級距。 |

#### OSD 數值

`Sharpness`、`Overdrive`、`BlackLevel` 與 `ColorAugmentation` 系列屬性使用螢幕上的選單（OSD）上顯示的數字：`get` 會印出這個數字，`set` 也接受這個數字。在許多螢幕上，這個數字與原始 VCP 值不同，因此 CLI 會依螢幕回報的最大值進行換算：

| 屬性 | VCP | 換算方式 |
| --- | --- | --- |
| `Sharpness` | `0x87` | 螢幕回報的最大值為 10 以下時 ×10，否則 1:1。 |
| `Overdrive` | `0xE0` | 最大值為 10 時 ×10，最大值為 5 時 ×20，否則 1:1。 |
| `BlackLevel` | `0xF2` | 僅限 ProArt：最大值小於 100 時 ×10，否則 1:1。 |
| `ColorAugmentationRed`、`Green`、`Yellow`、`Blue` | `0x59`、`0x5B`、`0x5A`、`0x5D` | 一律 ×10。 |

不是完整 OSD 級距的值會遭拒絕並以結束代碼 `2` 結束，且不會寫入任何內容。例如，在最大值為 5（級距為 20）的螢幕上執行 `dwc.exe set Overdrive 50` 會遭拒絕。如需使用原始 VCP 值，請使用 `getvcp` 與 `setvcp`。

### 顯示模式

| 屬性 | 數值 |
| --- | --- |
| `Splendid` | ZenScreen 與商務機種預設模式：`1:Theater`、`2:Scenery`、`3:sRGB`、`4:Standard`、`5:Game`、`6:Night View`、`7:Reading`、`8:Darkroom`。 |
| `GameVisual` | ROG/TUF 電競機種預設模式：`1:Cinema`、`2:Scenery`、`3:sRGB`、`4:User`、`5:Racing`、`6:RTS/RPG`、`7:FPS`、`8:MOBA`、`9:Night Vision`、`10:sRGB Calibration`。 |
| `ProArtPreset` | ProArt 預設模式：`0:Native`、`1:sRGB`、`2:AdobeRGB`、`3:Rec.2020`、`4:DCI-P3`、`5:DICOM`、`6:Rec.709`。 |
| `InputRange` | `0:Auto`、`1:Full`、`2:Limited 16-235`、`3:Limited 16-254`、`4:SDI Full`。 |
| `DualDisplay` | 僅限 ZenScreen（Portable），雙螢幕顯示模式：`1:Mirroring`、`2:Expansion`、`3:Sequence`、`4:Alone USB-C-1 & USB-C-2`、`5:Alone USB-C-1 & HDMI`、`6:Alone USB-C-2 & HDMI`。請參閱 [VCP 0xF2](#vcp-0xf2-依系列而異)。 |
| `PxPMode` | PIP/PBP 模式：`0:OFF`、`1:PIP Top-Right`、`2:PIP Top-Left`、`3:PIP Bottom-Right`、`4:PIP Bottom-Left`、`5:PBP Left/Right Equal`、`6:PBP Left Large`、`7:PBP Right Large`、`8:Frame x4 (2x2)`、`9:Frame x3 (Left Large, Right Top, Right Bottom)`、`10:Frame x3 (Right Large, Left Top, Left Bottom)`。 |
| `PIPSize` | PIP 視窗大小，`0:OFF`、`1:Small`、`2:Medium`、`3:Large`。 |

### 系統設定

| 屬性 | 數值 |
| --- | --- |
| `AudioVolume` | 喇叭音量，`0-100`。 |
| `PowerSaving` | 電源模式，`0:Standard/Performance`、`1:PowerSaving`。 |
| `UsageTime` | 螢幕總使用時數，唯讀。 |
| `PowerIndicator` | 電源指示燈，`0:OFF`、`1:ON`。 |
| `PowerKeyLock` | 電源鍵鎖定，`0:OFF`、`1:ON`。 |
| `KeyLock` | 按鍵鎖定，`0:OFF`、`1:ON`。 |
| `SoundMute` | 靜音，`0:OFF`、`1:ON`。 |
| `InputDetection` | 輸入源自動偵測，`0:OFF`、`1:ON`。 |
| `InputSource` | 影像輸入源：`1:VGA`、`15:DP-1`、`16:DP-2`、`17:HDMI-1`、`18:HDMI-2`、`19:HDMI-3`、`21:TB-1`、`22:TB-2`、`26:USBC-1`、`27:USBC-2`、`30:SDI-1`、`31:SDI-2`。`get` 只會印出目前的輸入源；如需完整的 VCP 值，請使用 `dwc.exe getvcp 0x60`。 |
| `OSDTransparency` | OSD 透明度，`0-Max`。 |
| `OSDTimeout` | OSD 顯示逾時秒數，`0-Max`。 |
| `OSDLanguage` | `1:ChineseTraditional`、`2:English`、`3:French`、`4:German`、`5:Italian`、`6:Japanese`、`7:Korean`、`8:Portuguese`、`9:Russian`、`10:Spanish`、`12:Turkish`、`13:ChineseSimplified`、`17:Croatian`、`18:Czech`、`20:Dutch`、`26:Hungarian`、`30:Polish`、`31:Romanian`、`35:Thai`、`36:Ukrainian`、`37:Vietnamese`、`38:Persian`、`39:Indonesian`。 |
| `EZOSD` | Easy OSD 選單控制：`0:Close Menu`、`1:Show Menu`、`2:Up`、`3:Down`、`4:Right`、`5:Left`、`6:Enter`、`7:Back`。 |

### GamePlus 與 QuickFit

| 屬性 | 數值 |
| --- | --- |
| `FPS` | FPS 計數器，`0:OFF`、`1:Numerical`、`2:Bar Graph`。 |
| `Timer` | 計時器疊層，`0:OFF`、`1:30s`、`2:40s`、`3:50s`、`4:60s`、`5:90s`。 |
| `Crosshair` | 準心疊層：`0:OFF`、`7:Blue dot`、`8:Green dot`、`9:Blue target`、`10:Green target`、`11:Blue crosshair`、`12:Green crosshair`。 |
| `DisplayAlignment` | 螢幕對齊，`0:OFF`、`1:ON`。 |

### Gaming AI 與更新率

| 屬性 | 數值 |
| --- | --- |
| `AIGameVisual` | Gaming：AI GameVisual，`0:OFF`、`1:ON`。 |
| `AIMOBAMapHelper` | Gaming：AI MOBA Map Helper，`0:OFF`、`1:ON`。 |
| `RapidRendering` | Rapid Rendering / ComfortRate：`0:OFF`、`16:Native`、`17:FreeSync Premium Pro`、`18:Up to 240Hz`、`19:Up to 120Hz`。MainStream ComfortRate：`0:OFF`、`1-Max`。CLI 會選用螢幕韌體所使用的 VCP 代碼（`0xC5` 或 `0xB3`）。 |

### OSD 快捷鍵

`Shortcut1` 與 `Shortcut2` 用來設定指派給各個 OSD 快捷鍵的功能。兩者共用同一個 VCP code，但可以各自設定，不會互相影響。`0` 在所有系列上都代表「Not set」（未設定）；其他值則依系列而異：

| 數值 | Gaming | ProArt | MainStream | Portable |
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

### Aura 燈效（Gaming）

這些屬性僅適用於 Gaming 螢幕。請參閱 [VCP 0xF2](#vcp-0xf2-依系列而異)。

| 屬性 | 數值 |
| --- | --- |
| `AuraColor` | Aura 顏色：`0:OFF`、`1:Red`、`2:Green`、`3:Blue`、`4:Cyan`、`5:Magenta`、`6:Yellow`。 |
| `AuraMode` | Aura 模式：`0:OFF`、`1:Aura Sync (Armoury Crate)`、`2:Aura RGB - Rainbow`、`3:Aura RGB - Color Cycle`、`4:Aura RGB - Static`、`5:Aura RGB - Breathing`、`6:Aura RGB - Strobing`。 |

#### VCP 0xF2 依系列而異

VCP `0xF2` 在各系列上控制的是不同的設定，而且 CLI 不會檢查螢幕的系列。在錯誤的系列上使用屬性，會讀取或寫入另一項設定：例如，在 Gaming 螢幕上執行 `dwc.exe set BlackLevel 0` 會變更其 Aura 燈效。

| 系列 | VCP `0xF2` | 屬性 |
| --- | --- | --- |
| Gaming | Aura 燈效 | `AuraMode`、`AuraColor` |
| Portable（ZenScreen） | 雙螢幕顯示（Dual Display） | `DualDisplay` |
| ProArt | 黑階訊號（Black Level Signal） | `BlackLevel` |

### 接近感測器（Gaming、ProArt）

`ProximityDistance` 與 `ProximityScreenOffTime` 共用同一個 VCP code，但可以各自設定，不會互相影響。

| 屬性 | 數值 |
| --- | --- |
| `ProximityDistance` | 偵測距離：`0:OFF`、`1:Max 120 cm`、`2:Max 90 cm`、`3:Max 60 cm`、`255:Tailored`。 |
| `ProximityScreenOffTime` | 螢幕關閉時間（分鐘），`0:OFF`、`1-255`。 |

### ProArt 自我校色

| 屬性 | 數值 |
| --- | --- |
| `SelfCalStart` | 自我校色執行方式：`0:OFF`、`1:Start with warm up`、`2:Start without warm up`。 |
| `SelfCalTarget` | 自我校色目標，以位元遮罩表示；將所需目標的值相加即可：`0x01:sRGB`、`0x02:Adobe RGB`、`0x04:Rec.2020`、`0x08:DCI-P3`、`0x10:DICOM`、`0x20:Rec.709`、`0x40:HDR_PQ`、`0x80:HDR_HLG`（例如 `0x48` = DCI-P3 + HDR_PQ）。 |
| `SelfCalRoutine` | 自我校色重複模式：`0:Off`、`1:Single`、`2:Daily`、`3:Every 7 days`、`4:Every 14 days`、`5:Every 28 days`。 |
| `SelfCalSystemDate` | 自我校色系統日期（依位元）：`[4:0]:Day`、`[8:5]:Month`、`[15:9]:Years since 2000`。 |
| `SelfCalSystemClock` | 自我校色系統時間（依位元）：`[5:0]:Minute`、`[10:6]:Hour`。 |
| `SelfCalApptDate` | 自我校色預約日期（依位元）：`[4:0]:Day`、`[8:5]:Month`、`[15:9]:Years since 2000`。 |
| `SelfCalApptClock` | 自我校色預約時間（依位元）：`[5:0]:Minute`、`[10:6]:Hour`。 |
| `SelfCalFWVersion` | 自我校色 MCU 韌體版本，唯讀。 |

### ProArt KVM 與 M-Model

`KVMUpstream1Source` 與 `KVMUpstream2Source` 共用同一個 VCP code，但可以各自設定，不會互相影響。

| 屬性 | 數值 |
| --- | --- |
| `KVMUpstream1Source` | KVM 上游 1 的來源：`0:Auto`，其他則為 `InputSource` 的值（例如 `15:DP-1`、`17:HDMI-1`、`21:TB-1`）。 |
| `KVMUpstream2Source` | KVM 上游 2 的來源：`0:Auto`，其他則為 `InputSource` 的值。 |
| `MModelColorData` | M-Model 色彩資料，高位元組為系列、低位元組為型號：`0x0100:MacBook Default`、`0x0101-0x0105:MacBook Pro M1-M5`、`0x0200:iPhone Default`、`0x0201-0x0203:iPhone 16-18`、`0x0300:iPad Default`。 |

### OLED 功能

| 屬性 | 數值 |
| --- | --- |
| `OledAntiFlicker` | OLED 防閃爍等級，`0:OFF`、`1:ON`。 |
| `OledScreenMove` | OLED 畫面位移，`0-Max`。 |
| `OledWarningTimer` | OLED 像素清潔提醒時數，`0-Max`。 |
| `OledPixelClean` | OLED 像素清潔，`0:Stop`、`1:Start`。 |
| `OledDisplaySaver` | OLED 螢幕保護，`0:OFF`、`1:ON`。 |
| `OledScreenDimming` | OLED 螢幕保護畫面調暗，`0:OFF`、`1:ON`。 |
| `OledUniformBrightness` | OLED 均勻亮度，`0:OFF`、`1:ON`。 |
| `OledOuterDimming` | OLED 螢幕保護外圍調暗，`0:OFF`、`1:ON`。 |
| `OledGlobalDimming` | OLED 螢幕保護全域調暗，`0:OFF`、`1:ON`。 |
| `OledLogoDetection` | OLED 自動標誌亮度之標誌偵測，`0:OFF`、`1:ON`。 |
| `OledTaskbarDetection` | OLED 自動標誌亮度之工作列偵測，`0:OFF`、`1:ON`。 |
| `OledBoundaryDetection` | OLED 自動標誌亮度之邊界偵測，`0:OFF`、`1:ON`。 |

## MCP 伺服器模式

`dwc.exe mcp` 會將 CLI 以 [MCP](https://modelcontextprotocol.io)（Model Context Protocol）伺服器的形式在 stdin/stdout 上執行，讓 AI 代理程式能列出螢幕，並讀取或變更螢幕設定。不需要其他執行環境：直接將代理程式指向 CLI 本身即可。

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

在 macOS 上，`command` 為 `dwc` 的路徑，例如 `/usr/local/bin/dwc`。

### 工具

| 工具 | 引數 | 等同於 |
| --- | --- | --- |
| `list_monitors` | 無 | `dwc.exe list`，但不含序號。會為後續的呼叫設定螢幕 ID。 |
| `get_monitor_info` | `id`（選用） | `dwc.exe info` |
| `get_property` | `property`、`id`（選用） | `dwc.exe get` |
| `set_property` | `property`、`value`、`id`（選用） | `dwc.exe set` |
| `get_capabilities` | `id`（選用） | `dwc.exe getcaps` |
| `get_vcp` | `code`、`id`（選用） | `dwc.exe getvcp`。`code` 為字串，例如 `"0x10"`。 |
| `set_vcp` | `code`、`value`、`id`（選用） | `dwc.exe setvcp` |
| `reset_settings` | `scope`（`all`、`color` 或 `mode`）、`id`（選用） | `dwc.exe reset-all`、`reset-color`、`reset-mode` |
| `get_cli_help` | 無 | `dwc.exe help` |
| `diagnose` | 無 | CLI 版本、作業系統與架構，以及偵測到的螢幕數量，供疑難排解使用。 |

注意事項：

- 工具會傳回 CLI 執行相同指令時印出的文字。若指令會以非零代碼結束，則會以錯誤結果傳回。
- 未指定 `id` 時，讀取類工具會作用於所有螢幕。未指定 `id` 的 `set_property`、`set_vcp` 與 `reset_settings`，只有在恰好連接一台螢幕時才會執行。
- 若螢幕在 `list_monitors` 之後有所變動，目標螢幕已不在原本 ID 上的呼叫會失敗，並要求重新執行 `list_monitors`。
- 一次只會執行一項螢幕操作；超過 30 秒的操作會以錯誤回應。
- stdin 關閉時，伺服器會以代碼 `0` 結束。

## 結束代碼

| 代碼 | 意義 |
| --- | --- |
| `0` | 成功。 |
| `1` | 操作在至少一台目標螢幕上失敗（例如不支援的 VCP 代碼，或 DDC/CI 通訊失敗）。 |
| `2` | 引數無效：未知的指令或屬性、無效的值或螢幕 ID，或是螢幕設定不接受的值（例如不是完整的 OSD 級距）。 |
| `3` | 找不到螢幕。 |

- 對所有螢幕執行的指令仍會在每台螢幕上執行，但只要其中任何一台失敗，指令就會失敗。
- 命令列會在偵測螢幕之前先行檢查，因此即使未連接任何螢幕，無效的引數仍會以 `2` 結束。
- 指令碼應檢查結束代碼，而非解析輸出內容。

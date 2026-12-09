> 🌐 **语言**: [English](CLI_REFERENCE.md) · [繁體中文](CLI_REFERENCE.zh-TW.md) · **简体中文** · [日本語](CLI_REFERENCE.ja.md) · [한국어](CLI_REFERENCE.ko.md) · [Español](CLI_REFERENCE.es.md)

# ASUS Display Control CLI 参考手册

本文档说明 ASUS Display Control CLI 的命令语法。

适用版本：`0.3.0`

如需下载与安装说明，请参阅 [README.md](../../README/README.zh-CN.md#-cli-快速入门)。

## 使用方法

### Windows

```powershell
dwc.exe <command> [options]
```

### macOS

```bash
dwc <command> [options]
```

## 全局选项

| 选项 | 说明 |
| --- | --- |
| `-h`, `--help` | 显示帮助信息。 |
| `-v`, `--version` | 显示 CLI 版本。 |
| `-id`, `--id <id>` | 指定目标显示器的 ID。 |
| `<id>` | `--id <id>` 的简写形式，例如 `dwc.exe info 1`。 |
| `--all` | 应用于所有显示器。此为默认目标。 |

命令名称以及帮助与版本选项不区分大小写（`dwc.exe HELP`、`dwc.exe -V`）。

显示器选择说明：

- 命令默认会应用于所有检测到的显示器。
- 使用 `--id <id>` 可指定单个显示器为目标。
- 请勿同时使用 `--all` 与 `--id`。
- 使用 `--id` 前，请先运行 `dwc.exe list` 查询显示器 ID。
- 显示器 ID 按显示器设备 ID 的顺序编号，因此只要显示器的连接方式不变，ID 就保持不变。

## 命令

| 命令 | 语法 | 说明 |
| --- | --- | --- |
| `help` | `dwc.exe help [<command>]` | 显示帮助信息，或显示单个命令的帮助（等同于 `dwc.exe <command> --help`）。 |
| `list` | `dwc.exe list` | 列出所有检测到的显示器及其 ID。 |
| `info` | `dwc.exe info [options]` | 显示显示器信息，例如型号、序列号与固件版本。 |
| `get` | `dwc.exe get <prop> [options]` | 获取属性的当前值。 |
| `set` | `dwc.exe set <prop> <value> [options]` | 将属性设置为指定值。 |
| `reset-all` | `dwc.exe reset-all [options]` | 将所有设置重置为出厂默认值。 |
| `reset-color` | `dwc.exe reset-color [options]` | 将颜色设置重置为出厂默认值。 |
| `reset-mode` | `dwc.exe reset-mode [options]` | 将当前模式重置为出厂默认值。 |
| `getcaps` | `dwc.exe getcaps [options]` | 获取原始 VCP 功能字符串。 |
| `getvcp` | `dwc.exe getvcp <code> [options]` | 获取原始 VCP 代码的值。 |
| `setvcp` | `dwc.exe setvcp <code> <value> [options]` | 设置原始 VCP 代码的值。 |
| `mcp` | `dwc.exe mcp` | 作为 MCP 服务器通过 stdin/stdout 运行，供 AI 代理使用。请参阅 [MCP 服务器模式](#mcp-服务器模式)。 |

### VCP 代码

`getvcp` 与 `setvcp` 的 `<code>` 是 `0x00` 至 `0xFF` 之间的 VCP 代码，写法为 `0x` 后接 1-2 位十六进制数字，例如 `0x10`。不带 `0x` 前缀的代码会被拒绝并返回退出代码 `2`，因为“VCP 10”通常指的是 `0x10`：VCP `0x10` 请写作 `0x10`，十进制 10 请写作 `0x0A`。`setvcp` 的 `<value>` 接受十进制或 `0x` 十六进制数值。

### 所有显示器的输出

未指定 `--id` 时，`get <prop>` 与 `getvcp <code>` 会为每台显示器输出一行。读取失败会显示在该显示器对应的行中，且命令以 `1` 退出：

```text
Monitor 1: 80
Monitor 2: Failed (code: 30) Unsupported VCP code
```

## 常见示例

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

## 属性参考

支持的属性会因 ASUS 显示器型号、固件、输入模式与连接方式而异。若属性不受支持，请使用 `dwc.exe --help`、`dwc.exe getcaps` 或型号专属文档以确认可用性。

### 图像与色彩

| 属性 | 数值 |
| --- | --- |
| `Brightness` | 亮度等级，`0-100`。 |
| `BlueLightFilter` | 蓝光过滤等级，`0:OFF`、`1-Max`。 |
| `Contrast` | 对比度等级，`0-100`。 |
| `ColorTemp` | `3:4000K`、`4:5000K`、`5:6500K`、`6:7500K`、`7:8200K`、`8:9300K`、`9:10000K`、`11:User`。 |
| `Gamma` | Gamma 曲线，`1.8`、`2.0`、`2.2`、`2.4`、`2.6`。其他带小数点的数值会被拒绝。 |
| `Hue` | 色相，`0-100`。 |
| `Saturation` | 饱和度，`0-100`。 |
| `Sharpness` | 锐度（OSD 上显示的数值），`0-100`。请参阅 [OSD 值](#osd-值)。 |
| `RedGain`、`GreenGain`、`BlueGain` | RGB 增益，`0-100`。 |
| `RedOffset`、`GreenOffset`、`BlueOffset` | RGB 偏移，`0-100`。 |
| `Overdrive` | 改善响应时间 / Trace Free（OSD 上显示的数值），`0:OFF` 至 OSD 最大值（例如 `0-100`）。请参阅 [OSD 值](#osd-值)。 |
| `BlackLevel` | 仅限 ProArt：黑电平信号（Black Level Signal，OSD 上显示的数值，例如 `0-240`，步长为 10）。请参阅 [OSD 值](#osd-值) 与 [VCP 0xF2](#vcp-0xf2-因系列而异)。 |
| `ShadowBoost` | 暗部增强，`0:OFF`、`1-Max`。 |
| `FrameRateBoost` | 双模式刷新率增强，`0:OFF`、`1:ON`。 |
| `DynamicDimming` | 动态调光，`0:OFF`、`1-Max`。 |
| `ASCR` | ASUS 智能对比比例，`0:OFF`、`1:ON`。 |
| `Uniformity` | 均匀度补偿，`0:OFF`、`1:ON`。 |
| `ColorAugmentationRed`、`ColorAugmentationGreen`、`ColorAugmentationYellow`、`ColorAugmentationBlue` | Eye Care 色彩增强（OSD 上显示的数值），`0` 至 Max × 10，步长为 10。 |

#### OSD 值

`Sharpness`、`Overdrive`、`BlackLevel` 以及 `ColorAugmentation` 系列属性使用显示器屏幕菜单（OSD）上显示的数值：`get` 输出该数值，`set` 也接受该数值。在许多显示器上，该数值与原始 VCP 值不同，因此 CLI 会根据显示器报告的最大值进行换算：

| 属性 | VCP | 换算方式 |
| --- | --- | --- |
| `Sharpness` | `0x87` | 显示器报告的最大值为 10 或以下时 ×10，否则 1:1。 |
| `Overdrive` | `0xE0` | 最大值为 10 时 ×10，最大值为 5 时 ×20，否则 1:1。 |
| `BlackLevel` | `0xF2` | 仅限 ProArt：最大值小于 100 时 ×10，否则 1:1。 |
| `ColorAugmentationRed`、`Green`、`Yellow`、`Blue` | `0x59`、`0x5B`、`0x5A`、`0x5D` | 始终 ×10。 |

不是完整 OSD 步长的数值会被拒绝并返回退出代码 `2`，且不会写入任何内容。例如，在最大值为 5（步长为 20）的显示器上运行 `dwc.exe set Overdrive 50` 会被拒绝。如需读写原始 VCP 值，请使用 `getvcp` 与 `setvcp`。

### 显示模式

| 属性 | 数值 |
| --- | --- |
| `Splendid` | ZenScreen 与商用机型预设模式：`1:Theater`、`2:Scenery`、`3:sRGB`、`4:Standard`、`5:Game`、`6:Night View`、`7:Reading`、`8:Darkroom`。 |
| `GameVisual` | ROG/TUF 电竞机型预设模式：`1:Cinema`、`2:Scenery`、`3:sRGB`、`4:User`、`5:Racing`、`6:RTS/RPG`、`7:FPS`、`8:MOBA`、`9:Night Vision`、`10:sRGB Calibration`。 |
| `ProArtPreset` | ProArt 预设模式：`0:Native`、`1:sRGB`、`2:AdobeRGB`、`3:Rec.2020`、`4:DCI-P3`、`5:DICOM`、`6:Rec.709`。 |
| `InputRange` | `0:Auto`、`1:Full`、`2:Limited 16-235`、`3:Limited 16-254`、`4:SDI Full`。 |
| `DualDisplay` | 仅限 ZenScreen（Portable），双屏显示模式：`1:Mirroring`、`2:Expansion`、`3:Sequence`、`4:Alone USB-C-1 & USB-C-2`、`5:Alone USB-C-1 & HDMI`、`6:Alone USB-C-2 & HDMI`。请参阅 [VCP 0xF2](#vcp-0xf2-因系列而异)。 |
| `PxPMode` | PIP/PBP 模式：`0:OFF`、`1:PIP Top-Right`、`2:PIP Top-Left`、`3:PIP Bottom-Right`、`4:PIP Bottom-Left`、`5:PBP Left/Right Equal`、`6:PBP Left Large`、`7:PBP Right Large`、`8:Frame x4 (2x2)`、`9:Frame x3 (Left Large, Right Top, Right Bottom)`、`10:Frame x3 (Right Large, Left Top, Left Bottom)`。 |
| `PIPSize` | PIP 窗口大小，`0:OFF`、`1:Small`、`2:Medium`、`3:Large`。 |

### 系统设置

| 属性 | 数值 |
| --- | --- |
| `AudioVolume` | 扬声器音量，`0-100`。 |
| `PowerSaving` | 电源模式，`0:Standard/Performance`、`1:PowerSaving`。 |
| `UsageTime` | 显示器总使用时长（小时），只读。 |
| `PowerIndicator` | 电源指示灯，`0:OFF`、`1:ON`。 |
| `PowerKeyLock` | 电源键锁定，`0:OFF`、`1:ON`。 |
| `KeyLock` | 按键锁定，`0:OFF`、`1:ON`。 |
| `SoundMute` | 静音，`0:OFF`、`1:ON`。 |
| `InputDetection` | 输入源自动检测，`0:OFF`、`1:ON`。 |
| `InputSource` | 视频输入源：`1:VGA`、`15:DP-1`、`16:DP-2`、`17:HDMI-1`、`18:HDMI-2`、`19:HDMI-3`、`21:TB-1`、`22:TB-2`、`26:USBC-1`、`27:USBC-2`、`30:SDI-1`、`31:SDI-2`。`get` 仅输出当前输入源；如需完整的 VCP 值，请使用 `dwc.exe getvcp 0x60`。 |
| `OSDTransparency` | OSD 透明度，`0-Max`。 |
| `OSDTimeout` | OSD 显示超时秒数，`0-Max`。 |
| `OSDLanguage` | `1:ChineseTraditional`、`2:English`、`3:French`、`4:German`、`5:Italian`、`6:Japanese`、`7:Korean`、`8:Portuguese`、`9:Russian`、`10:Spanish`、`12:Turkish`、`13:ChineseSimplified`、`17:Croatian`、`18:Czech`、`20:Dutch`、`26:Hungarian`、`30:Polish`、`31:Romanian`、`35:Thai`、`36:Ukrainian`、`37:Vietnamese`、`38:Persian`、`39:Indonesian`。 |
| `EZOSD` | Easy OSD 菜单控制：`0:Close Menu`、`1:Show Menu`、`2:Up`、`3:Down`、`4:Right`、`5:Left`、`6:Enter`、`7:Back`。 |

### GamePlus 与 QuickFit

| 属性 | 数值 |
| --- | --- |
| `FPS` | FPS 计数器，`0:OFF`、`1:Numerical`、`2:Bar Graph`。 |
| `Timer` | 计时器叠加层，`0:OFF`、`1:30s`、`2:40s`、`3:50s`、`4:60s`、`5:90s`。 |
| `Crosshair` | 准星叠加层：`0:OFF`、`7:Blue dot`、`8:Green dot`、`9:Blue target`、`10:Green target`、`11:Blue crosshair`、`12:Green crosshair`。 |
| `DisplayAlignment` | 显示对齐，`0:OFF`、`1:ON`。 |

### Gaming AI 与刷新率

| 属性 | 数值 |
| --- | --- |
| `AIGameVisual` | Gaming：AI GameVisual，`0:OFF`、`1:ON`。 |
| `AIMOBAMapHelper` | Gaming：AI MOBA Map Helper，`0:OFF`、`1:ON`。 |
| `RapidRendering` | Rapid Rendering / ComfortRate：`0:OFF`、`16:Native`、`17:FreeSync Premium Pro`、`18:Up to 240Hz`、`19:Up to 120Hz`。MainStream ComfortRate：`0:OFF`、`1-Max`。CLI 会自动选用显示器固件所使用的 VCP 代码（`0xC5` 或 `0xB3`）。 |

### OSD 快捷键

`Shortcut1` 与 `Shortcut2` 用于设置分配给各个 OSD 快捷键的功能。两者共用同一个 VCP code，但可以分别设置，互不影响。`0` 在所有系列上均表示“Not set”（未设置）；其他数值因系列而异：

| 数值 | Gaming | ProArt | MainStream | Portable |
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

### Aura 灯效（Gaming）

这些属性仅适用于 Gaming 显示器。请参阅 [VCP 0xF2](#vcp-0xf2-因系列而异)。

| 属性 | 数值 |
| --- | --- |
| `AuraColor` | Aura 颜色：`0:OFF`、`1:Red`、`2:Green`、`3:Blue`、`4:Cyan`、`5:Magenta`、`6:Yellow`。 |
| `AuraMode` | Aura 模式：`0:OFF`、`1:Aura Sync (Armoury Crate)`、`2:Aura RGB - Rainbow`、`3:Aura RGB - Color Cycle`、`4:Aura RGB - Static`、`5:Aura RGB - Breathing`、`6:Aura RGB - Strobing`。 |

#### VCP 0xF2 因系列而异

VCP `0xF2` 在不同系列上控制不同的设置，而 CLI 不会检查显示器系列。若在错误的系列上使用某个属性，会读取或写入另一项设置：例如，在 Gaming 显示器上运行 `dwc.exe set BlackLevel 0` 会更改其 Aura 灯效。

| 系列 | VCP `0xF2` | 属性 |
| --- | --- | --- |
| Gaming | Aura 灯效 | `AuraMode`、`AuraColor` |
| Portable（ZenScreen） | 双屏显示（Dual Display） | `DualDisplay` |
| ProArt | 黑电平信号（Black Level Signal） | `BlackLevel` |

### 接近传感器（Gaming、ProArt）

`ProximityDistance` 与 `ProximityScreenOffTime` 共用同一个 VCP code，但可以分别设置，互不影响。

| 属性 | 数值 |
| --- | --- |
| `ProximityDistance` | 检测距离：`0:OFF`、`1:Max 120 cm`、`2:Max 90 cm`、`3:Max 60 cm`、`255:Tailored`。 |
| `ProximityScreenOffTime` | 屏幕关闭时间（分钟），`0:OFF`、`1-255`。 |

### ProArt 自校色

| 属性 | 数值 |
| --- | --- |
| `SelfCalStart` | 自校色执行方式：`0:OFF`、`1:Start with warm up`、`2:Start without warm up`。 |
| `SelfCalTarget` | 自校色目标（位掩码），将所需目标的数值相加：`0x01:sRGB`、`0x02:Adobe RGB`、`0x04:Rec.2020`、`0x08:DCI-P3`、`0x10:DICOM`、`0x20:Rec.709`、`0x40:HDR_PQ`、`0x80:HDR_HLG`（例如 `0x48` = DCI-P3 + HDR_PQ）。 |
| `SelfCalRoutine` | 自校色重复模式：`0:Off`、`1:Single`、`2:Daily`、`3:Every 7 days`、`4:Every 14 days`、`5:Every 28 days`。 |
| `SelfCalSystemDate` | 自校色系统日期（按位）：`[4:0]:Day`、`[8:5]:Month`、`[15:9]:Years since 2000`。 |
| `SelfCalSystemClock` | 自校色系统时间（按位）：`[5:0]:Minute`、`[10:6]:Hour`。 |
| `SelfCalApptDate` | 自校色预约日期（按位）：`[4:0]:Day`、`[8:5]:Month`、`[15:9]:Years since 2000`。 |
| `SelfCalApptClock` | 自校色预约时间（按位）：`[5:0]:Minute`、`[10:6]:Hour`。 |
| `SelfCalFWVersion` | 自校色 MCU 固件版本，只读。 |

### ProArt KVM 与 M-Model

`KVMUpstream1Source` 与 `KVMUpstream2Source` 共用同一个 VCP code，但可以分别设置，互不影响。

| 属性 | 数值 |
| --- | --- |
| `KVMUpstream1Source` | KVM 上行端口 1 的输入源：`0:Auto`，否则为 `InputSource` 的数值（例如 `15:DP-1`、`17:HDMI-1`、`21:TB-1`）。 |
| `KVMUpstream2Source` | KVM 上行端口 2 的输入源：`0:Auto`，否则为 `InputSource` 的数值。 |
| `MModelColorData` | M-Model 色彩数据，高字节为系列、低字节为型号：`0x0100:MacBook Default`、`0x0101-0x0105:MacBook Pro M1-M5`、`0x0200:iPhone Default`、`0x0201-0x0203:iPhone 16-18`、`0x0300:iPad Default`。 |

### OLED 功能

| 属性 | 数值 |
| --- | --- |
| `OledAntiFlicker` | OLED 防闪烁等级，`0:OFF`、`1:ON`。 |
| `OledScreenMove` | OLED 画面位移，`0-Max`。 |
| `OledWarningTimer` | OLED 像素清洁提醒时长（小时），`0-Max`。 |
| `OledPixelClean` | OLED 像素清洁，`0:Stop`、`1:Start`。 |
| `OledDisplaySaver` | OLED 屏幕保护，`0:OFF`、`1:ON`。 |
| `OledScreenDimming` | OLED 屏幕保护画面调暗，`0:OFF`、`1:ON`。 |
| `OledUniformBrightness` | OLED 均匀亮度，`0:OFF`、`1:ON`。 |
| `OledOuterDimming` | OLED 屏幕保护外围调暗，`0:OFF`、`1:ON`。 |
| `OledGlobalDimming` | OLED 屏幕保护全局调暗，`0:OFF`、`1:ON`。 |
| `OledLogoDetection` | OLED 自动标志亮度之标志检测，`0:OFF`、`1:ON`。 |
| `OledTaskbarDetection` | OLED 自动标志亮度之任务栏检测，`0:OFF`、`1:ON`。 |
| `OledBoundaryDetection` | OLED 自动标志亮度之边界检测，`0:OFF`、`1:ON`。 |

## MCP 服务器模式

`dwc.exe mcp` 会将 CLI 作为 [MCP](https://modelcontextprotocol.io)（Model Context Protocol）服务器运行，通过 stdin/stdout 通信，让 AI 代理可以列出显示器并读取或更改其设置。无需任何其他运行环境：只需将代理指向 CLI 本身即可。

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

在 macOS 上，`command` 为 `dwc` 的路径，例如 `/usr/local/bin/dwc`。

### 工具

| 工具 | 参数 | 等同于 |
| --- | --- | --- |
| `list_monitors` | 无 | `dwc.exe list`，但不含序列号。会为后续调用确定显示器 ID。 |
| `get_monitor_info` | `id`（可选） | `dwc.exe info` |
| `get_property` | `property`、`id`（可选） | `dwc.exe get` |
| `set_property` | `property`、`value`、`id`（可选） | `dwc.exe set` |
| `get_capabilities` | `id`（可选） | `dwc.exe getcaps` |
| `get_vcp` | `code`、`id`（可选） | `dwc.exe getvcp`。`code` 为字符串，例如 `"0x10"`。 |
| `set_vcp` | `code`、`value`、`id`（可选） | `dwc.exe setvcp` |
| `reset_settings` | `scope`（`all`、`color` 或 `mode`）、`id`（可选） | `dwc.exe reset-all`、`reset-color`、`reset-mode` |
| `get_cli_help` | 无 | `dwc.exe help` |
| `diagnose` | 无 | CLI 版本、操作系统与架构，以及检测到的显示器数量，用于故障排除。 |

说明：

- 工具返回的文本与 CLI 执行相同命令时输出的文本一致。若该命令会以非零代码退出，则作为错误结果返回。
- 未指定 `id` 时，读取类工具会作用于所有显示器。未指定 `id` 时，`set_property`、`set_vcp` 与 `reset_settings` 仅在恰好连接一台显示器时才会执行。
- 若在调用 `list_monitors` 之后显示器发生变化，针对已不在原 ID 上的显示器的调用将会失败，并要求重新调用 `list_monitors`。
- 同一时间只执行一个显示器操作；超过 30 秒的操作会返回错误。
- stdin 关闭时，服务器以代码 `0` 退出。

## 退出代码

| 代码 | 含义 |
| --- | --- |
| `0` | 成功。 |
| `1` | 操作在至少一台目标显示器上失败（例如 VCP 代码不受支持，或 DDC/CI 通信失败）。 |
| `2` | 参数无效：未知的命令或属性、无效的数值或显示器 ID，或显示器设置不接受的数值（例如不是完整的 OSD 步长）。 |
| `3` | 未找到显示器。 |

- 在所有显示器上运行的命令仍会在每台显示器上执行，但只要其中任何一台失败，命令即视为失败。
- 命令行会在检测显示器之前进行检查，因此即使未连接任何显示器，无效参数也会以 `2` 退出。
- 脚本应检查退出代码，而不是解析输出内容。

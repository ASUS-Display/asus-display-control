> 🌐 **Language**: **English** · [繁體中文](CLI_REFERENCE.zh-TW.md) · [简体中文](CLI_REFERENCE.zh-CN.md) · [日本語](CLI_REFERENCE.ja.md) · [한국어](CLI_REFERENCE.ko.md) · [Español](CLI_REFERENCE.es.md)

# ASUS Display Control CLI Reference

This document describes the command syntax for the ASUS Display Control CLI.

Version covered: `0.3.0`

For download and installation instructions, see [README.md](../../README.md#-cli-quick-start).

## Usage

### Windows

```powershell
dwc.exe <command> [options]
```

### macOS

```bash
dwc <command> [options]
```

## Global Options

| Option | Description |
| --- | --- |
| `-h`, `--help` | Show help information. |
| `-v`, `--version` | Show CLI version. |
| `-id`, `--id <id>` | Target a specific monitor by ID. |
| `<id>` | Shorthand for `--id <id>`, such as `dwc.exe info 1`. |
| `--all` | Apply to all monitors. This is the default target. |

Command names and the help and version flags are not case-sensitive (`dwc.exe HELP`, `dwc.exe -V`).

Monitor selection notes:

- Commands target all detected monitors by default.
- Use `--id <id>` to target one monitor.
- Do not combine `--all` and `--id`.
- Run `dwc.exe list` to discover monitor IDs before using `--id`.
- Monitor IDs follow the order of the monitors' device IDs, so an ID stays the same as long as the monitors stay connected the same way.

## Commands

| Command | Syntax | Description |
| --- | --- | --- |
| `help` | `dwc.exe help [<command>]` | Show help information, or the help for one command (same as `dwc.exe <command> --help`). |
| `list` | `dwc.exe list` | List all detected monitors with IDs. |
| `info` | `dwc.exe info [options]` | Show monitor information, such as model, serial, and firmware. |
| `get` | `dwc.exe get <prop> [options]` | Get the current value of a property. |
| `set` | `dwc.exe set <prop> <value> [options]` | Set a property to the specified value. |
| `reset-all` | `dwc.exe reset-all [options]` | Reset all settings to factory defaults. |
| `reset-color` | `dwc.exe reset-color [options]` | Reset color settings to factory defaults. |
| `reset-mode` | `dwc.exe reset-mode [options]` | Reset the current mode to factory defaults. |
| `getcaps` | `dwc.exe getcaps [options]` | Get the raw VCP capabilities string. |
| `getvcp` | `dwc.exe getvcp <code> [options]` | Get the value of a raw VCP code. |
| `setvcp` | `dwc.exe setvcp <code> <value> [options]` | Set the value of a raw VCP code. |
| `mcp` | `dwc.exe mcp` | Run as an MCP server on stdin/stdout for AI agents. See [MCP Server Mode](#mcp-server-mode). |

### VCP codes

The `<code>` of `getvcp` and `setvcp` is a VCP code from `0x00` to `0xFF`, written as `0x` followed by 1-2 hex digits, such as `0x10`. A code without the `0x` prefix is rejected with exit code `2`, because "VCP 10" normally means `0x10`: write `0x10` for VCP `0x10`, or `0x0A` for decimal 10. The `<value>` of `setvcp` accepts decimal or `0x` hex.

### Output on all monitors

`get <prop>` and `getvcp <code>` without `--id` print one line per monitor. A failed read is reported on that monitor's line, and the command exits with `1`:

```text
Monitor 1: 80
Monitor 2: Failed (code: 30) Unsupported VCP code
```

## Common Examples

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

## Property Reference

Supported properties vary by ASUS monitor model, firmware, input mode, and connection path. If a property is not supported, use `dwc.exe --help`, `dwc.exe getcaps`, or monitor-specific documentation to confirm availability.

### Image And Color

| Property | Values |
| --- | --- |
| `Brightness` | Brightness level, `0-100`. |
| `BlueLightFilter` | Blue light filter level, `0:OFF`, `1-Max`. |
| `Contrast` | Contrast level, `0-100`. |
| `ColorTemp` | `3:4000K`, `4:5000K`, `5:6500K`, `6:7500K`, `7:8200K`, `8:9300K`, `9:10000K`, `11:User`. |
| `Gamma` | Gamma curve, `1.8`, `2.0`, `2.2`, `2.4`, `2.6`. Other values with a decimal point are rejected. |
| `Hue` | Color hue, `0-100`. |
| `Saturation` | Color saturation, `0-100`. |
| `Sharpness` | Sharpness as shown on the OSD, `0-100`. See [OSD values](#osd-values). |
| `RedGain`, `GreenGain`, `BlueGain` | RGB gain, `0-100`. |
| `RedOffset`, `GreenOffset`, `BlueOffset` | RGB offset, `0-100`. |
| `Overdrive` | Improve response time / Trace Free as shown on the OSD, `0:OFF` to the OSD maximum (for example `0-100`). See [OSD values](#osd-values). |
| `BlackLevel` | ProArt only: Black Level Signal as shown on the OSD (for example `0-240` in steps of 10). See [OSD values](#osd-values) and [VCP 0xF2](#vcp-0xf2-depends-on-the-series). |
| `ShadowBoost` | Shadow boost, `0:OFF`, `1-Max`. |
| `FrameRateBoost` | Dual Mode Frame Rate Boost, `0:OFF`, `1:ON`. |
| `DynamicDimming` | Dynamic dimming, `0:OFF`, `1-Max`. |
| `ASCR` | ASUS Smart Contrast Ratio, `0:OFF`, `1:ON`. |
| `Uniformity` | Uniformity compensation, `0:OFF`, `1:ON`. |
| `ColorAugmentationRed`, `ColorAugmentationGreen`, `ColorAugmentationYellow`, `ColorAugmentationBlue` | Eye Care Color Augmentation as shown on the OSD, `0` to Max × 10, in steps of 10. |

#### OSD values

`Sharpness`, `Overdrive`, `BlackLevel` and the `ColorAugmentation` properties use the number shown on the monitor's on-screen menu (OSD): `get` prints it and `set` takes it. On many monitors this differs from the raw VCP value, so the CLI converts it based on the maximum the monitor reports:

| Property | VCP | Conversion |
| --- | --- | --- |
| `Sharpness` | `0x87` | ×10 when the monitor reports a maximum of 10 or less, otherwise 1:1. |
| `Overdrive` | `0xE0` | ×10 at maximum 10, ×20 at maximum 5, otherwise 1:1. |
| `BlackLevel` | `0xF2` | ProArt only: ×10 when the maximum is below 100, otherwise 1:1. |
| `ColorAugmentationRed`, `Green`, `Yellow`, `Blue` | `0x59`, `0x5B`, `0x5A`, `0x5D` | Always ×10. |

A value that is not a whole OSD step is rejected with exit code `2`, and nothing is written. For example, `dwc.exe set Overdrive 50` on a monitor with maximum 5 (steps of 20) is rejected. Use `getvcp` and `setvcp` for the raw VCP value.

### Display Modes

| Property | Values |
| --- | --- |
| `Splendid` | ZenScreen and Business preset: `1:Theater`, `2:Scenery`, `3:sRGB`, `4:Standard`, `5:Game`, `6:Night View`, `7:Reading`, `8:Darkroom`. |
| `GameVisual` | ROG/TUF Gaming preset: `1:Cinema`, `2:Scenery`, `3:sRGB`, `4:User`, `5:Racing`, `6:RTS/RPG`, `7:FPS`, `8:MOBA`, `9:Night Vision`, `10:sRGB Calibration`. |
| `ProArtPreset` | ProArt preset: `0:Native`, `1:sRGB`, `2:AdobeRGB`, `3:Rec.2020`, `4:DCI-P3`, `5:DICOM`, `6:Rec.709`. |
| `InputRange` | `0:Auto`, `1:Full`, `2:Limited 16-235`, `3:Limited 16-254`, `4:SDI Full`. |
| `DualDisplay` | ZenScreen (Portable) only, Dual Display mode: `1:Mirroring`, `2:Expansion`, `3:Sequence`, `4:Alone USB-C-1 & USB-C-2`, `5:Alone USB-C-1 & HDMI`, `6:Alone USB-C-2 & HDMI`. See [VCP 0xF2](#vcp-0xf2-depends-on-the-series). |
| `PxPMode` | PIP/PBP mode: `0:OFF`, `1:PIP Top-Right`, `2:PIP Top-Left`, `3:PIP Bottom-Right`, `4:PIP Bottom-Left`, `5:PBP Left/Right Equal`, `6:PBP Left Large`, `7:PBP Right Large`, `8:Frame x4 (2x2)`, `9:Frame x3 (Left Large, Right Top, Right Bottom)`, `10:Frame x3 (Right Large, Left Top, Left Bottom)`. |
| `PIPSize` | PIP size, `0:OFF`, `1:Small`, `2:Medium`, `3:Large`. |

### System Setup

| Property | Values |
| --- | --- |
| `AudioVolume` | Speaker volume, `0-100`. |
| `PowerSaving` | Power mode, `0:Standard/Performance`, `1:PowerSaving`. |
| `UsageTime` | Total display usage time in hours, read-only. |
| `PowerIndicator` | Power LED indicator, `0:OFF`, `1:ON`. |
| `PowerKeyLock` | Power key lock, `0:OFF`, `1:ON`. |
| `KeyLock` | Key lock, `0:OFF`, `1:ON`. |
| `SoundMute` | Sound mute, `0:OFF`, `1:ON`. |
| `InputDetection` | Input auto detection, `0:OFF`, `1:ON`. |
| `InputSource` | Video input: `1:VGA`, `15:DP-1`, `16:DP-2`, `17:HDMI-1`, `18:HDMI-2`, `19:HDMI-3`, `21:TB-1`, `22:TB-2`, `26:USBC-1`, `27:USBC-2`, `30:SDI-1`, `31:SDI-2`. `get` prints only the current input; use `dwc.exe getvcp 0x60` for the whole VCP value. |
| `OSDTransparency` | OSD transparency, `0-Max`. |
| `OSDTimeout` | OSD timeout in seconds, `0-Max`. |
| `OSDLanguage` | `1:ChineseTraditional`, `2:English`, `3:French`, `4:German`, `5:Italian`, `6:Japanese`, `7:Korean`, `8:Portuguese`, `9:Russian`, `10:Spanish`, `12:Turkish`, `13:ChineseSimplified`, `17:Croatian`, `18:Czech`, `20:Dutch`, `26:Hungarian`, `30:Polish`, `31:Romanian`, `35:Thai`, `36:Ukrainian`, `37:Vietnamese`, `38:Persian`, `39:Indonesian`. |
| `EZOSD` | Easy OSD menu control: `0:Close Menu`, `1:Show Menu`, `2:Up`, `3:Down`, `4:Right`, `5:Left`, `6:Enter`, `7:Back`. |

### GamePlus And QuickFit

| Property | Values |
| --- | --- |
| `FPS` | FPS counter, `0:OFF`, `1:Numerical`, `2:Bar Graph`. |
| `Timer` | Timer overlay, `0:OFF`, `1:30s`, `2:40s`, `3:50s`, `4:60s`, `5:90s`. |
| `Crosshair` | Crosshair overlay: `0:OFF`, `7:Blue dot`, `8:Green dot`, `9:Blue target`, `10:Green target`, `11:Blue crosshair`, `12:Green crosshair`. |
| `DisplayAlignment` | Display alignment, `0:OFF`, `1:ON`. |

### Gaming AI And Refresh

| Property | Values |
| --- | --- |
| `AIGameVisual` | Gaming: AI GameVisual, `0:OFF`, `1:ON`. |
| `AIMOBAMapHelper` | Gaming: AI MOBA Map Helper, `0:OFF`, `1:ON`. |
| `RapidRendering` | Rapid Rendering / ComfortRate: `0:OFF`, `16:Native`, `17:FreeSync Premium Pro`, `18:Up to 240Hz`, `19:Up to 120Hz`. MainStream ComfortRate: `0:OFF`, `1-Max`. The CLI picks the VCP code (`0xC5` or `0xB3`) that the monitor's firmware uses. |

### OSD Shortcut Keys

`Shortcut1` and `Shortcut2` set the function assigned to each OSD shortcut key. They share one VCP code, but each can be set without changing the other. `0` means "Not set" on every series; the other values depend on the series:

| Value | Gaming | ProArt | MainStream | Portable |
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

### Aura Lighting (Gaming)

These properties are for Gaming monitors only. See [VCP 0xF2](#vcp-0xf2-depends-on-the-series).

| Property | Values |
| --- | --- |
| `AuraColor` | Aura color: `0:OFF`, `1:Red`, `2:Green`, `3:Blue`, `4:Cyan`, `5:Magenta`, `6:Yellow`. |
| `AuraMode` | Aura mode: `0:OFF`, `1:Aura Sync (Armoury Crate)`, `2:Aura RGB - Rainbow`, `3:Aura RGB - Color Cycle`, `4:Aura RGB - Static`, `5:Aura RGB - Breathing`, `6:Aura RGB - Strobing`. |

#### VCP 0xF2 depends on the series

VCP `0xF2` controls a different setting on each series, and the CLI does not check the series. A property used on the wrong series reads or writes another setting: for example, `dwc.exe set BlackLevel 0` on a Gaming monitor changes its Aura lighting.

| Series | VCP `0xF2` | Properties |
| --- | --- | --- |
| Gaming | Aura lighting | `AuraMode`, `AuraColor` |
| Portable (ZenScreen) | Dual Display | `DualDisplay` |
| ProArt | Black Level Signal | `BlackLevel` |

### Proximity Sensor (Gaming, ProArt)

`ProximityDistance` and `ProximityScreenOffTime` share one VCP code, but each can be set without changing the other.

| Property | Values |
| --- | --- |
| `ProximityDistance` | Detection distance: `0:OFF`, `1:Max 120 cm`, `2:Max 90 cm`, `3:Max 60 cm`, `255:Tailored`. |
| `ProximityScreenOffTime` | Screen-off time in minutes, `0:OFF`, `1-255`. |

### ProArt Self-Calibration

| Property | Values |
| --- | --- |
| `SelfCalStart` | Self-calibration execution: `0:OFF`, `1:Start with warm up`, `2:Start without warm up`. |
| `SelfCalTarget` | Self-calibration targets as a bit mask; add the values of the targets you want: `0x01:sRGB`, `0x02:Adobe RGB`, `0x04:Rec.2020`, `0x08:DCI-P3`, `0x10:DICOM`, `0x20:Rec.709`, `0x40:HDR_PQ`, `0x80:HDR_HLG` (for example `0x48` = DCI-P3 + HDR_PQ). |
| `SelfCalRoutine` | Self-calibration repeat mode: `0:Off`, `1:Single`, `2:Daily`, `3:Every 7 days`, `4:Every 14 days`, `5:Every 28 days`. |
| `SelfCalSystemDate` | Self-calibration system date by bits: `[4:0]:Day`, `[8:5]:Month`, `[15:9]:Years since 2000`. |
| `SelfCalSystemClock` | Self-calibration system clock by bits: `[5:0]:Minute`, `[10:6]:Hour`. |
| `SelfCalApptDate` | Self-calibration appointment date by bits: `[4:0]:Day`, `[8:5]:Month`, `[15:9]:Years since 2000`. |
| `SelfCalApptClock` | Self-calibration appointment clock by bits: `[5:0]:Minute`, `[10:6]:Hour`. |
| `SelfCalFWVersion` | Self-calibration MCU firmware version, read-only. |

### ProArt KVM And M-Model

`KVMUpstream1Source` and `KVMUpstream2Source` share one VCP code, but each can be set without changing the other.

| Property | Values |
| --- | --- |
| `KVMUpstream1Source` | KVM upstream 1 source: `0:Auto`, otherwise an `InputSource` value (for example `15:DP-1`, `17:HDMI-1`, `21:TB-1`). |
| `KVMUpstream2Source` | KVM upstream 2 source: `0:Auto`, otherwise an `InputSource` value. |
| `MModelColorData` | M-Model color data, high byte series and low byte model: `0x0100:MacBook Default`, `0x0101-0x0105:MacBook Pro M1-M5`, `0x0200:iPhone Default`, `0x0201-0x0203:iPhone 16-18`, `0x0300:iPad Default`. |

### OLED Features

| Property | Values |
| --- | --- |
| `OledAntiFlicker` | OLED anti-flicker level, `0:OFF`, `1:ON`. |
| `OledScreenMove` | OLED screen move, `0-Max`. |
| `OledWarningTimer` | OLED pixel cleaning reminder in hours, `0-Max`. |
| `OledPixelClean` | OLED pixel cleaning, `0:Stop`, `1:Start`. |
| `OledDisplaySaver` | OLED display saver, `0:OFF`, `1:ON`. |
| `OledScreenDimming` | OLED screen saver screen dimming, `0:OFF`, `1:ON`. |
| `OledUniformBrightness` | OLED uniform brightness, `0:OFF`, `1:ON`. |
| `OledOuterDimming` | OLED screen saver outer dimming, `0:OFF`, `1:ON`. |
| `OledGlobalDimming` | OLED screen saver global dimming, `0:OFF`, `1:ON`. |
| `OledLogoDetection` | OLED auto logo brightness logo detection, `0:OFF`, `1:ON`. |
| `OledTaskbarDetection` | OLED auto logo brightness taskbar detection, `0:OFF`, `1:ON`. |
| `OledBoundaryDetection` | OLED auto logo brightness boundary detection, `0:OFF`, `1:ON`. |

## MCP Server Mode

`dwc.exe mcp` runs the CLI as an [MCP](https://modelcontextprotocol.io) (Model Context Protocol) server over stdin/stdout, so that AI agents can list monitors and read or change their settings. No other runtime is needed: point the agent at the CLI itself.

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

On macOS, `command` is the path to `dwc`, such as `/usr/local/bin/dwc`.

### Tools

| Tool | Arguments | Same as |
| --- | --- | --- |
| `list_monitors` | none | `dwc.exe list`, without the serial numbers. Sets the monitor IDs for the following calls. |
| `get_monitor_info` | `id` (optional) | `dwc.exe info` |
| `get_property` | `property`, `id` (optional) | `dwc.exe get` |
| `set_property` | `property`, `value`, `id` (optional) | `dwc.exe set` |
| `get_capabilities` | `id` (optional) | `dwc.exe getcaps` |
| `get_vcp` | `code`, `id` (optional) | `dwc.exe getvcp`. `code` is a string such as `"0x10"`. |
| `set_vcp` | `code`, `value`, `id` (optional) | `dwc.exe setvcp` |
| `reset_settings` | `scope` (`all`, `color` or `mode`), `id` (optional) | `dwc.exe reset-all`, `reset-color`, `reset-mode` |
| `get_cli_help` | none | `dwc.exe help` |
| `diagnose` | none | CLI version, OS and architecture, and the number of monitors detected, for troubleshooting. |

Notes:

- A tool returns the text the CLI prints for the same command. A command that would exit with a non-zero code comes back as an error result.
- Without `id`, the read tools act on every monitor. `set_property`, `set_vcp` and `reset_settings` without `id` run only while exactly one monitor is connected.
- If the monitors change after `list_monitors`, a call that targets a monitor that is no longer at its ID fails and asks for `list_monitors` again.
- Only one monitor operation runs at a time; an operation that takes more than 30 seconds is answered with an error.
- The server exits with code `0` when stdin is closed.

## Exit Codes

| Code | Meaning |
| --- | --- |
| `0` | Success. |
| `1` | The operation failed on at least one target monitor (for example an unsupported VCP code, or DDC/CI communication failed). |
| `2` | Invalid arguments: unknown command or property, invalid value or monitor ID, or a value the monitor setting does not accept (for example not a whole OSD step). |
| `3` | No monitors found. |

- A command run on all monitors still runs on every monitor, but fails if it failed on any one of them.
- The command line is checked before the monitors are detected, so invalid arguments exit with `2` even when no monitor is connected.
- Scripts should check the exit code rather than parse the output.

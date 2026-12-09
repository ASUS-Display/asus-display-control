> 🌐 **언어**: [English](CLI_REFERENCE.md) · [繁體中文](CLI_REFERENCE.zh-TW.md) · [简体中文](CLI_REFERENCE.zh-CN.md) · [日本語](CLI_REFERENCE.ja.md) · **한국어** · [Español](CLI_REFERENCE.es.md)

# ASUS Display Control CLI 참조 문서

이 문서는 ASUS Display Control CLI의 명령어 구문을 설명합니다.

대상 버전: `0.3.0`

다운로드 및 설치 방법은 [README.md](../../README/README.ko.md#-cli-빠른-시작)를 참조하십시오.

## 사용법

### Windows

```powershell
dwc.exe <command> [options]
```

### macOS

```bash
dwc <command> [options]
```

## 전역 옵션

| 옵션 | 설명 |
| --- | --- |
| `-h`, `--help` | 도움말 정보를 표시합니다. |
| `-v`, `--version` | CLI 버전을 표시합니다. |
| `-id`, `--id <id>` | ID로 특정 모니터를 지정합니다. |
| `<id>` | `--id <id>`의 축약형, 예: `dwc.exe info 1`. |
| `--all` | 모든 모니터에 적용합니다. 기본 대상입니다. |

명령어 이름과 도움말 및 버전 플래그는 대소문자를 구분하지 않습니다(`dwc.exe HELP`, `dwc.exe -V`).

모니터 선택 관련 참고 사항:

- 명령어는 기본적으로 감지된 모든 모니터를 대상으로 합니다.
- 특정 모니터 하나를 대상으로 하려면 `--id <id>`를 사용하십시오.
- `--all`과 `--id`를 함께 사용하지 마십시오.
- `--id`를 사용하기 전에 `dwc.exe list`를 실행하여 모니터 ID를 확인하십시오.
- 모니터 ID는 모니터의 장치 ID 순서를 따르므로, 모니터를 같은 방식으로 연결해 두는 한 ID는 바뀌지 않습니다.

## 명령어

| 명령어 | 구문 | 설명 |
| --- | --- | --- |
| `help` | `dwc.exe help [<command>]` | 도움말 정보 또는 특정 명령어의 도움말을 표시합니다(`dwc.exe <command> --help`와 동일). |
| `list` | `dwc.exe list` | 감지된 모든 모니터와 ID를 나열합니다. |
| `info` | `dwc.exe info [options]` | 모델, 일련번호, 펌웨어 등 모니터 정보를 표시합니다. |
| `get` | `dwc.exe get <prop> [options]` | 속성의 현재 값을 가져옵니다. |
| `set` | `dwc.exe set <prop> <value> [options]` | 속성을 지정한 값으로 설정합니다. |
| `reset-all` | `dwc.exe reset-all [options]` | 모든 설정을 초기값으로 재설정합니다. |
| `reset-color` | `dwc.exe reset-color [options]` | 색상 설정을 초기값으로 재설정합니다. |
| `reset-mode` | `dwc.exe reset-mode [options]` | 현재 모드를 초기값으로 재설정합니다. |
| `getcaps` | `dwc.exe getcaps [options]` | 원시 VCP 기능 문자열을 가져옵니다. |
| `getvcp` | `dwc.exe getvcp <code> [options]` | 원시 VCP 코드의 값을 가져옵니다. |
| `setvcp` | `dwc.exe setvcp <code> <value> [options]` | 원시 VCP 코드의 값을 설정합니다. |
| `mcp` | `dwc.exe mcp` | AI 에이전트용 MCP 서버로 stdin/stdout에서 실행합니다. [MCP 서버 모드](#mcp-서버-모드)를 참조하십시오. |

### VCP 코드

`getvcp`와 `setvcp`의 `<code>`는 `0x00`부터 `0xFF`까지의 VCP 코드이며, `0x10`처럼 `0x` 뒤에 1~2자리 16진수를 붙여 씁니다. "VCP 10"은 보통 `0x10`을 의미하므로 `0x` 접두사가 없는 코드는 종료 코드 `2`와 함께 거부됩니다. VCP `0x10`은 `0x10`으로, 10진수 10은 `0x0A`로 쓰십시오. `setvcp`의 `<value>`는 10진수 또는 `0x` 16진수를 받습니다.

### 모든 모니터 대상 출력

`--id` 없이 실행한 `get <prop>`과 `getvcp <code>`는 모니터마다 한 줄씩 출력합니다. 읽기에 실패하면 해당 모니터의 줄에 표시되며, 명령어는 `1`로 종료됩니다.

```text
Monitor 1: 80
Monitor 2: Failed (code: 30) Unsupported VCP code
```

## 일반적인 예제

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

## 속성 참조

지원되는 속성은 ASUS 모니터 모델, 펌웨어, 입력 모드 및 연결 방식에 따라 다릅니다. 속성이 지원되지 않는 경우 `dwc.exe --help`, `dwc.exe getcaps` 또는 모델별 문서를 통해 지원 여부를 확인하십시오.

### 화질 및 색상

| 속성 | 값 |
| --- | --- |
| `Brightness` | 밝기 수준, `0-100`. |
| `BlueLightFilter` | 블루라이트 필터 수준, `0:OFF`, `1-Max`. |
| `Contrast` | 명암비 수준, `0-100`. |
| `ColorTemp` | `3:4000K`, `4:5000K`, `5:6500K`, `6:7500K`, `7:8200K`, `8:9300K`, `9:10000K`, `11:User`. |
| `Gamma` | 감마 곡선, `1.8`, `2.0`, `2.2`, `2.4`, `2.6`. 소수점이 있는 그 밖의 값은 거부됩니다. |
| `Hue` | 색상(Hue), `0-100`. |
| `Saturation` | 채도, `0-100`. |
| `Sharpness` | OSD에 표시되는 선명도, `0-100`. [OSD 값](#osd-값)을 참조하십시오. |
| `RedGain`, `GreenGain`, `BlueGain` | RGB 게인, `0-100`. |
| `RedOffset`, `GreenOffset`, `BlueOffset` | RGB 오프셋, `0-100`. |
| `Overdrive` | OSD에 표시되는 응답 속도 개선 / Trace Free, `0:OFF`부터 OSD 최댓값까지(예: `0-100`). [OSD 값](#osd-값)을 참조하십시오. |
| `BlackLevel` | ProArt 전용: OSD에 표시되는 Black Level Signal(예: 10 단위로 `0-240`). [OSD 값](#osd-값) 및 [VCP 0xF2](#시리즈에-따라-달라지는-vcp-0xf2)를 참조하십시오. |
| `ShadowBoost` | 섀도우 부스트, `0:OFF`, `1-Max`. |
| `FrameRateBoost` | 듀얼 모드 프레임 레이트 부스트, `0:OFF`, `1:ON`. |
| `DynamicDimming` | 다이내믹 디밍, `0:OFF`, `1-Max`. |
| `ASCR` | ASUS 스마트 명암비, `0:OFF`, `1:ON`. |
| `Uniformity` | 균일도 보정, `0:OFF`, `1:ON`. |
| `ColorAugmentationRed`, `ColorAugmentationGreen`, `ColorAugmentationYellow`, `ColorAugmentationBlue` | OSD에 표시되는 Eye Care Color Augmentation, `0`부터 Max × 10까지, 10 단위. |

#### OSD 값

`Sharpness`, `Overdrive`, `BlackLevel` 및 `ColorAugmentation` 속성은 모니터의 화면 메뉴(OSD)에 표시되는 숫자를 사용합니다. `get`은 이 숫자를 출력하고 `set`은 이 숫자를 받습니다. 많은 모니터에서 이 숫자는 원시 VCP 값과 다르므로, CLI는 모니터가 보고하는 최댓값을 기준으로 변환합니다.

| 속성 | VCP | 변환 |
| --- | --- | --- |
| `Sharpness` | `0x87` | 모니터가 보고하는 최댓값이 10 이하이면 ×10, 그 외에는 1:1. |
| `Overdrive` | `0xE0` | 최댓값이 10이면 ×10, 5이면 ×20, 그 외에는 1:1. |
| `BlackLevel` | `0xF2` | ProArt 전용: 최댓값이 100 미만이면 ×10, 그 외에는 1:1. |
| `ColorAugmentationRed`, `Green`, `Yellow`, `Blue` | `0x59`, `0x5B`, `0x5A`, `0x5D` | 항상 ×10. |

OSD 단계에 정확히 맞지 않는 값은 종료 코드 `2`와 함께 거부되며, 아무것도 기록되지 않습니다. 예를 들어 최댓값이 5(20 단위)인 모니터에서 `dwc.exe set Overdrive 50`은 거부됩니다. 원시 VCP 값을 다루려면 `getvcp`와 `setvcp`를 사용하십시오.

### 디스플레이 모드

| 속성 | 값 |
| --- | --- |
| `Splendid` | ZenScreen 및 비즈니스 프리셋: `1:Theater`, `2:Scenery`, `3:sRGB`, `4:Standard`, `5:Game`, `6:Night View`, `7:Reading`, `8:Darkroom`. |
| `GameVisual` | ROG/TUF 게이밍 프리셋: `1:Cinema`, `2:Scenery`, `3:sRGB`, `4:User`, `5:Racing`, `6:RTS/RPG`, `7:FPS`, `8:MOBA`, `9:Night Vision`, `10:sRGB Calibration`. |
| `ProArtPreset` | ProArt 프리셋: `0:Native`, `1:sRGB`, `2:AdobeRGB`, `3:Rec.2020`, `4:DCI-P3`, `5:DICOM`, `6:Rec.709`. |
| `InputRange` | `0:Auto`, `1:Full`, `2:Limited 16-235`, `3:Limited 16-254`, `4:SDI Full`. |
| `DualDisplay` | ZenScreen(Portable) 전용, 듀얼 디스플레이 모드: `1:Mirroring`, `2:Expansion`, `3:Sequence`, `4:Alone USB-C-1 & USB-C-2`, `5:Alone USB-C-1 & HDMI`, `6:Alone USB-C-2 & HDMI`. [VCP 0xF2](#시리즈에-따라-달라지는-vcp-0xf2)를 참조하십시오. |
| `PxPMode` | PIP/PBP 모드: `0:OFF`, `1:PIP Top-Right`, `2:PIP Top-Left`, `3:PIP Bottom-Right`, `4:PIP Bottom-Left`, `5:PBP Left/Right Equal`, `6:PBP Left Large`, `7:PBP Right Large`, `8:Frame x4 (2x2)`, `9:Frame x3 (Left Large, Right Top, Right Bottom)`, `10:Frame x3 (Right Large, Left Top, Left Bottom)`. |
| `PIPSize` | PIP 크기, `0:OFF`, `1:Small`, `2:Medium`, `3:Large`. |

### 시스템 설정

| 속성 | 값 |
| --- | --- |
| `AudioVolume` | 스피커 볼륨, `0-100`. |
| `PowerSaving` | 전원 모드, `0:Standard/Performance`, `1:PowerSaving`. |
| `UsageTime` | 총 사용 시간(시간 단위), 읽기 전용. |
| `PowerIndicator` | 전원 LED 표시등, `0:OFF`, `1:ON`. |
| `PowerKeyLock` | 전원 키 잠금, `0:OFF`, `1:ON`. |
| `KeyLock` | 키 잠금, `0:OFF`, `1:ON`. |
| `SoundMute` | 음소거, `0:OFF`, `1:ON`. |
| `InputDetection` | 입력 자동 감지, `0:OFF`, `1:ON`. |
| `InputSource` | 비디오 입력: `1:VGA`, `15:DP-1`, `16:DP-2`, `17:HDMI-1`, `18:HDMI-2`, `19:HDMI-3`, `21:TB-1`, `22:TB-2`, `26:USBC-1`, `27:USBC-2`, `30:SDI-1`, `31:SDI-2`. `get`은 현재 입력만 출력합니다. VCP 값 전체를 보려면 `dwc.exe getvcp 0x60`을 사용하십시오. |
| `OSDTransparency` | OSD 투명도, `0-Max`. |
| `OSDTimeout` | OSD 시간 초과(초), `0-Max`. |
| `OSDLanguage` | `1:ChineseTraditional`, `2:English`, `3:French`, `4:German`, `5:Italian`, `6:Japanese`, `7:Korean`, `8:Portuguese`, `9:Russian`, `10:Spanish`, `12:Turkish`, `13:ChineseSimplified`, `17:Croatian`, `18:Czech`, `20:Dutch`, `26:Hungarian`, `30:Polish`, `31:Romanian`, `35:Thai`, `36:Ukrainian`, `37:Vietnamese`, `38:Persian`, `39:Indonesian`. |
| `EZOSD` | 간편 OSD 메뉴 제어: `0:Close Menu`, `1:Show Menu`, `2:Up`, `3:Down`, `4:Right`, `5:Left`, `6:Enter`, `7:Back`. |

### GamePlus 및 QuickFit

| 속성 | 값 |
| --- | --- |
| `FPS` | FPS 카운터, `0:OFF`, `1:Numerical`, `2:Bar Graph`. |
| `Timer` | 타이머 오버레이, `0:OFF`, `1:30s`, `2:40s`, `3:50s`, `4:60s`, `5:90s`. |
| `Crosshair` | 조준선 오버레이: `0:OFF`, `7:Blue dot`, `8:Green dot`, `9:Blue target`, `10:Green target`, `11:Blue crosshair`, `12:Green crosshair`. |
| `DisplayAlignment` | 디스플레이 정렬, `0:OFF`, `1:ON`. |

### Gaming AI 및 주사율

| 속성 | 값 |
| --- | --- |
| `AIGameVisual` | Gaming: AI GameVisual, `0:OFF`, `1:ON`. |
| `AIMOBAMapHelper` | Gaming: AI MOBA Map Helper, `0:OFF`, `1:ON`. |
| `RapidRendering` | Rapid Rendering / ComfortRate: `0:OFF`, `16:Native`, `17:FreeSync Premium Pro`, `18:Up to 240Hz`, `19:Up to 120Hz`. MainStream ComfortRate: `0:OFF`, `1-Max`. CLI는 모니터 펌웨어가 사용하는 VCP 코드(`0xC5` 또는 `0xB3`)를 자동으로 선택합니다. |

### OSD 단축키

`Shortcut1`과 `Shortcut2`는 각 OSD 단축키에 할당되는 기능을 설정합니다. 두 속성은 같은 VCP 코드를 공유하지만, 서로 영향을 주지 않고 각각 설정할 수 있습니다. `0`은 모든 시리즈에서 "Not set"(설정 안 함)을 의미하며, 그 밖의 값은 시리즈에 따라 다릅니다.

| 값 | Gaming | ProArt | MainStream | Portable |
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

### Aura 라이팅 (Gaming)

이 속성들은 Gaming 모니터 전용입니다. [VCP 0xF2](#시리즈에-따라-달라지는-vcp-0xf2)를 참조하십시오.

| 속성 | 값 |
| --- | --- |
| `AuraColor` | Aura 색상: `0:OFF`, `1:Red`, `2:Green`, `3:Blue`, `4:Cyan`, `5:Magenta`, `6:Yellow`. |
| `AuraMode` | Aura 모드: `0:OFF`, `1:Aura Sync (Armoury Crate)`, `2:Aura RGB - Rainbow`, `3:Aura RGB - Color Cycle`, `4:Aura RGB - Static`, `5:Aura RGB - Breathing`, `6:Aura RGB - Strobing`. |

#### 시리즈에 따라 달라지는 VCP 0xF2

VCP `0xF2`는 시리즈마다 서로 다른 설정을 제어하며, CLI는 시리즈를 확인하지 않습니다. 다른 시리즈에서 속성을 사용하면 엉뚱한 설정을 읽거나 쓰게 됩니다. 예를 들어 Gaming 모니터에서 `dwc.exe set BlackLevel 0`을 실행하면 Aura 라이팅이 변경됩니다.

| 시리즈 | VCP `0xF2` | 속성 |
| --- | --- | --- |
| Gaming | Aura 라이팅 | `AuraMode`, `AuraColor` |
| Portable (ZenScreen) | 듀얼 디스플레이 | `DualDisplay` |
| ProArt | Black Level Signal | `BlackLevel` |

### 근접 센서 (Gaming, ProArt)

`ProximityDistance`와 `ProximityScreenOffTime`은 같은 VCP 코드를 공유하지만, 서로 영향을 주지 않고 각각 설정할 수 있습니다.

| 속성 | 값 |
| --- | --- |
| `ProximityDistance` | 감지 거리: `0:OFF`, `1:Max 120 cm`, `2:Max 90 cm`, `3:Max 60 cm`, `255:Tailored`. |
| `ProximityScreenOffTime` | 화면 꺼짐 시간(분), `0:OFF`, `1-255`. |

### ProArt 자체 캘리브레이션

| 속성 | 값 |
| --- | --- |
| `SelfCalStart` | 자체 캘리브레이션 실행 방식: `0:OFF`, `1:Start with warm up`, `2:Start without warm up`. |
| `SelfCalTarget` | 자체 캘리브레이션 대상(비트 마스크). 원하는 대상의 값을 더하십시오: `0x01:sRGB`, `0x02:Adobe RGB`, `0x04:Rec.2020`, `0x08:DCI-P3`, `0x10:DICOM`, `0x20:Rec.709`, `0x40:HDR_PQ`, `0x80:HDR_HLG`(예: `0x48` = DCI-P3 + HDR_PQ). |
| `SelfCalRoutine` | 자체 캘리브레이션 반복 모드: `0:Off`, `1:Single`, `2:Daily`, `3:Every 7 days`, `4:Every 14 days`, `5:Every 28 days`. |
| `SelfCalSystemDate` | 자체 캘리브레이션 시스템 날짜(비트 단위): `[4:0]:Day`, `[8:5]:Month`, `[15:9]:Years since 2000`. |
| `SelfCalSystemClock` | 자체 캘리브레이션 시스템 시각(비트 단위): `[5:0]:Minute`, `[10:6]:Hour`. |
| `SelfCalApptDate` | 자체 캘리브레이션 예약 날짜(비트 단위): `[4:0]:Day`, `[8:5]:Month`, `[15:9]:Years since 2000`. |
| `SelfCalApptClock` | 자체 캘리브레이션 예약 시각(비트 단위): `[5:0]:Minute`, `[10:6]:Hour`. |
| `SelfCalFWVersion` | 자체 캘리브레이션 MCU 펌웨어 버전, 읽기 전용. |

### ProArt KVM 및 M-Model

`KVMUpstream1Source`와 `KVMUpstream2Source`는 같은 VCP 코드를 공유하지만, 서로 영향을 주지 않고 각각 설정할 수 있습니다.

| 속성 | 값 |
| --- | --- |
| `KVMUpstream1Source` | KVM 업스트림 1 소스: `0:Auto`, 그 외에는 `InputSource` 값(예: `15:DP-1`, `17:HDMI-1`, `21:TB-1`). |
| `KVMUpstream2Source` | KVM 업스트림 2 소스: `0:Auto`, 그 외에는 `InputSource` 값. |
| `MModelColorData` | M-Model 색상 데이터, 상위 바이트는 시리즈, 하위 바이트는 모델: `0x0100:MacBook Default`, `0x0101-0x0105:MacBook Pro M1-M5`, `0x0200:iPhone Default`, `0x0201-0x0203:iPhone 16-18`, `0x0300:iPad Default`. |

### OLED 기능

| 속성 | 값 |
| --- | --- |
| `OledAntiFlicker` | OLED 안티 플리커 수준, `0:OFF`, `1:ON`. |
| `OledScreenMove` | OLED 화면 이동, `0-Max`. |
| `OledWarningTimer` | OLED 픽셀 클리닝 알림 시간(시간 단위), `0-Max`. |
| `OledPixelClean` | OLED 픽셀 클리닝, `0:Stop`, `1:Start`. |
| `OledDisplaySaver` | OLED 디스플레이 세이버, `0:OFF`, `1:ON`. |
| `OledScreenDimming` | OLED 스크린 세이버 화면 디밍, `0:OFF`, `1:ON`. |
| `OledUniformBrightness` | OLED 균일 밝기, `0:OFF`, `1:ON`. |
| `OledOuterDimming` | OLED 스크린 세이버 외곽 디밍, `0:OFF`, `1:ON`. |
| `OledGlobalDimming` | OLED 스크린 세이버 전체 디밍, `0:OFF`, `1:ON`. |
| `OledLogoDetection` | OLED 자동 로고 밝기의 로고 감지, `0:OFF`, `1:ON`. |
| `OledTaskbarDetection` | OLED 자동 로고 밝기의 작업 표시줄 감지, `0:OFF`, `1:ON`. |
| `OledBoundaryDetection` | OLED 자동 로고 밝기의 경계 감지, `0:OFF`, `1:ON`. |

## MCP 서버 모드

`dwc.exe mcp`는 CLI를 stdin/stdout 기반의 [MCP](https://modelcontextprotocol.io)(Model Context Protocol) 서버로 실행하여, AI 에이전트가 모니터를 나열하고 설정을 읽거나 변경할 수 있게 합니다. 별도의 런타임은 필요 없으며, 에이전트가 CLI 자체를 가리키도록 설정하면 됩니다.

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

macOS에서는 `command`에 `/usr/local/bin/dwc`와 같은 `dwc`의 경로를 지정합니다.

### 도구

| 도구 | 인수 | 대응 명령어 |
| --- | --- | --- |
| `list_monitors` | 없음 | `dwc.exe list`(일련번호 제외). 이후 호출에 사용할 모니터 ID를 정합니다. |
| `get_monitor_info` | `id`(선택) | `dwc.exe info` |
| `get_property` | `property`, `id`(선택) | `dwc.exe get` |
| `set_property` | `property`, `value`, `id`(선택) | `dwc.exe set` |
| `get_capabilities` | `id`(선택) | `dwc.exe getcaps` |
| `get_vcp` | `code`, `id`(선택) | `dwc.exe getvcp`. `code`는 `"0x10"`과 같은 문자열입니다. |
| `set_vcp` | `code`, `value`, `id`(선택) | `dwc.exe setvcp` |
| `reset_settings` | `scope`(`all`, `color` 또는 `mode`), `id`(선택) | `dwc.exe reset-all`, `reset-color`, `reset-mode` |
| `get_cli_help` | 없음 | `dwc.exe help` |
| `diagnose` | 없음 | 문제 해결용으로 CLI 버전, OS 및 아키텍처, 감지된 모니터 수를 반환합니다. |

참고 사항:

- 도구는 같은 명령어를 실행했을 때 CLI가 출력하는 텍스트를 반환합니다. 0이 아닌 코드로 종료될 명령어는 오류 결과로 반환됩니다.
- `id`가 없으면 읽기 도구는 모든 모니터를 대상으로 동작합니다. `set_property`, `set_vcp`, `reset_settings`는 `id` 없이 호출하면 모니터가 정확히 하나만 연결되어 있을 때만 실행됩니다.
- `list_monitors` 이후 모니터 구성이 바뀌면, 더 이상 해당 ID에 있지 않은 모니터를 대상으로 하는 호출은 실패하며 `list_monitors`를 다시 호출하라고 안내합니다.
- 모니터 작업은 한 번에 하나씩만 실행되며, 30초 넘게 걸리는 작업에는 오류가 반환됩니다.
- stdin이 닫히면 서버는 코드 `0`으로 종료됩니다.

## 종료 코드

| 코드 | 의미 |
| --- | --- |
| `0` | 성공. |
| `1` | 하나 이상의 대상 모니터에서 작업이 실패했습니다(예: 지원되지 않는 VCP 코드, 또는 DDC/CI 통신 실패). |
| `2` | 잘못된 인수: 알 수 없는 명령어 또는 속성, 잘못된 값 또는 모니터 ID, 또는 모니터 설정이 허용하지 않는 값(예: OSD 단계에 정확히 맞지 않는 값). |
| `3` | 모니터를 찾을 수 없습니다. |

- 모든 모니터를 대상으로 실행한 명령어는 모든 모니터에서 계속 실행되지만, 그중 하나라도 실패하면 실패로 처리됩니다.
- 명령줄은 모니터를 감지하기 전에 검사되므로, 연결된 모니터가 없어도 잘못된 인수는 `2`로 종료됩니다.
- 스크립트에서는 출력을 파싱하기보다 종료 코드를 확인하십시오.

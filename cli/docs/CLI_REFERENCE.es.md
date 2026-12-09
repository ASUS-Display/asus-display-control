> 🌐 **Idioma**: [English](CLI_REFERENCE.md) · [繁體中文](CLI_REFERENCE.zh-TW.md) · [简体中文](CLI_REFERENCE.zh-CN.md) · [日本語](CLI_REFERENCE.ja.md) · [한국어](CLI_REFERENCE.ko.md) · **Español**

# Referencia de la CLI de ASUS Display Control

Este documento describe la sintaxis de comandos de la CLI de ASUS Display Control.

Versión cubierta: `0.3.0`

Para instrucciones de descarga e instalación, consulte [README.md](../../README/README.es.md#-cli-inicio-rápido).

## Uso

### Windows

```powershell
dwc.exe <command> [options]
```

### macOS

```bash
dwc <command> [options]
```

## Opciones globales

| Opción | Descripción |
| --- | --- |
| `-h`, `--help` | Muestra información de ayuda. |
| `-v`, `--version` | Muestra la versión de la CLI. |
| `-id`, `--id <id>` | Selecciona un monitor específico por ID. |
| `<id>` | Forma abreviada de `--id <id>`, por ejemplo `dwc.exe info 1`. |
| `--all` | Se aplica a todos los monitores. Este es el objetivo predeterminado. |

Los nombres de los comandos y las opciones de ayuda y de versión no distinguen entre mayúsculas y minúsculas (`dwc.exe HELP`, `dwc.exe -V`).

Notas sobre la selección de monitores:

- Los comandos se aplican a todos los monitores detectados de forma predeterminada.
- Use `--id <id>` para seleccionar un solo monitor.
- No combine `--all` y `--id`.
- Ejecute `dwc.exe list` para conocer los ID de los monitores antes de usar `--id`.
- Los ID de los monitores siguen el orden de los ID de dispositivo de los monitores, por lo que un ID no cambia mientras los monitores sigan conectados de la misma manera.

## Comandos

| Comando | Sintaxis | Descripción |
| --- | --- | --- |
| `help` | `dwc.exe help [<command>]` | Muestra información de ayuda, o la ayuda de un comando concreto (igual que `dwc.exe <command> --help`). |
| `list` | `dwc.exe list` | Enumera todos los monitores detectados con sus ID. |
| `info` | `dwc.exe info [options]` | Muestra información del monitor, como modelo, número de serie y firmware. |
| `get` | `dwc.exe get <prop> [options]` | Obtiene el valor actual de una propiedad. |
| `set` | `dwc.exe set <prop> <value> [options]` | Establece una propiedad al valor especificado. |
| `reset-all` | `dwc.exe reset-all [options]` | Restablece todos los ajustes a los valores de fábrica. |
| `reset-color` | `dwc.exe reset-color [options]` | Restablece los ajustes de color a los valores de fábrica. |
| `reset-mode` | `dwc.exe reset-mode [options]` | Restablece el modo actual a los valores de fábrica. |
| `getcaps` | `dwc.exe getcaps [options]` | Obtiene la cadena de capacidades VCP en bruto. |
| `getvcp` | `dwc.exe getvcp <code> [options]` | Obtiene el valor de un código VCP en bruto. |
| `setvcp` | `dwc.exe setvcp <code> <value> [options]` | Establece el valor de un código VCP en bruto. |
| `mcp` | `dwc.exe mcp` | Se ejecuta como servidor MCP en stdin/stdout para agentes de IA. Consulte [Modo servidor MCP](#modo-servidor-mcp). |

### Códigos VCP

El `<code>` de `getvcp` y `setvcp` es un código VCP de `0x00` a `0xFF`, escrito como `0x` seguido de 1-2 dígitos hexadecimales, por ejemplo `0x10`. Un código sin el prefijo `0x` se rechaza con el código de salida `2`, porque "VCP 10" normalmente significa `0x10`: escriba `0x10` para el VCP `0x10`, o `0x0A` para el decimal 10. El `<value>` de `setvcp` acepta valores decimales o hexadecimales con `0x`.

### Salida en todos los monitores

`get <prop>` y `getvcp <code>` sin `--id` imprimen una línea por monitor. Una lectura fallida se indica en la línea de ese monitor, y el comando termina con el código `1`:

```text
Monitor 1: 80
Monitor 2: Failed (code: 30) Unsupported VCP code
```

## Ejemplos comunes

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

## Referencia de propiedades

Las propiedades compatibles varían según el modelo de monitor ASUS, el firmware, el modo de entrada y la ruta de conexión. Si una propiedad no es compatible, use `dwc.exe --help`, `dwc.exe getcaps` o la documentación específica del modelo para confirmar su disponibilidad.

### Imagen y color

| Propiedad | Valores |
| --- | --- |
| `Brightness` | Nivel de brillo, `0-100`. |
| `BlueLightFilter` | Nivel de filtro de luz azul, `0:OFF`, `1-Max`. |
| `Contrast` | Nivel de contraste, `0-100`. |
| `ColorTemp` | `3:4000K`, `4:5000K`, `5:6500K`, `6:7500K`, `7:8200K`, `8:9300K`, `9:10000K`, `11:User`. |
| `Gamma` | Curva gamma, `1.8`, `2.0`, `2.2`, `2.4`, `2.6`. Se rechazan otros valores con punto decimal. |
| `Hue` | Tono de color, `0-100`. |
| `Saturation` | Saturación de color, `0-100`. |
| `Sharpness` | Nitidez tal como se muestra en el OSD, `0-100`. Consulte [Valores del OSD](#valores-del-osd). |
| `RedGain`, `GreenGain`, `BlueGain` | Ganancia RGB, `0-100`. |
| `RedOffset`, `GreenOffset`, `BlueOffset` | Desplazamiento RGB, `0-100`. |
| `Overdrive` | Mejora del tiempo de respuesta / Trace Free tal como se muestra en el OSD, de `0:OFF` al máximo del OSD (por ejemplo `0-100`). Consulte [Valores del OSD](#valores-del-osd). |
| `BlackLevel` | Solo ProArt: Black Level Signal tal como se muestra en el OSD (por ejemplo `0-240` en pasos de 10). Consulte [Valores del OSD](#valores-del-osd) y [VCP 0xF2](#vcp-0xf2-depende-de-la-serie). |
| `ShadowBoost` | Realce de sombras, `0:OFF`, `1-Max`. |
| `FrameRateBoost` | Impulso de tasa de fotogramas en modo dual, `0:OFF`, `1:ON`. |
| `DynamicDimming` | Atenuación dinámica, `0:OFF`, `1-Max`. |
| `ASCR` | Relación de contraste inteligente ASUS, `0:OFF`, `1:ON`. |
| `Uniformity` | Compensación de uniformidad, `0:OFF`, `1:ON`. |
| `ColorAugmentationRed`, `ColorAugmentationGreen`, `ColorAugmentationYellow`, `ColorAugmentationBlue` | Eye Care Color Augmentation tal como se muestra en el OSD, de `0` a Max × 10, en pasos de 10. |

#### Valores del OSD

`Sharpness`, `Overdrive`, `BlackLevel` y las propiedades `ColorAugmentation` usan el número que se muestra en el menú en pantalla (OSD) del monitor: `get` lo imprime y `set` lo recibe. En muchos monitores este número difiere del valor VCP en bruto, por lo que la CLI lo convierte según el máximo que informa el monitor:

| Propiedad | VCP | Conversión |
| --- | --- | --- |
| `Sharpness` | `0x87` | ×10 cuando el monitor informa un máximo de 10 o menos; en caso contrario, 1:1. |
| `Overdrive` | `0xE0` | ×10 con máximo 10, ×20 con máximo 5; en caso contrario, 1:1. |
| `BlackLevel` | `0xF2` | Solo ProArt: ×10 cuando el máximo es inferior a 100; en caso contrario, 1:1. |
| `ColorAugmentationRed`, `Green`, `Yellow`, `Blue` | `0x59`, `0x5B`, `0x5A`, `0x5D` | Siempre ×10. |

Un valor que no corresponde a un paso entero del OSD se rechaza con el código de salida `2` y no se escribe nada. Por ejemplo, `dwc.exe set Overdrive 50` en un monitor con máximo 5 (pasos de 20) se rechaza. Use `getvcp` y `setvcp` para el valor VCP en bruto.

### Modos de visualización

| Propiedad | Valores |
| --- | --- |
| `Splendid` | Preajuste ZenScreen y Business: `1:Theater`, `2:Scenery`, `3:sRGB`, `4:Standard`, `5:Game`, `6:Night View`, `7:Reading`, `8:Darkroom`. |
| `GameVisual` | Preajuste ROG/TUF Gaming: `1:Cinema`, `2:Scenery`, `3:sRGB`, `4:User`, `5:Racing`, `6:RTS/RPG`, `7:FPS`, `8:MOBA`, `9:Night Vision`, `10:sRGB Calibration`. |
| `ProArtPreset` | Preajuste ProArt: `0:Native`, `1:sRGB`, `2:AdobeRGB`, `3:Rec.2020`, `4:DCI-P3`, `5:DICOM`, `6:Rec.709`. |
| `InputRange` | `0:Auto`, `1:Full`, `2:Limited 16-235`, `3:Limited 16-254`, `4:SDI Full`. |
| `DualDisplay` | Solo ZenScreen (Portable), modo de doble pantalla: `1:Mirroring`, `2:Expansion`, `3:Sequence`, `4:Alone USB-C-1 & USB-C-2`, `5:Alone USB-C-1 & HDMI`, `6:Alone USB-C-2 & HDMI`. Consulte [VCP 0xF2](#vcp-0xf2-depende-de-la-serie). |
| `PxPMode` | Modo PIP/PBP: `0:OFF`, `1:PIP Top-Right`, `2:PIP Top-Left`, `3:PIP Bottom-Right`, `4:PIP Bottom-Left`, `5:PBP Left/Right Equal`, `6:PBP Left Large`, `7:PBP Right Large`, `8:Frame x4 (2x2)`, `9:Frame x3 (Left Large, Right Top, Right Bottom)`, `10:Frame x3 (Right Large, Left Top, Left Bottom)`. |
| `PIPSize` | Tamaño de PIP, `0:OFF`, `1:Small`, `2:Medium`, `3:Large`. |

### Configuración del sistema

| Propiedad | Valores |
| --- | --- |
| `AudioVolume` | Volumen del altavoz, `0-100`. |
| `PowerSaving` | Modo de energía, `0:Standard/Performance`, `1:PowerSaving`. |
| `UsageTime` | Tiempo total de uso de la pantalla en horas, solo lectura. |
| `PowerIndicator` | Indicador LED de encendido, `0:OFF`, `1:ON`. |
| `PowerKeyLock` | Bloqueo del botón de encendido, `0:OFF`, `1:ON`. |
| `KeyLock` | Bloqueo de teclas, `0:OFF`, `1:ON`. |
| `SoundMute` | Silencio de sonido, `0:OFF`, `1:ON`. |
| `InputDetection` | Detección automática de entrada, `0:OFF`, `1:ON`. |
| `InputSource` | Entrada de vídeo: `1:VGA`, `15:DP-1`, `16:DP-2`, `17:HDMI-1`, `18:HDMI-2`, `19:HDMI-3`, `21:TB-1`, `22:TB-2`, `26:USBC-1`, `27:USBC-2`, `30:SDI-1`, `31:SDI-2`. `get` imprime solo la entrada actual; use `dwc.exe getvcp 0x60` para obtener el valor VCP completo. |
| `OSDTransparency` | Transparencia del OSD, `0-Max`. |
| `OSDTimeout` | Tiempo de espera del OSD en segundos, `0-Max`. |
| `OSDLanguage` | `1:ChineseTraditional`, `2:English`, `3:French`, `4:German`, `5:Italian`, `6:Japanese`, `7:Korean`, `8:Portuguese`, `9:Russian`, `10:Spanish`, `12:Turkish`, `13:ChineseSimplified`, `17:Croatian`, `18:Czech`, `20:Dutch`, `26:Hungarian`, `30:Polish`, `31:Romanian`, `35:Thai`, `36:Ukrainian`, `37:Vietnamese`, `38:Persian`, `39:Indonesian`. |
| `EZOSD` | Control del menú OSD sencillo: `0:Close Menu`, `1:Show Menu`, `2:Up`, `3:Down`, `4:Right`, `5:Left`, `6:Enter`, `7:Back`. |

### GamePlus y QuickFit

| Propiedad | Valores |
| --- | --- |
| `FPS` | Contador de FPS, `0:OFF`, `1:Numerical`, `2:Bar Graph`. |
| `Timer` | Superposición de temporizador, `0:OFF`, `1:30s`, `2:40s`, `3:50s`, `4:60s`, `5:90s`. |
| `Crosshair` | Superposición de mira: `0:OFF`, `7:Blue dot`, `8:Green dot`, `9:Blue target`, `10:Green target`, `11:Blue crosshair`, `12:Green crosshair`. |
| `DisplayAlignment` | Alineación de pantalla, `0:OFF`, `1:ON`. |

### IA y frecuencia de actualización (Gaming)

| Propiedad | Valores |
| --- | --- |
| `AIGameVisual` | Gaming: AI GameVisual, `0:OFF`, `1:ON`. |
| `AIMOBAMapHelper` | Gaming: AI MOBA Map Helper, `0:OFF`, `1:ON`. |
| `RapidRendering` | Rapid Rendering / ComfortRate: `0:OFF`, `16:Native`, `17:FreeSync Premium Pro`, `18:Up to 240Hz`, `19:Up to 120Hz`. ComfortRate de MainStream: `0:OFF`, `1-Max`. La CLI elige el código VCP (`0xC5` o `0xB3`) que usa el firmware del monitor. |

### Teclas de acceso directo del OSD

`Shortcut1` y `Shortcut2` establecen la función asignada a cada tecla de acceso directo del OSD. Comparten el mismo código VCP, pero cada una puede configurarse sin modificar la otra. `0` significa "Not set" (sin asignar) en todas las series; los demás valores dependen de la serie:

| Valor | Gaming | ProArt | MainStream | Portable |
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

### Iluminación Aura (Gaming)

Estas propiedades son solo para monitores Gaming. Consulte [VCP 0xF2](#vcp-0xf2-depende-de-la-serie).

| Propiedad | Valores |
| --- | --- |
| `AuraColor` | Color Aura: `0:OFF`, `1:Red`, `2:Green`, `3:Blue`, `4:Cyan`, `5:Magenta`, `6:Yellow`. |
| `AuraMode` | Modo Aura: `0:OFF`, `1:Aura Sync (Armoury Crate)`, `2:Aura RGB - Rainbow`, `3:Aura RGB - Color Cycle`, `4:Aura RGB - Static`, `5:Aura RGB - Breathing`, `6:Aura RGB - Strobing`. |

#### VCP 0xF2 depende de la serie

El VCP `0xF2` controla un ajuste distinto en cada serie, y la CLI no comprueba la serie. Una propiedad usada en la serie equivocada lee o escribe otro ajuste: por ejemplo, `dwc.exe set BlackLevel 0` en un monitor Gaming cambia su iluminación Aura.

| Serie | VCP `0xF2` | Propiedades |
| --- | --- | --- |
| Gaming | Iluminación Aura | `AuraMode`, `AuraColor` |
| Portable (ZenScreen) | Dual Display | `DualDisplay` |
| ProArt | Black Level Signal | `BlackLevel` |

### Sensor de proximidad (Gaming, ProArt)

`ProximityDistance` y `ProximityScreenOffTime` comparten el mismo código VCP, pero cada uno puede configurarse sin modificar el otro.

| Propiedad | Valores |
| --- | --- |
| `ProximityDistance` | Distancia de detección: `0:OFF`, `1:Max 120 cm`, `2:Max 90 cm`, `3:Max 60 cm`, `255:Tailored`. |
| `ProximityScreenOffTime` | Tiempo de apagado de pantalla en minutos, `0:OFF`, `1-255`. |

### Autocalibración ProArt

| Propiedad | Valores |
| --- | --- |
| `SelfCalStart` | Ejecución de la autocalibración: `0:OFF`, `1:Start with warm up`, `2:Start without warm up`. |
| `SelfCalTarget` | Objetivos de la autocalibración como máscara de bits; sume los valores de los objetivos que desee: `0x01:sRGB`, `0x02:Adobe RGB`, `0x04:Rec.2020`, `0x08:DCI-P3`, `0x10:DICOM`, `0x20:Rec.709`, `0x40:HDR_PQ`, `0x80:HDR_HLG` (por ejemplo `0x48` = DCI-P3 + HDR_PQ). |
| `SelfCalRoutine` | Modo de repetición de la autocalibración: `0:Off`, `1:Single`, `2:Daily`, `3:Every 7 days`, `4:Every 14 days`, `5:Every 28 days`. |
| `SelfCalSystemDate` | Fecha del sistema de autocalibración por bits: `[4:0]:Day`, `[8:5]:Month`, `[15:9]:Years since 2000`. |
| `SelfCalSystemClock` | Hora del sistema de autocalibración por bits: `[5:0]:Minute`, `[10:6]:Hour`. |
| `SelfCalApptDate` | Fecha de la cita de autocalibración por bits: `[4:0]:Day`, `[8:5]:Month`, `[15:9]:Years since 2000`. |
| `SelfCalApptClock` | Hora de la cita de autocalibración por bits: `[5:0]:Minute`, `[10:6]:Hour`. |
| `SelfCalFWVersion` | Versión de firmware del MCU de autocalibración, solo lectura. |

### KVM y M-Model de ProArt

`KVMUpstream1Source` y `KVMUpstream2Source` comparten el mismo código VCP, pero cada uno puede configurarse sin modificar el otro.

| Propiedad | Valores |
| --- | --- |
| `KVMUpstream1Source` | Fuente del upstream 1 del KVM: `0:Auto`; en caso contrario, un valor de `InputSource` (por ejemplo `15:DP-1`, `17:HDMI-1`, `21:TB-1`). |
| `KVMUpstream2Source` | Fuente del upstream 2 del KVM: `0:Auto`; en caso contrario, un valor de `InputSource`. |
| `MModelColorData` | Datos de color M-Model, con la serie en el byte alto y el modelo en el byte bajo: `0x0100:MacBook Default`, `0x0101-0x0105:MacBook Pro M1-M5`, `0x0200:iPhone Default`, `0x0201-0x0203:iPhone 16-18`, `0x0300:iPad Default`. |

### Funciones OLED

| Propiedad | Valores |
| --- | --- |
| `OledAntiFlicker` | Nivel antiparpadeo OLED, `0:OFF`, `1:ON`. |
| `OledScreenMove` | Desplazamiento de pantalla OLED, `0-Max`. |
| `OledWarningTimer` | Recordatorio de limpieza de píxeles OLED en horas, `0-Max`. |
| `OledPixelClean` | Limpieza de píxeles OLED, `0:Stop`, `1:Start`. |
| `OledDisplaySaver` | Protector de pantalla OLED, `0:OFF`, `1:ON`. |
| `OledScreenDimming` | Atenuación de pantalla del protector de pantalla OLED, `0:OFF`, `1:ON`. |
| `OledUniformBrightness` | Brillo uniforme OLED, `0:OFF`, `1:ON`. |
| `OledOuterDimming` | Atenuación exterior del protector de pantalla OLED, `0:OFF`, `1:ON`. |
| `OledGlobalDimming` | Atenuación global del protector de pantalla OLED, `0:OFF`, `1:ON`. |
| `OledLogoDetection` | Detección de logotipo del brillo automático de logotipo OLED, `0:OFF`, `1:ON`. |
| `OledTaskbarDetection` | Detección de barra de tareas del brillo automático de logotipo OLED, `0:OFF`, `1:ON`. |
| `OledBoundaryDetection` | Detección de límites del brillo automático de logotipo OLED, `0:OFF`, `1:ON`. |

## Modo servidor MCP

`dwc.exe mcp` ejecuta la CLI como servidor [MCP](https://modelcontextprotocol.io) (Model Context Protocol) sobre stdin/stdout, para que los agentes de IA puedan enumerar los monitores y leer o cambiar sus ajustes. No se necesita ningún otro entorno de ejecución: basta con indicar al agente la propia CLI.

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

En macOS, `command` es la ruta a `dwc`, por ejemplo `/usr/local/bin/dwc`.

### Herramientas

| Herramienta | Argumentos | Equivale a |
| --- | --- | --- |
| `list_monitors` | ninguno | `dwc.exe list`, sin los números de serie. Establece los ID de los monitores para las llamadas siguientes. |
| `get_monitor_info` | `id` (opcional) | `dwc.exe info` |
| `get_property` | `property`, `id` (opcional) | `dwc.exe get` |
| `set_property` | `property`, `value`, `id` (opcional) | `dwc.exe set` |
| `get_capabilities` | `id` (opcional) | `dwc.exe getcaps` |
| `get_vcp` | `code`, `id` (opcional) | `dwc.exe getvcp`. `code` es una cadena, por ejemplo `"0x10"`. |
| `set_vcp` | `code`, `value`, `id` (opcional) | `dwc.exe setvcp` |
| `reset_settings` | `scope` (`all`, `color` o `mode`), `id` (opcional) | `dwc.exe reset-all`, `reset-color`, `reset-mode` |
| `get_cli_help` | ninguno | `dwc.exe help` |
| `diagnose` | ninguno | Versión de la CLI, sistema operativo y arquitectura, y número de monitores detectados, para la resolución de problemas. |

Notas:

- Una herramienta devuelve el texto que la CLI imprime para el mismo comando. Un comando que terminaría con un código distinto de cero se devuelve como resultado de error.
- Sin `id`, las herramientas de lectura actúan sobre todos los monitores. `set_property`, `set_vcp` y `reset_settings` sin `id` solo se ejecutan mientras haya exactamente un monitor conectado.
- Si los monitores cambian después de `list_monitors`, una llamada dirigida a un monitor que ya no está en su ID falla y pide volver a ejecutar `list_monitors`.
- Solo se ejecuta una operación de monitor a la vez; una operación que tarda más de 30 segundos se responde con un error.
- El servidor termina con el código `0` cuando se cierra stdin.

## Códigos de salida

| Código | Significado |
| --- | --- |
| `0` | Éxito. |
| `1` | La operación falló en al menos un monitor de destino (por ejemplo, un código VCP no compatible o un fallo de comunicación DDC/CI). |
| `2` | Argumentos no válidos: comando o propiedad desconocidos, valor o ID de monitor no válidos, o un valor que el ajuste del monitor no acepta (por ejemplo, uno que no es un paso entero del OSD). |
| `3` | No se encontraron monitores. |

- Un comando ejecutado en todos los monitores se sigue ejecutando en cada uno de ellos, pero falla si ha fallado en cualquiera.
- La línea de comandos se comprueba antes de detectar los monitores, por lo que los argumentos no válidos terminan con `2` aunque no haya ningún monitor conectado.
- Los scripts deben comprobar el código de salida en lugar de analizar la salida.

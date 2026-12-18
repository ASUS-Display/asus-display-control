# 🖥️ ASUS Display Control

![CLI](https://img.shields.io/badge/CLI-Windows%20%7C%20macOS-blue)
![MCP](https://img.shields.io/badge/MCP-dwc%20mcp-purple)
![License](https://img.shields.io/badge/license-Apache%202.0-green)

> 🌐 **Idioma**: [English](../README.md) · [繁體中文](./README.zh-TW.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · **Español**

ASUS Display Control le permite consultar y cambiar los ajustes de los monitores ASUS desde scripts y agentes de IA. Este repositorio incluye:

- una [CLI](#cli) (`dwc`) para scripting y automatización;
- [MCP](#mcp) integrado en la CLI (`dwc mcp`), al que pueden llamar directamente agentes de IA como Claude, Codex, GitHub Copilot y Antigravity;
- un [Agent Skill](#agent-skill) para agentes que ejecutan comandos de shell en su equipo;
- un [plugin para agentes](#plugin-para-agentes) que instala los tres en su agente de IA en un solo paso.

Para usuarios que prefieren una interfaz gráfica (GUI), [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/) está disponible en el sitio oficial de ASUS.

## 📋 Descripción General

| Usuarios objetivo | Solución | Funcionalidades |
| --- | --- | --- |
| Administradores de TI empresarial | [CLI](#cli) + herramientas de TI | Scripts remotos, implementación, auditoría y configuración estandarizada de monitores en estaciones de trabajo corporativas. |
| Desarrolladores | [CLI](#cli) + Scripts | Automatización del control del monitor desde el Símbolo del sistema, PowerShell o scripts. |
| Usuarios de AI Agent | [Plugin para agentes](#plugin-para-agentes), [MCP](#mcp) o [Agent Skill](#agent-skill) | Control del monitor mediante lenguaje natural a través de un asistente de IA. |

## 🏢 Gestión de TI Empresarial

<img src="../image/IMG_DWC_CLI_Enterprise.png" alt="Enterprise IT Management" width="700">

Use ASUS Display Control CLI para la gestión remota de TI y la configuración estandarizada de monitores en estaciones de trabajo corporativas.

### Casos de Uso Típicos

- Configurar el brillo, los preajustes de color, la fuente de entrada, el comportamiento de energía o los ajustes relacionados con el OSD.
- Ejecutar scripts de inicio, tareas programadas o flujos de trabajo de gestión empresarial.
- Auditar los ajustes y las capacidades del monitor para inventario, cumplimiento normativo o resolución de problemas.
- Estandarizar las configuraciones de monitores en nuevas implementaciones, dispositivos de reemplazo o departamentos completos.

### Implementación Empresarial

- Para implementaciones a gran escala, ASUS Display Control CLI puede distribuirse y ejecutarse a través de la infraestructura de gestión de endpoints empresariales existente, como Microsoft Intune, Microsoft Configuration Manager (SCCM), PowerShell Remoting, SSH u otras herramientas de gestión empresarial similares.
- Tenga en cuenta que ASUS Display Control CLI proporciona control de monitor local únicamente en estaciones de trabajo individuales.

## ⚙️ Requisitos

- CLI: Windows 10/11 o macOS 13 o posterior (Apple silicon o Intel).
- Plugin: Windows 10/11 (x64) o macOS 13 o posterior (Apple silicon o Intel).
- Un monitor ASUS con compatibilidad DDC/CI.
- DDC/CI habilitado en el menú OSD del monitor.
- Una conexión de pantalla que transmita DDC/CI, como DisplayPort o HDMI.
- Para agregar MCP manualmente: CLI 0.3.0 o posterior.
- Para agentes de IA: un agente que se ejecute en el equipo al que está conectado el monitor. Consulte [Agentes Compatibles](#-agentes-compatibles).

## 📦 Instalación

Hay cuatro formas de instalar: tres opciones para agentes de IA, y la CLI para scripts y herramientas de TI. Para un agente de IA, instale el plugin. Si su agente no puede instalarlo, use MCP o el Agent Skill.

| Qué quiere hacer | Qué instalar | Qué obtiene |
| --- | --- | --- |
| Instalar en un agente de IA como plugin | [Plugin para agentes](#plugin-para-agentes) (recomendado) | La CLI, MCP y el Agent Skill, en un solo paso. |
| Instalar en un agente de IA como MCP local | [MCP](#mcp) | Solo MCP. Debe instalar la CLI primero. |
| Instalar en un agente de IA como Agent Skill | [Agent Skill](#agent-skill) | Solo el Agent Skill. El agente instala la CLI por usted. |
| Ejecutar comandos o scripts, o implementar con herramientas de TI | [CLI](#cli) | La herramienta de línea de comandos `dwc`. |

> **Importante:** MCP (`dwc mcp`) y los comandos `dwc` deben ejecutarse en el equipo al que está conectado el monitor. Los agentes que solo se ejecutan en la nube no pueden acceder a su monitor. Consulte [Agentes Compatibles](#-agentes-compatibles).

### Plugin para Agentes

Recomendado para agentes de IA. El plugin incluye la CLI, MCP y el Agent Skill, por lo que no necesita instalar la CLI primero. Su agente puede usar MCP o el skill. Funciona en Windows x64 y en macOS (Apple silicon e Intel).

Seleccione su agente para ver los pasos. Los agentes marcados con "vía Agent Plugins" usan el formato abierto [Agent Plugins 1.0](https://agent-plugins.org); Claude usa su propio formato de plugin.

<details>
<summary><b>Claude Code</b> (terminal)</summary>

```
/plugin install asus-display-control --marketplace ASUS-Display/asus-display-control
```

</details>

<details>
<summary><b>Claude Desktop, claude.ai y la extensión de VS Code</b></summary>

1. Abra el administrador de plugins:
   - Claude Desktop y claude.ai: abra **Plugins**.
   - Extensión de VS Code: escriba `/plugin`.
2. Agregue el marketplace `ASUS-Display/asus-display-control`; luego instale `asus-display-control`. En Claude Desktop y claude.ai, también puede descargar [asus-display-control-plugin.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/asus-display-control-plugin.zip) y subirlo con **Upload plugin**.
3. Para usar el plugin en un chat de Claude Desktop o claude.ai, mantenga Claude Desktop en ejecución en el equipo al que está conectado el monitor. Luego, en el chat, haga clic en **+** → **Devices** → **Run tasks on** y seleccione ese equipo.

</details>

<details>
<summary><b>OpenAI Codex</b> (vía Agent Plugins)</summary>

```
codex plugin marketplace add ASUS-Display/asus-display-control
codex plugin add asus-display-control@asus-display
```

</details>

<details>
<summary><b>GitHub Copilot</b> (VS Code y Copilot CLI, vía Agent Plugins)</summary>

Copilot CLI:

```
copilot plugin install ASUS-Display/asus-display-control:plugins/asus-display-control
```

VS Code: abra **Customizations** → **Plugins** → **+** y escriba `https://github.com/ASUS-Display/asus-display-control`.

</details>

<details>
<summary><b>Google Antigravity CLI</b> (vía Agent Plugins)</summary>

```
agy plugin install https://github.com/ASUS-Display/asus-display-control/tree/main/plugins/asus-display-control
```

</details>

Para actualizar o quitar el plugin:

| Agente | Actualizar | Quitar |
| --- | --- | --- |
| Claude Code | `claude plugin update asus-display-control@asus-display` | `claude plugin uninstall asus-display-control@asus-display` |
| OpenAI Codex | `codex plugin marketplace upgrade asus-display` | `codex plugin remove asus-display-control@asus-display` |

En otros agentes, actualice o quite el plugin desde su configuración de plugins.

### MCP

Agregue MCP manualmente si su agente no puede instalar el plugin. El agente debe admitir MCP local.

1. Instale la [CLI](#cli), versión 0.3.0 o posterior.
2. Busque la ruta completa de `dwc.exe` (Windows) o `dwc` (macOS): ejecute `(Get-Command dwc.exe).Source` en PowerShell o `command -v dwc` en la Terminal.
3. Agregue a su agente un MCP local que ejecute `dwc mcp`. Reemplace `<dwc>` por la ruta completa.

   | Agente | Comando |
   | --- | --- |
   | Claude Code | `claude mcp add --scope user asus-display -- "<dwc>" mcp` |
   | OpenAI Codex | `codex mcp add asus-display -- "<dwc>" mcp` |
   | GitHub Copilot CLI | `copilot mcp add asus-display -- "<dwc>" mcp` |
   | Google Antigravity | `agy mcp add asus-display "<dwc>" mcp` |

   Para otros agentes, agregue lo siguiente a su archivo de configuración de MCP:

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

Agregue el skill manualmente si su agente no puede instalar el plugin. El agente debe poder ejecutar comandos de shell directamente en su equipo.

Copie [SKILL.md](../plugins/asus-display-control/skills/asus-display-control/SKILL.md) en `~/.claude/skills/asus-display-control/SKILL.md` (Claude Code) o en `~/.agents/skills/asus-display-control/SKILL.md` (Codex, Copilot CLI y otros). El agente instala la CLI y ejecuta los comandos `dwc` por usted.

### CLI

Para scripts, automatización y herramientas de TI.

1. Descargue la última versión desde [Releases](https://github.com/ASUS-Display/asus-display-control/releases/latest) y descomprímala.

   | Plataforma | Descarga | Ejecutable |
   | --- | --- | --- |
   | Windows | [dwc_win.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_win.zip) | `dwc.exe` |
   | macOS | [dwc_mac.zip](https://github.com/ASUS-Display/asus-display-control/releases/latest/download/dwc_mac.zip) | `dwc` |

2. Ejecute el script de instalación que está en la carpeta descomprimida. Esto le permite ejecutar la CLI desde cualquier directorio sin especificar su ruta completa.

   | Plataforma | Script | Actualiza |
   | --- | --- | --- |
   | Windows | `dwc\install.bat` (elige `win-x64` o `win-x32` automáticamente) | `PATH` en las Variables de Entorno de Windows |
   | macOS | `macOS/install.sh` | Enlaza `dwc` en `/usr/local/bin` (predeterminado) o `~/.local/bin` (`--user`) |

3. Compruebe que funciona con los [comandos de CLI](#comandos-de-cli).

**Nota**: En Windows, no mueva ni elimine la carpeta después de una instalación predeterminada (para el usuario actual) — la CLI dejará de funcionar si la carpeta se mueve o se elimina. `dwc\install.bat /system` instala para todos los usuarios y copia la CLI en `%ProgramFiles%\ASUS\DisplayControlAPI\`. En macOS, `install.sh` copia la CLI, por lo que la carpeta se puede eliminar después.

**Desinstalación**: En Windows, quite la carpeta de la CLI del `PATH` de su usuario y, después, elimine la carpeta. Si instaló con `/system`, quite en su lugar `%ProgramFiles%\ASUS\DisplayControlAPI` del `PATH` del sistema y elimine esa carpeta. En macOS, ejecute `sh macOS/uninstall.sh` en la carpeta descomprimida; si eliminó la carpeta, vuelva a descargar y descomprimir `dwc_mac.zip`.

## 🚀 Uso

### Comandos de CLI

Abra el **Símbolo del sistema** (Windows) o la **Terminal** (macOS) e intente:

| Windows | macOS | Descripción |
| --- | --- | --- |
| `dwc.exe help` | `dwc help` | Mostrar comandos disponibles y sintaxis |
| `dwc.exe list` | `dwc list` | Listar todos los monitores ASUS conectados |
| `dwc.exe info` | `dwc info` | Mostrar información detallada de los monitores conectados |
| `dwc.exe get brightness` | `dwc get brightness` | Leer el valor de brillo actual |
| `dwc.exe set brightness 60` | `dwc set brightness 60` | Establecer el brillo en 60 |

Para la sintaxis de comandos, propiedades compatibles y ejemplos, consulte [CLI_REFERENCE.md](../docs/CLI_REFERENCE.es.md).

<img src="../image/IMG_DWC_CLI_Example.png" alt="CLI Example" width="700">

### Prompts para Agentes de IA

Pida a un asistente de IA que controle su monitor con lenguaje natural:

- 💬 "Baja el brillo del monitor 2."
- 💬 "Muéstrame la fuente de entrada actual."
- 💬 "Establece el brillo de todos los monitores en 50."
- 💬 "Comprueba qué ajustes admite este monitor."

Su agente controla el monitor de una de dos formas: a través de MCP (Model Context Protocol), integrado en la CLI (`dwc mcp`), o a través de un Agent Skill que ejecuta comandos `dwc`.

## 🤖 Agentes Compatibles

Tanto MCP como el Agent Skill deben ejecutarse en su propio equipo, porque ahí está la conexión DDC/CI del monitor. Para usar MCP, el agente debe admitir MCP local.

**✅ Funciona**:

- Claude Code (Desktop App, CLI, VS Code): MCP o skill
- Claude Desktop y el chat de claude.ai: solo MCP, cuando la app de Claude se ejecuta en el equipo y el chat ejecuta tareas en ese equipo
- Google Antigravity (Desktop App, CLI): MCP o skill
- OpenAI Codex (Desktop App, CLI): MCP o skill
- GitHub Copilot (VS Code, CLI): MCP o skill
- Cursor (Desktop App, CLI): MCP o skill
- OpenClaw, Hermes Agent: MCP o skill

**❌ No funciona** (ejecución en la nube):

- Cursor Cloud Agents
- GitHub Copilot Cloud Agents
- Google Jules
- Microsoft 365 Copilot
- OpenAI Codex Cloud

Esta lista no es exhaustiva. Si no está seguro de un agente en concreto, compruebe si puede ejecutar MCP local o comandos de shell locales en su propio equipo.

## 📚 Documentación

- [Referencia de CLI](../docs/CLI_REFERENCE.es.md)
- [Plugin](../plugins/asus-display-control/README.md)
- [AI Agent Skill](../plugins/asus-display-control/skills/asus-display-control/SKILL.md)
- [ASUS DisplayWidget Center](https://www.asus.com/content/monitor-software-osd-displaywidgetcenter/)

## 📄 Licencia

Con licencia bajo Apache License 2.0. Consulte [LICENSE](../LICENSE) para obtener más detalles.

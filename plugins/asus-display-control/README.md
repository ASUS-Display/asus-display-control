# ASUS Display Control plugin

Read and change ASUS monitor settings, such as brightness, contrast, and input source, by asking your AI agent.

The plugin gives your agent both MCP and an Agent Skill. The agent can use either one.

It includes ASUS Display Control CLI (`dwc`) 0.3.0, so you do not need to install the CLI.

## Requirements

- Windows 10/11 (x64), or macOS 13 or later (Apple silicon or Intel).
- An ASUS monitor with DDC/CI enabled in the OSD menu.
- The agent must run on the computer that the monitor is plugged into.

## Usage

Ask your agent in plain language. For example:

- 💬 "Lower the brightness on monitor 2."
- 💬 "Show me the current input source."
- 💬 "Set all monitors to brightness 50."
- 💬 "Check what settings this monitor supports."

The agent reads the current value before it changes a setting, and tells you the value before and after. Before it resets settings or sends a low-level command, it explains what will change and asks you to confirm.

Which settings you can change depends on the monitor model, its firmware, and the current input. To find out, ask the agent what your monitor supports. For every property and its values, see the [CLI reference](https://github.com/ASUS-Display/asus-display-control/blob/main/docs/CLI_REFERENCE.md).

## Troubleshooting

If the agent cannot find your monitor:

1. Check that the monitor is turned on and connected.
2. Enable DDC/CI in the monitor's OSD menu.
3. Connect the monitor directly to the computer. Docks, adapters, KVM switches, and converters can block DDC/CI.
4. Make sure the agent runs on the computer that the monitor is plugged into. An agent that runs in the cloud, or in an isolated sandbox or virtual machine, cannot reach the monitor.

## Install, update, or remove

See the [steps for every supported agent](https://github.com/ASUS-Display/asus-display-control#agent-plugin).

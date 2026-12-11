# ASUS Display Control plugin

Read and change ASUS monitor settings, such as brightness, contrast, and input source, by asking your AI agent.

The plugin gives your agent both MCP and an Agent Skill. The agent can use either one.

It includes ASUS Display Control CLI (`dwc`) 0.3.0, so you do not need to install the CLI.

## Requirements

- Windows 10/11 (x64), or macOS 13 or later (Apple silicon or Intel).
- An ASUS monitor with DDC/CI enabled in the OSD menu.
- The agent must run on the computer that the monitor is plugged into.

## Install

See [Install the agent plugin](../../README.md#install-the-agent-plugin) for every supported agent.

Claude Code:

```
/plugin install asus-display-control --marketplace ASUS-Display/asus-display-control
```

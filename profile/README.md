# AmazingDraw

抽卡引擎，以及两套 Telegram 桥：用手机控制 Cursor / Copilot。

交流：[Telegram](https://t.me/AmazingDraw)

## 抽卡引擎

[AmazingDraw](https://github.com/AmazingDraw/AmazingDraw) — 抽卡引擎，带 WebUI 与 CLI。支持 macOS 与 Windows（Git Bash）。解压后也可直接当 skill 给 agent 用。

![总架构](architecture-light.svg)

安装包：[Releases](https://github.com/AmazingDraw/AmazingDraw/releases)（darwin / windows × Python 3.9 / 3.12）

## Telegram 桥

| 仓库 | 说明 |
| :--- | :--- |
| [cursor-telegram-bridge](https://github.com/AmazingDraw/cursor-telegram-bridge) | 用 Telegram 控制 Mac 上的 Cursor 本地 Agent：选目录开会话，手机发指令，同一条消息里看工具调用和回复 |
| [copilot-telegram-bridge](https://github.com/AmazingDraw/copilot-telegram-bridge) | 把 GitHub Copilot 桌面 / 无头会话接到 Telegram：多 bot、权限确认、模型切换 |

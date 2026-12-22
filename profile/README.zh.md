# App X Shell

[English](README.md) | 简体中文

给常用应用做原生、优质体验的壳。每个壳一个仓库，用 NSH（Native Shell）编写，在 iOS、Android、macOS、Windows、Linux 和 Web 上体验一致。

| 仓库                                                  | 做什么                                                                            |
| ----------------------------------------------------- | --------------------------------------------------------------------------------- |
| [xshell.app](https://github.com/appxshell/xshell.app) | 官网、交互规范、路线图、品牌资源                                                  |
| [dsh-shell](https://github.com/appxshell/dsh-shell)   | DSH Shell，基于 DeepSeek Harness 的全端原生客户端（首发）                         |
| [ui](https://github.com/appxshell/ui)                 | ui.xshell，各个应用共用的界面组件、主题和风格，在每个平台上都像原生应用（开发中） |
| [link](https://github.com/appxshell/link)             | link.xshell，基于 iroh、嵌在各个应用里的设备直连，直连优先，中继兜底，可自建      |
| [skills](https://github.com/appxshell/skills)         | 给 AI Agent 用的技能，教它们怎么搭建、开发、检查和发布这些项目                    |

两层共用基础：界面层 ui.xshell 和连接层 link.xshell。两者都不是单独的应用。

DSH Shell 基于 DeepSeek Harness 构建，不是 DeepSeek 官方产品。

所有代码以 Apache-2.0 发布。

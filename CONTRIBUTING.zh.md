# 参与贡献

[English](https://github.com/appxshell/.github/blob/main/CONTRIBUTING.md) | 简体中文

感谢你愿意帮忙。下面是 appxshell 组织里所有仓库共用的规范。仓库可以在自己的 `AGENTS.md` 或 `docs/ARCHITECTURE.md`
里加规则；两者不一致时以仓库自己的为准，并写明原因。

如果你和 AI Agent 一起工作，请安装组织的技能，它把这些规范写成了 Agent 能照着做的形式：

```sh
npx skills add appxshell/skills
npx skills add longbridge/nsh    # NSH 官方的编码和设计指南
```

## 开始之前

- 较大的改动先开 issue 讨论，小修正可以直接提 PR。
- 一个 PR 只交付一个目标，不要把修复、重构和新功能混在一起。
- 先读仓库的 `AGENTS.md`，有 `docs/ARCHITECTURE.md` 的也一起读。

## 分支、提交和 PR

- **所有改动都走 PR**，维护者也一样，没有人直接推 `main`。只有一位维护者时，检查通过后可以自己合自己的 PR；PR
  是记录，也是 CI 运行的地方。
- **用英文**写分支名、提交信息、PR 标题和描述、评审意见。issue 和讨论可以用中文或英文。
- **分支名**：`<type>/<topic>`，简短、小写，例如 `feat/session-list`、`fix/relay-timeout`。
- **提交信息**遵循 [Conventional Commits](https://www.conventionalcommits.org)：`type(scope): subject`。type 取
  `feat`、`fix`、`refactor`、`perf`、`test`、`docs`、`ci`、`chore` 之一；scope 是包或模块；subject 写改完之后的行为。
  破坏性改动在 scope 后加 `!`，并在正文里说明调用方要怎么改。
- **每个提交是一步**：能单独构建、单独看懂。引入替代品的那个提交，同时删掉被替代的东西。
- **合并方式**：rebase merge，每个提交原样进入 `main`。本来就只有一步的分支才用 squash。CI 通过后才合并。
- **PR 描述**：为什么改、对用户来说改前和改后有什么不同、怎么验证的、有意不做什么。PR 模板会提示这几项。

## 签名（DCO）

维护者以外的贡献者，提交需要带 [Developer Certificate of Origin](https://developercertificate.org) 签名：
`git commit -s`，表示你有权以仓库的许可（Apache-2.0）贡献这些代码。

签名是本人的声明，所以 Agent 从不替任何人签。维护者自己的 PR，包括 Agent 替维护者写的提交，不需要签名。

## 语言和文档

- **给用户看的内容中英两份**：README、各个网站、用户指南。
  - 每个 README 在同一目录下有两份：英文 `README.md`（GitHub 默认显示这份）和简体中文 `README.zh.md`。
  - 两份在标题下方互相链接：`English | [简体中文](README.zh.md)` 和 `[English](README.md) | 简体中文`。
  - 两份在同一个 PR 里一起改。只能写一种语言时在 PR 里说明，维护者会在合并前补上另一份。
  - 网站英文在 `/`，简体中文在 `/zh/`，每页都能切换语言。
- **给贡献者和 Agent 看的内容只写英文**：`AGENTS.md`、`docs/ARCHITECTURE.md`、`docs/GLOSSARY.md`、需求说明和决策记录。
  只有一份，就不会两份对不上。
- 产品名在任何语言里都不翻译：App X Shell、`<名称> Shell`（DSH Shell、Link Shell）、ui.xshell。

## 每个仓库都有的文件

| 文件                        | 用途                                                             |
| --------------------------- | ---------------------------------------------------------------- |
| `README.md`、`README.zh.md` | 是什么、怎么运行，中英两份                                       |
| `docs/social-preview.png`   | 1280×640 的分享预览图，在两份 README 的语言切换下方显示          |
| `LICENSE`、`NOTICE`         | Apache-2.0；`NOTICE` 写明 App X Shell 的名称和标志不随代码授权   |
| `AGENTS.md`、`CLAUDE.md`    | 在这个仓库里怎么工作；`CLAUDE.md` 只有一行 `@AGENTS.md`          |
| `CHANGELOG.md`              | 仓库开始发布之后才有                                             |
| 一个 CI workflow            | 每个 PR 都跑 `check` 和 `test` 两个入口                          |

分享预览图用 appxshell/xshell.app 里的 `brand/tools/social.py` 生成。同一张图也要在仓库的 Settings → General →
Social preview 里上传。

## 代码和检查

- **每个项目都有三个入口**：`check`（格式、lint、类型检查，只读不改）、`fix`（自动修 `check` 报的问题）、`test`。
  TypeScript 项目用 `bun run <名称>`，其他项目用 `make <名称>`。提 PR 前先跑 `check` 和 `test`。
- **应用用 [NSH](https://nsh.dev) 写**：默认 TSX，TSX 不适合做的部分写成 `ext/` 里的 Rust nshm crate。固定 NSH
  版本：`nsh.json` 的 `nsh` 键写明应用适用的版本范围，CI 安装一个固定版本。
- **从最新稳定版开始**：语言、工具链和依赖都用最新稳定版；提交一份锁文件。
- **界面相关的改动**遵循 ui.xshell 和 NSH 的设计指南。跨平台界面规则还在 appxshell/ui 里起草，定下来之前先按各平台
  自己的惯例。

## 版本和发布

- **[语义化版本](https://semver.org/lang/zh-CN/)**。从 `0.1.0` 开始；主版本号为 0 期间，次版本可以有破坏性改动，
  但要写明。
- **`CHANGELOG.md`** 用 [Keep a Changelog](https://keepachangelog.com/zh-CN/) 格式。用户、调用方或部署能察觉到的改动，
  在 PR 里往 `## Unreleased` 下加一行。
- **发布**是一个 PR：把 `Unreleased` 移到新版本号下，并改好各清单文件里的版本。合并后给这个提交打 `vX.Y.Z` 标签，
  发一个 GitHub Release，说明就用 CHANGELOG 里这一节。
- **NSH 应用**：`nsh.json` 的 `version` 用同一个版本号；`build` 每次上传应用商店都要增加，由 CI 用运行编号填。各平台
  在各自系统的 runner 上打包。

## CI

- 用 GitHub Actions。workflow 只调用入口命令，不另外维护一份命令。
- action 用最新的主版本，按锁文件安装依赖，取消被新提交取代的运行。
- 改 `.github/workflows/` 下的文件需要带 `workflow` 权限的令牌。推不了的话，把文件内容写进 PR 描述，由维护者添加。

## 名称和品牌

- 产品名用 `<名称> Shell`，缩写全部大写（DSH Shell）。母品牌叫 App X Shell，不写成 “Xshell” 或 “XShell”。完整规则
  在 appxshell/xshell.app 的 `brand/` 里。
- DSH Shell 基于 DeepSeek Harness 构建，不是 DeepSeek 官方产品。介绍 DSH Shell 的地方都要写明这一点。
- App X Shell 的名称和标志不在 Apache-2.0 授权范围内。

## 安全

请按 [SECURITY.md](https://github.com/appxshell/.github/blob/main/SECURITY.md) 私下报告漏洞，不要发在公开 issue 里。

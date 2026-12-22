# 参与贡献

[English](https://github.com/appxshell/.github/blob/main/CONTRIBUTING.md) | 简体中文

感谢你愿意帮忙。下面是 appxshell 组织里所有仓库共用的规范。仓库可以在自己的 `AGENTS.md` 或 `docs/ARCHITECTURE.md`
里加规则；两者不一致时以仓库自己的为准，并写明原因。

规范只写在这里。如果你和 AI Agent 一起工作，请安装组织的技能：技能不复述这些规范，只链接到这里，并补充每个阶段的
工作怎么做好。

```sh
bunx skills add appxshell/skills
bunx skills add longbridge/nsh    # NSH 官方的编码和设计指南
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
  Agent 只在维护者对这个 PR 明确同意后才合并。
- **PR 标题**：用 Conventional Commits 格式写一句话，告诉用户改了什么（`feat(client): show recent sessions`）。
  它就是这个 PR 在发版说明里的那一行。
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
- **给贡献者和 Agent 看的内容只写英文**：`AGENTS.md`、`docs/ARCHITECTURE.md`、`docs/GLOSSARY.md`、需求说明、决策记录、
  `docs/reference/` 里的参考文档和 Agent 技能。
  只有一份，就不会两份对不上。
- 产品名在任何语言里都不翻译：App X Shell、`<名称> Shell`（DSH Shell）、ui.xshell、link.xshell。

## 每个仓库都有的文件

| 文件                                        | 用途                                                                               |
| ------------------------------------------- | ---------------------------------------------------------------------------------- |
| `README.md`、`README.zh.md`                 | 是什么、怎么运行，中英两份                                                         |
| `docs/social-preview.png`                   | 1280×640 的分享预览图，在两份 README 的语言切换下方显示                            |
| `LICENSE`、`NOTICE`                         | Apache-2.0；`NOTICE` 写明 App X Shell 的名称和标志不随代码授权，并链接商标使用规则 |
| `AGENTS.md`、`CLAUDE.md`                    | 在这个仓库里怎么工作；`CLAUDE.md` 只有一行 `@AGENTS.md`                            |
| `docs/ARCHITECTURE.md`                      | 怎么构建的（技术栈、目录、分层、接缝），定下第一条约定时创建                       |
| `docs/GLOSSARY.md`                          | 术语的含义，定下第一个术语时创建                                                   |
| `docs/specs/`、`docs/decisions/`            | 可选：`YYYY-MM-DD-<feature>.md` 写目标，`NNNN-<decision>.md` 写难以撤回的决定      |
| `website/`                                  | 产品自己的官网和使用指南，部署在 `<id>.xshell.app`（见下一节）                     |
| `docs/reference/`、`skills/appxshell-<id>/` | 参考文档和 Agent 技能，项目有了给别人用的 API、命令行或配置后就要有（见下一节）    |
| 锁文件                                      | 提交进仓库，安装和 CI 都按它来                                                     |
| 一个 CI workflow                            | 每个 PR 都跑 `check` 和 `test` 两个入口                                            |

分享预览图用 appxshell/xshell.app 里的 `brand/tools/social.py` 生成。同一张图也要在仓库的 Settings → General →
Social preview 里上传。

## 官网、文档和 Agent 技能

每个项目的文档都放在自己的仓库里，分三层，每层只有一个来源：

| 层             | 位置                                 | 给谁看                       | 语言     |
| -------------- | ------------------------------------ | ---------------------------- | -------- |
| 参考文档       | `docs/reference/`                    | 使用这个项目的开发者和 Agent | 英文     |
| Agent 技能     | `skills/appxshell-<id>/`             | 使用这个项目的编码 Agent     | 英文     |
| 官网和使用指南 | `website/`，部署在 `<id>.xshell.app` | 用户                         | 中英两份 |

- **参考文档是唯一来源**，写这个项目提供给代码和写脚本的人的东西：API、组件、命令行、配置、文件格式和协议。每个单元一个
  文件（`docs/reference/<unit>.md`），在 `docs/reference/README.md` 里按用途索引。每个文件开头依次是 Usage、When not
  to use、API（用表格）和 Examples，怎么实现的、为什么这样定写在它们后面。
- **先改参考文档。** 改动上面这些东西的 PR，先改参考文档再改代码，放在同一个 PR 或它之前的 PR 里，并在 PR 描述里列出
  改了什么。
- **Agent 技能教 Agent 怎么用这个项目**，不教怎么开发它（那是 appxshell/skills 的事）。`SKILL.md` 手写：什么时候用、
  Agent 容易做错的规则、怎么验证。`references/` 由 `fix` 从 `docs/reference/` 生成（上面那四节），过期时 `check`
  报错。生成的文件开头写明从哪里生成，不手改。安装方式是 `bunx skills add appxshell/<仓库名>`。
- **官网**用 [Astro](https://astro.build) 加 [Fumadocs](https://www.fumadocs.dev/docs/astro)，放在 `website/`，
  套用共用主题 `@appxshell/docs-theme`（在 appxshell/xshell.app 里），让每个站点和 xshell.app 一个样子，强调色用
  产品自己的颜色；怎么搭见[文档站](https://xshell.app/zh/docs/docs-sites/)。由 GitHub Pages 部署到
  `<id>.xshell.app`：产品是什么、下载、使用指南。官网不重写参考文档，只链接过去，并给 Agent 发布
  `llms.txt`（和技能的 references 一起生成）和 `llms-full.txt`（构建网站时生成）。
- **每个项目要有哪些。** 被别的代码调用的库或服务（ui、link）三层都要。应用先要官网和使用指南，有了给别人用的
  命令行、配置或 API 后再加参考文档和技能。什么数据离开设备、发到哪里、保存什么，写成使用指南里的一页隐私说明。
- **xshell.app** 只放品牌、产品目录和路线图，链接到各产品的官网；产品文档留在产品自己的仓库里。
- **`AGENTS.md` 写明先读哪份**：用一张表把每类改动对应到要先读的文档。

## 代码和检查

- **每个项目都有三个入口**：`check`（格式、lint、类型检查，只读不改）、`fix`（自动修 `check` 报的问题）、`test`。
  TypeScript 项目用 `bun run <名称>`，其他项目用 `make <名称>`。提 PR 前先跑 `check` 和 `test`。
- **应用用 [NSH](https://nsh.dev) 写**：默认 TSX，TSX 不适合做的部分写成 `ext/` 里的 Rust nshm crate。固定 NSH
  版本：`nsh.json` 的 `nsh` 键写明应用适用的版本范围，CI 安装一个固定版本。
- **JavaScript 和 TypeScript 只用 [Bun](https://bun.com)**（1.5 及以上）：安装、格式化、lint、类型检查、测试和运行都用
  它自带的命令，配置写在 `bunfig.toml`。不用 Node.js、npm 和 Vite+，也不另装格式化、lint 或类型检查工具；确实离不开
  其中某一个时，在 `docs/ARCHITECTURE.md` 写明原因。`package.json` 的 `packageManager` 固定 Bun 版本，锁文件是
  `bun.lock`。每个仓库的 Markdown 和 JSON 都用 `bun fmt` 格式化。
- **每个仓库的 `bunfig.toml` 都是同一份文件**，从
  [codebase-setup](https://github.com/appxshell/skills/blob/main/skills/code/codebase-setup/assets/bunfig.toml) 复制。
  要改先改那一份；各仓库不加自己的路径或设置。
- **提交前自动修 lint 并格式化**：`.githooks/pre-commit` 先运行 `bun lint --staged --fix`，再运行
  `bun fmt --staged`；有修不了的错误就停止提交。有工具链的仓库都用同一个钩子。`bun install` 会自动启用它（没有
  `package.json` 的仓库用 `make hooks`）。
- **一个仓库里有多个包时用 [Bun workspaces](https://bun.com/docs/install/workspaces)**：成员之间用 `workspace:*`
  互相依赖，共用的版本写进 catalog，根目录的 `check`、`fix`、`test` 覆盖所有成员。每个产品仍然各用一个仓库。
- **从最新稳定版开始**：语言、工具链和依赖都用最新稳定版；提交一份锁文件。
- **界面相关的改动**遵循 ui.xshell 和 NSH 的设计指南。跨平台界面规则还在 appxshell/ui 里起草，定下来之前先按各平台
  自己的惯例。

## 版本和发布

- **[语义化版本](https://semver.org/lang/zh-CN/)**。从 `0.1.0` 开始；主版本号为 0 期间，次版本可以有破坏性改动，
  但要写明。
- **破坏性改动**指用户、调用方或部署依赖的东西行为变了：公开 API、命令行参数、配置项名称和格式、文件格式、数据结构、
  环境变量、最低平台版本。
- **版本号只放一处**：主清单文件（`package.json`、`Cargo.toml`、`nsh.json`），其他地方的副本都从它生成。
- **不用 `CHANGELOG.md`**。发版说明用 GitHub 自动生成的 Release Notes：每个合并的 PR 一行，就是它的标题。所以每个 PR
  标题都要写给用户看。
- **发布**是一个标题为 `chore(release): vX.Y.Z` 的 PR：只改主清单里的版本，别的什么都不改。合并后给这个提交打附注标签
  `vX.Y.Z`，从这个标签发 GitHub Release，说明用自动生成的；只有破坏性改动需要用户做什么时才手动补上。预发布版本是
  `vX.Y.Z-beta.1`，并标为预发布。要发出去的东西由 CI 从标签构建。标签不移动、不复用。
- **发布到**应用商店、包仓库或网站，只在维护者对这次发布明确同意后进行。
- **NSH 应用**：`nsh.json` 的 `version` 用同一个版本号；`build` 每次上传应用商店都要增加，由 CI 用运行编号填。各平台
  在各自系统的 runner 上打包。应用 id `app.xshell.<id>` 上架后不再改。签名密钥和商店凭据放在 CI secrets 里，不进仓库。

## CI

- 用 GitHub Actions。workflow 只调用入口命令，不另外维护一份命令。
- action 用最新的主版本，按锁文件安装依赖，取消被新提交取代的运行。
- 改 `.github/workflows/` 下的文件需要带 `workflow` 权限的令牌。推不了的话，把文件内容写进 PR 描述，由维护者添加。

## 哪个仓库放什么

| 仓库         | 内容                                                                                  |
| ------------ | ------------------------------------------------------------------------------------- |
| `.github`    | 组织主页、这份规范、`SECURITY`、issue 和 PR 模板                                      |
| `xshell.app` | 官网、路线图，以及 `brand/` 里的品牌规则和素材                                        |
| `ui`         | ui.xshell：共用的界面组件和各平台样式                                                 |
| `link`       | link.xshell：嵌进应用里的设备间连接，以及 Link Relay                                  |
| `dsh-shell`  | DSH Shell：DeepSeek Harness 的原生客户端                                              |
| `skills`     | 组织的 Agent 技能，教怎么开发这些仓库；教怎么用某个项目的技能放在那个项目自己的仓库里 |

改动放在归属它的仓库：两个 shell 都要用的东西放进 `ui`（界面）或 `link`（连接），不在每个 shell 里各放一份。
窗口、导航、更新和系统能力直接用 NSH 的。

## 名称和品牌

- 产品名用 `<名称> Shell`，缩写全部大写（DSH Shell）。母品牌叫 App X Shell，每次都写全称，不写成 “X Shell”、
  “Xshell” 或 “XShell”。ui.xshell 和 link.xshell 是平台层：应用建在它们上面，它们自己不是应用，所以名字里没有 “Shell”。完整规则在 appxshell/xshell.app 的 `brand/naming.md` 里。
- 标识符用小写的 `<id>`：网站 `<id>.xshell.app`，仓库 `appxshell/<id>-shell`，包 `@appxshell/<id>`，应用 id
  `app.xshell.<id>`。平台层用网站 `<id>.xshell.app`、仓库 `appxshell/<id>`、包 `xshell-<id>`。
- 颜色、标志、图标和分享预览图都来自 appxshell/xshell.app 的 `brand/`（`tokens.json`、`products.json` 和
  `brand/tools/` 里的生成脚本）；新产品先在 `products.json` 里加一项。
- DSH Shell 基于 DeepSeek Harness 构建，不是 DeepSeek 官方产品。介绍 DSH Shell 的地方都要写明这一点。
- App X Shell 的名称和标志不在 Apache-2.0 授权范围内，别人可以怎么用见
  [商标使用规则](https://github.com/appxshell/xshell.app/blob/main/TRADEMARKS.zh.md)；App X Shell 与 NetSarang 的
  Xshell 没有关系。
- 从别处改编的代码保留原许可和署名，写在 `NOTICE` 里或代码旁边；许可与 Apache-2.0 不兼容的代码不引入。

## 安全

请按 [SECURITY.md](https://github.com/appxshell/.github/blob/main/SECURITY.md) 私下报告漏洞，不要发在公开 issue 里。

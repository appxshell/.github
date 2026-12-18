# Contributing / 参与贡献

English | [简体中文](#参与贡献)

Thanks for helping out.

- Open an issue to discuss larger changes first; small fixes can go straight to a PR.
- Sign off every commit for the DCO: `git commit -s`. It states that you have the right to contribute the code under this repository's license (Apache-2.0).
- Keep one change per PR and describe how things behave before and after.
- Check UI and interaction changes against the interaction guidelines in the xshell.app repository.

## Bilingual documentation

- Every README comes in two files in the same folder: `README.md` in English (GitHub shows this one by default) and `README.zh.md` in Simplified Chinese.
- Right under the title, each file links to the other: `English | [简体中文](README.zh.md)` in `README.md`, and `[English](README.md) | 简体中文` in `README.zh.md`.
- Change both files in the same PR. If you can only write one language, say so in the PR and a maintainer will fill in the other before merging.
- Product names stay the same in both languages: App X Shell, `<Name> Shell` (for example DSH Shell, Link Shell), ui.xshell.
- The website xshell.app follows the same rule: English at `/`, Simplified Chinese at `/zh/`, with a language switch on every page.
- Each project repository keeps its social preview image at `docs/social-preview.png` (1280×640, made with `brand/tools/social.py` in appxshell/xshell.app) and shows it right under the language links in both READMEs. Upload the same image in the repository's Settings → General → Social preview.

---

## 参与贡献

[English](#contributing--参与贡献) | 简体中文

感谢你愿意帮忙。

- 先开 issue 讨论较大的改动，小修正可以直接提 PR。
- 提交需带 DCO 签名：`git commit -s`，表示你有权以本仓库的许可（Apache-2.0）贡献这些代码。
- 一个 PR 只做一件事，说明改动前后的区别。
- 界面和交互改动请对照 xshell.app 仓库里的交互规范。

### 中英双语文档

- 每个 README 都有两份，放在同一目录：英文 `README.md`（GitHub 默认显示这份）和简体中文 `README.zh.md`。
- 两份在标题下方互相链接：`README.md` 里写 `English | [简体中文](README.zh.md)`，`README.zh.md` 里写 `[English](README.md) | 简体中文`。
- 两份在同一个 PR 里一起改。只能写一种语言时，在 PR 里说明，维护者会在合入前补上另一份。
- 产品名在两种语言里都不翻译：App X Shell、`<名称> Shell`（如 DSH Shell、Link Shell）、ui.xshell。
- 官网 xshell.app 同样中英两版：英文在 `/`，简体中文在 `/zh/`，每页都能切换语言。
- 每个项目仓库把自己的分享预览图放在 `docs/social-preview.png`（1280×640，用 appxshell/xshell.app 里的 `brand/tools/social.py` 生成），并在中英两份 README 的语言切换下面显示它。同一张图也在仓库 Settings → General → Social preview 里上传。

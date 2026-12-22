# Contributing

English | [简体中文](https://github.com/appxshell/.github/blob/main/CONTRIBUTING.zh.md)

Thanks for helping out. These are the conventions of every repository in the appxshell organization. A repository can
add its own rules in its `AGENTS.md` or `docs/ARCHITECTURE.md`; where it does, the repository's rule wins and says why.

The rules are written here and nowhere else. If you work with an AI agent, install the organization's skills: they
don't repeat these rules, they link here and add how to do each stage of the work well.

```sh
bunx skills add appxshell/skills
bunx skills add longbridge/nsh    # NSH's own coding and design guides
```

## Before you start

- Open an issue to discuss larger changes first. Small fixes can go straight to a pull request.
- One pull request delivers one goal. Don't mix a fix, a refactor and a feature.
- Read the repository's `AGENTS.md`, and `docs/ARCHITECTURE.md` when it has one.

## Branches, commits and pull requests

- **Every change goes through a pull request**, maintainers' too. Nobody pushes to `main`. A sole maintainer may merge
  their own pull request once its checks pass; the pull request is the record and the place CI runs.
- **English** for branch names, commit messages, pull request titles and descriptions, and review comments. Issues and
  discussions can be in English or Chinese.
- **Branch names**: `<type>/<topic>`, short and lowercase, for example `feat/session-list` or `fix/relay-timeout`.
- **Commits** follow [Conventional Commits](https://www.conventionalcommits.org): `type(scope): subject`. The type is
  one of `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `ci`, `chore`; the scope is the package or module; the
  subject says what the behaviour now is. A breaking change adds `!` and says in the body what callers must do.
- **Each commit is one step** that builds and makes sense alone. The commit that adds a replacement removes what it
  replaces.
- **Merging**: rebase merge, so each commit lands on `main` as written. Squash only a branch that is one step anyway.
  Merge only when CI is green. An agent merges only when a maintainer says so for that pull request.
- **Pull request title**: one sentence in Conventional Commits form that tells users what changed
  (`feat(client): show recent sessions`). It becomes that pull request's line in the release notes.
- **Pull request description**: why, what changes for the user (before and after), how it was verified, and what is
  deliberately left out. The template asks for these.

## Sign-off (DCO)

Commits from contributors outside the maintainers carry a
[Developer Certificate of Origin](https://developercertificate.org) sign-off: `git commit -s`. It states that you have
the right to contribute the code under the repository's license (Apache-2.0).

The sign-off is a person's own statement, so an agent never adds one on someone's behalf. A maintainer's own pull
request, including commits an agent wrote for them, needs no sign-off.

## Languages and documentation

- **What users read comes in English and Simplified Chinese**: READMEs, the websites and user guides.
  - Every README has two files in the same folder: `README.md` in English (GitHub shows this one) and `README.zh.md`.
  - Right under the title, each links to the other: `English | [简体中文](README.zh.md)` and
    `[English](README.md) | 简体中文`.
  - Change both in the same pull request. If you can only write one language, say so and a maintainer fills in the
    other before merging.
  - Websites keep English at `/` and Simplified Chinese at `/zh/`, with a language switch on every page.
- **What contributors and agents read is English only**: `AGENTS.md`, `docs/ARCHITECTURE.md`, `docs/GLOSSARY.md`,
  specs, decision records, the reference in `docs/reference/` and agent skills. One copy can't drift.
- Product names are never translated: App X Shell, `<Name> Shell` (DSH Shell), ui.xshell, link.xshell.

## What every repository has

| File                                        | What for                                                                                                                        |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `README.md`, `README.zh.md`                 | What it is and how to run it, in both languages                                                                                 |
| `docs/social-preview.png`                   | The 1280×640 social preview, shown under the language links in both READMEs                                                     |
| `LICENSE`, `NOTICE`                         | Apache-2.0; `NOTICE` says that the App X Shell name and logo are not licensed with the code, and links the trademark guidelines |
| `AGENTS.md`, `CLAUDE.md`                    | How to work in the repo; `CLAUDE.md` is one line, `@AGENTS.md`                                                                  |
| `docs/ARCHITECTURE.md`                      | How it is built (stack, layout, layers, seams), once the first convention is settled                                            |
| `docs/GLOSSARY.md`                          | What its terms mean, once the first term is settled                                                                             |
| `docs/specs/`, `docs/decisions/`            | Optional: `YYYY-MM-DD-<feature>.md` goals, `NNNN-<decision>.md` hard-to-undo choices                                            |
| `website/`                                  | The product's own site and user guide at `<id>.xshell.app` (see below)                                                          |
| `docs/reference/`, `skills/appxshell-<id>/` | The reference and the agent skill, once the project has an API, a command line or a configuration others use (see below)        |
| A lockfile                                  | Committed; installs and CI use it                                                                                               |
| A CI workflow                               | Runs the `check` and `test` entry points on every pull request                                                                  |

The social preview is made with `brand/tools/social.py` in appxshell/xshell.app. Upload the same image in the
repository's Settings → General → Social preview.

## Websites, documentation and agent skills

Every project documents itself in its own repository, in three layers, each with one source:

| Layer                  | Where                            | For                                     | Language            |
| ---------------------- | -------------------------------- | --------------------------------------- | ------------------- |
| Reference              | `docs/reference/`                | Developers and agents using the project | English             |
| Agent skill            | `skills/appxshell-<id>/`         | Coding agents using the project         | English             |
| Website and user guide | `website/`, at `<id>.xshell.app` | Users                                   | English and Chinese |

- **The reference is the one source** for what the project offers to code and to people who script it: its API,
  components, command line, configuration, file formats and protocol. One file per unit (`docs/reference/<unit>.md`),
  indexed by what each is for in `docs/reference/README.md`. A unit's file starts with the sections Usage, When not to
  use, API (as tables) and Examples; how it is built and why go below them.
- **Reference first.** A pull request that changes any of these changes its reference before the code, in the same
  pull request or one before it, and lists the changes in its description.
- **The agent skill teaches agents to use the project**, not to work on it (that is appxshell/skills). `SKILL.md` is
  written by hand: when it applies, the rules agents get wrong, and how to verify. Its `references/` are generated
  from `docs/reference/` (the four sections above) by `fix`, and `check` fails when they are out of date. A generated
  file says at its top where it comes from and is never edited by hand. It installs with
  `bunx skills add appxshell/<repository>`.
- **The website** is [Astro](https://astro.build) with [Fumadocs](https://www.fumadocs.dev/docs/astro) in `website/`,
  styled with the shared theme `@appxshell/docs-theme` (in appxshell/xshell.app) so every site looks like xshell.app,
  with the product's colour as its accent; [Docs sites](https://xshell.app/docs/docs-sites/) says how to set one up.
  It is deployed by GitHub Pages to `<id>.xshell.app`: what the product is, downloads, and the user guide. It doesn't
  restate the reference but links to it, and publishes for agents an `llms.txt` (generated with the skill's
  references) and an `llms-full.txt` (made when the site builds).
- **What each project has.** A library or a service other code calls (ui, link) has all three. An app has its
  website and user guide, and adds the reference and the skill once it has a command line, a configuration or an API
  that others use. What leaves the device, where it goes and what is kept is a page of the user guide, the privacy
  note.
- **xshell.app** holds the brand, the product list and the roadmap, and links to each product's site; product docs
  stay in the product's repository.
- **`AGENTS.md` says where to read**: a table from each kind of change to the document to read first.

## Code and checks

- **Three entry points in every project**: `check` (format, lint, type check; reads only), `fix` (autofix what `check`
  reports) and `test`. `bun run <name>` in TypeScript projects, `make <name>` elsewhere. Run `check` and `test` before
  you open a pull request.
- **Apps are built with [NSH](https://nsh.dev)**: TSX by default, with Rust as nshm crates in `ext/` where TSX should
  not do the work. Pin the NSH version: the `nsh` key in `nsh.json` says which versions the app is written for, and CI
  installs one fixed version.
- **JavaScript and TypeScript run on [Bun](https://bun.com) alone**, 1.5 or later: its own commands install, format,
  lint, type check, test and run, set up in `bunfig.toml`. No Node.js, npm or Vite+, and no separate formatter, linter or
  type checker. Where something can't run without one of them, `docs/ARCHITECTURE.md` says why. `package.json` pins the
  Bun version in `packageManager`, and the lockfile is `bun.lock`. Markdown and JSON are formatted by `bun fmt` in every
  repository.
- **`bunfig.toml` is the same file in every repository**, copied from
  [codebase-setup](https://github.com/appxshell/skills/blob/main/skills/code/codebase-setup/assets/bunfig.toml). A change
  is made there first; a repository adds no paths or settings of its own.
- **Commits are linted and formatted**: `.githooks/pre-commit` runs `bun lint --staged --fix`, then `bun fmt --staged`.
  An error it can't fix stops the commit. The hook is the same in every repository with a toolchain. `bun install` turns
  it on (`make hooks` where there is no `package.json`).
- **Several packages in one repository are [Bun workspaces](https://bun.com/docs/install/workspaces)**: members depend
  on each other with `workspace:*`, share versions through a catalog, and the root's `check`, `fix` and `test` cover
  them all. Each product keeps its own repository.
- **Start from the latest stable** language, toolchain and dependencies; commit one lockfile.
- **Interface work** follows ui.xshell and NSH's design guides. The cross-platform interface rules are still being
  written in appxshell/ui; until they land, follow the platform's own conventions.

## Versions and releases

- **[Semantic Versioning](https://semver.org)**. Versions start at `0.1.0`; while the major version is 0, a minor
  release may break things and says so.
- **Breaking** means anything a user, caller or deployment relied on that now works differently: public API, CLI flags,
  config names and formats, file formats, schemas, environment variables, a minimum platform version.
- **The version lives in one place**, the main manifest (`package.json`, `Cargo.toml`, `nsh.json`); other copies are
  generated from it.
- **No `CHANGELOG.md`.** Release notes are GitHub's automatically generated notes: one line per merged pull request,
  its title. That is why every pull request title is written for users.
- **A release** is a pull request titled `chore(release): vX.Y.Z` that sets the version in the manifest and changes
  nothing else. Once it merges, the merged commit gets an annotated tag `vX.Y.Z` and a GitHub Release from that tag with
  generated release notes; add by hand only what a breaking change requires users to do. Pre-releases are
  `vX.Y.Z-beta.1` and marked as such. What ships is built from the tag in CI. A tag is never moved or reused.
- **Publishing** to a store, a registry or a website happens only when a maintainer says so for that release.
- **NSH apps**: `version` in `nsh.json` is the same version; `build` grows with every store upload, set by CI from the
  run number. Each platform packages on a runner of its own system. The app id `app.xshell.<id>` never changes once an
  app is in a store. Signing keys and store credentials live in CI secrets, never in the repository.

## CI

- GitHub Actions. Workflows call the entry points and never keep their own copy of the commands.
- Use the latest major version of every action, install from the lockfile, cancel superseded runs.
- Changes under `.github/workflows/` need a token with the `workflow` scope. If yours can't push them, put the file in
  the pull request description and a maintainer adds it.

## Which repository holds what

| Repository   | What it holds                                                                                                              |
| ------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `.github`    | The organization profile, these conventions, `SECURITY`, issue and PR templates                                            |
| `xshell.app` | The website, the roadmap, and the brand rules and assets in `brand/`                                                       |
| `ui`         | ui.xshell: the shared interface components and their per-platform styles                                                   |
| `link`       | link.xshell: device-to-device connections that apps embed, and Link Relay                                                  |
| `dsh-shell`  | DSH Shell: the native client for DeepSeek Harness                                                                          |
| `skills`     | The organization's agent skills for working on these repositories; each project's skill for using it lives in that project |

A change goes where its owner is: what two shells need goes into `ui` (interface) or `link` (connectivity), not a
copy in each. Windows, navigation, updates and system capabilities come from NSH itself.

## Names and brand

- Products are named `<Name> Shell`; an abbreviation is written in capitals (DSH Shell). The parent brand is App X
  Shell, written in full every time, never "X Shell", "Xshell" or "XShell". ui.xshell and link.xshell are the platform
  layer: packages apps are built on, not apps, so their names have no "Shell". The full rules are in `brand/naming.md` of appxshell/xshell.app.
- Identifiers use the lowercase `<id>`: site `<id>.xshell.app`, repository `appxshell/<id>-shell`, package
  `@appxshell/<id>`, app id `app.xshell.<id>`. The platform layer uses site `<id>.xshell.app`, repository
  `appxshell/<id>` and package `xshell-<id>`.
- Colours, logos, icons and social previews come from `brand/` in appxshell/xshell.app (`tokens.json`,
  `products.json`, and the generators in `brand/tools/`); a new product gets its `products.json` entry first.
- DSH Shell is built on DeepSeek Harness and is not an official DeepSeek product. Say so wherever DSH Shell is
  presented.
- The App X Shell name and logo are not covered by Apache-2.0. How others may use them is in the
  [trademark guidelines](https://github.com/appxshell/xshell.app/blob/main/TRADEMARKS.md); App X Shell is not
  affiliated with NetSarang's Xshell.
- Code adapted from elsewhere keeps its license and attribution, noted in `NOTICE` or beside the code; code under a
  license incompatible with Apache-2.0 doesn't come in.

## Security

Report vulnerabilities privately, as [SECURITY.md](https://github.com/appxshell/.github/blob/main/SECURITY.md) describes, never in a public issue.

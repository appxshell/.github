# Contributing

English | [简体中文](https://github.com/appxshell/.github/blob/main/CONTRIBUTING.zh.md)

Thanks for helping out. These are the conventions of every repository in the appxshell organization. A repository can
add its own rules in its `AGENTS.md` or `docs/ARCHITECTURE.md`; where it does, the repository's rule wins and says why.

If you work with an AI agent, install the organization's skills, which carry these conventions in a form agents follow:

```sh
npx skills add appxshell/skills
npx skills add longbridge/nsh    # NSH's own coding and design guides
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
  Merge only when CI is green.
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
  specs and decision records. One copy can't drift.
- Product names are never translated: App X Shell, `<Name> Shell` (DSH Shell, Link Shell), ui.xshell.

## What every repository has

| File                        | What for                                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------- |
| `README.md`, `README.zh.md` | What it is and how to run it, in both languages                                             |
| `docs/social-preview.png`   | The 1280×640 social preview, shown under the language links in both READMEs                 |
| `LICENSE`, `NOTICE`         | Apache-2.0; `NOTICE` says that the App X Shell name and logo are not licensed with the code |
| `AGENTS.md`, `CLAUDE.md`    | How to work in the repo; `CLAUDE.md` is one line, `@AGENTS.md`                              |
| `CHANGELOG.md`              | Once the repository releases anything                                                       |
| A CI workflow               | Runs the `check` and `test` entry points on every pull request                              |

The social preview is made with `brand/tools/social.py` in appxshell/xshell.app. Upload the same image in the
repository's Settings → General → Social preview.

## Code and checks

- **Three entry points in every project**: `check` (format, lint, type check; reads only), `fix` (autofix what `check`
  reports) and `test`. `bun run <name>` in TypeScript projects, `make <name>` elsewhere. Run `check` and `test` before
  you open a pull request.
- **Apps are built with [NSH](https://nsh.dev)**: TSX by default, with Rust as nshm crates in `ext/` where TSX should
  not do the work. Pin the NSH version: the `nsh` key in `nsh.json` says which versions the app is written for, and CI
  installs one fixed version.
- **Start from the latest stable** language, toolchain and dependencies; commit one lockfile.
- **Interface work** follows ui.xshell and NSH's design guides. The cross-platform interface rules are still being
  written in appxshell/ui; until they land, follow the platform's own conventions.

## Versions and releases

- **[Semantic Versioning](https://semver.org)**. Versions start at `0.1.0`; while the major version is 0, a minor
  release may break things and says so.
- **`CHANGELOG.md`** in the [Keep a Changelog](https://keepachangelog.com) format. A pull request that changes anything
  a user, a caller or a deployment notices adds a line under `## Unreleased`.
- **A release** is a pull request that moves `Unreleased` under the new version and sets the version in the manifests;
  once it merges, the release commit gets a tag `vX.Y.Z` and a GitHub Release whose notes are that CHANGELOG section.
- **NSH apps**: `version` in `nsh.json` is the same version; `build` grows with every store upload, set by CI from the
  run number. Each platform packages on a runner of its own system.

## CI

- GitHub Actions. Workflows call the entry points and never keep their own copy of the commands.
- Use the latest major version of every action, install from the lockfile, cancel superseded runs.
- Changes under `.github/workflows/` need a token with the `workflow` scope. If yours can't push them, put the file in
  the pull request description and a maintainer adds it.

## Names and brand

- Products are named `<Name> Shell`; an abbreviation is written in capitals (DSH Shell). The parent brand is App X
  Shell, never "Xshell" or "XShell". The full rules are in `brand/` of appxshell/xshell.app.
- DSH Shell is built on DeepSeek Harness and is not an official DeepSeek product. Say so wherever DSH Shell is
  presented.
- The App X Shell name and logo are not covered by Apache-2.0.

## Security

Report vulnerabilities privately, as [SECURITY.md](https://github.com/appxshell/.github/blob/main/SECURITY.md) describes, never in a public issue.

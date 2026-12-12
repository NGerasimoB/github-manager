# GitHub Manager

[Русский](README.md) · Codex · 2026.12.13

Manage repositories and publish skills with duplicate, permission and installation checks.

## Examples

> `$github-manager` Check which skills are already in my repositories. Read only.

Matches and possible duplicates.

## Requirements

Codex · Windows / macOS / Linux

Connect GitHub to Codex or set up Git and GitHub CLI (`gh auth login`). Confirm identity with `gh api user --jq .login`. Permissions depend on the operation.

## Agent prompt

> Install into Codex from https://github.com/NGerasimoB/github-manager, branch main: . → $CODEX_HOME/skills/github-manager. Copy complete folders with resources, exclude .git and preserve local edits. Check dependencies and skill discovery. Report paths and missing components without running a production task.

## Manual setup

1. Download and extract the [ZIP](https://github.com/NGerasimoB/github-manager/archive/refs/heads/main.zip) or run `git clone --depth 1 https://github.com/NGerasimoB/github-manager.git`.
2. From the checkout copy the root contents (`.`) except `.git` into the folder below. The usual `$CODEX_HOME` is `~/.codex` or `%USERPROFILE%\.codex` on Windows.

| Source | Installed file |
|---|---|
| [.](./SKILL.md) | `$CODEX_HOME/skills/github-manager/SKILL.md` |

## Verify, update and uninstall

- Type `$` in a new Codex chat and select an installed skill such as `$github-manager`. Ask for required inputs without running the task.
- Download the latest version and replace only the chosen folder after saving local edits.
- To uninstall remove only that skill folder from `skills` and start a new chat.

## Version and credits

2026.12.13 · First publication of this Codex package. Prepared by NGerasimoB.

No separate license is specified for this package.

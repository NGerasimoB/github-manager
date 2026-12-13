# GitHub Manager

**Manage repositories and publish skills with duplicate, permission and installation checks.**

Codex · 2026.12.13 · [Русский](README.md)

[Features](#features) · [Install](#install) · [Commands](#commands) · [FAQ](#faq)

<a name="features"></a>

## What GitHub Manager does

```text
$github-manager Check which skills are already in my repositories. Read only.
```

Matches and possible duplicates.

## Why use it

A repository name can differ from its skill name. For instance, summ-2 lives inside adaptive-summary-ng. Checking nested directories finds the maintained copy. Checking the remote commit after a disconnect prevents a second push.

## How it works

1. Confirm owner, repository and branch.
2. Select only the requested changes.
3. Verify the result on GitHub.

<a name="install"></a>

## Installation

Paste into Codex:

```text
Install from https://github.com/NGerasimoB/github-manager, branch main:
. → $CODEX_HOME/skills/github-manager
Copy the folders with resources, excluding .git. A dot means the repository root.
CODEX_HOME defaults to ~/.codex. Preserve local edits.
Check dependencies and skill discovery. Report missing components.
Do not run production tasks during setup.
```

<details>
<summary><strong>Requirements and dependencies</strong></summary>

Codex · Windows / macOS / Linux

Connect GitHub to Codex or set up Git and GitHub CLI (`gh auth login`). Confirm identity with `gh api user --jq .login`. Permissions depend on the operation.

</details>

<details>
<summary><strong>Manual installation and setup</strong></summary>

1. Download and extract the [ZIP](https://github.com/NGerasimoB/github-manager/archive/refs/heads/main.zip) or run `git clone --depth 1 https://github.com/NGerasimoB/github-manager.git`.
2. From the checkout copy the root contents (`.`) except `.git` into the folder below. The usual `$CODEX_HOME` is `~/.codex` or `%USERPROFILE%\.codex` on Windows.

| Source | Installed file |
|---|---|
| [.](./SKILL.md) | `$CODEX_HOME/skills/github-manager/SKILL.md` |

</details>

<details>
<summary><strong>Verification, updates and removal</strong></summary>

- Type `$` in a new Codex chat and select an installed skill such as `$github-manager`. Ask for required inputs without running the task.
- Download the latest version and replace only the chosen folder after saving local edits.
- To uninstall remove only that skill folder from `skills` and start a new chat.

</details>

<a name="commands"></a>

## Commands

| Request | Result |
| :--- | :--- |
| `$github-manager Publish the new skill in a public repository and check my profile catalog` | After verification, the skill appears once in each language of the existing catalog |
| `$github-manager Format this skill’s GitHub page without changing the code.` | Text-only Russian and English READMEs covering practical benefits, examples, installation and FAQ |
| `$github-manager Update only README and description, leave code alone` | Documentation changes without a code sync |
| `$github-manager Check whether my last push arrived after disconnecting` | Local versus remote commit SHA |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>When does the skill catalog update?</strong></summary>

When GitHub Manager publishes a new public skill, it checks the owner's existing profile catalog in both languages and adds missing entries. Private projects stay out of the catalog. No background service is required.

</details>

<details>
<summary><strong>Does a private repository 404 mean it is missing?</strong></summary>

Check the owner and access through an authorized client before drawing conclusions.

</details>

<details>
<summary><strong>Will duplicates be deleted?</strong></summary>

No. Finding a duplicate is separate from authorizing deletion.

</details>

<details>
<summary><strong>Change history</strong></summary>

2026.12.13 · Added profile catalog checks after publication and conventions for versions, releases and licenses.

2026.12.13 · Added a shared text-only template for new skill pages and full rewrites. Targeted edits stay scoped to the requested change.

2026.12.13 · First publication of this Codex package. Prepared by NGerasimoB.

</details>

<details>
<summary><strong>Technical documentation</strong></summary>

- [github-manager](./SKILL.md)

</details>

<details>
<summary><strong>License and sources</strong></summary>

No separate license is specified for this package.

</details>

---

Package by [NGerasimoB](https://github.com/NGerasimoB) · [More skills](https://github.com/NGerasimoB?tab=repositories)

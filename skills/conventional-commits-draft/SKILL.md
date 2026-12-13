---
name: conventional-commits-draft
description: 'Draft a conventional commit message from the staged diff.'
disable-model-invocation: true
---

# Drafting a Conventional Commit Message

## Overview

Draft a standardized, semantic git commit message using the Conventional Commits specification. Analyze the staged diff to determine appropriate type, scope, and message.

## Conventional Commit Format

```
# Single line, no body, no footer
<type>[optional scope]: <description>
```

## Commit Types

| Type       | Purpose                        |
| ---------- | ------------------------------ |
| `feat`     | New feature                    |
| `fix`      | Bug fix                        |
| `docs`     | Documentation only             |
| `style`    | Formatting/style (no logic)    |
| `refactor` | Code refactor (no feature/fix) |
| `perf`     | Performance improvement        |
| `test`     | Add/update tests               |
| `build`    | Build system/dependencies      |
| `ci`       | CI/config changes              |
| `chore`    | Maintenance/misc               |
| `revert`   | Revert commit                  |

## Config-Only Repositories

When the repo's product is configuration itself (e.g. dotfiles, agent skills):

| Change                                      | Type   |
| ------------------------------------------- | ------ |
| Add/adjust configuration                    | `feat` |
| Correct misbehavior caused by configuration | `fix`  |

## Breaking Changes

```
# Exclamation mark after type/scope
feat!: remove deprecated endpoint
```

## Workflow

### 1. Analyze Diff

```bash
# Only use staged diff
git diff --staged
```

### 2. Match Repo Conventions

Reference recent commits to align type, scope, and language with the repository's existing style:

```bash
# Global style: type, language, tone
git log --format="%s" -50

# Same-path scope (single staged file only)
git diff --staged --name-only
git log --format="%s" -20 -- path/to/staged/file
```

- **Language**: write the description in the same language as recent commits.
- **Type**: reuse the wording and abbreviations already used in the repo; no matching type in recent commits → fall back to the type rules above.
- **Scope**: single staged file → prefer same-path scopes, global as fallback; multiple staged files → global only.

### 3. Generate Commit Message

Analyze the diff to determine:

- **Type**: What kind of change is this?
- **Scope**: What area/module is affected?
- **Description**: One-line summary of what changed (present tense, imperative mood, <72 chars)
- **Breaking change**: if so, append `!` after the type/scope.

## Best Practices

- Present tense: "add" not "added"
- Imperative mood: "fix bug" not "fixes bug"
- Keep description under 72 characters

### Rules by Type

**`fix`** — describe the post-fix behavior, not the fix itself:

- `fix(v-model): handle events on blur`, not `fix(v-model): add blur event listeners`
- `fix(runtime-core): avoid caching unmounted suspense children`, not `fix(runtime-core): add vnode.component check before caching`

## Constraints

- NEVER update git config
- NEVER run git commit command

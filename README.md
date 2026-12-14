# agent-skills

Skills for the artisanal programmer. AI for speed, craft for control.

Artisanal as in handcrafted, not as in Luddite. The point of this repo is to let AI accelerate everything it can. The non-negotiable: your hands stay on the wheel. To that end, every skill here plays by the same four rules:

- **Readable.** Plain Markdown only.
- **Self-contained.** No hidden dependencies.
- **User-invoked.** `disable-model-invocation: true` — it runs when you ask, never when the model decides.
- **Model-invoked, reference-only.** It informs, never acts.

## Installation

Global installation is recommended.

To install from `skills/`:

```bash
# Pick interactively
npx skills add NolanJX/agent-skills
pnpx skills add NolanJX/agent-skills  # if using pnpm

# Install all
npx skills add NolanJX/agent-skills --skill '*'
pnpx skills add NolanJX/agent-skills --skill '*'  # if using pnpm
```

To install from the recommended upstream snapshots:

```bash
# Pick interactively
npx skills add https://github.com/NolanJX/agent-skills/tree/main/recommendations/upstream-snapshots
pnpx skills add https://github.com/NolanJX/agent-skills/tree/main/recommendations/upstream-snapshots  # if using pnpm

# Install all
npx skills add https://github.com/NolanJX/agent-skills/tree/main/recommendations/upstream-snapshots --skill '*'
pnpx skills add https://github.com/NolanJX/agent-skills/tree/main/recommendations/upstream-snapshots --skill '*'  # if using pnpm
```

## Skills

> **Self-contained versions.** Some upstream skills are thin wrappers that delegate to other skills — installing one via the Skills CLI means installing its dependencies separately too. When a skill below is described as a *self-contained version*, it inlines the delegated content directly, so it installs standalone with no extra skills required. For example, Matt Pocock's `grill-me` and `grill-with-docs` delegate to `grilling` (and, for `grill-with-docs`, `domain-modeling`); the versions in this repo inline those skills' content.

### brainstorming

Help turn ideas into fully formed designs and specs through natural collaborative dialogue. Adapted from [obra/superpowers' `brainstorming`](https://github.com/obra/superpowers/blob/05d90ac/skills/brainstorming/SKILL.md) at `05d90ac` (pre-router era) — visual companion and `writing-plans` handoff removed. User-invoked.

```bash
npx skills add NolanJX/agent-skills --skill brainstorming
pnpx skills add NolanJX/agent-skills --skill brainstorming  # if using pnpm
```

### bug-fix-strategies

Identify a bug's root cause and the class of bugs that share it, then propose three fixes: a redesign, a sweep, and a patch. User-invoked.

```bash
npx skills add NolanJX/agent-skills --skill bug-fix-strategies
pnpx skills add NolanJX/agent-skills --skill bug-fix-strategies  # if using pnpm
```

### clean-up-after-yourself

Take stock of the temporary changes left behind in this session, then undo the ones the user confirms. User-invoked.

```bash
npx skills add NolanJX/agent-skills --skill clean-up-after-yourself
pnpx skills add NolanJX/agent-skills --skill clean-up-after-yourself  # if using pnpm
```

### conventional-commits-draft

Draft a Conventional Commits message from the staged diff. Adapted from [awesome-copilot's `git-commit`](https://github.com/github/awesome-copilot/blob/e24be77e/skills/git-commit/SKILL.md) at `e24be77e`. User-invoked.

```bash
npx skills add NolanJX/agent-skills --skill conventional-commits-draft
pnpx skills add NolanJX/agent-skills --skill conventional-commits-draft  # if using pnpm
```

### grill-me

A relentless interview to sharpen a plan or design. A self-contained version of [Matt Pocock's `grill-me`](https://github.com/mattpocock/skills/blob/697d4ce/skills/productivity/grill-me/SKILL.md) at `697d4ce`. User-invoked.

```bash
npx skills add NolanJX/agent-skills --skill grill-me
pnpx skills add NolanJX/agent-skills --skill grill-me  # if using pnpm
```

### grill-with-docs

A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go. A self-contained version of [Matt Pocock's `grill-with-docs`](https://github.com/mattpocock/skills/blob/697d4ce/skills/engineering/grill-with-docs/SKILL.md) at `697d4ce`. User-invoked.

```bash
npx skills add NolanJX/agent-skills --skill grill-with-docs
pnpx skills add NolanJX/agent-skills --skill grill-with-docs  # if using pnpm
```

### in-your-own-words

In your own words, restate what the user said: their goal and problem, thoughts they're still sorting out, or both. Adapted from [pstack's `in-your-own-words`](https://github.com/cursor/plugins/blob/dbf49813/pstack/skills/in-your-own-words/SKILL.md) at `dbf49813`. User-invoked.

```bash
npx skills add NolanJX/agent-skills --skill in-your-own-words
pnpx skills add NolanJX/agent-skills --skill in-your-own-words  # if using pnpm
```

### retro

Conduct a retrospective on a coding session. A self-contained version of [Matt Pocock's `retro`](https://github.com/mattpocock/skills/blob/a7d038f/skills/engineering/retro/SKILL.md) at `a7d038f`. User-invoked.

```bash
npx skills add NolanJX/agent-skills --skill retro
pnpx skills add NolanJX/agent-skills --skill retro  # if using pnpm
```

## Upstream snapshots

This repo also archives upstream skills as verbatim snapshots, in two roles.

**Stability snapshots** are for installation — worthwhile skills pinned at a commit chosen for stability. Two factors go into the choice — both rules of thumb rather than fixed thresholds, and both weighed per upstream repo:

- The skill has gone a good while — three weeks or more — without substantive changes to its own content.
- The skill has sat unchanged through a good run of upstream commits — a few dozen.

Changes that don't touch a skill's content, such as an `agents/openai.yaml` tweak, don't count.

**Adaptation references** are for provenance — the upstream originals behind adapted skills in `skills/`, pinned at the commit that last touched them. Stability plays no part: the archive preserves the exact text the adaptation was based on. They aren't installable — the adapted version in `skills/` is.

Nothing under `upstream/` is ever deleted or rewritten, so the same skill can appear under more than one `<hash>/` — a shared dependency re-included in another skill's batch, or an earlier archive kept alongside its successor.

Some upstream skills are thin wrappers that delegate to other skills — those already have self-contained versions above. The rest aren't copied into `skills/` — there's nothing to inline — so you install them straight from their snapshot:

```bash
npx skills add https://github.com/NolanJX/agent-skills/tree/main/upstream/<source>/<snapshot-hash>/<skill-name>
pnpx skills add https://github.com/NolanJX/agent-skills/tree/main/upstream/<source>/<snapshot-hash>/<skill-name>  # if using pnpm
```

Among the upstream skills that don't delegate, the ones recommended below are pinned at their latest archived snapshots (an omission says nothing about a skill's worth — it just means agents today probably no longer need it).

The `<snapshot-hash>` in each path pins the version: `upstream/` is never rewritten, so an old path keeps installing the exact version it names. The copy under `recommendations/` follows the current recommendation instead.

### handoff

Compact the current conversation into a handoff document for another agent to pick up. From [Matt Pocock's skills](https://github.com/mattpocock/skills). User-invoked.

```bash
npx skills add https://github.com/NolanJX/agent-skills/tree/main/upstream/mattpocock/697d4ce/handoff
pnpx skills add https://github.com/NolanJX/agent-skills/tree/main/upstream/mattpocock/697d4ce/handoff  # if using pnpm
```

### show-me

Help the user understand the current topic visually with concise diagrams, code-shape sketches, and focused HTML artifacts. From [HumanLayer's skills](https://github.com/humanlayer/skills). User-invoked.

```bash
npx skills add https://github.com/NolanJX/agent-skills/tree/main/upstream/humanlayer/bba9d13/show-me
pnpx skills add https://github.com/NolanJX/agent-skills/tree/main/upstream/humanlayer/bba9d13/show-me  # if using pnpm
```

### writing-for-agents

Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md. From [Matt Pocock's skills](https://github.com/mattpocock/skills). Model-invoked.

```bash
npx skills add https://github.com/NolanJX/agent-skills/tree/main/upstream/mattpocock/3216582/writing-for-agents
pnpx skills add https://github.com/NolanJX/agent-skills/tree/main/upstream/mattpocock/3216582/writing-for-agents  # if using pnpm
```

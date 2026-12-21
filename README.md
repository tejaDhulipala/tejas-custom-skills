# tejas-custom-skills

A Claude Code plugin marketplace with my custom skills.

## Install

In Claude Code:

```
/plugin marketplace add tejaDhulipala/tejas-custom-skills
/plugin install custom-skills@tejas-custom-skills
```

To get updates later:

```
/plugin marketplace update tejas-custom-skills
```

## What's inside

| Plugin | Skill | What it does |
| --- | --- | --- |
| `custom-skills` | `commit-message` | Writes a clear git commit message from your staged changes. |
| `custom-skills` | `grill-me-popups` | grill-me interview, but every question is a clickable popup. Adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT). |
| `custom-skills` | `orchestrate` | Turns the session into an orchestrator for coding-agent CLIs (Claude Code, Codex, Antigravity): asks setup questions as popups, keeps agents in a context "green zone", splits usage limits, and runs only after you approve the plan. |

## Using a skill on claude.ai instead

Zip the skill's folder (e.g. `plugins/custom-skills/skills/commit-message`) and upload it under **Settings → Capabilities → Skills**.

## Adding a skill

1. Create `plugins/custom-skills/skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Bump `version` in `plugins/custom-skills/.claude-plugin/plugin.json` and in `.claude-plugin/marketplace.json`.
3. Commit and push.

Skills can contain scripts that Claude runs. Read a skill before you install it.

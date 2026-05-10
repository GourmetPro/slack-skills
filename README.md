# Slack Agent Skills

[![skills.sh](https://skills.sh/b/gourmetpro/slack-skills)](https://skills.sh/gourmetpro/slack-skills)

Agent skills for working with Slack — message design, Block Kit, and related workflows.

## Background Skills

Auto-applied when relevant to the current task.

### `slack-block-kit-designer`

Design Slack Block Kit messages and emit JSON plus a Block Kit Builder preview URL. Triggers whenever the user wants to design, build, or compose a Slack message with structure beyond plain text — notifications, alerts, digests, reports, approval requests, polls, task lists, search results, welcome messages, modals, or App Home views.

- [SKILL.md](./skills/slack-block-kit-designer/SKILL.md)
- [Block reference](./skills/slack-block-kit-designer/references/blocks.md)
- [Pattern catalog](./skills/slack-block-kit-designer/references/patterns/)

## Installation

```bash
# Install everything
npx skills add gourmetpro/slack-skills

# Or install a specific skill
npx skills add gourmetpro/slack-skills --skill slack-block-kit-designer
```

## Usage

Background skills auto-trigger from natural-language asks — you don't need a slash command. For example:

> Draft a Slack message announcing the Spring Launch 2026 campaign.

The `slack-block-kit-designer` skill activates and emits the Block Kit JSON plus a Builder preview URL.

## Contributing

Each skill follows the [Agent Skills open standard](https://github.com/anthropics/skills). See [AGENTS.md](./AGENTS.md) for authoring conventions, frontmatter requirements, and style rules.

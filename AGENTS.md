# Agent Instructions

Rules for contributing to this repository.

## What this repo is

A collection of [Agent Skills](https://github.com/anthropics/skills) for working with Slack, distributed via [skills.sh](https://skills.sh/). Each skill lives at `skills/<skill-name>/` with a `SKILL.md` entrypoint plus optional supporting files. No build step, no tests, no package manager — the unit of work is a skill directory.

## Skill frontmatter

Every `SKILL.md` starts with YAML frontmatter. Two required fields, plus one repo-specific convention:

```yaml
---
name: skill-name
description: Use when [specific triggers, symptoms, contexts]. Triggers on phrases like "...".
user-invocable: false
---
```

- `name`: lowercase, hyphens only, 64-char max. Prefer gerund form (`designing-slack-messages`) for activity-style skills, or noun-phrase (`slack-block-kit-designer`) for tool/reference-style. Skill names are not auto-prefixed in this repo — pick a name distinctive enough to avoid collision with other Slack skills consumers might install.
- `description`: third person, starts with `Use when…`, **describes triggering conditions only — never summarizes the workflow**. 1024-char max. Cover synonyms and concrete trigger phrases so retrieval matches loose user asks.
- `user-invocable: false` for background skills that should auto-trigger from natural-language asks. Omit (or set `true`) for skills the user invokes explicitly via slash command.

## SKILL.md body

Distilled from Anthropic's [skill-authoring best practices](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices) and the `superpowers:writing-skills` discipline.

- Body under 500 lines. If approaching that, split into separate `.md` files in the same directory or under `references/`.
- Open with the skill's job in 3–6 numbered steps, then a "what this produces" / output-shape section.
- Treat the body as a router: list patterns/references in a table, instruct future Claude to open **only** the relevant one.
- Include a "When NOT to use" section to prevent over-triggering.
- Use consistent terminology throughout (pick one term per concept).
- Forward-slash paths only.
- Avoid time-sensitive statements. Deprecated material goes in a collapsed "Old patterns" section with the deprecation date.

## Style

- **No emojis in skill body prose, contributor docs, or code comments.** Emojis inside *example output* (e.g. a sample Slack notification fallback like `"✅ Deploy succeeded"`) are fine when domain-appropriate — the rule is about meta-prose, not content the skill is teaching the model to produce.
- Use `Yes` / `No` in tables, not checkmarks or emoji.
- Code examples use `// Bad:` and `// Good:` comments (or language-equivalent: `# Bad:`, `<!-- Bad: -->`):

```tsx
// Bad: passing a non-serializable function as a prop to a Server Component
<ServerComp onClick={handler} />

// Good: keep handlers in Client Components
<ClientComp onClick={handler} />
```

- One excellent example per pattern beats five mediocre ones. Don't ship the same example in multiple languages.
- Inline concrete sample values, not `{{placeholders}}`. Examples should be runnable or previewable as-is.

## File layout

Two acceptable shapes, choose by skill complexity:

**Flat** (preferred when total content fits in ~10 short files):

```
skills/<skill>/
  SKILL.md
  <topic-1>.md
  <topic-2>.md
```

**Nested with patterns** (use when the skill has a router + many small variants):

```
skills/<skill>/
  SKILL.md
  references/
    <domain>.md           # one heavy reference per domain
    patterns/
      p01-<name>.md       # one pattern per file, opened on demand
      p02-<name>.md
```

The existing `slack-block-kit-designer` uses the nested form. `next-best-practices` (Vercel) uses the flat form. Both are valid.

### One level deep

Reference files must be **one level deep from SKILL.md** — never `SKILL.md → ref-a.md → ref-b.md → details.md`. Claude may stop reading partway through nested chains. Reference files >100 lines start with a contents list so partial reads still surface scope.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with the frontmatter above.
2. If it grows past one screen, split into additional `.md` files (flat) or `references/` (nested).
3. Add a one-line entry to `README.md` under the appropriate section (Background or Slash Commands).
4. Verify the description matches what the body actually does — drift between description and body is the most common skills.sh discovery bug.

## Editing a skill

Same discipline as adding. If the change alters when the skill should trigger, update the description first, then verify the body still serves that scope.

For discipline-enforcing edits (rules the model is expected to follow under pressure), use the `superpowers:writing-skills` TDD flow: run a pressure scenario without the change (RED), with the change (GREEN), then close any rationalization loopholes (REFACTOR).

## Out of scope

- Code that runs. Skills here are pure markdown. If a future skill needs an executable utility, place it under `skills/<skill>/scripts/` and have SKILL.md instruct the consumer to run it.
- Project-specific Slack credentials, channel IDs, or workspace config — skills are reusable across consumers.
- Build, lint, or test tooling. There is none and this repo doesn't need any.

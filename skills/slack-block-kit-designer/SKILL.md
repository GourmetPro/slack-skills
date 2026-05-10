---
name: slack-block-kit-designer
description: >
  Designs Slack Block Kit messages and emits the layout as JSON plus a Block Kit
  Builder preview URL. Output is language-agnostic — the calling context handles
  translating to whatever Slack SDK the project uses. Use this skill whenever the
  user wants to design, build, or compose a Slack message with structure beyond
  plain text — including notifications, alerts, digests, reports, approval
  requests, polls, task lists, search results, welcome messages, modals, or App
  Home views — even if they don't say "Block Kit" by name. Trigger on phrases
  like "design a Slack message that...", "build a Slack notification for X",
  "format this for Slack", "make a Slack approval flow", "Slack digest", or any
  request involving headers, sections, dividers, buttons, select menus, or
  interactive Slack elements. Always reach for this skill for Slack message
  design — even casual asks like "draft a Slack message about X".
---

# Slack Block Kit Designer

## Your job (in order)

1. Read the user's request and identify what kind of message they want
2. **Clarify intent** if any of these is genuinely ambiguous and would change the design: surface (channel message, ephemeral, thread reply, modal, App Home), interactivity (static vs. clickable), action vs. link buttons. One question max — only if it actually blocks the design.
3. **Pick a pattern** from the [Pattern catalog](#pattern-catalog) below — open ONLY the matching pattern file. Compose from primitives if nothing fits.
4. **Look up block-level details** in `references/blocks.md` for any block, element, or composition object you're not 100% sure about — required fields, allowed text types, character limits
5. **Assemble the JSON** with concrete sample values inlined so the Builder URL renders something real. For messages and ephemerals, include a strong `text` fallback alongside the `blocks` array.
6. **Emit the output** in three parts: plan → JSON → Block Kit Builder URL

The reference files exist so this main file stays lean. Read them on demand — open one pattern file from the catalog below for "how do I structure a digest", `blocks.md` for "what's the max length on a section text".

---

## What this skill produces

Two artifacts, every time:

1. **JSON.** For messages and ephemerals, `{"text": "...", "blocks": [...]}` — the full payload the calling code can spread into `chat.postMessage`. For modals, the full `view` object (with `type`, `title`, `submit`, `blocks`, etc., no `text`). For App Home, `{"type": "home", "blocks": [...]}` (no `text`). Sample values are inlined as concrete strings/numbers so the preview renders.
2. **A Block Kit Builder URL** that opens the layout in Slack's visual previewer.

Don't produce code in any language. Don't wrap blocks in functions, type aliases, or imports. Don't reference SDK methods (`chat.postMessage`, `views.open`). The calling context translates the JSON to whatever the project needs.

---

## Workflow detail

### 1. Clarify intent (if needed)

Most asks are clear. Only ask when the design changes based on the answer:

- **Surface**: channel message, ephemeral, thread reply, modal, or App Home? Each surface has different rules — `input` blocks only work in modals, App Home views can't have `input` either, etc. Modals and App Home don't take a `text` field; messages and ephemerals do.
- **Interactivity**: are buttons/menus wired to a handler, or just link buttons (`url` field, no handler)?
- **Update vs. new**: a fresh message or an update replacing an existing one? (Affects what fields are needed, not the JSON shape itself.)

If the request is "design a daily digest with our top 5 opens", just build it — surface is obviously a channel message and there's no interactivity to clarify.

### 2. Pick a pattern

Scan the [Pattern catalog](#pattern-catalog) below, pick the closest match, and open ONLY that file. Patterns are starting points — combine, trim, extend. Per-pattern files cross-reference related patterns when composition is useful (e.g., P5 + P10 for "approve + then update message").

If nothing fits, compose from primitives — read `references/blocks.md` first.

### 3. Assemble the JSON

Default output shape for messages and ephemerals (top-level `text` is the notification fallback — see [Writing a strong `text` fallback](#writing-a-strong-text-fallback) below):

```json
{
  "text": "Headline summary as a plain sentence",
  "blocks": [
    { "type": "header", "text": { "type": "plain_text", "text": "..." } },
    { "type": "section", "text": { "type": "mrkdwn", "text": "..." } }
  ]
}
```

For modals, output the full view object (no `text`):

```json
{
  "type": "modal",
  "callback_id": "...",
  "title": { "type": "plain_text", "text": "..." },
  "submit": { "type": "plain_text", "text": "Submit" },
  "close": { "type": "plain_text", "text": "Cancel" },
  "blocks": [ ]
}
```

For App Home (no `text`):

```json
{
  "type": "home",
  "blocks": [ ]
}
```

**Inline real sample values.** Don't use template placeholders like `{{name}}` or `<DYNAMIC>`. Use concrete strings ("Spring Launch 2026", "May 10, 2026") and real-looking IDs ("U123ABC", "C0123456789"). The Builder URL needs resolved JSON to render, and concrete values are easier to read.

Block-picking shortcuts:

- **header** — large bold title. plain_text only. One per message at most. Max 150 chars.
- **section** — workhorse. mrkdwn or plain_text. Optional `accessory` (one element). Optional `fields` (up to 10) for two-column layouts.
- **divider** — visual breath. Use generously between logical sections.
- **context** — small grey footer text + small images, useful for timestamps / source attribution / metadata. Max 10 elements.
- **actions** — row of interactive elements. Max 25 elements.
- **rich_text** — for prose with mixed formatting (real bullet/numbered lists, code blocks, quotes). Often unnecessary if mrkdwn-in-section will do.
- **input** — modals only.
- **image / video** — embed media.

For full constraints (limits, required fields, allowed text types, gotchas), consult `references/blocks.md`.

### 4. Build the Block Kit Builder URL

Format:

```
https://app.slack.com/block-kit-builder#<URL-encoded JSON>
```

The JSON encoded into the fragment is **not** the full message payload — Builder validates the fragment and rejects unknown top-level keys. Strip the `text` fallback (and any other sender-level fields) before encoding:

- **Messages / ephemerals:** encode `{"blocks": [...]}` only. Drop the top-level `text`.
- **Modals:** encode the full view object — `type`, `title`, `submit`, `close`, `blocks`, `callback_id`, `private_metadata`, etc. are all part of the view shape and Builder accepts them.
- **App Home:** encode `{"type": "home", "blocks": [...]}`.

The skill's emitted JSON (the artifact the user copies into their codebase) still includes `text` — that's the API payload. The URL fragment is a Builder-only stripped variant.

To generate the URL, run a small inline script. Build the Builder-only payload first (drop `text` for messages), then encode:

- **Node:** `const { text, ...builderPayload } = payload; const url = baseUrl + encodeURIComponent(JSON.stringify(builderPayload));`
- **Python:** `builder_payload = {k: v for k, v in payload.items() if k != "text"}; url = base_url + urllib.parse.quote(json.dumps(builder_payload), safe="")`

Don't try to encode by hand; the spaces, line breaks, special characters, and emoji escapes are easy to get wrong. Present the resulting URL as a markdown link in the response: `[Open in Block Kit Builder](https://...)`.

**URL length:** Builder loads via the URL fragment, which has practical browser limits (~8KB encoded is a safe ceiling). Slack itself accepts ~40KB payloads, so a long message can be valid yet not openable in Builder. If the encoded payload approaches that, mention it and offer a trimmed-for-preview version alongside the full JSON.

### 5. Emit the output

Three parts, in this order:

**A. Plan** — 1–3 sentences explaining which blocks and why, and a one-line note on the chosen `text` fallback (what makes it strong). Skip if the message is trivially obvious (single-section notification with no choices to explain).

**B. JSON** — in a fenced `json` code block. Pretty-printed. Concrete sample values inlined.

**C. Builder URL** — on its own line as a markdown link.

Keep prose minimal. The user wants the JSON and the preview, not an essay. If you need to flag something (handler required for interactive elements, limits at risk, surface-specific gotcha), keep it to one bullet at the end.

---

## Pattern catalog

Each entry below is a thin router — pick by reading the description, then open **only** that pattern's file. Per-pattern files include the full JSON example, notes, and "composes well with" cross-refs to related patterns.

| ID | Pattern | Surface | Use when |
|----|---------|---------|----------|
| [P1](references/patterns/p01-simple-notification.md) | Simple notification | message | Single-purpose alert. Header, body, optional footer. |
| [P2](references/patterns/p02-status-update.md) | Status update with mrkdwn | message | Prose-heavy update with light formatting. No interactivity. |
| [P3](references/patterns/p03-header-section-context.md) | Header + section + context | message | The most common shape — title, body, metadata footer. |
| [P4](references/patterns/p04-digest.md) | Daily/weekly digest | message | Multi-section report with stats grid + key items + dashboard CTA. |
| [P5](references/patterns/p05-approval.md) | Approval request | message | Approve/Reject (with confirm dialog) on a draft, deploy, or expense. |
| [P6](references/patterns/p06-poll.md) | Poll | message | Quick inline poll. For richer polls, use a modal. |
| [P7](references/patterns/p07-task-list.md) | Task list / checklist | message | Display-only checklist. For interactive check/uncheck, use a modal. |
| [P8](references/patterns/p08-search-results.md) | Search results | message | List of items with thumbnails. Watch the 50-block limit. |
| [P9](references/patterns/p09-welcome.md) | Welcome / onboarding | message | First-message-from-the-bot greeting with quick links / setup. |
| [P10](references/patterns/p10-update-message.md) | Update existing message | message | Replace an existing message in place after a button click. |
| [P11](references/patterns/p11-thread-reply.md) | Thread reply | message | Continuing a conversation in-thread. |
| [P12](references/patterns/p12-ephemeral.md) | Ephemeral message | ephemeral | Feedback only one user sees (slash-command response, error). |
| [P13](references/patterns/p13-modal-form.md) | Modal with form inputs | modal | Open a form. Modals support `input` blocks; messages don't. |
| [P14](references/patterns/p14-rich-text.md) | Rich text with lists and code | message | Real bullet/numbered lists, code blocks, quotes. |
| [P15](references/patterns/p15-agent-plan.md) | Agent plan / live progress | message | AI agent task list, CI/deploy pipeline, multi-step process. Updates over time. |
| [P16](references/patterns/p16-ai-answer.md) | AI answer with feedback | message | LLM reply: `markdown` body + 👍/👎/Copy via `context_actions`. |
| [P17](references/patterns/p17-tabular-report.md) | Tabular report | message | Real rows/cells with alignment. Beyond what `section.fields` can do. |
| [P18](references/patterns/p18-alert.md) | Severity-tagged alert | message | `alert` block with built-in `level` styling (info/warning/error/success). |
| [P19](references/patterns/p19-card-carousel.md) | Card carousel for selection | message | Swipeable horizontal browse — pick a template, recent items, etc. |

Most real messages combine 2–3 patterns. A few common compositions:

- **Daily digest with approval CTA** — P4 + P5's actions block at the end
- **Welcome with poll** — P9 + P6
- **Search results with bulk-action buttons** — P8 + an actions block
- **Deploy failed with thinking trace** — P18 alert + P15 plan showing which step failed
- **AI Q&A with citations** — P15 (thinking) → updated to P16 (answer) via P10

When composing, watch the 50-block ceiling and aggregate `accessory` widgets where it makes sense.

---

## Best practices

### Writing a strong `text` fallback

The `text` is what users see in notifications (mobile push, desktop pop, browser tab title), in-app search results, the Threads sidebar, screen readers, and email digests of unread messages. For the substantial fraction of users who triage Slack via notifications, `text` is effectively *the whole message* — they decide whether to open Slack based on it alone. Make it count.

A strong fallback reads like the sentence a colleague would say out loud. It front-loads the headline so it survives mobile truncation (~80 chars on iOS lockscreen). It's complete enough that the user can decide whether to engage now or later without opening the full message.

**Good fallbacks:**
- `"✅ Deploy succeeded: campaigns-api in production (commit a3f29b1)"`
- `"Daily digest May 10: 12 active campaigns, 47 new replies this week"`
- `"Approval needed by Friday: Q2 Press Release from Polina"`
- `"Spring Launch 2026 just went live — owned by Polina, starts today"`
- `"⚠️ Build failed: campaigns-api on main (last commit by Ugo)"`

**Weak fallbacks:**
- `"Notification"` — says nothing
- `"campaigns_digest_2026_05_10"` — internal ID, not human language
- `"📊"` — emoji-only, fails screen readers, gives no information
- `"You have a new message"` — generic, defeats the purpose
- `"Q2 Press Release"` — title-only, doesn't say what's needed or by when

**Guidelines:**

- **Plaintext.** Slack mrkdwn (`*bold*`, `_italic_`, `<url|label>`) does **not** render in notifications — the asterisks and brackets show up literally. Write `text` as plain prose.
- **Front-load the headline.** Mobile push truncates around 80 chars; iOS lockscreen even shorter. Lead with the most important fact.
- **Lead with the action when interactivity is involved.** "Approval needed", "Action required", "Reply requested" — so the user knows immediately whether they need to do something.
- **Include resource name + time-sensitive info.** What is it about, what's the deadline or severity?
- **Pair emoji with words.** ✅ alone is meaningless to screen readers and to anyone glancing at a desktop banner. "✅ Deploy succeeded" beats "✅".
- **Use plain names, not `<@U123>` mentions.** Mentions in `blocks` carry the resolved `@username` and trigger pings. The same syntax in the top-level `text` field may render unresolved (showing `<@U123>` literally) on some preview surfaces — push, email digests, screen readers. Write plain names in `text` and let `blocks` carry the resolved mention.
- **Aim for one sentence, ~60–120 chars.** Long enough to inform, short enough to fit. If the message has multiple equally-important pieces, prioritize one and trust the blocks to carry the rest.
- **Match the message's intent.**
  - Notification of a state change → describe the new state ("Deploy succeeded", "Campaign live")
  - Call to action → lead with the verb ("Approval needed", "Reply by Friday")
  - Periodic digest → name the period and the headline metric ("Daily digest May 10: 47 new replies")
  - Error/alert → severity + what failed ("⚠️ Build failed: campaigns-api on main")

When emitting the plan, include a brief one-liner on the `text` choice so the user knows *why* you wrote it that way, e.g. *"Fallback front-loads the deadline since approval requests are time-sensitive."*

### Text formatting

Slack mrkdwn (used inside `mrkdwn` text objects in blocks — *not* in the top-level `text` field) is a subset of standard Markdown with quirks:

- **Bold**: `*single asterisks*` (not `**double**`)
- **Italic**: `_underscores_`
- **Strike**: `~tildes~`
- **Inline code**: `` `backticks` ``
- **Code block**: ``` ```triple backticks``` ```
- **Quote**: `> quoted line` (each line needs the prefix)
- **Link**: `<https://example.com|label>` (Slack's bracket syntax, not standard `[label](url)`)
- **Bullet**: no native bullet syntax in mrkdwn — use `•` or `-` manually, or use a `rich_text` block for proper lists

Plain-text-only contexts (mrkdwn fails or gets escaped here):

- `header` block text
- `image` block titles
- Button labels
- Input block labels
- All `plain_text` typed text objects
- The top-level `text` fallback (always plaintext)

### Mentions and special tokens

- User: `<@U123ABC>` (renders as `@username`)
- Channel link: `<#C123ABC>` (renders as `#channel-name`)
- Broadcasts: `<!here>`, `<!channel>`, `<!everyone>` — ping a lot of people; use sparingly
- Date with timezone-aware rendering: `<!date^1620000000^{date_short_pretty} at {time}|May 3 at 12:00 PM>` — Slack auto-localizes for each viewer

These tokens work inside block `mrkdwn` text. They don't render in the top-level `text` fallback — use plain names there.

### Limits to internalize

| Thing | Limit |
|---|---|
| Blocks per message | 50 |
| Blocks per modal/Home | 100 |
| Section text | 3000 chars |
| Header text | 150 chars |
| Button text | 75 chars |
| Actions block elements | 25 |
| Section fields | 10 |
| Context block elements | 10 |
| Overflow menu options | 5 |
| Total payload | ~40 KB |

If content might exceed these, plan for splitting into multiple messages or summarizing.

### Accessibility

- Always set meaningful `alt_text` on images — screen readers depend on it
- Don't rely on emoji alone to convey state — pair with text ("✅ Approved" not just "✅"). Same goes for the `text` fallback.
- Color in Slack messages comes from the legacy `attachments` field's `color` (sidebar bar). Block Kit itself has no colors — don't promise red/green/yellow output from blocks alone. If the user wants colored sidebars, mention `attachments` as the legacy escape hatch.

### Other sender-level concerns (mention but don't include in output)

These belong on the API call wrapping the blocks, not in the JSON the skill emits:

- **`channel`, `user`, `ts`, `thread_ts`**: addressing parameters; sender concerns.
- **`unfurl_links`, `unfurl_media`, `link_names`**: sender flags.

The `text` fallback is the one wrapper field the skill *does* include, since the layout choice and the headline summary go hand in hand.

### Interactivity reality check

Interactive elements (buttons, selects, datepickers, etc.) do nothing on their own — they post to the app's request URL when clicked, and the app needs a handler.

Button shapes:

- **`url` only** — pure link button. Click opens the URL. No handler. Simplest case.
- **`action_id` only** — action button. Click fires a `block_actions` event. Handler required, or the user sees a "we couldn't deliver this action" warning.
- **Both `url` and `action_id`** — hybrid. Click opens the URL AND fires the event. Useful when you want to track click-throughs. Handler must be registered (same warning otherwise). When in doubt, drop the `action_id` and keep `url`.

Other interactive elements (selects, datepickers, timepickers, checkboxes, etc.) always require a handler — they have no "link-only" mode.

When emitting JSON with elements that have `action_id`, add a one-line note: *"Interactive elements with `action_id`s `approve_request`, `reject_request` — the calling app's handler needs to be registered for these."*

### Surface-specific rules

- **Messages**: most blocks allowed. No `input` block. Include `text` fallback in output.
- **Ephemeral messages**: same block rules as regular messages. Include `text` fallback in output.
- **Modals** (`type: "modal"`): use `input` blocks for forms. Submission flows through a `view_submission` event. Up to 100 blocks. No `text` field — modals don't generate notifications. View-level fields beyond `blocks` (`private_metadata`, `external_id`, `notify_on_close`, `clear_on_close`, `callback_id`) are documented in [P13](references/patterns/p13-modal-form.md).
- **App Home** (`type: "home"`): static layout. Up to 100 blocks. No `input` blocks. No `text` field — App Home is opened by the user, not pushed.

---

## Output format

Every response follows this shape:

```
[Plan: 1–3 sentences. Skip if trivial. Include a one-liner on the text fallback choice if it's notable.]

[JSON: in a ```json fenced block. Pretty-printed. Concrete sample values. text + blocks for messages, view object for modals.]

[Preview: markdown link to Block Kit Builder URL on its own line.]

[Optional one-bullet note: handler required, surface caveats, limits at risk.]
```

Keep prose minimal. The user copies the JSON into their codebase; the calling context translates it to the project's language and SDK.

---

## When NOT to use this skill

- Plain-text messages with no structure: a one-line message with no formatting doesn't need Block Kit.
- Pure documentation/explanation requests ("how does Block Kit work?") — answer directly without designing a message, unless the user explicitly asks for an example.
- Slack admin tasks (creating channels, managing users) — not a Block Kit concern.

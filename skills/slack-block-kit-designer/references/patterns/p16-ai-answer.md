---
id: P16
name: AI-generated answer with feedback
description: Bot reply to an LLM query — markdown body + thumbs-up/thumbs-down/copy via context_actions.
surface: message
interactive: true
---

# P16 — AI-generated answer with feedback

**When to use:** an AI/LLM response posted back into Slack — Q&A reply, summarization output, generated draft. The `markdown` block reliably renders standard markdown (lists, code, headings, tables) emitted by an LLM, and the `context_actions` row gives users a quick way to thumbs-up / thumbs-down / copy without taking up full button width.

```json
{
  "text": "Answer: the campaigns-api uses Drizzle for DB access and Resend for email — full breakdown in this Slack reply",
  "blocks": [
    {
      "type": "markdown",
      "text": "**campaigns-api** uses two main outbound integrations:\n\n1. **Database access** — [Drizzle ORM](https://orm.drizzle.team/) over Supabase Postgres. Queries live in `src/server/db/queries/`, mutations in `src/server/db/mutations.ts`.\n2. **Outbound email** — [Resend](https://resend.com/) via `src/server/email/`. Templates are React Email components.\n\n```ts\n// example query\nimport { db } from '@/server/db'\nconst campaigns = await db.query.campaigns.findMany()\n```\n\nLet me know if you want to dig into either."
    },
    {
      "type": "context",
      "elements": [
        { "type": "mrkdwn", "text": "Sources: `src/server/db/`, `src/server/email/`, `AGENTS.md`" }
      ]
    },
    {
      "type": "context_actions",
      "elements": [
        {
          "type": "icon_button",
          "icon": "thumbs_up",
          "text": { "type": "plain_text", "text": "Helpful" },
          "action_id": "answer_feedback_up",
          "value": "ans_2026_05_10_001"
        },
        {
          "type": "icon_button",
          "icon": "thumbs_down",
          "text": { "type": "plain_text", "text": "Not helpful" },
          "action_id": "answer_feedback_down",
          "value": "ans_2026_05_10_001"
        },
        {
          "type": "icon_button",
          "icon": "copy",
          "text": { "type": "plain_text", "text": "Copy" },
          "action_id": "answer_copy",
          "value": "ans_2026_05_10_001"
        }
      ]
    }
  ]
}
```

**Notes:**
- The `markdown` block is purpose-built for LLM-generated text — Slack handles standard markdown reliably. `mrkdwn`-in-section is fine for hand-written messages but quirky with heavy LLM output (no headings, no real tables).
- The 12,000-char cap on `markdown` text is **cumulative across all `markdown` blocks in one payload**, not per block. Long answers may need truncation + a "View full" link.
- `context_actions` only accepts feedback buttons and `icon_button` elements — regular `button`s are rejected. For a regular Approve/Reject row, use [P5](p05-approval.md)'s `actions` block instead.

**Note to flag:** the calling app needs handlers registered for `answer_feedback_up`, `answer_feedback_down`, `answer_copy`. The shared `value` (`ans_2026_05_10_001`) carries the response ID into the payload.

**Composes well with:** [P15](p15-agent-plan.md) (precede the answer with a live thinking trace), [P10](p10-update-message.md) (replace a "Thinking…" placeholder with the final answer), [P14](p14-rich-text.md) (when you control formatting and want richer prose styles than the markdown block offers).

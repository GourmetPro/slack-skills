---
id: P17
name: Tabular report
description: Real rows/cells with alignment. Beyond what section.fields can do.
surface: message
interactive: false
---

# P17 — Tabular report

**When to use:** structured comparisons, leaderboards, before/after diffs — anything that wants real columns, alignment, and rich-text cells. `section.fields` is hard-capped at a 2-column layout and 10 entries; the `table` block gives you up to 20 columns × 100 rows with per-column alignment and `rich_text` cells (links, mentions, code, emoji).

```json
{
  "text": "Top 5 campaigns this week — Spring Launch leads at 342 signups (+18% WoW)",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "Top 5 campaigns — week of May 10, 2026" }
    },
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "Ranked by signups. WoW = week-over-week delta." }
    },
    {
      "type": "table",
      "column_settings": [
        {},
        { "align": "right" },
        { "align": "right" },
        { "align": "right" }
      ],
      "rows": [
        [
          { "type": "raw_text", "text": "Campaign" },
          { "type": "raw_text", "text": "Signups" },
          { "type": "raw_text", "text": "Reply rate" },
          { "type": "raw_text", "text": "WoW" }
        ],
        [
          {
            "type": "rich_text",
            "elements": [
              {
                "type": "rich_text_section",
                "elements": [
                  { "type": "link", "text": "Spring Launch", "url": "https://app.example.com/c/1" }
                ]
              }
            ]
          },
          { "type": "raw_text", "text": "342" },
          { "type": "raw_text", "text": "4.2%" },
          { "type": "raw_text", "text": "+18%" }
        ],
        [
          {
            "type": "rich_text",
            "elements": [
              {
                "type": "rich_text_section",
                "elements": [
                  { "type": "link", "text": "Q2 Reactivation", "url": "https://app.example.com/c/2" }
                ]
              }
            ]
          },
          { "type": "raw_text", "text": "187" },
          { "type": "raw_text", "text": "3.9%" },
          { "type": "raw_text", "text": "+9%" }
        ],
        [
          {
            "type": "rich_text",
            "elements": [
              {
                "type": "rich_text_section",
                "elements": [
                  { "type": "link", "text": "Welcome Series", "url": "https://app.example.com/c/3" }
                ]
              }
            ]
          },
          { "type": "raw_text", "text": "124" },
          { "type": "raw_text", "text": "5.1%" },
          { "type": "raw_text", "text": "+2%" }
        ]
      ]
    }
  ]
}
```

**Notes:**
- **One table per message.** If you need two tables, split into two messages or a thread reply.
- Limits: max 100 rows, max 20 cells per row, max 20 entries in `column_settings`.
- The first row is treated as a header row visually; mark its cells `raw_text` for plain headers, or `rich_text` if you need formatting/emoji in headers.
- `rich_text` cells support inline links, user mentions, channel mentions, code spans, and emoji — same element shape as a [P14](p14-rich-text.md) `rich_text_section`.
- `column_settings` is positional — `{}` keeps defaults (`align: "left"`, `is_wrapped: false`). Pad with `{}` for columns you don't want to customize.

**Composes well with:** [P4](p04-digest.md) (when stats fit in a 2-column `fields` grid rather than a real table), [P3](p03-header-section-context.md) (header + intro + table is a common shape), [P18](p18-alert.md) (lead with a severity alert when the table reports a regression).

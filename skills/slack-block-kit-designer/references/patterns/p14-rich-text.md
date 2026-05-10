---
id: P14
name: Rich text with lists and code
description: Prose where you need real bullet/numbered lists, code blocks, or quotes alongside regular text.
surface: message
interactive: false
---

# P14 — Rich text with lists and code

**When to use:** prose where you need real bullet/numbered lists or a properly rendered code block. Verbose to construct — only reach for it when [P2](p02-status-update.md)'s mrkdwn-in-section won't suffice.

```json
{
  "text": "Deployment notes for v2.4.0: per-channel prefs, timezone fix, breaking column rename (campaign_id → campaign_uuid)",
  "blocks": [
    {
      "type": "rich_text",
      "elements": [
        {
          "type": "rich_text_section",
          "elements": [
            { "type": "text", "text": "Deployment notes for ", "style": { "bold": true } },
            { "type": "text", "text": "v2.4.0:" }
          ]
        },
        {
          "type": "rich_text_list",
          "style": "bullet",
          "elements": [
            {
              "type": "rich_text_section",
              "elements": [{ "type": "text", "text": "New: per-channel notification preferences" }]
            },
            {
              "type": "rich_text_section",
              "elements": [{ "type": "text", "text": "Fix: digest timezone now respects user setting" }]
            },
            {
              "type": "rich_text_section",
              "elements": [
                { "type": "text", "text": "Breaking: " },
                { "type": "text", "text": "renamed", "style": { "italic": true } },
                { "type": "text", "text": " " },
                { "type": "text", "text": "campaign_id", "style": { "code": true } },
                { "type": "text", "text": " to " },
                { "type": "text", "text": "campaign_uuid", "style": { "code": true } }
              ]
            }
          ]
        },
        {
          "type": "rich_text_section",
          "elements": [{ "type": "text", "text": "Migration script:" }]
        },
        {
          "type": "rich_text_preformatted",
          "elements": [
            { "type": "text", "text": "ALTER TABLE campaigns RENAME COLUMN campaign_id TO campaign_uuid;" }
          ]
        }
      ]
    }
  ]
}
```

**Notes:**
- Verbose to construct. If you only need bold/italic and a few bullets, [P2](p02-status-update.md) (mrkdwn in a section with `•` prefixes) is faster.
- Some rich_text features (syntax-highlighted code via a `language` field on `rich_text_preformatted`, tables, task lists, dividers within rich_text) are newer additions — verify current schema in Slack docs before relying on them.

**Composes well with:** [P3](p03-header-section-context.md) (header + rich_text body + context footer).

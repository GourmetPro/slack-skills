---
id: P4
name: Daily/weekly digest
description: Multi-section structured report. Stats grid up top via fields, key items as their own sections, dashboard CTA at the end.
surface: message
interactive: true
---

# P4 — Daily/weekly digest

**When to use:** multi-section structured report. Stats up top via `fields`, key items below as their own sections, dashboard link at the end.

```json
{
  "text": "Daily Digest May 10: 12 active campaigns, 47 new replies this week — top performer Spring Launch (+18% WoW)",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "Daily Digest — May 10, 2026" }
    },
    {
      "type": "section",
      "fields": [
        { "type": "mrkdwn", "text": "*Active*\n12" },
        { "type": "mrkdwn", "text": "*Paused*\n3" },
        { "type": "mrkdwn", "text": "*New replies*\n47" },
        { "type": "mrkdwn", "text": "*Reply rate*\n3.9%" }
      ]
    },
    { "type": "divider" },
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "*Top campaigns this week*" }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*<https://app.example.com/c/1|Spring Launch>*\n342 signups (+18% WoW)"
      }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*<https://app.example.com/c/2|Q2 Reactivation>*\n187 replies (+9% WoW)"
      }
    },
    { "type": "divider" },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "text": { "type": "plain_text", "text": "Open dashboard" },
          "url": "https://app.example.com/dashboard",
          "action_id": "open_dashboard"
        }
      ]
    }
  ]
}
```

**Notes:**
- `fields` give a 2-column stat grid for free. Don't exceed 10.
- The `Open dashboard` button has both `url` and `action_id` — clicking opens the URL AND fires the action. If the app doesn't register a handler for `open_dashboard`, drop the field (see SKILL.md "Interactivity reality check").

**Composes well with:** [P5](p05-approval.md) (digest + Approve/Reject CTA), [P8](p08-search-results.md) (digest of matching items with thumbnails), [P17](p17-tabular-report.md) (when the stats want a real table with alignment beyond what `fields` can do).

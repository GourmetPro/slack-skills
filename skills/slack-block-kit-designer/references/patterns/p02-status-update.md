---
id: P2
name: Status update with mrkdwn
description: Prose-heavy update with light formatting. No interactivity.
surface: message
interactive: false
---

# P2 — Status update with mrkdwn

**When to use:** prose-heavy update with light formatting. No interactivity.

```json
{
  "text": "Q2 Launch week 3: 2,400 of 3,000 signups (80%) — pausing paid social, doubling down on email",
  "blocks": [
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Q2 Launch — Week 3 update*\n\nWe hit 2,400 of the 3,000-signup target (~80%).\n\n• Highest-converting channel: <https://example.com/dashboards/email|email>\n• Lowest: paid social (CPL up 32% WoW)\n• Next step: pause paid social, double down on email + organic"
      }
    }
  ]
}
```

**Notes:**
- mrkdwn doesn't support real bullets — using `•` works but doesn't indent. For real bullets/numbers, use [P14](p14-rich-text.md).
- Slack's link format is `<url|label>`, not standard markdown.

**Composes well with:** [P3](p03-header-section-context.md) (add a header + footer), [P14](p14-rich-text.md) (when you need real lists or code blocks).

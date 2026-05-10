---
id: P1
name: Simple notification
description: Single-purpose alert. One header, one body, optional footer.
surface: message
interactive: false
---

# P1 — Simple notification

**When to use:** a single-purpose alert. One header, one body, optional footer.

```json
{
  "text": "✅ Deploy succeeded: campaigns-api in production (commit a3f29b1)",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "✅ Deploy succeeded" }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*service:* `campaigns-api`\n*environment:* production\n*commit:* `a3f29b1`"
      }
    },
    {
      "type": "context",
      "elements": [
        {
          "type": "mrkdwn",
          "text": "Triggered by <@U123ABC> • <!date^1714915200^{date_short_pretty} at {time}|May 5 at 12:00>"
        }
      ]
    }
  ]
}
```

**Variations:**
- Replace `✅` with `❌` / `⚠️` for failure / warning
- Add a `divider` between section and context for more breathing room

**Composes well with:** [P3](p03-header-section-context.md) (same shape, different framing), [P5](p05-approval.md) (when the alert needs an Approve/Reject CTA), [P18](p18-alert.md) (when severity should drive built-in banner styling rather than your own emoji prefix).

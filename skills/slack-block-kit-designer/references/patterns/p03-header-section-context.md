---
id: P3
name: Header + section + context (footer)
description: The most common message shape — title, body, metadata footer.
surface: message
interactive: false
---

# P3 — Header + section + context (footer)

**When to use:** the most common message shape. Title, body, metadata footer.

```json
{
  "text": "Weekly Campaign Digest — top performer: Spring Launch (+18% WoW, 342 signups)",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "Weekly Campaign Digest" }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "Top performer this week: *Spring Launch*\n_+342 signups, +18% WoW_"
      }
    },
    { "type": "divider" },
    {
      "type": "context",
      "elements": [
        {
          "type": "mrkdwn",
          "text": "Source: campaigns-bot • Generated <!date^1714915200^{date_short_pretty}|May 5>"
        }
      ]
    }
  ]
}
```

**Composes well with:** almost everything — this is the base shape most other patterns extend. See [P4](p04-digest.md) for a stats-heavy version, [P5](p05-approval.md) for an action-required variant.

---
id: P10
name: Update an existing message
description: Replace an existing message in place — same JSON shape; sender code calls update with the original ts.
surface: message
interactive: false
---

# P10 — Update an existing message

**When to use:** a button was clicked and the original message should be replaced (e.g., after Approve, swap the buttons for an "Approved by @user" footer).

The JSON shape is the same as a regular message — `{"text": "...", "blocks": [...]}`. The sender code calls the update method (rather than post) with the original message's `ts`. The `blocks` array fully replaces the previous one — there's no patching.

```json
{
  "text": "Q2 Press Release approved by Polina (was requested by Ugo on May 5)",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "✅ Q2 Press Release — Approved" }
    },
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "*Originally requested by:* <@U123ABC>" }
    },
    {
      "type": "context",
      "elements": [
        {
          "type": "mrkdwn",
          "text": "Approved by <@U456DEF> at <!date^1746864000^{date_short_pretty} at {time}|just now>"
        }
      ]
    }
  ]
}
```

**Composes well with:** [P5](p05-approval.md) (update the approval message after a decision), [P6](p06-poll.md) (update vote counts in place).

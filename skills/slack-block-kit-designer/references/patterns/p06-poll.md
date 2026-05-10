---
id: P6
name: Poll
description: Quick inline team poll. Buttons share an action_id, differentiate via value. For richer polls, use a modal.
surface: message
interactive: true
---

# P6 — Poll

**When to use:** quick team poll inline. For richer polls (multi-vote, anonymous), use a modal — see [P13](p13-modal-form.md).

```json
{
  "text": "📊 Lunch poll for Friday: pizza, sushi, or salad? Closes Friday 11am",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "📊 Where's lunch on Friday?" }
    },
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "Pick one — vote count updates live." }
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "text": { "type": "plain_text", "text": "🍕 Pizza (0)" },
          "action_id": "poll_vote",
          "value": "pizza"
        },
        {
          "type": "button",
          "text": { "type": "plain_text", "text": "🍣 Sushi (0)" },
          "action_id": "poll_vote",
          "value": "sushi"
        },
        {
          "type": "button",
          "text": { "type": "plain_text", "text": "🥗 Salad (0)" },
          "action_id": "poll_vote",
          "value": "salad"
        }
      ]
    },
    {
      "type": "context",
      "elements": [
        { "type": "mrkdwn", "text": "Closes Friday 11am • Created by <@U123ABC>" }
      ]
    }
  ]
}
```

**Note to flag:** all three buttons share `action_id: "poll_vote"` and differentiate via `value`. The handler updates the message in place (see [P10](p10-update-message.md)) with the new counts.

**Composes well with:** [P10](p10-update-message.md) (in-place updates after each vote), [P13](p13-modal-form.md) (richer poll forms via `checkboxes` or `radio_buttons`).

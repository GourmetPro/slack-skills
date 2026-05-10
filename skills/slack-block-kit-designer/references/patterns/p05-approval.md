---
id: P5
name: Approval request
description: "Should we ship this?" — needs a human Approve/Reject decision, with confirm dialogs for destructive actions.
surface: message
interactive: true
---

# P5 — Approval request

**When to use:** "should we ship this?" — needs a human Approve/Reject decision.

```json
{
  "text": "Approval needed by Friday May 9: Q2 Press Release for the Spring Launch announcement",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "Approval needed: Q2 Press Release" }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Requested by:* <@U123ABC>\n*For:* Spring Launch announcement\n*Deadline:* Friday, May 9"
      }
    },
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "<https://docs.example.com/press/q2|Open draft →>" }
    },
    { "type": "divider" },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "style": "primary",
          "text": { "type": "plain_text", "text": "Approve" },
          "action_id": "approve_press_release",
          "value": "press_release_q2"
        },
        {
          "type": "button",
          "style": "danger",
          "text": { "type": "plain_text", "text": "Reject" },
          "action_id": "reject_press_release",
          "value": "press_release_q2",
          "confirm": {
            "title": { "type": "plain_text", "text": "Reject this draft?" },
            "text": { "type": "mrkdwn", "text": "The requester will be notified and the draft will be sent back for revision." },
            "confirm": { "type": "plain_text", "text": "Reject" },
            "deny": { "type": "plain_text", "text": "Cancel" },
            "style": "danger"
          }
        },
        {
          "type": "button",
          "text": { "type": "plain_text", "text": "Comment" },
          "action_id": "comment_press_release",
          "value": "press_release_q2"
        }
      ]
    }
  ]
}
```

**Note to flag:** the calling app needs handlers registered for `approve_press_release`, `reject_press_release`, `comment_press_release`. The `value` field carries the resource ID into the payload.

**Composes well with:** [P10](p10-update-message.md) (after Approve, swap the buttons for an "Approved by @user" footer), [P4](p04-digest.md) (digest with CTA at the bottom).

---
id: P9
name: Welcome / onboarding
description: First-message-from-the-bot greeting with quick links and inline setup actions.
surface: message
interactive: true
---

# P9 — Welcome / onboarding

**When to use:** first-message-from-the-bot greeting with quick links.

```json
{
  "text": "👋 Welcome to Campaigns Bot — connect your account and set your daily digest time to get started",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "👋 Welcome to Campaigns Bot" }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "Hey <@U123ABC>! I'll send you daily digests, deploy notifications, and approval requests for your campaigns.\n\nHere's how to get started:"
      }
    },
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "*1. Connect your account*\nLink your campaigns dashboard so I know what to track." },
      "accessory": {
        "type": "button",
        "style": "primary",
        "text": { "type": "plain_text", "text": "Connect" },
        "url": "https://app.example.com/connect",
        "action_id": "connect_account"
      }
    },
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "*2. Set your digest time*\nWhen would you like the daily digest?" },
      "accessory": {
        "type": "timepicker",
        "action_id": "set_digest_time",
        "initial_time": "09:00",
        "placeholder": { "type": "plain_text", "text": "Pick a time" }
      }
    },
    { "type": "divider" },
    {
      "type": "context",
      "elements": [
        { "type": "mrkdwn", "text": "Need help? Type `/campaigns help` or DM <@U999BOT>." }
      ]
    }
  ]
}
```

**Notes:**
- The `Connect` button has both `url` and `action_id` — clicking opens the URL AND fires `connect_account`. Useful when you want to track click-through. If the app can't handle the action event, drop `action_id` and keep the `url` (link button).
- The timepicker fires `set_digest_time` on selection — the app must register a handler.

**Composes well with:** [P13](p13-modal-form.md) (open a richer setup modal from a button), [P3](p03-header-section-context.md) (subsequent welcome-back messages).

---
id: P11
name: Thread reply
description: Continuing a conversation in-thread. Same JSON shape; sender passes thread_ts.
surface: message
interactive: false
---

# P11 — Thread reply

**When to use:** continuing a conversation in-thread.

The JSON is just the regular message shape. The sender code passes `thread_ts` alongside `channel`, `text`, and `blocks` — that's a sender-level concern, not part of the Block Kit JSON.

```json
{
  "text": "Deploy is stable — confirmed in production (thread reply)",
  "blocks": [
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "Just confirmed — the deploy is stable. ✅" }
    }
  ]
}
```

**Composes well with:** [P1](p01-simple-notification.md) (richer status update in-thread), [P10](p10-update-message.md) (update the parent message after the thread resolves).

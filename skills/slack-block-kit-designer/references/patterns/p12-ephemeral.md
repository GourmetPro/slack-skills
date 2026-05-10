---
id: P12
name: Ephemeral message
description: Feedback only one user sees — slash-command response, error visible to the invoker.
surface: ephemeral
interactive: false
---

# P12 — Ephemeral message

**When to use:** feedback that only one user should see (slash-command response, an error visible to the invoker).

The JSON shape is identical to a regular message. Ephemeral-ness is set by the API method/parameters at send time, not in the block JSON.

```json
{
  "text": "Couldn't find a campaign named spring-launch-2026 — try /campaigns list",
  "blocks": [
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "⚠️ I couldn't find a campaign named *spring-launch-2026*.\n\nTry `/campaigns list` to see active campaigns."
      }
    }
  ]
}
```

**Notes:**
- Same block rules as regular messages. No special block types unlocked by ephemeral.
- Ephemerals disappear when the user reloads. Don't use for anything that needs persistence.

**Composes well with:** any message pattern — surface choice is at send time, not in the JSON.

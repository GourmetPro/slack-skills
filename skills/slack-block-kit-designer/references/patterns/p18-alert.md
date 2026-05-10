---
id: P18
name: Severity-tagged alert
description: alert block with built-in level styling (info/warning/error/success).
surface: message
interactive: false
---

# P18 — Severity-tagged alert

**When to use:** an event where visual severity matters — build broken, deploy failed, on-call paged, or the inverse (deploy succeeded, incident resolved). The `alert` block has built-in `level` styling, so you don't need to roll your own emoji-prefix convention or attach a legacy `attachments.color` sidebar.

```json
{
  "text": "⚠️ Build failed: campaigns-api on main (last commit by Ugo, 8 min ago)",
  "blocks": [
    {
      "type": "alert",
      "level": "error",
      "text": {
        "type": "mrkdwn",
        "text": "*Build failed:* `campaigns-api` on `main`\nLast commit: <https://github.com/example/campaigns-api/commit/a3f29b1|a3f29b1> by <@U123ABC>"
      }
    },
    {
      "type": "context",
      "elements": [
        {
          "type": "mrkdwn",
          "text": "<https://ci.example.com/build/123|View build logs> • Failed at <!date^1746864000^{date_short_pretty} at {time}|just now>"
        }
      ]
    }
  ]
}
```

**Notes:**
- `level` values: `default`, `info`, `warning`, `error`, `success`. Each renders with its own banner color and icon — let Slack handle the visuals rather than prefixing with `❌` / `✅` yourself.
- Still write a strong `text` fallback with an emoji + plain word — push notifications, email digests, and screen readers don't render the alert block's color/icon. `"⚠️ Build failed: campaigns-api on main"` survives the surfaces where the alert styling can't.
- The `alert` block is a single banner. For a multi-block message that *includes* a banner, place the alert at the top and follow with `section`s, `context`, or an `actions` block.
- Add an `actions` block after the alert to attach Approve/Reject or Acknowledge / Snooze CTAs — see [P5](p05-approval.md).

**Composes well with:** [P15](p15-agent-plan.md) (alert at the top + plan below for "deploy failed at step 3"), [P17](p17-tabular-report.md) (alert + a table breaking down what regressed), [P5](p05-approval.md) (alert + Approve/Reject for incidents that need a human call).

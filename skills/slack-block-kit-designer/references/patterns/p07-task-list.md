---
id: P7
name: Task list / checklist
description: List of items with status. Display-only here; for interactive check/uncheck use a modal with checkboxes.
surface: message
interactive: false
---

# P7 — Task list / checklist

**When to use:** display a list of items with status. For interactivity (check/uncheck), use a modal with `checkboxes` inside an `input` block — see [P13](p13-modal-form.md).

**Display-only (rendered in mrkdwn):**

```json
{
  "text": "Q2 Launch checklist: 2 of 4 complete — hero image and social posts pending",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "Q2 Launch Checklist" }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "✅ ~Draft press release~\n✅ ~Send to legal review~\n⬜️ Finalize hero image\n⬜️ Schedule social posts"
      }
    },
    {
      "type": "context",
      "elements": [
        { "type": "mrkdwn", "text": "*2 of 4 complete*" }
      ]
    }
  ]
}
```

**Composes well with:** [P13](p13-modal-form.md) (real interactive checklist via modal + `checkboxes`), [P14](p14-rich-text.md) (proper bullet lists with mixed inline styles).

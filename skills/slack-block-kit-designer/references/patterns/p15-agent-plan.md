---
id: P15
name: Agent plan / live progress
description: AI agent task list, CI/deploy pipeline, multi-step process. Statuses update over time via message-update.
surface: message
interactive: false
---

# P15 — Agent plan / live progress

**When to use:** showing a multi-step process that updates over time — an AI agent's reasoning trace, a CI/deploy pipeline, a multi-stage approval. The list of tasks has clear statuses (`pending` → `in_progress` → `complete` / `error`) and the message gets updated in place as those statuses change.

```json
{
  "text": "Generating weekly digest — summarizing top performers (2 of 3 complete)",
  "blocks": [
    {
      "type": "plan",
      "title": "Generating weekly digest",
      "tasks": [
        {
          "task_id": "fetch_data",
          "title": "Pull campaign metrics",
          "status": "complete",
          "output": {
            "type": "rich_text",
            "elements": [
              {
                "type": "rich_text_section",
                "elements": [{ "type": "text", "text": "Loaded 12 active campaigns from the last 7 days" }]
              }
            ]
          }
        },
        {
          "task_id": "summarize",
          "title": "Summarize top performers",
          "status": "in_progress",
          "details": {
            "type": "rich_text",
            "elements": [
              {
                "type": "rich_text_section",
                "elements": [{ "type": "text", "text": "Comparing WoW deltas across signups and reply rate…" }]
              }
            ]
          }
        },
        {
          "task_id": "format",
          "title": "Format for Slack",
          "status": "pending"
        }
      ]
    }
  ]
}
```

**Notes:**
- The whole shape is one `plan` block with an inline `tasks` array — each task is task_card-shaped (omit the `type` field). To use a `task_card` standalone, see the block reference in `../blocks.md`.
- Updates happen via [P10](p10-update-message.md) — re-emit the full payload with new statuses and call `chat.update` with the original `ts`.
- Statuses are exactly: `pending`, `in_progress`, `complete`, `error`. Use `error` for failed steps and put the error message in `output`.
- Optional `sources` array on a task carries citations (`{ "type": "url", "url": "...", "text": "..." }`) — useful when the agent looked up information.

**Composes well with:** [P10](p10-update-message.md) (the update mechanism), [P16](p16-ai-answer.md) (post the final answer once the plan completes), [P18](p18-alert.md) (lead with a severity alert if the plan ends in `error`).

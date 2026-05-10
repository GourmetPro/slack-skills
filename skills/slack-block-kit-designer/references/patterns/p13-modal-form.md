---
id: P13
name: Modal with form inputs
description: Open a form when a user clicks a button or runs a slash command. Modals support input blocks; messages don't.
surface: modal
interactive: true
---

# P13 — Modal with form inputs

**When to use:** opening a form when a user clicks a button or runs a slash command. Modals support `input` blocks (regular messages don't).

The output for a modal is the full `view` object — no `text` field, since modals don't post to channels and don't generate notifications.

```json
{
  "type": "modal",
  "callback_id": "create_campaign_modal",
  "private_metadata": "{\"source_channel\":\"C0123456789\"}",
  "title": { "type": "plain_text", "text": "New campaign" },
  "submit": { "type": "plain_text", "text": "Create" },
  "close": { "type": "plain_text", "text": "Cancel" },
  "blocks": [
    {
      "type": "input",
      "block_id": "name_block",
      "label": { "type": "plain_text", "text": "Campaign name" },
      "element": {
        "type": "plain_text_input",
        "action_id": "name_input",
        "placeholder": { "type": "plain_text", "text": "e.g., Spring Launch 2026" },
        "max_length": 80
      }
    },
    {
      "type": "input",
      "block_id": "type_block",
      "label": { "type": "plain_text", "text": "Campaign type" },
      "element": {
        "type": "static_select",
        "action_id": "type_input",
        "placeholder": { "type": "plain_text", "text": "Pick a type" },
        "options": [
          { "text": { "type": "plain_text", "text": "Email sequence" }, "value": "email" },
          { "text": { "type": "plain_text", "text": "LinkedIn outreach" }, "value": "linkedin" },
          { "text": { "type": "plain_text", "text": "Multi-channel" }, "value": "multi" }
        ]
      }
    },
    {
      "type": "input",
      "block_id": "start_block",
      "label": { "type": "plain_text", "text": "Start date" },
      "element": {
        "type": "datepicker",
        "action_id": "start_input",
        "initial_date": "2026-05-10"
      }
    },
    {
      "type": "input",
      "block_id": "notes_block",
      "optional": true,
      "label": { "type": "plain_text", "text": "Notes" },
      "element": {
        "type": "plain_text_input",
        "action_id": "notes_input",
        "multiline": true,
        "max_length": 1000
      }
    }
  ]
}
```

**Note to flag:** on submit, the values come back to the calling app via a `view_submission` event, where `view.state.values["name_block"]["name_input"].value` (and similar for the other blocks) gives the submitted data.

## Useful view-level fields (besides `blocks`)

These live on the modal view itself, not inside the block array. Add them only when needed:

- **`private_metadata`** (string, max 3000 chars) — opaque payload echoed back on `view_submission` / `view_closed`. Use for context that shouldn't be visible to the user (e.g., the channel that opened the modal, the resource being edited).
- **`external_id`** (string) — your own ID for the view. Lets you find/update the view later via `views.update` without tracking Slack's `view_id`.
- **`notify_on_close`** (boolean) — fire a `view_closed` event when the user dismisses the modal. Default `false`.
- **`clear_on_close`** (boolean) — close the entire modal stack (not just the current view) when the user cancels. Useful for multi-step flows.
- **`callback_id`** (string) — your handler key for `view_submission` events. Required if you process submissions.

**Composes well with:** [P5](p05-approval.md) (open a comment/edit modal from a button), [P9](p09-welcome.md) (run a richer setup flow), [P7](p07-task-list.md) (interactive checklist via `checkboxes`).

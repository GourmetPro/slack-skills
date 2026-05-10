# Block Kit Reference — Blocks, Elements, Composition Objects

Dense reference of every block type, element, and composition object. Read the section that matches what you're using, not the whole file. All examples are valid JSON.

## Table of contents

**Blocks** (top-level layout components)
- [section](#section)
- [header](#header)
- [divider](#divider)
- [context](#context)
- [actions](#actions)
- [input](#input) (modals only)
- [image](#image)
- [video](#video)
- [rich_text](#rich_text)
- [file](#file)
- [markdown](#markdown)
- [alert](#alert)
- [table](#table)
- [context_actions](#context_actions)
- [card](#card)
- [carousel](#carousel)
- [task_card](#task_card)
- [plan](#plan)

**Block elements** (interactive bits inside blocks)
- [button](#button)
- [Date/time pickers](#datetime-pickers): datepicker, timepicker, datetimepicker
- [Select menus](#select-menus): static, external, users, channels, conversations + multi variants
- [checkboxes](#checkboxes)
- [radio_buttons](#radio-buttons)
- [overflow](#overflow)
- [Text inputs](#text-inputs): plain_text_input, email_input, url_input, number_input
- [file_input](#file-input)
- [image element](#image-element)
- [workflow_button](#workflow-button)
- [rich_text_input](#rich-text-input)

**Composition objects** (sub-pieces inside blocks/elements)
- [text object](#text-object)
- [confirmation dialog](#confirmation-dialog)
- [option](#option), [option_group](#option-group)
- [dispatch_action_config](#dispatch-action-config)
- [slack_file](#slack-file)

---

## Blocks

### section

The workhorse. Use for almost any text content.

**Required:** either `text` OR `fields` (or both)

**Constraints:**
- `text.text`: max 3000 chars
- `fields`: max 10 entries, each max 2000 chars. Renders as 2-column layout.
- One `accessory` element allowed, displayed on the right side.
- `block_id` is optional, max 255 chars.

**When to use:** body text, key-value pairs (via fields), text-with-image, text-with-button.

**Gotchas:**
- Fields render in column-major order on desktop (top-to-bottom, then next column). On mobile, single column.
- The accessory only takes ONE element — for a row of buttons, use an `actions` block instead.

**Example:**
```json
{
  "type": "section",
  "text": { "type": "mrkdwn", "text": "*Campaign:* Q2 Launch\nStatus: live" },
  "accessory": {
    "type": "button",
    "text": { "type": "plain_text", "text": "View" },
    "url": "https://app.example.com/campaigns/123",
    "action_id": "view_campaign"
  }
}
```

---

### header

Big bold title. Use sparingly — one per message at most.

**Required:** `text` (must be `plain_text`)

**Constraints:**
- `text.text`: max 150 chars
- `text.type` must be `plain_text` — mrkdwn is rejected

**When to use:** the title of the message. "Daily Digest", "Approval Required", "Q2 Launch — Week 3 Recap".

**Gotchas:**
- Emoji works in plain_text (`emoji: true` is the default).
- No mrkdwn means no bold-within-bold, no links. Headers are already bold.

**Example:**
```json
{
  "type": "header",
  "text": { "type": "plain_text", "text": "Daily Digest — May 10, 2026" }
}
```

---

### divider

Visual line separator. Free, use generously.

**Example:**
```json
{ "type": "divider" }
```

---

### context

Small grey footer-style text + small images. Use for metadata.

**Required:** `elements` array

**Constraints:**
- `elements`: max 10 (mix of text and image elements)

**When to use:** "Posted by @bot at 9:00 UTC", small avatar + name combos, source attribution, "Last updated…".

**Example:**
```json
{
  "type": "context",
  "elements": [
    { "type": "image", "image_url": "https://example.com/bot.png", "alt_text": "Bot avatar" },
    { "type": "mrkdwn", "text": "Posted by *Campaigns Bot* • <!date^1714915200^{date_short_pretty}|May 5>" }
  ]
}
```

---

### actions

Row of interactive elements. The interactive workhorse.

**Required:** `elements` array

**Constraints:**
- `elements`: max 25
- All elements must be interactive types (no plain images, no text)

**Allowed element types:** button, static_select / external_select / users_select / channels_select / conversations_select (+ multi_ variants), datepicker, timepicker, datetimepicker, checkboxes, radio_buttons, overflow, workflow_button, rich_text_input.

**When to use:** approve/reject buttons, multi-button toolbars, a single dropdown for selection.

**Gotchas:**
- Layout wraps automatically based on element widths and viewport.
- Each element needs a unique `action_id` if you want to handle clicks separately.

**Example:**
```json
{
  "type": "actions",
  "elements": [
    {
      "type": "button",
      "text": { "type": "plain_text", "text": "Approve" },
      "style": "primary",
      "action_id": "approve_request",
      "value": "req_123"
    },
    {
      "type": "button",
      "text": { "type": "plain_text", "text": "Reject" },
      "style": "danger",
      "action_id": "reject_request",
      "value": "req_123"
    }
  ]
}
```

---

### input

Form input wrapper — **modals only**. Will be rejected in regular messages and App Home.

**Required:** `label` and `element`

**Optional:** `hint`, `optional` (boolean), `dispatch_action` (boolean), `block_id`

**Allowed element types:** plain_text_input, email_input, url_input, number_input, checkboxes, radio_buttons, all select/multi-select variants, datepicker, timepicker, datetimepicker, file_input, rich_text_input.

**Gotchas:**
- `dispatch_action: true` makes the input fire `block_actions` events on every change (not just submit). Costs more event traffic — use only when you need live validation.
- The submitted value comes back in `view.state.values[block_id][action_id]`.

**Example:**
```json
{
  "type": "input",
  "block_id": "name_block",
  "label": { "type": "plain_text", "text": "Campaign name" },
  "element": {
    "type": "plain_text_input",
    "action_id": "name_input",
    "max_length": 80
  }
}
```

---

### image

Standalone image, full width.

**Required:** `alt_text` AND one of `image_url` or `slack_file`

**Constraints:**
- `alt_text`: max 2000 chars
- `image_url`: must be HTTPS, publicly accessible OR use `slack_file` for private images uploaded to Slack
- `title.text`: optional, max 2000 chars, plain_text only

**Gotchas:**
- Slack caches and resizes images. Don't expect pixel-perfect rendering.
- For private/internal images, upload to Slack first via `files.upload`, then reference via `slack_file: { "id": "F123ABC" }`.

**Example:**
```json
{
  "type": "image",
  "title": { "type": "plain_text", "text": "Q2 signups" },
  "image_url": "https://charts.example.com/q2.png",
  "alt_text": "Bar chart showing Q2 signups by week, peaking in week 3"
}
```

---

### video

Embedded video player.

**Required:** `video_url`, `thumbnail_url`, `alt_text`, `title`

**Optional:** `title_url`, `description`, `provider_name`, `provider_icon_url`, `author_name`, `block_id`

**Gotchas:**
- App needs the `links.embed:write` scope.
- `video_url` must come from a domain on Slack's allowlist OR your app's allowed unfurl domains.

**Example:**
```json
{
  "type": "video",
  "title": { "type": "plain_text", "text": "Q2 launch retro" },
  "video_url": "https://example.com/video/q2-retro.mp4",
  "thumbnail_url": "https://example.com/video/q2-retro-thumb.jpg",
  "alt_text": "Q2 launch retrospective video"
}
```

---

### rich_text

Mixed-formatting prose block. Best when you need lists, code blocks, or quotes alongside regular text. Verbose to construct — only reach for it when `mrkdwn` in a section won't suffice.

**Required:** `elements` array

**Sub-element types:**
- `rich_text_section` — inline content
- `rich_text_list` — ordered or bullet list
- `rich_text_preformatted` — code block
- `rich_text_quote` — blockquote

**`rich_text_section` element types:**
- `text` (with optional `style: { bold, italic, strike, code }`)
- `link` (with `url`, optional `text`, optional `style`)
- `user` (`user_id`)
- `channel` (`channel_id`)
- `emoji` (`name`)
- `date` (`timestamp`, `format`, `fallback`)

**`rich_text_list` fields:**
- `style`: `"ordered"` or `"bullet"`
- `elements`: array of `rich_text_section` (each is one list item)
- `indent`: 0–7
- `border`: 0 or 1

**Newer additions:** syntax-highlighted code blocks (`language` field on `rich_text_preformatted`), tables, task lists, dividers within rich_text, variable-sized headers. Verify the current schema in Slack docs before relying on these — they're recent and may still be evolving.

**Example (bullet list with mixed inline styles):**
```json
{
  "type": "rich_text",
  "elements": [
    {
      "type": "rich_text_section",
      "elements": [
        { "type": "text", "text": "Release notes for ", "style": { "bold": true } },
        { "type": "text", "text": "v2.4.0:" }
      ]
    },
    {
      "type": "rich_text_list",
      "style": "bullet",
      "elements": [
        {
          "type": "rich_text_section",
          "elements": [{ "type": "text", "text": "New: per-channel notification preferences" }]
        },
        {
          "type": "rich_text_section",
          "elements": [
            { "type": "text", "text": "Breaking: renamed " },
            { "type": "text", "text": "campaign_id", "style": { "code": true } },
            { "type": "text", "text": " to " },
            { "type": "text", "text": "campaign_uuid", "style": { "code": true } }
          ]
        }
      ]
    }
  ]
}
```

---

### file

Display info about a remote file uploaded to Slack.

**Required:** `external_id`, `source: "remote"`

**When to use:** when an external file (Box, Dropbox, etc.) has been registered with Slack via `files.remote.add` and should be displayed in the message.

**Gotchas:** rare. Only matters for apps integrating remote file sources.

**Example:**
```json
{
  "type": "file",
  "external_id": "ABCD1",
  "source": "remote"
}
```

---

### markdown

Pure markdown text. Designed for AI/LLM-generated content where standard markdown rendering matters — `mrkdwn`-in-section is fine for hand-written messages.

**Required:**
- `type`: `"markdown"`
- `text`: standard markdown string

**Constraints:**
- Total `text` across all `markdown` blocks in a single payload: 12,000 chars
- `block_id` is silently ignored

**Supported:** bold, italic, links, ordered/unordered lists, strikethrough, headers (all render same size), inline code, blockquotes, fenced code blocks (with syntax highlighting via fence info string), horizontal rules, tables, task lists, images (rendered as hyperlinks).

**Example:**
```json
{ "type": "markdown", "text": "**Result:** found 3 matches in the documentation" }
```

---

### alert

Pre-styled banner for warnings, info, errors, success.

**Required:**
- `type`: `"alert"`
- `text`: text object (`plain_text` or `mrkdwn`)

**Optional:**
- `level`: `"default"` (default), `"info"`, `"warning"`, `"error"`, `"success"`
- `block_id`

**When to use:** standalone notice that should visually pop. For richer context (header + body + actions), use a section + actions instead.

**Example:**
```json
{
  "type": "alert",
  "level": "warning",
  "text": {
    "type": "mrkdwn",
    "text": "Build failed on `main`. Logs: <https://ci.example.com/build/123|view>"
  }
}
```

---

### table

Tabular data. One table per message.

**Required:**
- `type`: `"table"`
- `rows`: array of row arrays. Each row is an array of cells.

**Optional:**
- `column_settings`: array, max 20 entries. Each: `{ "align": "left" | "center" | "right", "is_wrapped": boolean }`. Defaults: `align: "left"`, `is_wrapped: false`.
- `block_id`: max 255 chars, unique per message

**Cell types:**
- `raw_text`: `{ "type": "raw_text", "text": "..." }`
- `rich_text`: `{ "type": "rich_text", "elements": [...] }` — supports inline formatting, links, mentions, emoji

**Constraints:**
- Max 100 rows, max 20 cells per row
- One table per message

**Example:**
```json
{
  "type": "table",
  "column_settings": [{}, { "align": "right" }],
  "rows": [
    [
      { "type": "raw_text", "text": "Campaign" },
      { "type": "raw_text", "text": "Signups" }
    ],
    [
      { "type": "raw_text", "text": "Spring Launch" },
      { "type": "raw_text", "text": "342" }
    ]
  ]
}
```

---

### context_actions

Row of feedback / icon buttons. Stricter than `actions` — only specific element types accepted.

**Required:**
- `type`: `"context_actions"`
- `elements`: array, max 5

**Optional:** `block_id` (max 255 chars)

**Allowed elements:** feedback buttons, `icon_button`. Regular `button` elements are NOT accepted — use a regular [actions](#actions) block for those.

**When to use:** small toolbar of meta-actions (👍 / 👎 / Copy / Delete) that don't deserve full button width.

**Example:**
```json
{
  "type": "context_actions",
  "elements": [
    {
      "type": "icon_button",
      "icon": "trash",
      "text": { "type": "plain_text", "text": "Delete" },
      "action_id": "delete_message",
      "value": "msg_123"
    }
  ]
}
```

---

### card

Single rich content tile — icon, title, hero image, body, optional buttons.

**Required:**
- `type`: `"card"`
- At least one of: `hero_image`, `title`, `actions`, or `body`

**Optional:**
- `icon`: image object
- `hero_image`: image object
- `title`: mrkdwn text, max 150 chars
- `subtitle`: mrkdwn text, max 150 chars
- `body`: mrkdwn text, max 200 chars
- `actions`: array of button elements
- `block_id`

**When to use:** as a child of a [carousel](#carousel) block, or standalone for a tile-style preview.

**Example:**
```json
{
  "type": "card",
  "icon": {
    "type": "image",
    "image_url": "https://logos.example.com/spring.png",
    "alt_text": "Spring Launch icon"
  },
  "title": { "type": "mrkdwn", "text": "Spring Launch" },
  "subtitle": { "type": "mrkdwn", "text": "Launched May 1 — 342 signups" },
  "body": { "type": "mrkdwn", "text": "Top performer this week. +18% WoW." },
  "actions": [
    {
      "type": "button",
      "text": { "type": "plain_text", "text": "Open" },
      "url": "https://app.example.com/c/1",
      "action_id": "open_campaign"
    }
  ]
}
```

---

### carousel

Swipeable horizontal collection of [card](#card) blocks.

**Required:**
- `type`: `"carousel"`
- `elements`: array of `card` blocks. 1–10 cards.

**Optional:** `block_id`

**Example:**
```json
{
  "type": "carousel",
  "elements": [
    {
      "type": "card",
      "title": { "type": "mrkdwn", "text": "Spring Launch" },
      "body": { "type": "mrkdwn", "text": "342 signups (+18% WoW)" }
    },
    {
      "type": "card",
      "title": { "type": "mrkdwn", "text": "Q2 Reactivation" },
      "body": { "type": "mrkdwn", "text": "187 replies (+9% WoW)" }
    }
  ]
}
```

---

### task_card

Single-task display with status, output, and source attribution. Typically a child of a [plan](#plan) block, but works standalone.

**Required:**
- `type`: `"task_card"`
- `task_id`: string
- `title`: plain text string

**Optional:**
- `status`: `"pending"` | `"in_progress"` | `"complete"` | `"error"`
- `details`: a `rich_text` object — what the task is doing
- `output`: a `rich_text` object — result
- `sources`: array of `{ "type": "url", "url": "...", "text": "..." }` — citations
- `block_id`: max 255 chars

**When to use:** AI/agent task progress, build/job step status, multi-stage workflow update.

**Example:**
```json
{
  "type": "task_card",
  "task_id": "fetch_weather",
  "title": "Fetching weather data",
  "status": "complete",
  "output": {
    "type": "rich_text",
    "elements": [
      {
        "type": "rich_text_section",
        "elements": [{ "type": "text", "text": "Found weather data for Chicago" }]
      }
    ]
  },
  "sources": [{ "type": "url", "url": "https://weather.com/", "text": "weather.com" }]
}
```

---

### plan

Collection of `task_card`s representing a plan or multi-step process.

**Required:**
- `type`: `"plan"`
- `title`: plain text

**Optional:**
- `tasks`: array of task-card-shaped objects (same fields as [task_card](#task_card), can omit `type`)
- `block_id`: max 255 chars

**When to use:** showing an AI agent's reasoning steps, a deploy pipeline, a multi-stage approval flow. The list of tasks updates over time.

**Example:**
```json
{
  "type": "plan",
  "title": "Generating weekly digest",
  "tasks": [
    { "task_id": "fetch_data", "title": "Pull campaign metrics", "status": "complete" },
    { "task_id": "summarize", "title": "Summarize top performers", "status": "in_progress" },
    { "task_id": "format", "title": "Format for Slack", "status": "pending" }
  ]
}
```

---

## Block elements

### button

**Required:** `text` (plain_text, max 75 chars)

**Optional fields:**
- `action_id` — required if not a link button (i.e., no `url`)
- `url` — makes it a link button (no handler needed; clicking opens the URL)
- `value` — arbitrary string passed to the handler
- `style`: `"primary"` (green) or `"danger"` (red); default style if omitted
- `confirm` — confirmation dialog
- `accessibility_label` — overrides screen-reader text

**Example (link button):**
```json
{
  "type": "button",
  "text": { "type": "plain_text", "text": "Open dashboard" },
  "url": "https://app.example.com/dashboard",
  "action_id": "open_dashboard"
}
```

**Example (action button with confirm):**
```json
{
  "type": "button",
  "style": "danger",
  "text": { "type": "plain_text", "text": "Delete" },
  "action_id": "delete_record",
  "value": "rec_123",
  "confirm": {
    "title": { "type": "plain_text", "text": "Delete this record?" },
    "text": { "type": "mrkdwn", "text": "This can't be undone." },
    "confirm": { "type": "plain_text", "text": "Delete" },
    "deny": { "type": "plain_text", "text": "Cancel" },
    "style": "danger"
  }
}
```

### Datetime pickers

**datepicker:**
```json
{
  "type": "datepicker",
  "action_id": "select_date",
  "initial_date": "2026-05-10",
  "placeholder": { "type": "plain_text", "text": "Pick a date" }
}
```

**timepicker:**
```json
{
  "type": "timepicker",
  "action_id": "select_time",
  "initial_time": "09:00",
  "timezone": "America/New_York",
  "placeholder": { "type": "plain_text", "text": "Pick a time" }
}
```

**datetimepicker:**
```json
{
  "type": "datetimepicker",
  "action_id": "select_datetime",
  "initial_date_time": 1746864000
}
```

(`initial_date_time` is a Unix timestamp in seconds.)

### Select menus

Single-select variants:

- **static_select** — options defined inline
- **external_select** — options loaded from your app's options URL
- **users_select** — pick a workspace member
- **channels_select** — pick a public channel
- **conversations_select** — pick any conversation (channel, DM, group)

**Example (static_select):**
```json
{
  "type": "static_select",
  "action_id": "select_priority",
  "placeholder": { "type": "plain_text", "text": "Pick a priority" },
  "options": [
    { "text": { "type": "plain_text", "text": "High" }, "value": "high" },
    { "text": { "type": "plain_text", "text": "Medium" }, "value": "medium" },
    { "text": { "type": "plain_text", "text": "Low" }, "value": "low" }
  ]
}
```

Multi-select variants — same as above but prefixed `multi_` (e.g., `multi_static_select`, `multi_users_select`). Multi-select adds:

- `initial_options` (array)
- `initial_users` / `initial_channels` / `initial_conversations` (for the typed variants)
- `max_selected_items` (number)

### checkboxes

```json
{
  "type": "checkboxes",
  "action_id": "select_tags",
  "options": [
    { "text": { "type": "plain_text", "text": "Urgent" }, "value": "urgent" },
    { "text": { "type": "plain_text", "text": "Customer-facing" }, "value": "cx" }
  ]
}
```

### radio_buttons

Max 10 options.

```json
{
  "type": "radio_buttons",
  "action_id": "pick_one",
  "options": [
    { "text": { "type": "plain_text", "text": "Option A" }, "value": "a" },
    { "text": { "type": "plain_text", "text": "Option B" }, "value": "b" }
  ]
}
```

### overflow

A "..." menu with up to 5 items. Use for secondary actions that don't deserve their own button.

```json
{
  "type": "overflow",
  "action_id": "row_more_actions",
  "options": [
    { "text": { "type": "plain_text", "text": "Edit" }, "value": "edit" },
    { "text": { "type": "plain_text", "text": "Archive" }, "value": "archive" },
    { "text": { "type": "plain_text", "text": "Delete" }, "value": "delete" }
  ]
}
```

### Text inputs

**plain_text_input:**
```json
{
  "type": "plain_text_input",
  "action_id": "comments",
  "multiline": true,
  "max_length": 1000,
  "placeholder": { "type": "plain_text", "text": "Anything to add?" }
}
```

Optional fields: `initial_value`, `min_length`, `max_length` (1–3000), `multiline`, `dispatch_action_config`, `focus_on_load`.

**email_input, url_input** — same shape as plain_text_input but with type validation.

**number_input** — same shape, plus `is_decimal_allowed` (boolean), `min_value`, `max_value` (string-encoded numbers).

### file_input

```json
{
  "type": "file_input",
  "action_id": "upload_attachments",
  "filetypes": ["jpg", "png", "pdf"],
  "max_files": 5
}
```

### image element

For use as a section accessory or inside a context block (different from the standalone `image` block).

```json
{
  "type": "image",
  "image_url": "https://example.com/avatar.png",
  "alt_text": "User avatar"
}
```

### workflow_button

Triggers a Workflow Builder workflow.

```json
{
  "type": "workflow_button",
  "text": { "type": "plain_text", "text": "Run workflow" },
  "workflow": {
    "trigger": {
      "url": "https://slack.com/shortcuts/Ft01...",
      "customizable_input_parameters": [
        { "name": "input_a", "value": "hello" }
      ]
    }
  },
  "action_id": "run_workflow",
  "style": "primary"
}
```

### rich_text_input

Free-form rich-text input field for modals.

```json
{
  "type": "rich_text_input",
  "action_id": "rich_notes",
  "placeholder": { "type": "plain_text", "text": "Detailed notes..." }
}
```

---

## Composition objects

### text object

Used everywhere there's text inside a block.

**mrkdwn variant:**
```json
{ "type": "mrkdwn", "text": "*bold* and _italic_ and a <https://example.com|link>" }
```

Optional: `verbatim` (boolean, disables Slack's auto-linking).

**plain_text variant:**
```json
{ "type": "plain_text", "text": "Plain text :sparkles:", "emoji": true }
```

`emoji: true` (default) renders `:emoji:` codes as actual emoji.

### confirmation dialog

Adds a "Are you sure?" step before an interactive element fires.

**Constraints:**
- `title.text`: max 100 chars
- `text.text`: max 300 chars
- `confirm.text`, `deny.text`: max 30 chars each

**Example:**
```json
{
  "title": { "type": "plain_text", "text": "Reject this draft?" },
  "text": { "type": "mrkdwn", "text": "The requester will be notified and the draft sent back." },
  "confirm": { "type": "plain_text", "text": "Reject" },
  "deny": { "type": "plain_text", "text": "Cancel" },
  "style": "danger"
}
```

**When to use:** destructive actions (delete, archive, send to all).

### option

Used inside select menus, checkboxes, radio_buttons, overflow.

```json
{
  "text": { "type": "plain_text", "text": "Spring Launch" },
  "value": "campaign_spring",
  "description": { "type": "plain_text", "text": "Launched May 1" }
}
```

**Constraints:**
- `text.text`: max 75 chars (mrkdwn allowed in radio/checkboxes)
- `value`: max 75 chars
- `description.text`: max 75 chars
- `url`: only allowed in overflow menus

### option_group

Groups options inside select menus.

```json
{
  "label": { "type": "plain_text", "text": "Active" },
  "options": [
    { "text": { "type": "plain_text", "text": "Spring Launch" }, "value": "c1" },
    { "text": { "type": "plain_text", "text": "Q2 Reactivation" }, "value": "c2" }
  ]
}
```

**Constraints:**
- `label.text`: max 75 chars
- `options`: max 100 entries

### dispatch_action_config

Controls when `plain_text_input` fires events.

```json
{
  "trigger_actions_on": ["on_enter_pressed"]
}
```

Valid values: `"on_enter_pressed"`, `"on_character_entered"`.

### slack_file

References a file uploaded to Slack (alternative to public `image_url`).

```json
{ "id": "F123ABC" }
```

Or by permalink:
```json
{ "url": "https://files.slack.com/..." }
```

(For overall limits — blocks per message/modal, character maxes, payload size — see SKILL.md's "Limits to internalize" table.)

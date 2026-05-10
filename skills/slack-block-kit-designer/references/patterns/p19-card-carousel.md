---
id: P19
name: Card carousel for selection
description: Swipeable horizontal browse — pick a template, recent campaigns, etc.
surface: message
interactive: true
---

# P19 — Card carousel for selection

**When to use:** the user needs to **pick one of a few rich tiles** — campaign templates, recent items to resume, plan tiers, suggested next actions. Cards are visual (icon, hero image, body, CTA) and the carousel is swipeable horizontally, so it shines on mobile. For a vertical scannable list of search results, use [P8](p08-search-results.md) instead.

```json
{
  "text": "3 templates to choose from — Welcome Series, Reactivation, or Win-back",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "Pick a template" }
    },
    {
      "type": "carousel",
      "elements": [
        {
          "type": "card",
          "icon": {
            "type": "image",
            "image_url": "https://logos.example.com/welcome.png",
            "alt_text": "Welcome Series icon"
          },
          "title": { "type": "mrkdwn", "text": "Welcome Series" },
          "subtitle": { "type": "mrkdwn", "text": "5-email sequence over 14 days" },
          "hero_image": {
            "type": "image",
            "image_url": "https://images.example.com/templates/welcome-hero.png",
            "alt_text": "Welcome Series preview"
          },
          "body": { "type": "mrkdwn", "text": "Onboard new signups with intro, primer, and a check-in." },
          "actions": [
            {
              "type": "button",
              "style": "primary",
              "text": { "type": "plain_text", "text": "Use template" },
              "action_id": "use_template",
              "value": "welcome_series"
            }
          ]
        },
        {
          "type": "card",
          "icon": {
            "type": "image",
            "image_url": "https://logos.example.com/reactivation.png",
            "alt_text": "Reactivation icon"
          },
          "title": { "type": "mrkdwn", "text": "Reactivation" },
          "subtitle": { "type": "mrkdwn", "text": "3-email sequence over 7 days" },
          "hero_image": {
            "type": "image",
            "image_url": "https://images.example.com/templates/reactivation-hero.png",
            "alt_text": "Reactivation preview"
          },
          "body": { "type": "mrkdwn", "text": "Re-engage subscribers who haven't opened in 90+ days." },
          "actions": [
            {
              "type": "button",
              "style": "primary",
              "text": { "type": "plain_text", "text": "Use template" },
              "action_id": "use_template",
              "value": "reactivation"
            }
          ]
        },
        {
          "type": "card",
          "icon": {
            "type": "image",
            "image_url": "https://logos.example.com/winback.png",
            "alt_text": "Win-back icon"
          },
          "title": { "type": "mrkdwn", "text": "Win-back" },
          "subtitle": { "type": "mrkdwn", "text": "2-email sequence over 5 days" },
          "hero_image": {
            "type": "image",
            "image_url": "https://images.example.com/templates/winback-hero.png",
            "alt_text": "Win-back preview"
          },
          "body": { "type": "mrkdwn", "text": "Last-chance offer for subscribers about to churn." },
          "actions": [
            {
              "type": "button",
              "style": "primary",
              "text": { "type": "plain_text", "text": "Use template" },
              "action_id": "use_template",
              "value": "winback"
            }
          ]
        }
      ]
    }
  ]
}
```

**Notes:**
- Limits: 1–10 cards per carousel. Card text caps: `title` 150, `subtitle` 150, `body` 200 chars.
- All three cards share `action_id: "use_template"` and differentiate via `value` — the handler reads `value` to know which template was picked. Same pattern as [P6](p06-poll.md).
- For a single rich tile (not a swipeable set), use a standalone `card` block — see the block reference in `../blocks.md`.
- Mobile-first shape. On desktop, carousel is still swipeable but a vertical list of sections may scan better — pick the surface based on where users actually read.

**Note to flag:** the calling app needs a handler registered for `use_template`. The `value` field carries the chosen template ID into the payload.

**Composes well with:** [P8](p08-search-results.md) (vertical alternative when items are scannable rather than browsable), [P13](p13-modal-form.md) (open a configuration modal after the user picks a card), [P9](p09-welcome.md) (welcome flow that ends with a "pick how you'd like to start" carousel).

---
id: P8
name: Search results
description: List of items with thumbnails — search hits, contact matches, etc.
surface: message
interactive: false
---

# P8 — Search results

**When to use:** showing a list of items with thumbnails (search hits, contact matches, etc.).

```json
{
  "text": "2 matches for Acme: Acme Beverage Co (Tokyo) and Acme Foods Ltd (London)",
  "blocks": [
    {
      "type": "header",
      "text": { "type": "plain_text", "text": "2 matches" }
    },
    { "type": "divider" },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*<https://crm.example.com/c/123|Acme Beverage Co>*\nTokyo, Japan • CEO: Takeda Hiroshi"
      },
      "accessory": {
        "type": "image",
        "image_url": "https://logos.example.com/acme.png",
        "alt_text": "Acme Beverage Co"
      }
    },
    { "type": "divider" },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*<https://crm.example.com/c/456|Acme Foods Ltd>*\nLondon, UK • CEO: Sarah Mendel"
      },
      "accessory": {
        "type": "image",
        "image_url": "https://logos.example.com/acme-foods.png",
        "alt_text": "Acme Foods Ltd"
      }
    }
  ]
}
```

**Notes:**
- Watch the 50-block limit — paginate if results exceed about 24 (each result is divider + section).
- For per-row actions (Open / Edit / Archive), add an `actions` block per result, or use an `overflow` element as the section accessory in place of the image.

**Composes well with:** an `actions` block for bulk actions, [P13](p13-modal-form.md) (open a row in a detail modal), [P19](p19-card-carousel.md) (when the items are rich tiles and the user picks one rather than scanning a list).

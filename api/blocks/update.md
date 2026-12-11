---
outline: deep
---

# Update Block

<ApiEndpoint method="PUT" path="/blocks/:id" />

Update an existing block. Only the attributes you include are changed.

## Attributes

| Attribute     | Type             | Description                                                                                                                                                                                                                                                                                       |
| ------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`        | enum             | `text`, `header`, `gallery`, `video`, `speakers`, `schedule`, `sponsors`, `organisers`, `location`, `countdown`, `mailinglist`, `live`, `custom`, `organisation-events`, `menu-organisation`, `link`, `message-text`, `message-image`. Prefer standard types; custom (raw HTML) is a last resort. |
| `status`      | enum             | `published`, `preview`, `deleted`, `hidden`. Block visibility status.                                                                                                                                                                                                                             |
| `order`       | number           |                                                                                                                                                                                                                                                                                                   |
| `content`     | string           | Fields without Types apply to all block types. On update, send the full object; it replaces the current content.                                                                                                                                                                                  |
| `blockLinkId` | number           | Types: link. ID of the block to show, from this workspace or its events (see get_event with pages.blocks). null removes the link.                                                                                                                                                                 |
| `categoryIds` | array of numbers |                                                                                                                                                                                                                                                                                                   |

> All attributes are optional.

## Request

::: code-group

```js [JavaScript]
import Confetti from 'confetti'

const confetti = new Confetti({ apiKey: 'your-key' })

const block = await confetti.blocks.update(210645, {
  type: 'text',
  status: 'published',
  order: 0,
  content: 'example',
})
```

```sh [cURL]
curl -X PUT "https://api.confetti.events/blocks/210645" \
  -H "Content-Type: application/json" \
  -H "Authorization: apikey your-key" \
  -d '{
  "data": {
    "type": "block",
    "id": "210645",
    "attributes": {
      "type": "text",
      "status": "published",
      "order": 0,
      "content": "example"
    }
  }
}'
```

:::

---
outline: deep
---

# Create Block

<ApiEndpoint method="POST" path="/blocks" />

Create a new block.

## Attributes

| Attribute     | Type             | Description                                                                                                                                                                                                                                                                                       |
| ------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type` *      | enum             | `text`, `header`, `gallery`, `video`, `speakers`, `schedule`, `sponsors`, `organisers`, `location`, `countdown`, `mailinglist`, `live`, `custom`, `organisation-events`, `menu-organisation`, `link`, `message-text`, `message-image`. Prefer standard types; custom (raw HTML) is a last resort. |
| `status` *    | enum             | `published`, `preview`, `deleted`, `hidden`. Block visibility status.                                                                                                                                                                                                                             |
| `order`       | number           |                                                                                                                                                                                                                                                                                                   |
| `content`     | string           | Fields without Types apply to all block types. On update, send the full object; it replaces the current content.                                                                                                                                                                                  |
| `blockLinkId` | number           | Types: link. ID of the block to show, from this workspace or its events (see get_event with pages.blocks). null removes the link.                                                                                                                                                                 |
| `pageId`      | number           |                                                                                                                                                                                                                                                                                                   |
| `eventId`     | number           |                                                                                                                                                                                                                                                                                                   |
| `workspaceId` | number           |                                                                                                                                                                                                                                                                                                   |
| `categoryIds` | array of numbers |                                                                                                                                                                                                                                                                                                   |

> Fields marked with **\*** are required.

## Request

::: code-group

```js [JavaScript]
import Confetti from 'confetti'

const confetti = new Confetti({ apiKey: 'your-key' })

const block = await confetti.blocks.create({
  type: 'text',
  status: 'published',
})
```

```sh [cURL]
curl -X POST "https://api.confetti.events/blocks" \
  -H "Content-Type: application/json" \
  -H "Authorization: apikey your-key" \
  -d '{
  "data": {
    "type": "block",
    "attributes": {
      "type": "text",
      "status": "published"
    }
  }
}'
```

:::

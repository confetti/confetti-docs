---
outline: deep
---

# Update Image

<ApiEndpoint method="PUT" path="/images/:id" />

Update an existing image. Only the attributes you include are changed.

## Attributes

| Attribute     | Type   | Description                                          |
| ------------- | ------ | ---------------------------------------------------- |
| `title`       | string |                                                      |
| `description` | string |                                                      |
| `link`        | string | URL the image links to, where the block shows links. |
| `alt`         | string | Alternative text for screen readers.                 |
| `order`       | number |                                                      |
| `width`       | number |                                                      |
| `height`      | number |                                                      |

> All attributes are optional.

## Request

::: code-group

```js [JavaScript]
import Confetti from 'confetti'

const confetti = new Confetti({ apiKey: 'your-key' })

const image = await confetti.images.update(4242, {
  title: 'example',
})
```

```sh [cURL]
curl -X PUT "https://api.confetti.events/images/4242" \
  -H "Content-Type: application/json" \
  -H "Authorization: apikey your-key" \
  -d '{
  "data": {
    "type": "image",
    "id": "4242",
    "attributes": {
      "title": "example"
    }
  }
}'
```

:::

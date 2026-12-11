---
outline: deep
---

# Create Event

<ApiEndpoint method="POST" path="/events" />

Create a new event.

## Attributes

| Attribute                | Type    | Description                                                                                                                                                                                                                                                                                    |
| ------------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name` *                 | string  |                                                                                                                                                                                                                                                                                                |
| `startDate` *            | string  |                                                                                                                                                                                                                                                                                                |
| `endDate`                | string  |                                                                                                                                                                                                                                                                                                |
| `status`                 | enum    | `draft`, `open`, `cancelled`. Event lifecycle status. 'draft' = unpublished/private, 'open' = published and live, 'cancelled' = cancelled. To publish a draft event, set status to 'open'; to unpublish, set it back to 'draft'. Publishing requires the event owner's account to be verified. |
| `signupType`             | enum    | `rsvp`, `tickets`                                                                                                                                                                                                                                                                              |
| `signupStartAt`          | string  |                                                                                                                                                                                                                                                                                                |
| `signupEndAt`            | string  |                                                                                                                                                                                                                                                                                                |
| `privacyVisibility`      | enum    | `everyone`, `invite`, `password`. Who can view the event page. 'everyone' = public, 'invite' = only invited guests with a valid invite, 'password' = requires the event password.                                                                                                              |
| `privacyAttendability`   | enum    | `everyone`, `invite`, `password`. Who can register / RSVP for the event. 'everyone' = anyone, 'invite' = requires a valid invite, 'password' = requires the event password.                                                                                                                    |
| `privacyPassword`        | string  | Password required to view/attend when privacyVisibility or privacyAttendability is 'password'.                                                                                                                                                                                                 |
| `rsvpLimit`              | number  |                                                                                                                                                                                                                                                                                                |
| `email`                  | string  |                                                                                                                                                                                                                                                                                                |
| `timeZone`               | string  |                                                                                                                                                                                                                                                                                                |
| `continuous`             | boolean |                                                                                                                                                                                                                                                                                                |
| `slug`                   | string  |                                                                                                                                                                                                                                                                                                |
| `primaryColor`           | string  | Main brand color (hex). Used for buttons, links, and accent elements. Must contrast against contrastColor (background).                                                                                                                                                                        |
| `contrastColor`          | string  | Background color (hex). Used for page backgrounds and button text. Must contrast against primaryColor.                                                                                                                                                                                         |
| `signupColor`            | string  | CTA/button color used on signup and payment forms (hex). Must contrast against white (#FFFFFF). Defaults to primaryColor.                                                                                                                                                                      |
| `textColor`              | string  | Default body text color (hex). Must contrast against contrastColor (background).                                                                                                                                                                                                               |
| `secondaryContrastColor` | string  | Secondary background color (hex). Used for alternate sections. Must contrast against primaryColor.                                                                                                                                                                                             |
| `hasAdvancedColors`      | boolean | When false, only primaryColor is used and other colors are auto-derived. When true, all colors are set independently.                                                                                                                                                                          |
| `fontNormal`             | string  | Google Fonts font family for body text (e.g. "Inter").                                                                                                                                                                                                                                         |
| `fontNormalCategory`     | string  | CSS font category: sans-serif, serif, or monospace.                                                                                                                                                                                                                                            |
| `fontNormalVariant`      | string  | Font variant/weight (e.g. "400", "600").                                                                                                                                                                                                                                                       |
| `fontHeading`            | string  | Google Fonts font family for headings (e.g. "Playfair Display").                                                                                                                                                                                                                               |
| `fontHeadingCategory`    | string  | CSS font category: sans-serif, serif, or monospace.                                                                                                                                                                                                                                            |
| `fontHeadingVariant`     | string  | Font weight and style (e.g. "700", "600italic").                                                                                                                                                                                                                                               |
| `buttonBorderRadius`     | number  | Button corner radius in pixels (e.g. 4 for square, 35 for rounded).                                                                                                                                                                                                                            |
| `customCss`              | string  | CSS on every event page. Last resort: prefer the color and font fields. Can break the page and is hard for organisers to undo; keep it small and tell the user.                                                                                                                                |
| `shareTitle`             | string  |                                                                                                                                                                                                                                                                                                |
| `shareDescription`       | string  |                                                                                                                                                                                                                                                                                                |
| `summary`                | string  |                                                                                                                                                                                                                                                                                                |
| `locale`                 | enum    | `en`, `sv`, `da`, `de`, `nb`, `fr`, `ja`. Language of the event page, emails and tickets: en (English), sv (Swedish), da (Danish), de (German), nb (Norwegian), fr (French), ja (Japanese).                                                                                                    |
| `emailSenderName`        | string  | Sender name shown on emails sent for the event. Falls back to the event name when empty.                                                                                                                                                                                                       |
| `smsSenderName`          | string  |                                                                                                                                                                                                                                                                                                |
| `calendarText`           | string  | Description added to calendar invites (.ics / Google Calendar) for the event. Falls back to summary when empty.                                                                                                                                                                                |
| `ticketsPerPurchase`     | number  |                                                                                                                                                                                                                                                                                                |
| `locationName`           | string  |                                                                                                                                                                                                                                                                                                |
| `locationPlace`          | object  | Location/venue details. Both formatted_address and geometry.location (lat/lng) are needed for the map to render. Without coordinates the map image will be broken.                                                                                                                             |
| `workspaceId`            | number  |                                                                                                                                                                                                                                                                                                |

> Fields marked with **\*** are required.

## Request

::: code-group

```js [JavaScript]
import Confetti from 'confetti'

const confetti = new Confetti({ apiKey: 'your-key' })

const event = await confetti.events.create({
  name: 'example',
  startDate: 'example',
  email: 'jane@example.com',
})
```

```sh [cURL]
curl -X POST "https://api.confetti.events/events" \
  -H "Content-Type: application/json" \
  -H "Authorization: apikey your-key" \
  -d '{
  "data": {
    "type": "event",
    "attributes": {
      "name": "example",
      "startDate": "example",
      "email": "jane@example.com"
    }
  }
}'
```

:::

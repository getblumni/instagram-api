<div align="center">

<img src=".github/images/blumni-logo.png" alt="Blumni logo" width="96">

# Blumni API

**Build on Instagram DMs, comments, contacts and posts.**

Send messages, launch comment-to-DM automations, schedule content and sync contacts over REST.

</div>

## Technical details

| | |
| :--- | :--- |
| Base URL | `https://api.blumni.com/api/v1` |
| Format | JSON over HTTPS |
| Authentication | `Authorization: Bearer <your-api-token>` |
| Reference | [Interactive docs](https://api.blumni.com/api_doc.html) · [Swagger file](https://api.blumni.com/api/v1/swagger_doc) |

## Quick start

> [!IMPORTANT]
> You need a Blumni account before calling the API. [Sign up free](https://app.blumni.com/register?utm_source=github&utm_medium=repo&utm_campaign=instagram-api), then connect your Instagram Business or Creator account in Blumni.

Owners and admins can copy the workspace's private API token from **Integrations → Private API**. Save it as an environment variable, then check which account it belongs to:

```bash
export BLUMNI_API_TOKEN="your-token"

curl https://api.blumni.com/api/v1/me \
  -H "Authorization: Bearer $BLUMNI_API_TOKEN"
```

The token gives access to the whole workspace. Use it only on your server, never in a browser, a mobile app or a committed file.

## Examples

### Send a DM

```bash
curl -X POST https://api.blumni.com/api/v1/messages \
  -H "Authorization: Bearer $BLUMNI_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "contact_username": "leah.morgan",
    "content": "Hi Leah! Your order is ready for pickup."
  }'
```

One request can reach up to 1,000 contacts. Messages go out in the background, and contacts who opted out are skipped.

### Turn comments into DMs

Send a link to everyone who comments GUIDE on a post. Get the post's `id` from `GET /medias`.

```bash
curl -X POST https://api.blumni.com/api/v1/medias/123/comment_to_dm \
  -H "Authorization: Bearer $BLUMNI_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "comment_options": {
      "comment_type": "comment_keywords",
      "comment_keywords": ["GUIDE"]
    },
    "conversion_link": { "url": "https://example.com/guide" }
  }'
```

### Schedule a post

Add the image with `POST /media_files`, then use the `id` it returns.

```bash
curl -X POST https://api.blumni.com/api/v1/medias \
  -H "Authorization: Bearer $BLUMNI_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "publish_media_type": "IMAGE",
    "media_file_id": 456,
    "caption": "The Day Bag drops at 11 AM.",
    "scheduled_at": "2027-01-15T11:00:00Z"
  }'
```

Leave out `scheduled_at` to save a draft, or send `"publish_now": true` to publish right away. Scheduling and publishing need the Instagram publishing permission on the connected account.

## What's in the API

| Area | Endpoints |
| :--- | :--- |
| 👥 **Contacts** | `/contacts` `/contact` `/folders` `/segments` `/contact_properties` |
| 💬 **Messaging** | `/messages` `/conversations` `/conversion_links` |
| 🔁 **Automations** | `/scenarios` `/scenario_folders` `/templates` `/automation` |
| 📣 **Campaigns** | `/campaigns` `/campaign_folders` |
| 📅 **Content** | `/medias` `/stories` `/media_files` |
| 🤖 **AI Agent** | `/agent` |
| ⚙️ **Instagram profile** | `/icebreakers` `/persistent_menu` `/settings/optout` |
| 🔔 **Webhooks** | `/webhook_subscriptions` `/webhook_events` |
| 🏢 **Workspace** | `/me` `/batch_tasks` `/partner` |

A *scenario* is an automation, and `medias` covers posts, Reels and carousels. The [interactive docs](https://api.blumni.com/api_doc.html) list every parameter and response.

## Webhooks

Get a `POST` to your HTTPS URL when something happens in the workspace:

```bash
curl -X POST https://api.blumni.com/api/v1/webhook_subscriptions \
  -H "Authorization: Bearer $BLUMNI_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/webhooks/blumni",
    "events": ["message.received", "comment.received"]
  }'
```

- **Verify each delivery.** `X-Blumni-Signature` is `sha256=` followed by the HMAC-SHA256 of `<X-Blumni-Timestamp>.<raw body>`, keyed with the subscription's secret.
- **Answer with a 2xx within 10 seconds.** Failed deliveries are retried up to 5 times. A `410` removes the subscription.

`GET /webhook_events` lists every event with a sample payload.

## Agencies

A partner token works across client accounts. Name the account with a header on each request, using an ID from `GET /partner/organizations`:

```http
X-Blumni-Organization: <organization-id>
```

See [Blumni for agencies](https://blumni.com/solutions/agencies).

## Errors and limits

Errors use the HTTP status and a JSON body:

```json
{
  "error": "unauthorized",
  "error_description": "Missing or invalid API key"
}
```

Every plan, including Free, can use the API, and paid plans have much higher limits. The allowance is shared with the [MCP server](https://blumni.com/product/mcp). Past it, the API returns `429` with a `Retry-After` header in seconds.

## Links

- Product page: https://blumni.com/product/api
- API reference: https://api.blumni.com/api_doc.html
- Pricing: https://blumni.com/pricing
- Help: [support@blumni.com](mailto:support@blumni.com)

Please don't post tokens or customer messages in a GitHub issue.

## License

The files in this repository are available under the [MIT License](LICENSE). The hosted Blumni service is proprietary and covered by its [Terms of Service](https://blumni.com/legal/terms-of-service).

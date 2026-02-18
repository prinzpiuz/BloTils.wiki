# API Reference

BloTils provides a REST API for all its features.

## Base URL

```
https://your-blotils-instance.com/api/v1
```

## Authentication

Most public endpoints (like likes) don't require authentication. Admin endpoints require session-based authentication.

## CORS

API endpoints support CORS for registered domains only. Requests from unregistered domains will be rejected.

---

## Endpoints

### Health Check

Check if the server is running.

```
GET /api/v1/ping
```

**Response:**

```json
{
  "status": "ok"
}
```

---

### Likes Counter

#### Get Like Count

Get the current like count for a page.

```
GET /api/v1/count_like?page={page_path}
```

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `page` | string | Yes | Page path (e.g., `/posts/my-article`) |

**Example Request:**

```sh
curl "https://blotils.example.com/api/v1/count_like?page=/posts/hello-world"
```

**Success Response (200):**

```json
{
  "success": true,
  "count": 42
}
```

**Error Response (400):**

```json
{
  "success": false,
  "message": "page parameter is required"
}
```

---

#### Submit Like

Submit a like for a page.

```
POST /api/v1/count_like
```

**Headers:**

| Header | Required | Description |
|--------|----------|-------------|
| `Content-Type` | Yes | Must be `application/json` |
| `Origin` | Yes | Must match a registered domain |

**Request Body:**

```json
{
  "page": "/posts/my-article"
}
```

**Example Request:**

```sh
curl -X POST https://blotils.example.com/api/v1/count_like \
  -H "Content-Type: application/json" \
  -H "Origin: https://myblog.com" \
  -d '{"page": "/posts/hello-world"}'
```

**Success Response (200):**

```json
{
  "success": true,
  "count": 43
}
```

**Already Liked Response (200):**

```json
{
  "success": false,
  "message": "Clap Already Counted",
  "count": 42
}
```

**Error Response (403):**

```json
{
  "success": false,
  "message": "Domain not registered"
}
```

---

## Error Codes

| HTTP Code | Meaning |
|-----------|---------|
| `200` | Success |
| `400` | Bad Request - Invalid parameters |
| `403` | Forbidden - Domain not registered or feature disabled |
| `404` | Not Found - Endpoint doesn't exist |
| `405` | Method Not Allowed |
| `429` | Too Many Requests - Rate limited |
| `500` | Internal Server Error |

---

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

| Endpoint | Limit |
|----------|-------|
| `GET /api/v1/count_like` | 100 requests/minute per IP |
| `POST /api/v1/count_like` | 10 requests/minute per IP |

When rate limited, you'll receive:

```json
{
  "success": false,
  "message": "Rate limit exceeded. Try again later."
}
```

---

## Domain Verification

All API requests are verified against registered domains:

1. The `Origin` header is checked against the domains list
2. If the domain is not registered, the request is rejected
3. If the feature (e.g., Likes) is disabled for that domain, the request is rejected

**Example Error:**

```json
{
  "success": false,
  "message": "Domain not registered"
}
```

---

## JavaScript Integration

The `BloTils.js` library handles all API calls automatically. You don't need to call the API directly unless you're building a custom integration.

```javascript
// BloTils.js handles this internally
window.blotils.get_likes();  // GET /api/v1/count_like
window.blotils.count_like(); // POST /api/v1/count_like
```

---

## cURL Examples

### Check Server Health

```sh
curl https://blotils.example.com/api/v1/ping
```

### Get Likes

```sh
curl "https://blotils.example.com/api/v1/count_like?page=/posts/hello"
```

### Submit Like

```sh
curl -X POST https://blotils.example.com/api/v1/count_like \
  -H "Content-Type: application/json" \
  -H "Origin: https://myblog.com" \
  -d '{"page": "/posts/hello"}'
```

---

## Webhook Support (Coming Soon)

Future versions will support webhooks for:

- New likes
- New comments
- Milestone notifications (e.g., 100 likes)

---

## What's Next?

- [BloTils.js Reference](BloTils-JS-Reference) - Client-side integration
- [Troubleshooting](Troubleshooting) - Common issues

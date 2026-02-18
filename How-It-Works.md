# How It Works

This page explains the architecture of BloTils and how the Likes Counter (Clap Counter) works.

## Architecture Overview

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Your Blog     │     │   BloTils.js    │     │  BloTils Server │
│  (Static Site)  │────▶│  (Client-Side)  │────▶│    (Go + SQLite)│
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                       │
        │   1. Page loads       │                       │
        │──────────────────────▶│                       │
        │                       │   2. GET /api/v1/     │
        │                       │      count_like       │
        │                       │──────────────────────▶│
        │                       │                       │
        │                       │   3. Returns count    │
        │                       │◀──────────────────────│
        │   4. Shows count      │                       │
        │◀──────────────────────│                       │
        │                       │                       │
        │   5. User clicks      │                       │
        │──────────────────────▶│                       │
        │                       │   6. POST /api/v1/    │
        │                       │      count_like       │
        │                       │──────────────────────▶│
        │                       │                       │
        │                       │   7. Returns new count│
        │                       │◀──────────────────────│
        │   8. Updates UI       │                       │
        │◀──────────────────────│                       │
```

## Components

### 1. BloTils Server (Backend)

The server is built with Go and uses SQLite for data storage. It handles:

- **API Endpoints**: REST API for likes, comments, etc.
- **Domain Verification**: Ensures requests come from registered domains
- **Rate Limiting**: Prevents spam and abuse
- **Admin Panel**: Web interface for managing domains and viewing stats

### 2. BloTils.js (Frontend)

A lightweight JavaScript library (~3KB minified) that:

- Automatically fetches the current like count on page load
- Handles user interactions (clicks)
- Manages UI state (liked/not liked, loading, error)
- Provides animations (heart pop, floating hearts)
- Prevents duplicate clicks (debouncing)

### 3. Your Blog (Integration)

Your static site includes:

- A button element with a specific ID
- The BloTils.js script with configuration
- Optional: Custom styling for the button

## Likes Counter Flow

### Initial Page Load

1. **Page loads** → BloTils.js initializes
2. **Script reads configuration** from `data-*` attributes
3. **GET request** to `/api/v1/count_like?page=/your-post-url`
4. **Server responds** with current like count
5. **UI updates** to show the count

### User Clicks Like

1. **User clicks** the like button
2. **Debounce check** prevents rapid clicks (300ms delay)
3. **POST request** to `/api/v1/count_like` with page URL
4. **Server checks**:
   - Is the domain registered?
   - Has this IP already liked this page?
5. **Server responds** with success/failure and new count
6. **UI updates**:
   - Button shows "liked" state
   - Count increments
   - Animations play (heart pop, floating hearts)

### Duplicate Prevention

BloTils prevents the same user from liking a page multiple times:

- **Server-side**: IP-based tracking (hashed for privacy)
- **Client-side**: Visual feedback shows already-liked state

## Data Storage

### Database Schema (Simplified)

```
domains
├── id
├── domain (e.g., "myblog.com")
├── likes_enabled
└── comments_enabled

likes
├── id
├── domain_id (foreign key)
├── page_path (e.g., "/posts/my-article")
├── ip_hash (privacy-preserving)
└── created_at
```

### Privacy Considerations

- **IP addresses are hashed** before storage
- **No cookies** are used for tracking
- **No personal data** is collected
- **Self-hosted** means you control all data

## API Request/Response

### Get Like Count

**Request:**
```
GET /api/v1/count_like?page=/posts/my-article
Host: your-blotils-instance.com
Origin: https://myblog.com
```

**Response:**
```json
{
  "success": true,
  "count": 42
}
```

### Submit Like

**Request:**
```
POST /api/v1/count_like
Host: your-blotils-instance.com
Origin: https://myblog.com
Content-Type: application/json

{
  "page": "/posts/my-article"
}
```

**Response (Success):**
```json
{
  "success": true,
  "count": 43
}
```

**Response (Already Liked):**
```json
{
  "success": false,
  "message": "Clap Already Counted",
  "count": 42
}
```

## Security Features

| Feature | Description |
|---------|-------------|
| **Domain Whitelist** | Only registered domains can use the API |
| **CORS Protection** | Requests validated against registered domains |
| **Rate Limiting** | Prevents API abuse |
| **IP Hashing** | Privacy-preserving duplicate detection |
| **Input Validation** | All inputs sanitized and validated |

## What's Next?

- [BloTils.js Reference](BloTils-JS-Reference) - Detailed script documentation
- [API Reference](API-Reference) - Full API documentation
- [Self-Hosting Guide](Self-Hosting-Guide) - Deploy your own instance

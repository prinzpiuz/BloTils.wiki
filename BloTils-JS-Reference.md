# BloTils.js Reference

BloTils.js is the client-side JavaScript library that connects your static blog to your BloTils server.

## Installation

### Via jsDelivr CDN (Recommended)

```html
<script
  src="https://cdn.jsdelivr.net/gh/prinzpiuz/BloTils@v1.0.0/dist/BloTils.min.js"
  integrity="sha384-YOUR_HASH_HERE"
  crossorigin="anonymous"
  data-blotils_url="https://your-blotils-instance.com/"
  data-blotils_like_btn="blotils_like_btn">
</script>
```

### Self-Hosted

Download from [GitHub Releases](https://github.com/prinzpiuz/BloTils/releases) and host on your server:

```html
<script
  src="/path/to/BloTils.min.js"
  data-blotils_url="https://your-blotils-instance.com/"
  data-blotils_like_btn="blotils_like_btn">
</script>
```

## Configuration

Configuration is done via `data-*` attributes on the script tag:

| Attribute | Required | Default | Description |
|-----------|----------|---------|-------------|
| `data-blotils_url` | Yes | `https://blotils.com` | URL of your BloTils server |
| `data-blotils_like_btn` | No | `blotils_like_btn` | ID of the like button element |
| `data-blotils_count` | No | Auto-detected | ID of the count display element |

### Example

```html
<script
  src="https://cdn.jsdelivr.net/gh/prinzpiuz/BloTils@v1.0.0/dist/BloTils.min.js"
  data-blotils_url="https://my-blotils.example.com/"
  data-blotils_like_btn="my_custom_btn_id">
</script>
```

## HTML Structure

### Minimal Setup

```html
<button id="blotils_like_btn">Like</button>
<span data-blotils-count>0</span>
```

### Recommended Setup

```html
<div class="love-wrapper">
  <button id="blotils_like_btn" class="love-btn" aria-label="Like this post">
    <svg class="heart-icon" viewBox="0 0 24 24">
      <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 
        2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 
        3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 
        3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
    </svg>
  </button>
  <span class="love-count" data-blotils-count>0</span>
</div>
```

## Count Element Detection

BloTils.js automatically finds the count display element. It looks for (in order):

1. Element with ID specified in `data-blotils_count`
2. Element with class `.blotils-count`
3. Element with class `.love-count`
4. Element with attribute `[data-blotils-count]`

## CSS Classes

BloTils.js automatically adds/removes these classes:

| Class | Applied To | When |
|-------|------------|------|
| `.liked` | Button | User has liked the page |
| `.loading` | Button | Request in progress |
| `.error` | Button | Request failed |
| `.bump` | Count element | Count updated (for animation) |

### Example CSS

```css
/* Base button */
.love-btn {
  width: 56px;
  height: 56px;
  border: none;
  border-radius: 50%;
  background: #fef2f2;
  cursor: pointer;
}

/* Liked state */
.love-btn.liked .heart-icon {
  fill: #e53935;
}

/* Loading state */
.love-btn.loading {
  opacity: 0.7;
  pointer-events: none;
}

/* Error state */
.love-btn.error {
  animation: shake 0.4s ease;
}

/* Count bump animation */
.love-count.bump {
  animation: countBump 0.3s ease;
}

@keyframes countBump {
  50% { transform: scale(1.3); color: #e53935; }
}

@keyframes shake {
  25% { transform: translateX(-5px); }
  75% { transform: translateX(5px); }
}
```

## Built-in Animations

BloTils.js injects CSS for these animations automatically:

### Heart Pop

When the button is clicked, the heart icon "pops":

```css
@keyframes blotilsHeartPop {
  0% { transform: scale(1); }
  25% { transform: scale(1.3); }
  50% { transform: scale(0.9); }
  75% { transform: scale(1.1); }
  100% { transform: scale(1); }
}
```

### Floating Hearts

Small heart emojis float up from the button:

```css
@keyframes blotilsFloatUp {
  0% { opacity: 1; transform: translateY(0) scale(1); }
  100% { opacity: 0; transform: translateY(-80px) scale(0.5); }
}
```

### Count Bump

The count number briefly scales up:

```css
@keyframes blotilsCountBump {
  0% { transform: scale(1); }
  50% { transform: scale(1.3); color: #e53935; }
  100% { transform: scale(1); }
}
```

## JavaScript API

BloTils.js exposes a global `window.blotils` object:

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `window.blotils.base_url` | String | Configured server URL |
| `window.blotils.like_button` | Element | Reference to the button element |
| `window.blotils.initialized` | Boolean | Whether the script has initialized |

### Methods

#### `window.blotils.get_likes()`

Fetches the current like count from the server.

```javascript
// Refresh the count
await window.blotils.get_likes();
```

#### `window.blotils.count_like()`

Submits a like to the server.

```javascript
// Programmatically like the page
await window.blotils.count_like();
```

#### `window.blotils.refresh()`

Alias for `get_likes()`. Refreshes the count.

```javascript
window.blotils.refresh();
```

#### `window.blotils.getState()`

Returns the current state object.

```javascript
const state = window.blotils.getState();
console.log(state);
// { isLiked: true, count: 42, isLoading: false, hasError: false }
```

## Accessibility

BloTils.js automatically updates ARIA attributes:

| Attribute | Value |
|-----------|-------|
| `aria-pressed` | `true` when liked, `false` otherwise |
| `aria-label` | Updates to reflect current state |

Example:
```html
<!-- Before click -->
<button aria-pressed="false" aria-label="Like this. 42 likes">

<!-- After click -->
<button aria-pressed="true" aria-label="Liked. 43 likes">
```

## Error Handling

BloTils.js handles errors gracefully:

- **Network errors**: Button shows `.error` class, logs to console
- **Already liked**: Shows liked state, no error
- **Server errors**: Logs to console, UI remains functional

## Browser Support

BloTils.js supports all modern browsers:

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## File Sizes

| File | Size |
|------|------|
| `BloTils.js` | ~8 KB |
| `BloTils.min.js` | ~3 KB |
| `BloTils.min.js` (gzipped) | ~1.5 KB |

## Security

### Subresource Integrity (SRI)

Always use SRI when loading from CDN:

```html
<script
  src="https://cdn.jsdelivr.net/gh/prinzpiuz/BloTils@v1.0.0/dist/BloTils.min.js"
  integrity="sha384-YOUR_HASH_HERE"
  crossorigin="anonymous">
</script>
```

Get the latest SRI hash from the [GitHub Releases](https://github.com/prinzpiuz/BloTils/releases) page.

### Version Pinning

Always pin to a specific version:

```
✅ @v1.0.0  (specific version)
❌ @main    (unstable, may break)
❌ @latest  (not supported by jsDelivr for GitHub)
```

## What's Next?

- [API Reference](API-Reference) - Server API documentation
- [Self-Hosting Guide](Self-Hosting-Guide) - Deploy your own instance
- [Troubleshooting](Troubleshooting) - Common issues

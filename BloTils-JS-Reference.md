<html><head></head><body><h1>BloTils.js Reference</h1>
<p>BloTils.js is the client-side JavaScript library that connects your static blog to your BloTils server.</p>
<h2>Installation</h2>
<h3>Via jsDelivr CDN (Recommended)</h3>
<pre><code class="language-html">&lt;script
  src="https://cdn.jsdelivr.net/gh/prinzpiuz/BloTils@v1.0.0/dist/BloTils.min.js"
  integrity="sha384-YOUR_HASH_HERE"
  crossorigin="anonymous"
  data-blotils_url="https://your-blotils-instance.com/"
  data-blotils_like_btn="blotils_like_btn"&gt;
&lt;/script&gt;
</code></pre>
<h3>Self-Hosted</h3>
<p>Download from <a href="https://github.com/prinzpiuz/BloTils/releases">GitHub Releases</a> and host on your server:</p>
<pre><code class="language-html">&lt;script
  src="/path/to/BloTils.min.js"
  data-blotils_url="https://your-blotils-instance.com/"
  data-blotils_like_btn="blotils_like_btn"&gt;
&lt;/script&gt;
</code></pre>
<hr>
<h2>Configuration</h2>
<p>Configuration is done via <code>data-*</code> attributes on the script tag:</p>

Attribute | Required | Default | Description
-- | -- | -- | --
data-blotils_url | Yes | https://blotils.prinzpiuz.in | URL of your BloTils server
data-blotils_like_btn | No | blotils_like_btn | ID of the like button element
data-blotils_count | No | Auto-detected | ID of the count display element


<hr>
<h2>Security</h2>
<h3>Subresource Integrity (SRI)</h3>
<p>Always use SRI when loading from CDN:</p>
<pre><code class="language-html">&lt;script
  src="https://cdn.jsdelivr.net/gh/prinzpiuz/BloTils@v1.0.0/dist/BloTils.min.js"
  integrity="sha384-YOUR_HASH_HERE"
  crossorigin="anonymous"&gt;
&lt;/script&gt;
</code></pre>
<p>Get the latest SRI hash from the <a href="https://github.com/prinzpiuz/BloTils/releases">GitHub Releases</a> page.</p>
<h3>Version Pinning</h3>
<p>Always pin to a specific version:</p>
<pre><code>✅ @v1.0.0  (specific version)
❌ @main    (unstable, may break)
❌ @latest  (not supported by jsDelivr for GitHub)
</code></pre>
<hr>
<h2>Complete Example</h2>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;title&gt;My Blog Post&lt;/title&gt;
  &lt;style&gt;
    .love-wrapper {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      margin: 20px 0;
    }
    
    .love-btn {
      width: 56px;
      height: 56px;
      border: none;
      border-radius: 50%;
      background: #fef2f2;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      transition: transform 0.2s ease, background 0.2s ease;
    }
    
    .love-btn:hover {
      background: #fee2e2;
      transform: scale(1.05);
    }
    
    .love-btn .heart-icon {
      width: 28px;
      height: 28px;
      fill: #ccc;
      transition: fill 0.3s ease;
    }
    
    .love-btn.liked .heart-icon {
      fill: #e53935;
    }
    
    .love-btn.loading {
      opacity: 0.7;
      pointer-events: none;
    }
    
    .love-count {
      font-size: 1.25rem;
      font-weight: 600;
      color: #444;
    }
  &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;article&gt;
    &lt;h1&gt;My Amazing Blog Post&lt;/h1&gt;
    &lt;p&gt;Your content here...&lt;/p&gt;
    
    &lt;!-- Like Button --&gt;
    &lt;div class="love-wrapper"&gt;
      &lt;button id="blotils_like_btn" class="love-btn" aria-label="Like this post"&gt;
        &lt;svg class="heart-icon" viewBox="0 0 24 24"&gt;
          &lt;path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 
            2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 
            3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 
            3.78-3.4 6.86-8.55 11.54L12 21.35z"/&gt;
        &lt;/svg&gt;
      &lt;/button&gt;
      &lt;span class="love-count" data-blotils-count&gt;0&lt;/span&gt;
    &lt;/div&gt;
  &lt;/article&gt;

  &lt;!-- BloTils Script --&gt;
  &lt;script
    src="https://cdn.jsdelivr.net/gh/prinzpiuz/BloTils@v1.0.0/dist/BloTils.min.js"
    integrity="sha384-YOUR_HASH_HERE"
    crossorigin="anonymous"
    data-blotils_url="https://your-blotils-instance.com/"
    data-blotils_like_btn="blotils_like_btn"&gt;
  &lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<hr>
<h2>What's Next?</h2>
<ul>
<li><a href="https://claude.ai/chat/API-Reference">API Reference</a> - Server API documentation</li>
<li><a href="https://claude.ai/chat/Self-Hosting-Guide">Self-Hosting Guide</a> - Deploy your own instance</li>
<li><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a> - Common issues</li>
</ul></body></html># BloTils.js Reference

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

Download from [[GitHub Releases](https://github.com/prinzpiuz/BloTils/releases)](https://github.com/prinzpiuz/BloTils/releases) and host on your server:

```html
<script
  src="/path/to/BloTils.min.js"
  data-blotils_url="https://your-blotils-instance.com/"
  data-blotils_like_btn="blotils_like_btn">
</script>
```

---

## Configuration

Configuration is done via `data-*` attributes on the script tag:

| Attribute | Required | Default | Description |
|-----------|----------|---------|-------------|
| `data-blotils_url` | Yes | `https://blotils.prinzpiuz.in` | URL of your BloTils server |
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

---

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

---

## Multiple Count Displays

BloTils.js automatically updates **all elements** that match the count selectors. This is useful when you want to show the like count in multiple places (header, footer, sidebar, etc.).

```html
<!-- All of these will update automatically -->
<span data-blotils-count>0</span>
<div data-blotils-count>0</div>
<p>This post has <span data-blotils-count>0</span> likes</p>
<footer>
  <span class="love-count">0</span> people liked this
</footer>
```

### Count Element Detection

BloTils.js finds all elements matching (in this order):

1. `[data-blotils-count]` - attribute (recommended)
2. `.blotils-count` - class
3. `.love-count` - class
4. `#blotils_count` - ID (or custom ID from config)

---

## CSS Classes

BloTils.js automatically adds/removes these classes on the button:

| Class | When Applied |
|-------|--------------|
| `.liked` | User has liked the page |
| `.loading` | API request in progress |
| `.error` | API request failed |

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
  transition: transform 0.2s ease, background 0.2s ease;
}

.love-btn:hover {
  background: #fee2e2;
  transform: scale(1.05);
}

/* Heart icon */
.love-btn .heart-icon {
  width: 28px;
  height: 28px;
  fill: #ccc;
  transition: fill 0.3s ease;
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

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-5px); }
  75% { transform: translateX(5px); }
}
```

---

## Optional Animations

BloTils.js does not inject any styles. Add these CSS animations to enhance the user experience:

### Heart Pop Animation

```css
.love-btn.liked .heart-icon {
  animation: heartPop 0.4s ease;
}

@keyframes heartPop {
  0% { transform: scale(1); }
  25% { transform: scale(1.3); }
  50% { transform: scale(0.9); }
  75% { transform: scale(1.1); }
  100% { transform: scale(1); }
}
```

### Count Bump Animation

```css
.love-count {
  transition: transform 0.2s ease;
}

.love-count.bump {
  animation: countBump 0.3s ease;
}

@keyframes countBump {
  0% { transform: scale(1); }
  50% { transform: scale(1.3); color: #e53935; }
  100% { transform: scale(1); }
}
```

**Note:** To trigger the bump animation, add this JavaScript:

```javascript
// Listen for count changes
const countEl = document.querySelector('[data-blotils-count]');
const observer = new MutationObserver(() => {
  countEl.classList.remove('bump');
  void countEl.offsetWidth; // Force reflow
  countEl.classList.add('bump');
});
observer.observe(countEl, { childList: true });
```

### Floating Hearts Animation

```css
.floating-heart {
  position: absolute;
  pointer-events: none;
  font-size: 20px;
  animation: floatUp 1s ease-out forwards;
}

@keyframes floatUp {
  0% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
  100% {
    opacity: 0;
    transform: translateY(-80px) scale(0.5);
  }
}
```

```javascript
// Add floating hearts on click
document.getElementById('blotils_like_btn').addEventListener('click', () => {
  const hearts = ['❤️', '💕', '💗', '💖', '💓'];
  const btn = document.getElementById('blotils_like_btn');
  
  for (let i = 0; i < 5; i++) {
    setTimeout(() => {
      const heart = document.createElement('span');
      heart.className = 'floating-heart';
      heart.textContent = hearts[Math.floor(Math.random() * hearts.length)];
      heart.style.left = `${15 + Math.random() * 25}px`;
      heart.style.top = `${5 + Math.random() * 15}px`;
      btn.appendChild(heart);
      setTimeout(() => heart.remove(), 1000);
    }, i * 80);
  }
});
```

---

## JavaScript API

BloTils.js exposes a global `window.blotils` object:

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `window.blotils.count` | Number | Current like count (read-only) |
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

### Using `window.blotils.count`

Access the current count directly:

```javascript
// Get current count
console.log(window.blotils.count); // 42

// Use in custom logic
if (window.blotils.count > 100) {
  showCelebration();
}

// Display in custom element
document.getElementById('my-custom-counter').textContent = window.blotils.count;
```

---

## Accessibility

BloTils.js automatically updates ARIA attributes:

| Attribute | Value |
|-----------|-------|
| `aria-pressed` | `true` when liked, `false` otherwise |
| `aria-label` | Updates to reflect current state |
| `disabled` | `true` during loading |

Example:
```html
<!-- Before click -->
<button aria-pressed="false" aria-label="Like this. 42 likes">

<!-- After click -->
<button aria-pressed="true" aria-label="Liked. 43 likes">
```

---

## Error Handling

BloTils.js handles errors gracefully:

- **Network errors**: Button shows `.error` class, logs to console
- **Already liked**: Shows `.liked` state, no error
- **Server errors**: Logs to console, UI remains functional

---

## Browser Support

BloTils.js supports all modern browsers:

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

---

## File Sizes

| File | Size |
|------|------|
| `BloTils.js` | ~5 KB |
| `BloTils.min.js` | ~2 KB |
| `BloTils.min.js` (gzipped) | ~1 KB |

---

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

Get the latest SRI hash from the [[GitHub Releases](https://github.com/prinzpiuz/BloTils/releases)](https://github.com/prinzpiuz/BloTils/releases) page.

### Version Pinning

Always pin to a specific version:

```
✅ @v1.0.0  (specific version)
❌ @main    (unstable, may break)
❌ @latest  (not supported by jsDelivr for GitHub)
```

---

## Complete Example

```html
<!DOCTYPE html>
<html>
<head>
  <title>My Blog Post</title>
  <style>
    .love-wrapper {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      margin: 20px 0;
    }
    
    .love-btn {
      width: 56px;
      height: 56px;
      border: none;
      border-radius: 50%;
      background: #fef2f2;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      transition: transform 0.2s ease, background 0.2s ease;
    }
    
    .love-btn:hover {
      background: #fee2e2;
      transform: scale(1.05);
    }
    
    .love-btn .heart-icon {
      width: 28px;
      height: 28px;
      fill: #ccc;
      transition: fill 0.3s ease;
    }
    
    .love-btn.liked .heart-icon {
      fill: #e53935;
    }
    
    .love-btn.loading {
      opacity: 0.7;
      pointer-events: none;
    }
    
    .love-count {
      font-size: 1.25rem;
      font-weight: 600;
      color: #444;
    }
  </style>
</head>
<body>
  <article>
    <h1>My Amazing Blog Post</h1>
    <p>Your content here...</p>
    
    <!-- Like Button -->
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
  </article>

  <!-- BloTils Script -->
  <script
    src="https://cdn.jsdelivr.net/gh/prinzpiuz/BloTils@v1.0.0/dist/BloTils.min.js"
    integrity="sha384-YOUR_HASH_HERE"
    crossorigin="anonymous"
    data-blotils_url="https://your-blotils-instance.com/"
    data-blotils_like_btn="blotils_like_btn">
  </script>
</body>
</html>
```

---

## What's Next?

- [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) - Server API documentation
- [[Self-Hosting Guide](https://claude.ai/chat/Self-Hosting-Guide)](Self-Hosting-Guide) - Deploy your own instance
- [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) - Common issues
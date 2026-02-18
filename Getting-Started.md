# Getting Started

This guide will help you add BloTils to your static blog in under 5 minutes.

## Prerequisites

- A static blog (Hugo, Jekyll, Astro, 11ty, or plain HTML)
- A running BloTils instance (self-hosted or Docker)

## Step 1: Add the Like Button

Add this HTML where you want the like button to appear (typically at the end of your blog posts):

```html
<div class="love-wrapper">
  <button id="blotils_like_btn">❤️ Like</button>
  <span class="love-count" data-blotils-count>0</span>
</div>
```

## Step 2: Include the BloTils Script

Add the script tag before the closing `</body>` tag:

### Option A: Via CDN (Recommended)

```html
<script
  src="https://cdn.jsdelivr.net/gh/prinzpiuz/BloTils@v1.0.0/dist/BloTils.min.js"
  integrity="sha384-YOUR_HASH_HERE"
  crossorigin="anonymous"
  data-blotils_url="https://your-blotils-instance.com/"
  data-blotils_like_btn="blotils_like_btn">
</script>
```

### Option B: Self-Hosted

Download `BloTils.min.js` and host it on your server:

```html
<script
  src="/js/BloTils.min.js"
  data-blotils_url="https://your-blotils-instance.com/"
  data-blotils_like_btn="blotils_like_btn">
</script>
```

## Step 3: Configure Your Domain

1. Log in to your BloTils admin panel
2. Navigate to **Domains**
3. Add your blog's domain (e.g., `myblog.com`)
4. Enable the features you want (Likes, Comments, etc.)

## Complete Example

```html
<!DOCTYPE html>
<html>
<head>
  <title>My Blog Post</title>
</head>
<body>
  <article>
    <h1>My Amazing Blog Post</h1>
    <p>Your blog content here...</p>
    
    <!-- Like Button -->
    <div class="love-wrapper">
      <button id="blotils_like_btn">❤️ Like</button>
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

## Styled Version

Want a prettier like button? Here's a styled version with animations:

```html
<style>
  .love-wrapper {
    display: inline-flex;
    align-items: center;
    gap: 12px;
  }
  .love-btn {
    width: 56px;
    height: 56px;
    border: none;
    border-radius: 50%;
    background: #fef2f2;
    cursor: pointer;
    position: relative;
    overflow: visible;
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
  .love-count {
    font-size: 1.25rem;
    font-weight: 600;
    color: #444;
  }
</style>

<div class="love-wrapper">
  <button id="blotils_like_btn" class="love-btn">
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

## What's Next?

- [How It Works](How-It-Works) - Understand the architecture
- [BloTils.js Reference](BloTils-JS-Reference) - Customize the script
- [Self-Hosting Guide](Self-Hosting-Guide) - Deploy your own instance

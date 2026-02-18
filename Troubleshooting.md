# Troubleshooting

Common issues and their solutions.

---

## Client-Side Issues

### Like button doesn't work / Nothing happens on click

**Possible Causes:**

1. **Script not loaded**
   - Check browser console for 404 errors
   - Verify the script URL is correct

2. **Button ID mismatch**
   - Ensure `data-blotils_like_btn` matches your button's `id`
   ```html
   <!-- These must match -->
   <button id="blotils_like_btn">Like</button>
   <script data-blotils_like_btn="blotils_like_btn" ...>
   ```

3. **Domain not registered**
   - Log in to your BloTils admin panel
   - Add your domain under **Domains**
   - Enable **Likes** for that domain

**Debug Steps:**

```javascript
// Open browser console and check:
console.log(window.blotils);  // Should exist
console.log(window.blotils.like_button);  // Should be your button element
```

---

### CORS Error in Browser Console

**Error Message:**
```
Access to fetch at 'https://blotils.example.com/api/v1/count_like' 
from origin 'https://myblog.com' has been blocked by CORS policy
```

**Solutions:**

1. **Register your domain** in BloTils admin panel
2. **Check domain spelling** - must match exactly (including `www` or non-`www`)
3. **Check protocol** - `http://` vs `https://` must match

---

### Count shows 0 but likes were submitted

**Possible Causes:**

1. **Different page paths**
   - Likes are tracked per page path
   - `/posts/hello` and `/posts/hello/` are different paths

2. **Count element not found**
   - Ensure you have an element with `data-blotils-count` attribute
   ```html
   <span data-blotils-count>0</span>
   ```

---

### SVG icons not showing

**If using external SVG files:**

1. **Check Content-Type** - Server must return `image/svg+xml`
2. **Check file path** - Verify the SVG file exists at the specified path
3. **Add middleware** (for Go servers):
   ```go
   case strings.Contains(r.URL.Path, ".svg"):
       w.Header().Add("Content-Type", "image/svg+xml")
   ```

---

## Server-Side Issues

### "database is locked" Error

**Cause:** SQLite doesn't handle concurrent writes well.

**Solutions:**

1. **Ensure single instance** - Only run one BloTils instance per database
2. **Restart the application**
3. **Check for hanging queries**:
   ```sh
   # Find processes using the database
   fuser BloTils.db
   ```

---

### "createAdmin" command fails

**Check:**

1. **Database file exists**:
   ```sh
   ls -la BloTils.db
   ```

2. **Environment variables are set**:
   ```sh
   echo $BT_DBLOCATION
   ```

3. **Config file exists**:
   ```sh
   cat config.json
   ```

---

### Server won't start

**Common Issues:**

1. **Port already in use**:
   ```sh
   # Check what's using port 8000
   lsof -i :8000
   
   # Or use a different port in config.json
   ```

2. **Missing config.json**:
   ```sh
   # Create a basic config
   cat > config.json << 'EOF'
   {
       "AppConfig": {"Env": "dev"},
       "ServerConfig": {"Port": 8000},
       "DBConfig": {"DBLocation": "./BloTils.db"}
   }
   EOF
   ```

3. **Permission issues**:
   ```sh
   # Check file permissions
   ls -la BloTils.db config.json
   
   # Fix permissions
   chmod 644 config.json
   chmod 664 BloTils.db
   ```

---

## Docker Issues

### Container exits immediately

**Check logs:**
```sh
docker logs blotils
```

**Common causes:**

1. **Missing volumes**:
   ```sh
   # Ensure files exist
   touch BloTils.db
   
   # Ensure config.json exists
   ```

2. **Invalid config.json**:
   ```sh
   # Validate JSON
   cat config.json | python -m json.tool
   ```

---

### "permission denied" in container

**Solution:** The container runs as non-root. Ensure mounted files are readable:

```sh
chmod 644 config.json
chmod 664 BloTils.db
```

---

### Health check failing

**Check:**

```sh
# Test the health endpoint
curl http://localhost:8000/api/v1/ping

# Check container logs
docker logs blotils
```

---

## Email Issues

### Emails not sending

**Check:**

1. **SMTP is enabled**:
   ```sh
   echo $BT_SMTP_ENABLED  # Should be "true"
   ```

2. **SMTP credentials are correct**:
   ```sh
   # Test SMTP manually
   telnet smtp.example.com 587
   ```

3. **Check application logs** for SMTP errors

---

### Emails going to spam

**Solutions:**

1. **Set up SPF record** for your domain
2. **Set up DKIM** with your email provider
3. **Use a reputable SMTP provider** (SendGrid, Mailgun, AWS SES)

---

## Performance Issues

### Slow response times

**Possible Causes:**

1. **Large database**
   ```sh
   # Check database size
   ls -lh BloTils.db
   
   # Optimize with vacuum
   sqlite3 BloTils.db "VACUUM;"
   ```

2. **Missing indexes** (should be created by migrations)

3. **High traffic** - Consider:
   - Adding a reverse proxy with caching
   - Using a CDN for static files

---

## Getting Help

If you're still having issues:

1. **Check existing issues**: [GitHub Issues](https://github.com/prinzpiuz/BloTils/issues)
2. **Open a new issue** with:
   - BloTils version
   - Browser/OS information
   - Steps to reproduce
   - Error messages/screenshots
3. **Ask in Discussions**: [GitHub Discussions](https://github.com/prinzpiuz/BloTils/discussions)

---

## Debug Mode

Enable debug logging:

```sh
# Set environment
export BT_ENV=dev

# For Sentry debug
export BT_SENTRY_DEBUG=true
```

Check browser console for detailed BloTils.js logs.

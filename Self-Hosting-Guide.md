# Self-Hosting Guide

This guide covers how to deploy BloTils on your own server.

## Deployment Options

| Option | Best For | Difficulty |
|--------|----------|------------|
| [Docker](#docker-deployment) | Most users | Easy |
| [Docker Compose](#docker-compose) | Production | Easy |
| [Manual](#manual-deployment) | Custom setups | Medium |

---

## Docker Deployment

### Prerequisites

- Docker installed on your server
- A domain pointing to your server (optional but recommended)

### Quick Start

1. **Create required files:**

```sh
# Create an empty database file
touch BloTils.db

# Create config.json
cat > config.json << 'EOF'
{
    "AppConfig": {
        "Name": "BloTils",
        "Version": "1.0.0",
        "Env": "production",
        "BaseDirectory": "."
    },
    "ServerConfig": {
        "Host": "",
        "Port": 8000,
        "StaticFiles": "static"
    },
    "DBConfig": {
        "DBLocation": "./BloTils.db",
        "Vacuum": "full",
        "ForeignKeys": true
    },
    "SMTPConfig": {
        "Enabled": false
    },
    "SentryConfig": {
        "Enabled": false,
        "Debug": false
    }
}
EOF
```

2. **Run the container:**

```sh
docker run -d \
  --name blotils \
  -p 8000:8000 \
  -e BT_ENV=production \
  -v $(pwd)/BloTils.db:/blotils/BloTils.db \
  -v $(pwd)/config.json:/blotils/config.json \
  ghcr.io/prinzpiuz/blotils:latest
```

3. **Create an admin user:**

```sh
docker exec -it blotils /blotils/BloTils createAdmin
```

4. **Access the admin panel:**

Open `http://your-server:8000` in your browser.

---

## Docker Compose

For production deployments, use Docker Compose:

### 1. Create `docker-compose.yml`

```yaml
services:
  blotils:
    image: ghcr.io/prinzpiuz/blotils:latest
    container_name: blotils
    restart: unless-stopped
    ports:
      - "8000:8000"
    environment:
      BT_ENV: production
      BT_SMTP_ENABLED: "false"
      # Add SMTP config if needed:
      # BT_SMTP_HOST: smtp.example.com
      # BT_SMTP_PORT: 587
      # BT_SMTP_USERNAME: your_username
      # BT_SMTP_PASSWORD: your_password
    volumes:
      - ./BloTils.db:/blotils/BloTils.db
      - ./config.json:/blotils/config.json
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8000/api/v1/ping"]
      interval: 30s
      timeout: 3s
      start_period: 5s
      retries: 3
```

### 2. Start the service

```sh
# Create required files
touch BloTils.db

# Start
docker compose up -d

# Create admin user
docker compose exec blotils /blotils/BloTils createAdmin

# View logs
docker compose logs -f
```

### 3. With Reverse Proxy (Nginx)

```nginx
server {
    listen 80;
    server_name blotils.yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name blotils.yourdomain.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 4. With Traefik

```yaml
services:
  blotils:
    image: ghcr.io/prinzpiuz/blotils:latest
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.blotils.rule=Host(`blotils.yourdomain.com`)"
      - "traefik.http.routers.blotils.tls.certresolver=letsencrypt"
      - "traefik.http.services.blotils.loadbalancer.server.port=8000"
    # ... rest of config
```

---

## Manual Deployment

### Prerequisites

- Go 1.24+ installed
- SQLite3
- Git

### 1. Clone and Build

```sh
git clone https://github.com/prinzpiuz/BloTils.git
cd BloTils

go build -ldflags "-s -w" -o BloTils .
```

### 2. Configure

Create `.env` file:

```sh
# Application
BT_ENV=production
BT_BASE_URL=https://blotils.yourdomain.com

# Database
BT_DBLOCATION=./BloTils.db

# SMTP (optional)
BT_SMTP_ENABLED=false
BT_SMTP_HOST=
BT_SMTP_PORT=587
BT_SMTP_USERNAME=
BT_SMTP_PASSWORD=
BT_SMTP_FROM=noreply@yourdomain.com
BT_SMTP_FROMNAME=BloTils

# Sentry (optional)
BT_SENTRY_ENABLED=false
BT_SENTRY_DSN=
```

### 3. Run

```sh
# Source environment variables
export $(cat .env | xargs)

# Create admin user
./BloTils createAdmin

# Run the server
./BloTils
```

### 4. Systemd Service (Optional)

Create `/etc/systemd/system/blotils.service`:

```ini
[Unit]
Description=BloTils Server
After=network.target

[Service]
Type=simple
User=blotils
WorkingDirectory=/opt/blotils
EnvironmentFile=/opt/blotils/.env
ExecStart=/opt/blotils/BloTils
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and start:

```sh
sudo systemctl daemon-reload
sudo systemctl enable blotils
sudo systemctl start blotils
```

---

## Post-Deployment

### 1. Create Admin Account

```sh
# Docker
docker exec -it blotils /blotils/BloTils createAdmin

# Manual
./BloTils createAdmin
```

### 2. Add Your Domain

1. Log in to the admin panel
2. Go to **Domains**
3. Click **Add Domain**
4. Enter your blog's domain (e.g., `myblog.com`)
5. Enable desired features (Likes, Comments, etc.)

### 3. Update Your Blog

Add the BloTils script to your blog:

```html
<script
  src="https://cdn.jsdelivr.net/gh/prinzpiuz/BloTils@v1.0.0/dist/BloTils.min.js"
  data-blotils_url="https://blotils.yourdomain.com/"
  data-blotils_like_btn="blotils_like_btn">
</script>
```

---

## Updating

### Docker

```sh
docker pull ghcr.io/prinzpiuz/blotils:latest
docker compose down
docker compose up -d
```

### Manual

```sh
cd BloTils
git pull
go build -ldflags "-s -w" -o BloTils .
sudo systemctl restart blotils
```

---

## Backup

### Database

```sh
# Docker
docker cp blotils:/blotils/BloTils.db ./backup/BloTils.db

# Manual
cp /opt/blotils/BloTils.db ./backup/
```

### Automated Backup Script

```sh
#!/bin/bash
BACKUP_DIR="/backups/blotils"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p $BACKUP_DIR
docker cp blotils:/blotils/BloTils.db "$BACKUP_DIR/BloTils_$DATE.db"

# Keep only last 7 days
find $BACKUP_DIR -name "*.db" -mtime +7 -delete
```

---

## What's Next?

- [Configuration](Configuration) - All configuration options
- [Troubleshooting](Troubleshooting) - Common issues
- [API Reference](API-Reference) - REST API documentation

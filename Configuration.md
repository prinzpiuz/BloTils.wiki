# Configuration

BloTils can be configured via a JSON config file and environment variables.

## Configuration Methods

| Method | Priority | Best For |
|--------|----------|----------|
| Environment Variables | Highest | Secrets, deployment-specific values |
| `config.json` | Lower | Default settings, shared config |

Environment variables override `config.json` values.

---

## config.json

### Full Example

```json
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
        "Enabled": true
    },
    "SentryConfig": {
        "Enabled": false,
        "Debug": false
    }
}
```

### Sections

#### AppConfig

| Field | Type | Description |
|-------|------|-------------|
| `Name` | string | Application name |
| `Version` | string | Application version |
| `Env` | string | Environment: `dev`, `staging`, `production` |
| `BaseDirectory` | string | Base directory for relative paths |

#### ServerConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `Host` | string | `""` (all interfaces) | Server host to bind |
| `Port` | int | `8000` | Server port |
| `StaticFiles` | string | `"static"` | Static files directory |

#### DBConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `DBLocation` | string | `"./BloTils.db"` | SQLite database path |
| `Vacuum` | string | `"full"` | Vacuum mode: `full`, `incremental`, `none` |
| `ForeignKeys` | bool | `true` | Enable foreign key constraints |

#### SMTPConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `Enabled` | bool | `false` | Enable SMTP for emails |

#### SentryConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `Enabled` | bool | `false` | Enable Sentry error tracking |
| `Debug` | bool | `false` | Log Sentry events to console |

---

## Environment Variables

### Application

| Variable | Default | Description |
|----------|---------|-------------|
| `BT_ENV` | `dev` | Environment mode |
| `BT_BASE_URL` | `http://localhost:8000` | Base URL for generated links |

### Database

| Variable | Default | Description |
|----------|---------|-------------|
| `BT_DBLOCATION` | `./BloTils.db` | SQLite database file path |

### SMTP

| Variable | Default | Description |
|----------|---------|-------------|
| `BT_SMTP_ENABLED` | `false` | Enable/disable SMTP |
| `BT_SMTP_HOST` | - | SMTP server hostname |
| `BT_SMTP_PORT` | `587` | SMTP server port |
| `BT_SMTP_USERNAME` | - | SMTP authentication username |
| `BT_SMTP_PASSWORD` | - | SMTP authentication password |
| `BT_SMTP_FROM` | - | From email address |
| `BT_SMTP_FROMNAME` | `BloTils` | From display name |

### Sentry

| Variable | Default | Description |
|----------|---------|-------------|
| `BT_SENTRY_ENABLED` | `false` | Enable Sentry |
| `BT_SENTRY_DSN` | - | Sentry DSN URL |
| `BT_SENTRY_DEBUG` | `false` | Enable Sentry debug mode |

---

## Example .env File

```sh
# ===================
# Application
# ===================
BT_ENV=production
BT_BASE_URL=https://blotils.yourdomain.com

# ===================
# Database
# ===================
BT_DBLOCATION=./BloTils.db

# ===================
# SMTP Configuration
# ===================
BT_SMTP_ENABLED=true
BT_SMTP_HOST=smtp.sendgrid.net
BT_SMTP_PORT=587
BT_SMTP_USERNAME=apikey
BT_SMTP_PASSWORD=SG.xxxxxxxxxxxxxxxxxxxxx
BT_SMTP_FROM=noreply@yourdomain.com
BT_SMTP_FROMNAME=BloTils

# ===================
# Sentry (Optional)
# ===================
BT_SENTRY_ENABLED=false
BT_SENTRY_DSN=
BT_SENTRY_DEBUG=false
```

---

## SMTP Providers

BloTils works with any SMTP provider. Here are common configurations:

### SendGrid

```sh
BT_SMTP_HOST=smtp.sendgrid.net
BT_SMTP_PORT=587
BT_SMTP_USERNAME=apikey
BT_SMTP_PASSWORD=SG.your_api_key_here
```

### Mailgun

```sh
BT_SMTP_HOST=smtp.mailgun.org
BT_SMTP_PORT=587
BT_SMTP_USERNAME=postmaster@your-domain.mailgun.org
BT_SMTP_PASSWORD=your_mailgun_password
```

### AWS SES

```sh
BT_SMTP_HOST=email-smtp.us-east-1.amazonaws.com
BT_SMTP_PORT=587
BT_SMTP_USERNAME=your_ses_smtp_username
BT_SMTP_PASSWORD=your_ses_smtp_password
```

### Gmail (Not recommended for production)

```sh
BT_SMTP_HOST=smtp.gmail.com
BT_SMTP_PORT=587
BT_SMTP_USERNAME=your_email@gmail.com
BT_SMTP_PASSWORD=your_app_specific_password
```

> **Note**: Gmail requires an [App Password](https://support.google.com/accounts/answer/185833) if 2FA is enabled.

---

## Environment-Specific Configs

### Development

```json
{
    "AppConfig": {
        "Env": "dev"
    },
    "SMTPConfig": {
        "Enabled": false
    },
    "SentryConfig": {
        "Enabled": false
    }
}
```

### Production

```json
{
    "AppConfig": {
        "Env": "production"
    },
    "SMTPConfig": {
        "Enabled": true
    },
    "SentryConfig": {
        "Enabled": true,
        "Debug": false
    }
}
```

---

## Docker Configuration

When running in Docker, pass environment variables:

```sh
docker run -d \
  -e BT_ENV=production \
  -e BT_SMTP_ENABLED=true \
  -e BT_SMTP_HOST=smtp.sendgrid.net \
  -e BT_SMTP_PORT=587 \
  -e BT_SMTP_USERNAME=apikey \
  -e BT_SMTP_PASSWORD=SG.xxxxx \
  -v ./config.json:/blotils/config.json \
  ghcr.io/prinzpiuz/blotils:latest
```

Or use Docker Compose:

```yaml
services:
  blotils:
    image: ghcr.io/prinzpiuz/blotils:latest
    environment:
      BT_ENV: production
      BT_SMTP_ENABLED: "true"
      BT_SMTP_HOST: smtp.sendgrid.net
      BT_SMTP_PORT: 587
      BT_SMTP_USERNAME: apikey
      BT_SMTP_PASSWORD: ${SMTP_PASSWORD}  # From .env file
```

---

## What's Next?

- [API Reference](API-Reference) - REST API documentation
- [Troubleshooting](Troubleshooting) - Common issues

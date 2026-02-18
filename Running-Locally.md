# Running Locally

This guide covers how to set up BloTils for local development.

## Prerequisites

- **Go**: Version 1.24.1 or later
- **Git**: For cloning the repository
- **SQLite**: Usually pre-installed on most systems

## Quick Start

### 1. Clone the Repository

```sh
git clone https://github.com/prinzpiuz/BloTils.git
cd BloTils
```

### 2. Set Environment Variables

Create a `.env` file or export variables directly:

```sh
# Option A: Create .env file
cat > .env << 'EOF'
BT_ENV=dev
BT_BASE_URL=http://localhost:8000
BT_DBLOCATION=./BloTils.db
BT_SMTP_ENABLED=false
BT_SENTRY_ENABLED=false
EOF

# Source the variables
export $(cat .env | xargs)
```

```sh
# Option B: Export directly
export BT_ENV="dev"
export BT_BASE_URL="http://localhost:8000"
export BT_DBLOCATION="./BloTils.db"
export BT_SMTP_ENABLED="false"
```

### 3. Create Config File

Create `config.json` in the project root:

```json
{
    "AppConfig": {
        "Name": "BloTils",
        "Version": "1.0.0",
        "Env": "dev",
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
```

### 4. Run the Application

```sh
go run blotils.go
```

Or build and run:

```sh
go build -o BloTils .
./BloTils
```

### 5. Create Admin User

In a separate terminal:

```sh
go run blotils.go createAdmin
# Or if built:
./BloTils createAdmin
```

Follow the prompts to create your admin account.

### 6. Access the Application

Open your browser and navigate to:

- **Home**: http://localhost:8000
- **Admin Login**: http://localhost:8000/login

---

## Development Workflow

### Project Structure

```
BloTils/
├── api/              # API handlers
├── config/           # Configuration loading
├── database/         # Database models and queries
├── docker/           # Docker files
├── middleware/       # HTTP middleware
├── migrations/       # Database migrations
├── routes/           # Route definitions
├── static/           # Static assets (CSS, JS, images)
│   ├── css/
│   ├── js/
│   ├── icons/
│   └── favicon/
├── templates/        # HTML templates
├── blotils.go        # Main entry point
├── config.json       # Configuration file
└── go.mod            # Go module definition
```

### Hot Reload (Optional)

For automatic reloading during development, use [Air](https://github.com/air-verse/air):

```sh
# Install Air
go install github.com/air-verse/air@latest

# Run with hot reload
air
```

Create `.air.toml` for configuration:

```toml
root = "."
tmp_dir = "tmp"

[build]
cmd = "go build -o ./tmp/main ."
bin = "./tmp/main"
include_ext = ["go", "html", "css", "js"]
exclude_dir = ["tmp", "vendor", "node_modules"]

[log]
time = false

[color]
main = "magenta"
watcher = "cyan"
build = "yellow"
runner = "green"
```

### Running Tests

```sh
# Run all tests
go test ./...

# Run with coverage
go test -cover ./...

# Run specific package tests
go test ./api/...
```

### Linting

```sh
# Install golangci-lint
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# Run linter
golangci-lint run
```

---

## Testing the Like Button Locally

### 1. Add a Test Domain

1. Log in to http://localhost:8000
2. Go to **Domains**
3. Add `localhost` as a domain
4. Enable **Likes**

### 2. Create a Test HTML File

Create `test.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <title>BloTils Test</title>
</head>
<body>
  <h1>Test Page</h1>
  
  <button id="blotils_like_btn">❤️ Like</button>
  <span data-blotils-count>0</span>

  <script
    data-blotils_url="http://localhost:8000/"
    data-blotils_like_btn="blotils_like_btn"
    src="http://localhost:8000/static/js/BloTils.js">
  </script>
</body>
</html>
```

### 3. Serve the Test File

You can open `test.html` directly, but for proper CORS handling, serve it:

```sh
# Using Python
python -m http.server 3000

# Using Node.js
npx serve -p 3000
```

Then visit http://localhost:3000/test.html

---

## Common Development Tasks

### Reset Database

```sh
rm BloTils.db
go run blotils.go  # Migrations will recreate tables
go run blotils.go createAdmin
```

### View Database

```sh
sqlite3 BloTils.db

# List tables
.tables

# View schema
.schema likes

# Query data
SELECT * FROM likes;
```

### Check API Endpoints

```sh
# Health check
curl http://localhost:8000/api/v1/ping

# Get likes count
curl "http://localhost:8000/api/v1/count_like?page=/test"

# Submit a like
curl -X POST http://localhost:8000/api/v1/count_like \
  -H "Content-Type: application/json" \
  -H "Origin: http://localhost" \
  -d '{"page": "/test"}'
```

---

## Environment Variables Reference

| Variable | Default | Description |
|----------|---------|-------------|
| `BT_ENV` | `dev` | Environment: `dev`, `staging`, `production` |
| `BT_BASE_URL` | `http://localhost:8000` | Base URL for email links |
| `BT_DBLOCATION` | `./BloTils.db` | SQLite database path |
| `BT_SMTP_ENABLED` | `false` | Enable SMTP for emails |
| `BT_SMTP_HOST` | - | SMTP server host |
| `BT_SMTP_PORT` | `587` | SMTP server port |
| `BT_SMTP_USERNAME` | - | SMTP username |
| `BT_SMTP_PASSWORD` | - | SMTP password |
| `BT_SMTP_FROM` | - | From email address |
| `BT_SMTP_FROMNAME` | `BloTils` | From display name |
| `BT_SENTRY_ENABLED` | `false` | Enable Sentry error tracking |
| `BT_SENTRY_DSN` | - | Sentry DSN |
| `BT_SENTRY_DEBUG` | `false` | Sentry debug mode |

---

## Troubleshooting

### "database is locked"

SQLite doesn't handle concurrent writes well. This usually happens when:
- Multiple instances are running
- A query is hanging

Solution: Restart the application, ensure only one instance is running.

### "CORS error" in browser

Make sure:
1. Your domain is registered in BloTils
2. The `Origin` header matches your registered domain
3. You're using the correct `data-blotils_url`

### "createAdmin" not working

Ensure:
1. Database file exists and is writable
2. Environment variables are set
3. Config file exists

---

## What's Next?

- [Configuration](Configuration) - All configuration options
- [API Reference](API-Reference) - REST API documentation
- [Contributing](Contributing) - How to contribute

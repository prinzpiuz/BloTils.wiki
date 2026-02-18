# Contributing

Thank you for your interest in contributing to BloTils! This guide will help you get started.

## Ways to Contribute

- **Report bugs** - Found a bug? [Open an issue](https://github.com/prinzpiuz/BloTils/issues/new)
- **Suggest features** - Have an idea? [Start a discussion](https://github.com/prinzpiuz/BloTils/discussions)
- **Submit code** - Fix bugs or add features via pull requests
- **Improve docs** - Help improve this documentation
- **Share** - Star the repo and share with others

---

## Development Setup

### Prerequisites

- Go 1.24+
- Git
- SQLite

### Clone and Run

```sh
git clone https://github.com/prinzpiuz/BloTils.git
cd BloTils

# Set up environment
export BT_ENV=dev
export BT_DBLOCATION=./BloTils.db

# Run
go run blotils.go
```

See [Running Locally](Running-Locally) for detailed setup instructions.

---

## Code Style

### Go

- Follow [Effective Go](https://golang.org/doc/effective_go) guidelines
- Use `gofmt` for formatting
- Run `golangci-lint` before committing

```sh
# Format code
gofmt -w .

# Run linter
golangci-lint run
```

### JavaScript

- Use vanilla JavaScript (no frameworks)
- Use `'use strict'`
- Keep it minimal and lightweight

### CSS

- Use minimal, modern CSS
- Avoid external dependencies
- Support responsive design

---

## Pre-commit Hooks

BloTils uses pre-commit hooks for code quality:

```sh
# Install pre-commit
pip install pre-commit

# Install hooks
pre-commit install

# Run manually
pre-commit run --all-files
```

---

## Submitting Changes

### 1. Fork the Repository

Click "Fork" on GitHub to create your own copy.

### 2. Create a Branch

```sh
git checkout -b feature/my-new-feature
# or
git checkout -b fix/bug-description
```

### 3. Make Changes

- Write clear, concise code
- Add tests if applicable
- Update documentation if needed

### 4. Test Your Changes

```sh
# Run tests
go test ./...

# Run linter
golangci-lint run

# Test manually
go run blotils.go
```

### 5. Commit

Write clear commit messages:

```sh
# Good
git commit -m "Add rate limiting to likes API"
git commit -m "Fix CORS issue with subdomain matching"

# Bad
git commit -m "fix stuff"
git commit -m "updates"
```

### 6. Push and Create PR

```sh
git push origin feature/my-new-feature
```

Then create a Pull Request on GitHub.

---

## Pull Request Guidelines

### PR Title

Use a clear, descriptive title:
- `Add: Rate limiting for API endpoints`
- `Fix: CORS not working with subdomains`
- `Docs: Update self-hosting guide`

### PR Description

Include:
- What the change does
- Why it's needed
- How to test it
- Screenshots (for UI changes)

### PR Checklist

- [ ] Code follows project style
- [ ] Tests pass
- [ ] Linter passes
- [ ] Documentation updated (if needed)
- [ ] Commit messages are clear

---

## Issue Guidelines

### Bug Reports

Include:
- BloTils version
- Browser/OS (for frontend issues)
- Steps to reproduce
- Expected vs actual behavior
- Error messages/logs
- Screenshots (if applicable)

### Feature Requests

Include:
- Clear description of the feature
- Use case / why it's needed
- Possible implementation approach (optional)

---

## Project Structure

```
BloTils/
├── api/              # API handlers
├── config/           # Configuration
├── database/         # Database layer
├── docker/           # Docker files
├── middleware/       # HTTP middleware
├── migrations/       # DB migrations
├── routes/           # Route definitions
├── static/           # Static assets
│   ├── css/
│   ├── js/
│   └── icons/
├── templates/        # HTML templates
├── blotils.go        # Entry point
└── go.mod
```

---

## License

By contributing, you agree that your contributions will be licensed under the GPL-3.0 License.

---

## Questions?

- [GitHub Discussions](https://github.com/prinzpiuz/BloTils/discussions)
- [GitHub Issues](https://github.com/prinzpiuz/BloTils/issues)

Thank you for contributing!

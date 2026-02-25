# CLAUDE.md — debank-stream

This file provides guidance for AI assistants working on this repository.

---

## Project Overview

**debank-stream** is a minimal Go background service that periodically fetches the top "hot" trending cryptocurrency news article from the [CryptoPanic API](https://cryptopanic.com/developers/api/) and posts it as an article to [DeBankAPI](https://debank.com).

The entire application is contained in a single file: `main.go` (160 lines).

---

## Repository Structure

```
debank-stream/
├── main.go        # Entire application — data structures, HTTP logic, cron scheduler
├── go.mod         # Go module definition (module: github.com/alonecandies/debank-stream)
├── go.sum         # Dependency checksums
├── .gitignore     # Standard Go gitignore
└── README.md      # Minimal project title only
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Go 1.21.0 |
| Scheduler | `gopkg.in/robfig/cron.v2` |
| HTTP | Go standard library `net/http` |
| Serialization | Go standard library `encoding/json` |

---

## Architecture

The application follows a simple **pull-transform-post** pipeline executed on a cron schedule:

```
CryptoPanic API  →  getDataAndPost()  →  debankPost()  →  DeBankAPI
(source news)        (fetch & filter)    (format & POST)   (destination)
```

### Cron Schedule

```
"1 */4 * * *"   →   Runs at minute 1 of every 4th hour (00:01, 04:01, 08:01, ...)
```

The `main()` function initializes the cron scheduler and blocks indefinitely with `select {}`.

### Key Functions

| Function | Responsibility |
|---|---|
| `main()` | Sets up cron scheduler, starts it, blocks forever |
| `getDataAndPost()` | GETs hot posts from CryptoPanic; calls `debankPost()` with the first result |
| `debankPost(title, published_at, domain, slug)` | Formats content and POSTs to `https://api.debank.com/article/add` |

### Data Structures

```go
// Represents one news article from CryptoPanic
type Article struct {
    Domain      string `json:"domain"`
    Title       string `json:"title"`
    PublishedAt string `json:"published_at"`  // RFC3339 format
    Slug        string `json:"slug"`
}

// Top-level CryptoPanic API response wrapper
type NewsResponse struct {
    Results []Article `json:"results"`
}

// Payload posted to DeBankAPI
type RequestBody struct {
    Content string `json:"content"`
}
```

---

## Configuration

### API Key (Required)

The `apiKey` constant in `main.go` (line 17) must be populated with a valid **CryptoPanic authentication token** before the application will work:

```go
const (
    apiKey = ""  // Replace with your CryptoPanic auth token
)
```

There is no `.env` file or environment variable support — the key is set directly in source code.

### DeBankAPI Authentication

The `debankPost()` function sends a hardcoded `account` header containing a Metamask wallet address, session ID, and random ID (lines 81–98). These values must be updated to authenticate with a real DeBank account before production use.

---

## Development Workflow

### Prerequisites

- Go 1.21 or later (`go version`)

### Running Locally

```bash
# Install dependencies
go mod download

# Run (will block and execute on cron schedule)
go run main.go
```

> **Note:** The application blocks indefinitely. There is no graceful shutdown; use Ctrl+C to stop.

### Building

```bash
go build -o debank-stream .
./debank-stream
```

### Dependency Management

```bash
# Add a new dependency
go get <package>
go mod tidy

# Verify module integrity
go mod verify
```

---

## Error Handling Conventions

The codebase uses two error-handling patterns:

| Pattern | Used when |
|---|---|
| `log.Fatal(...)` | Non-recoverable errors (JSON encoding, HTTP request creation, response read) |
| `fmt.Println("Error ...", err); return` | Soft errors where the function can exit gracefully (date parsing) |

There is **no retry logic** anywhere in the codebase. A fatal error will terminate the process.

---

## Testing

There are **no test files** in this repository. When adding tests:

- Follow Go conventions: create `main_test.go` alongside `main.go`
- Use the standard `testing` package
- Run with `go test ./...`

---

## Code Conventions

- Standard Go formatting — always run `gofmt` (or `go fmt ./...`) before committing
- No linter configuration is present; follow standard `go vet` rules
- JSON field names use `snake_case` (matching the external API responses)
- HTTP headers are set individually using `req.Header.Set()`
- Logging uses `fmt.Println` for informational output and `log.Fatal` for errors

---

## External API References

| API | Endpoint | Purpose |
|---|---|---|
| CryptoPanic | `https://cryptopanic.com/api/v1/posts/?auth_token=<key>&filter=hot` | Fetch trending crypto news |
| DeBankAPI | `https://api.debank.com/article/add` | Post article content |

The article URL is constructed as: `https://<domain>/<lowercase-slug>`

The `published_at` timestamp from CryptoPanic is RFC3339 and is reformatted to `"Monday, January 2, 2006 at 3:04 PM MST"` before posting.

---

## Git Branches

| Branch | Purpose |
|---|---|
| `master` | Main production branch |
| `claude/*` | AI-generated feature/change branches |

All AI assistant changes must be developed on a `claude/`-prefixed branch and pushed with:

```bash
git push -u origin <branch-name>
```

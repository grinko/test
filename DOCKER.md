# Docker Instructions

## Overview

A minimal Node.js HTTP server built with the built-in `http` module. It listens on port `3000` and exposes a `/healthcheck` endpoint.

## Build

```bash
# From the root of the extracted source archive:
docker build -t grinko-test .
```

## Run

```bash
docker run -p 3000:3000 grinko-test
```

## Endpoints

| Path | Method | Response Code | Description |
|------|--------|---------------|-------------|
| `/healthcheck` | GET | `201` | Health check endpoint |
| `/*` | GET | `403` | Default response |

## Environment Variables

No environment variables are required for this application.

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created
```

## Notes

- The application runs as a non-root user (`appuser`) for security.
- Logs are written to stdout and are compatible with ECS/EKS container logging.
- No external dependencies or persistent storage are required.

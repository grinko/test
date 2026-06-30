# Docker Instructions

## Overview

A minimal Node.js 20 HTTP server with no external dependencies. It listens on port `3000` and exposes a `/healthcheck` endpoint.

## Build

From the root of the extracted source directory:

```bash
docker build -t grinko-test .
```

## Run

```bash
docker run -p 3000:3000 grinko-test
```

The server will be available at `http://localhost:3000`.

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP 201 OK
```

## Environment Variables

No environment variables are required for this application.

## Ports

| Port | Protocol | Description          |
|------|----------|----------------------|
| 3000 | HTTP     | Main application port |

## Notes

- The application runs as a non-root user (`appuser`) for security.
- All routes except `/healthcheck` return HTTP 403 with body `Hello World!`.
- Logs are written to stdout, compatible with ECS/CloudWatch.

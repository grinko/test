# Docker Instructions

## Overview

A minimal Node.js HTTP server that listens on port `3000`.

- All routes respond with `Hello World!` (HTTP 403)
- Health check endpoint: `GET /healthcheck` → HTTP 201

## Build

```bash
# From the root of the extracted source archive:
docker build -t test .
```

## Run

```bash
docker run -p 3000:3000 test
```

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created
```

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) for security.
- Logs are written to stdout and are compatible with ECS/CloudWatch logging.

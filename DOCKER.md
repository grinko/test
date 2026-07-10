# Docker Instructions

## Overview

A minimal Node.js HTTP server with no external dependencies.

- **Port:** `3000`
- **Health Check:** `GET /healthcheck` → HTTP 201
- **Runtime:** Node.js 20 on Amazon Linux 2023

## Build

```bash
# From the root of the extracted source archive:
docker build -t grinko-test .
```

## Run

```bash
docker run -p 3000:3000 grinko-test
```

## Verify

```bash
# Health check endpoint
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201

# Default route
curl -i http://localhost:3000/
# Expected: HTTP/1.1 403 with body "Hello World!"
```

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) for security.
- Logs are written to stdout and are compatible with ECS/CloudWatch logging.

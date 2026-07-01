# Docker Instructions

## Overview

A minimal Node.js HTTP server running on port `3000`.

- **Health check endpoint:** `GET /healthcheck` → HTTP 201
- **Default response:** `GET /` → HTTP 403 with body `Hello World!`

## Build

```bash
# From the root of the extracted source archive:
docker build -t test .
```

## Run

```bash
docker run -p 3000:3000 test
```

## Environment Variables

No environment variables are required for this application.

## Ports

| Port | Protocol | Description          |
|------|----------|----------------------|
| 3000 | HTTP     | Main HTTP server port |

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created
```

# Docker Instructions

## Overview

A minimal Node.js HTTP server running on port `3000`.

- **Health check endpoint:** `GET /healthcheck` → HTTP 201
- **Default response:** `GET /` → HTTP 403 with body `Hello World!`

## Prerequisites

- Docker installed and running

## Build

From the root of the extracted source directory:

```bash
docker build -t test .
```

## Run

```bash
docker run -p 3000:3000 test
```

The server will be available at `http://localhost:3000/`.

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created
```

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) inside the container.
- Logs are written to stdout and are compatible with ECS/CloudWatch.

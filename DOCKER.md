# Docker Instructions

## Overview

A minimal Node.js HTTP server that listens on port `3000`.

- All routes return `Hello World!` with HTTP `403`
- `/healthcheck` returns `OK` with HTTP `201`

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

No environment variables are required for this application.

## Notes

- The application runs as a non-root user (`appuser`) inside the container.
- Logs are written to stdout and are compatible with container log aggregation (ECS, CloudWatch, etc.).

# Docker Instructions

## Overview

A minimal Node.js HTTP server built with the built-in `http` module. It listens on port `3000` and exposes a `/healthcheck` endpoint.

## Build

From the root of the extracted source directory:

```bash
docker build -t grinko-test .
```

## Run

```bash
docker run -p 3000:3000 grinko-test
```

## Endpoints

| Endpoint       | Method | Response Code | Description         |
|----------------|--------|---------------|---------------------|
| `/healthcheck` | GET    | 201           | Health check        |
| `/*`           | GET    | 403           | Default response    |

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
```

Expected response: `HTTP/1.1 201 Created` with body `OK`

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) inside the container.
- Logs are written to stdout, making them compatible with ECS/CloudWatch log collection.

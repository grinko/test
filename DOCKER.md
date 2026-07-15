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

The server will be available at `http://localhost:3000/`.

## Health Check

```
GET /healthcheck
```

Returns HTTP `201` with body `OK` when the service is healthy.

## Endpoints

| Method | Path | Response |
|--------|------|----------|
| GET | `/healthcheck` | `201 OK` |
| GET | `/*` | `403 Hello World!` |

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) for security.
- Logs are written to stdout, compatible with ECS and EKS log collection.
- For secret handling in production, use [ECS Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html) or [EKS Secrets Manager / KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html).

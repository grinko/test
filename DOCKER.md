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

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP 201 OK
```

## Endpoints

| Path | Method | Response |
|------|--------|----------|
| `/healthcheck` | GET | HTTP 201 — `OK` |
| `/*` | GET | HTTP 403 — `Hello World!` |

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) for security.
- Logs are written to stdout and are compatible with ECS/CloudWatch.
- For secret handling in production, use [ECS Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html) or [EKS Secrets Manager/KMS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html).

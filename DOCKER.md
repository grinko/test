# Docker Instructions

## Overview

This is a minimal Node.js HTTP server with no external dependencies. It listens on port `3000` and exposes a `/healthcheck` endpoint.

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

## Endpoints

| Endpoint       | Method | Response Code | Description         |
|----------------|--------|---------------|---------------------|
| `/healthcheck` | GET    | 201           | Health check        |
| `/*`           | GET    | 403           | All other routes    |

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) inside the container.
- Logs are written to stdout and are compatible with ECS/CloudWatch logging.
- For secret handling in production, use [ECS Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html) or [EKS Secrets Manager/KMS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html).

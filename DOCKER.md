# Docker Instructions — grinko/test

## Overview

A minimal Node.js HTTP server built with the built-in `http` module. It listens on port `3000` and exposes a `/healthcheck` endpoint.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running

## Build

From the root of the extracted source directory:

```bash
docker build -t grinko-test .
```

## Run

```bash
docker run -p 3000:3000 grinko-test
```

The server will be available at: `http://localhost:3000`

## Endpoints

| Path | Method | Response Code | Description |
|---|---|---|---|
| `/healthcheck` | GET | 201 | Health check endpoint |
| `/*` | GET | 403 | Default response — returns "Hello World!" |

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created
```

## Environment Variables

No environment variables are required for this application.

## Security Notes

- The application runs as a non-root user (`appuser`) inside the container.
- For secret management in production, use:
  - **EKS**: [AWS Secrets Manager with Kubernetes Secrets Store CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)
  - **ECS**: [ECS Secrets via AWS Secrets Manager](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)

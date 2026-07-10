# Docker Instructions

## Overview

A simple Node.js HTTP server that listens on port `3000`.

- `GET /healthcheck` → HTTP `201 OK`
- All other routes → HTTP `403 Hello World!`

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

The server will be available at `http://localhost:3000`.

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
- For secret handling in production, use [ECS Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html) or [EKS Secrets Manager / KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html).

# Docker Instructions

## Overview

A simple Node.js HTTP server running on port 3000.

- **Health check endpoint:** `GET /healthcheck` → HTTP 201
- **Default response:** `GET /` → HTTP 403 with body `Hello World!`

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running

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

## Verify

```bash
# Health check
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created

# Default route
curl -i http://localhost:3000/
# Expected: HTTP/1.1 403 Forbidden
```

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) for security.
- For secret handling in production, use [ECS Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html) or [EKS Secrets Manager / KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html).

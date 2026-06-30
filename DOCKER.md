# Docker Instructions

## Overview

A minimal Node.js HTTP server running on port `3000`.

- **Health check endpoint:** `GET /healthcheck` → HTTP 201
- **Default response:** `GET /` → HTTP 403 with body `Hello World!`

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

The server will be available at `http://localhost:3000`.

## Verify

```bash
# Health check (returns HTTP 201)
curl -i http://localhost:3000/healthcheck

# Default route (returns HTTP 403)
curl -i http://localhost:3000/
```

## Environment Variables

No environment variables are required for this application.

## Security Notes

- The application runs as a non-root user (`appuser`) inside the container.
- For production deployments, manage any future secrets using:
  - **ECS:** [AWS Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
  - **EKS:** [Secrets Manager or KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

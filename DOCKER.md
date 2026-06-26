# Docker Instructions

## Overview

A minimal Node.js HTTP server listening on port `3000`.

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

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created
```

## Environment Variables

No environment variables are required for this application.

## Notes

- The application runs as a non-root user (`appuser`) inside the container.
- For secret handling in production deployments:
  - **Amazon EKS:** Use [Kubernetes Secrets via AWS Secrets Manager or KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)
  - **Amazon ECS:** Use [AWS Secrets Manager integration for ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)

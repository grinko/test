# Docker Instructions

## Overview

A minimal Node.js HTTP server running on port `3000`.

- **Language:** JavaScript (Node.js 20)
- **Entry point:** `index.js`
- **Port:** `3000`
- **Health check endpoint:** `GET /healthcheck` → HTTP 201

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

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created
```

## Environment Variables

No environment variables are required to run this application.

## Security Notes

- The application runs as a non-root user (`appuser`) inside the container.
- For production deployments, manage any future secrets using:
  - **ECS:** [AWS Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
  - **EKS:** [Secrets Manager or KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

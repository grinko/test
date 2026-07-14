# Docker Instructions

## Overview

A minimal Node.js HTTP server that responds with `Hello World!` on all routes and `OK` on `/healthcheck`.

- **Port:** `3000`
- **Health check endpoint:** `GET /healthcheck` → HTTP 201

## Build

```bash
# From the root of the extracted source archive:
docker build -t test .
```

## Run

```bash
docker run -p 3000:3000 test
```

## Verify

```bash
# Health check
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created

# Main endpoint
curl -i http://localhost:3000/
# Expected: HTTP/1.1 403 Forbidden, body: Hello World!
```

## Environment Variables

No environment variables are required to run this application.

## Secret Handling

For production deployments, use AWS Secrets Manager integration:
- **EKS:** [Secrets Manager with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html) (via Secrets Manager or KMS encryption)
- **ECS:** [Secrets Manager with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)

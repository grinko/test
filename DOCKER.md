# Docker Instructions

## Overview

A simple Node.js HTTP server running on port 3000.

- **Language:** Node.js 20
- **Port:** 3000
- **Health Check:** `GET /healthcheck` → HTTP 201

## Build

From the root of the extracted source directory:

```bash
docker build -t grinko-test .
```

## Run

```bash
docker run -p 3000:3000 grinko-test
```

## Verify

```bash
# Health check
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201

# Main endpoint
curl -i http://localhost:3000/
# Expected: HTTP/1.1 403 with body "Hello World!"
```

## Environment Variables

No environment variables are required to run this application.

## Secret Handling

For production deployments, use AWS Secrets Manager integration:
- **ECS:** [Inject secrets as environment variables via Secrets Manager](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS:** [Manage secrets with Secrets Manager or KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

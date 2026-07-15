# Docker Instructions

## Overview

A minimal Node.js HTTP server running on port `3000`.

- **Health check endpoint:** `GET /healthcheck` → HTTP 201 `OK`
- **Default response:** `GET /` → HTTP 403 `Hello World!`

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

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
```

Expected response: `HTTP/1.1 201 Created`

## Environment Variables

No environment variables are required for this application.

## Notes

- The application runs as a non-root user (`appuser`) for security.
- Logs are written to stdout, compatible with ECS/CloudWatch logging.
- For secret management in production, use:
  - **ECS:** [AWS Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
  - **EKS:** [Secrets Manager or KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

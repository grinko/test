# Docker Instructions

## Overview

A simple Node.js HTTP server that listens on port `3000`. It responds with `Hello World!` on all routes and provides a health check endpoint at `/healthcheck`.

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

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP 201 OK
```

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) for security.
- All routes (except `/healthcheck`) return HTTP 403 with the body `Hello World!`.
- Logs are written to stdout, compatible with ECS/EKS log collection.

## Secret Handling

This application has no secrets. If secrets are added in the future, use:
- **ECS**: [Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS**: [Secrets Manager or KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

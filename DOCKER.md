# Docker Instructions

## Overview

This is a minimal Node.js HTTP server that listens on port `3000`.

- All routes return HTTP `403` with body `Hello World!`
- `GET /healthcheck` returns HTTP `201` with body `OK`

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
# Expected: HTTP/1.1 201 Created
```

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) inside the container.
- For secret handling in production, use [EKS Secrets Manager integration](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html) (via Secrets Manager or KMS encryption) to inject sensitive environment variables securely.

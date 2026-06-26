# Docker Instructions

## Overview

A simple Node.js HTTP server built with the built-in `http` module. It listens on port `3000` and exposes a `/healthcheck` endpoint.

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

The server will be available at `http://localhost:3000/`.

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP 201 OK
```

## Endpoints

| Endpoint       | Method | Response Code | Description          |
|----------------|--------|---------------|----------------------|
| `/healthcheck` | GET    | 201           | Health check         |
| `/*`           | GET    | 403           | Default response     |

## Environment Variables

No environment variables are required to run this application.

## Notes

- The application runs as a non-root user (`appuser`) for security.
- For secret management on **EKS**, use [AWS Secrets Manager with Kubernetes Secrets Store CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html) (via Secrets Manager or KMS encryption).

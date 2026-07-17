# Docker Instructions

## Overview

This is a minimal Node.js HTTP server running on port `3000`.

| Endpoint | Response |
|---|---|
| `GET /healthcheck` | `201 OK` |
| `GET /*` (all other routes) | `403 Hello World!` |

## Build

From the root of the extracted source directory:

```bash
docker build -t grinko-test .
```

## Run

```bash
docker run -p 3000:3000 grinko-test
```

The server will be available at: `http://localhost:3000`

## Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created
```

## Environment Variables

No environment variables are required for this application.

## Notes

- The application runs as a non-root user (`appuser`) for security.
- Logs are written to stdout and are compatible with EKS/container logging systems.
- For secret management in EKS, use [AWS Secrets Manager with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html).

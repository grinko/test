# Docker Instructions

## Overview

A simple Node.js HTTP server running on port `3000`.

- **Health check endpoint:** `GET /healthcheck` → HTTP 201
- **Runtime:** Node.js 20 on Amazon Linux 2023
- **Runs as:** `appuser` (non-root)

## Environment Variables

No environment variables are required to run this application.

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

### Health Check

```bash
curl -i http://localhost:3000/healthcheck
# Expected: HTTP/1.1 201 Created
```

## Secret Handling

This application has no secrets. If secrets are added in the future, use:

- **Amazon EKS:** [Secrets Manager or KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html) via Kubernetes Secrets or the AWS Secrets and Configuration Provider (ASCP).
- **Amazon ECS:** [Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html) via ECS task definition `secrets` field.

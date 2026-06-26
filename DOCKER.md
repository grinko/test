# Docker Instructions

## Overview

This is a minimal Node.js HTTP server running on port `3000`.

- **Health check endpoint:** `GET /healthcheck` → HTTP `201`
- **Default response:** `GET /` → HTTP `403` with body `Hello World!`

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

No environment variables are required to run this application.

## Secret Handling

If secrets are needed in the future, use:
- **ECS:** [AWS Secrets Manager integration with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS:** [Secrets Manager or KMS encryption with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

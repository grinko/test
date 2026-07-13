# Docker Instructions

## Overview

A minimal Node.js HTTP server listening on port `3000`.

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

No environment variables are required to run this application.

## Secret Handling (EKS)

For any future secrets or sensitive configuration, use [AWS Secrets Manager with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html) via Secrets Manager or KMS encryption to inject secrets as environment variables or mounted volumes into the pod — avoid hardcoding secrets in the image or Kubernetes manifests.

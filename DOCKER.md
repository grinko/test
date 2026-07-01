# Docker Instructions

## Overview

A minimal Node.js HTTP server listening on port `3000`.

- **Health check endpoint:** `GET /healthcheck` → HTTP 201
- **Default response:** `GET /` → HTTP 403 with body `Hello World!`

---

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

## Environment Variables

No environment variables are required to run this application.

---

## Deployment Notes

### Amazon EKS

For EKS deployments, secrets and sensitive configuration should be managed using:
- **AWS Secrets Manager** via the [Secrets Store CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)
- **AWS KMS** for envelope encryption of Kubernetes Secrets at rest

Define liveness and readiness probes in your Pod spec pointing to `/healthcheck` (port `3000`, expected HTTP 201):

```yaml
livenessProbe:
  httpGet:
    path: /healthcheck
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 10
readinessProbe:
  httpGet:
    path: /healthcheck
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 10
```

### Amazon ECS

For ECS deployments, secrets should be managed using [AWS Secrets Manager integration with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html).

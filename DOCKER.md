# Docker Instructions

## Overview

This is a minimal Node.js HTTP server built with the built-in `http` module. It listens on port `3000` and exposes a `/healthcheck` endpoint.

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
```

Expected response: HTTP `201 OK`

## Endpoints

| Method | Path          | Description              | Response Code |
|--------|---------------|--------------------------|---------------|
| GET    | `/healthcheck`| Health check endpoint    | 201           |
| GET    | `/*`          | Default response         | 403           |

## Environment Variables

No environment variables are required to run this application.

## Deployment on Amazon EKS

When deploying to Amazon EKS, configure the following in your Kubernetes manifests:

### Liveness / Readiness Probes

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

### Service

```yaml
ports:
  - containerPort: 3000
    protocol: TCP
```

### Secret Handling

For any secrets required in future iterations, use [AWS Secrets Manager with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html) via the Secrets Store CSI Driver or KMS encryption.

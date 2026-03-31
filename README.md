# platform-webapp-service

<!-- TODO: Replace with your service name and description -->

> A Node.js/TypeScript microservice template with CI/CD, security scanning, and deployment automation.

[![CI](https://github.com/jumainfomagnus/platform-webapp-service/actions/workflows/ci.yml/badge.svg)](https://github.com/jumainfomagnus/platform-webapp-service/actions/workflows/ci.yml)

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Development](#development)
- [Testing](#testing)
- [Deployment](#deployment)
- [Environment Variables](#environment-variables)
- [Documentation](#documentation)

---

## Overview

<!-- TODO: Describe what this service does, its business context, and its consumers. -->

This service provides...

---

## Architecture

<!-- TODO: Add an architecture diagram or link to docs/architecture.md -->

See [docs/architecture.md](docs/architecture.md) for system design, data flow, and external dependencies.

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) >= 20 LTS
- [Docker](https://www.docker.com/) and Docker Compose
- npm >= 10

### Local Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/jumainfomagnus/platform-webapp-service.git
   cd platform-webapp-service
   ```

2. Install dependencies:

   ```bash
   npm ci
   ```

3. Start local dependencies (database, cache, etc.):

   ```bash
   docker compose up -d
   ```

4. Run the service:

   ```bash
   npm run dev
   ```

---

## Development

| Command | Description |
|---|---|
| `npm run dev` | Start the service in development mode with hot reload |
| `npm run build` | Compile TypeScript to JavaScript |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Run ESLint with auto-fix |
| `npm run format` | Run Prettier |

---

## Testing

| Command | Description |
|---|---|
| `npm test` | Run all unit tests |
| `npm run test:coverage` | Run unit tests with coverage report |
| `npm run test:integration` | Run integration tests (requires Docker) |
| `npm run test:e2e` | Run end-to-end tests against staging |

> **Note:** Unit tests must not require external dependencies (network, database). Use containerized dependencies for integration tests.

---

## Deployment

| Environment | Trigger | Approval |
|---|---|---|
| `staging` | Push to `main` | Automatic |
| `production` | Published release (`v*.*.*`) | Manual approval required |

See [docs/runbook.md](docs/runbook.md) for operational procedures and rollback instructions.

---

## Environment Variables

<!-- TODO: Update with your actual environment variables -->

| Variable | Required | Default | Description |
|---|---|---|---|
| `NODE_ENV` | Yes | `development` | Runtime environment |
| `PORT` | No | `3000` | HTTP server port |
| `DATABASE_URL` | Yes | — | PostgreSQL connection string |
| `LOG_LEVEL` | No | `info` | Logging verbosity |

---

## Documentation

- [Architecture](docs/architecture.md) — System design and data flow
- [API Reference](docs/api.md) — OpenAPI specification
- [Runbook](docs/runbook.md) — Operational procedures
- [ADRs](docs/adr/) — Architecture Decision Records
- [Changelog](CHANGELOG.md) — Release history
- [Security Policy](SECURITY.md) — Vulnerability reporting
- [Contributing Guide](CONTRIBUTING.md) — How to contribute

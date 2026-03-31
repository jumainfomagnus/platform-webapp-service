# Architecture

<!-- TODO: Replace this template with your actual architecture documentation. -->

## Overview

Describe the high-level architecture of this service, including its responsibilities and position within the broader system.

## System Diagram

<!-- TODO: Add a Mermaid diagram or link to an external diagram. -->

```mermaid
graph TD
    A[Client] --> B[API Gateway]
    B --> C[platform-webapp-service]
    C --> D[Database]
    C --> E[Cache]
    C --> F[External Service]
```

## External Dependencies

| Dependency | Purpose | SLA | Fallback |
|---|---|---|---|
| PostgreSQL | Primary data store | 99.9% | Read replica |
| Redis | Caching layer | 99.9% | Bypass (DB direct) |

## Data Flow

Describe how data flows through the service from ingress to persistence.

## Key Design Decisions

See [ADRs](adr/) for recorded architecture decisions.

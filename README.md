# Cloud-Native Document Extraction Platform

A scalable, cloud-native backend that routes uploaded documents to specialised extraction microservices based on document type and user configuration, with usage-based billing and no frontend changes needed to add new document types.

**🔗 Live demo:** [iohdocxtract.proxyvally.com](https://iohdocxtract.proxyvally.com/)

> The source code is private (production system). This repository documents the architecture, design decisions and my contribution.

## My role

Co-developer on this project, working mainly on the **backend**.

## Features

- **Dynamic document types:** document types and extraction API endpoints live in PostgreSQL, so new types are added without redeploying the frontend.
- **Microservice architecture:** each document type is handled by an independent extraction service; a central gateway routes requests from configuration.
- **Credit-based billing:** per-page credit deduction with configurable pricing, free trial credits and multiple credit plans.
- **User-specific workflows:** global document types for everyone, plus additive user-specific extraction APIs that never override global ones.
- **Secure, stateless processing:** files stored in Google Cloud Storage and processed on Google Cloud Run.
- **Structured output:** JSON, with dynamic JSON-to-Excel report generation.

## Architecture

```mermaid
flowchart LR
    U[User uploads document + selects type] --> G[Gateway API · FastAPI]
    G --> DB[(PostgreSQL: doc types, pricing, endpoints)]
    G --> S[(Google Cloud Storage)]
    G -->|route by config| M1[Invoice service]
    G -->|route by config| M2[Passport / ID service]
    G -->|route by config| M3[Certificate service]
    M1 & M2 & M3 --> G
    G --> C[Count pages and deduct credits]
    C --> O[JSON / Excel output]
```

## How a request flows

1. The user uploads a document and selects a type.
2. The gateway loads the type's configuration and pricing from PostgreSQL.
3. The request is routed to the matching extraction microservice (Cloud Run).
4. Pages are counted and credits are deducted.
5. Extracted data is returned as structured JSON or Excel.

## Tech stack

Python · FastAPI · PostgreSQL · Docker · Google Cloud Run · Google Cloud Storage · REST (multipart/form-data) · Excel automation

## Configuration

Document types, pricing and API endpoints are stored in PostgreSQL. Cloud credentials and secrets are supplied through environment variables and are never committed.

## Use cases

Invoices and financial documents · identity documents and certificates · enterprise document automation · usage-based document-processing SaaS

## Roadmap

- Async processing with job queues
- Webhooks for extraction completion
- Advanced analytics and billing dashboards

<!-- NOTE: your live site already has signup/login. If authentication and role-based access are done, do not list them as "future"; if only partly done, say what exists. -->

## License

All rights reserved. The code is private; this repository is documentation only.

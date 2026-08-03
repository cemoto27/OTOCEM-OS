# System Architecture

This document describes the complete high-level system architecture for Otocem-os (Milestone 1 — folder scaffolding). It outlines major components, responsibilities, boundaries, and deployment considerations.

Overview

Otocem-os is organized into discrete layers and projects to separate concerns and enable parallel development:

- backend/ — Server-side services, business logic, data persistence, background workers, and programmatic interfaces.
- frontend/ — Web user interface and administration console.
- mobile/ — Mobile applications for technicians and field personnel (iOS/Android).
- knowledge/ — Canonical knowledge base for vehicle systems, diagnostics, pinouts, and technical documents. Structured by domain and system type.
- infra/ — Infrastructure definitions, IaC templates, and deployment manifests.
- scripts/ — DevOps and developer helper scripts.

Backend

The backend is subdivided to encourage clean architecture and modular ownership:

- api/ — API surface (HTTP/GRPC) and contract documentation. For Milestone 1 this is a placeholder.
- core/ — Core orchestration and runtime components.
- modules/ — Encapsulated features and plugin-style modules.
- database/ — Migrations, schema artifacts and persistence adapters.
- services/ — Application services implementing use-cases.
- repositories/ — Data access layer abstractions.
- schemas/ — Validation and serialization schemas (JSON, protobuf, etc.).
- models/ — Domain models and DTOs.
- workers/ — Background processing, queues and async consumers.
- tasks/ — Scheduled and recurring task definitions.
- tests/ — Unit and integration tests.

Frontend and Mobile

- frontend/ will host a single-page application (SPA) or multi-app setup depending on the final UI strategy.
- mobile/ will hold native projects (Swift/Kotlin/React Native/Flutter) for technicians.

Knowledge Base

The knowledge/ tree is critical to Otocem-os. It stores vendor- and vehicle-specific technical content, organized so teams can add and maintain content independently. Key categories include:

- ECUs (ecu, tcu, bcm, gateway)
- Safety systems (abs, airbag)
- Vehicle subsystems (hvac, instrument_cluster)
- Diagnostics (dtc, diagnostic_procedures)
- Physical interfaces (pinouts, connectors, wiring, fuses, relays)
- Procedures and artifacts (coding, adaptation, retrofit, technical_documents, service_bulletins, training)
- Tools and signals (oscilloscope, firmware)

Infrastructure & Deployment

infra/ will contain Terraform/CloudFormation/Ansible manifests and deployment pipeline artifacts. The deployment model should support:

- Development: single-host or docker-compose local stack for quick iteration
- Staging: small replica cluster with CI integration
- Production: scalable cluster (Kubernetes or managed PaaS)

Scripts

scripts/ will contain helper scripts for bootstrapping environments, data imports into the knowledge base, and operational tasks.

Data Flow (high level)

1. User interacts with frontend/mobile which communicates with backend api/ for read/write operations.
2. Backend services coordinate with repositories/ to persist data in the database/.
3. Background jobs in workers/ process long-running tasks, queued events, and scheduled tasks/.
4. Knowledge assets are consumed as read-only content by backend services or ingested into search indexes.
5. Infra artifacts define how backend and auxiliary services are deployed and scaled.

Security and Access Control

- Access to knowledge assets should be role-based and audited.
- Secrets and credentials must be managed by infrastructure (secret manager) and not checked into source.

Observability

- Centralized logging, metrics and distributed tracing are recommended for backend services and workers.
- Health checks and readiness probes should be defined for production deployments.

Next steps

- Populate folders with module skeletons, documentation, and contribution guidelines.
- Decide on technology stack (language/runtime, DB, message broker) and capture choices in docs/.


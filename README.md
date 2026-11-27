# Clinic Automation Platform

**Engineering portfolio · Automation & systems integration**

![n8n](https://img.shields.io/badge/n8n-Orchestration-EA4B71)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Data%20%26%20State-4169E1)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E)
![Docker](https://img.shields.io/badge/Docker-Development-2496ED)

An independent, AI-assisted engineering project focused on reliable, reusable automation for private healthcare practices.

> **Project status:** Development and pilot preparation. Not a production deployment.

## At a glance

| Engineering challenge | Design approach |
|---|---|
| Repeated external events | Idempotent processing and data integrity |
| Multiple independent customers | Tenant-scoped data and authorization |
| Scheduled operations | Persistent operational state |
| Service interruptions | Failure-aware processing and recovery |
| Changing appointments | State synchronization and revalidation |

## Explore the project

| Document | What it demonstrates |
|---|---|
| [Architecture overview](architecture/overview.md) | System design and separation of responsibilities |
| [Illustrative demonstration](demo/scenario.md) | Appointment lifecycle and exception handling |
| [Duplicate notification prevention](case-studies/01-idempotency.md) | Idempotency and integration reliability |
| [Multi-tenant system design](case-studies/02-multi-tenancy.md) | Data isolation and reusable components |
| [Reliable job processing](case-studies/03-reliability.md) | Concurrency, persistence and recovery |
| [Validation approach](testing/validation.md) | Test strategy and evidence boundaries |

## System architecture

```mermaid
flowchart TD
 A["External systems"] --> B["n8n · Integration and orchestration"]
 B <--> C[("PostgreSQL / Supabase")]
 C --> D["Eligibility and job processing"]
 D --> E["Communication delivery"]
 E --> C
 C --> F["Operational records and audit"]
```

PostgreSQL holds operational state and business rules; n8n coordinates integrations and execution. The architecture is conceptual, not a deployment blueprint.

## Development status

| Area | Status |
|---|---|
| Data model and tenant isolation | Implemented in development; production security validation pending |
| Telegram reminders and response handling | Development testing reported |
| Email follow-up | Development testing reported |
| Calendar cancellation and absence handling | Development testing reported |
| First review-request pilot | In development; full acceptance testing pending |
| WhatsApp and SMS | Planned integrations |

## My contribution

I define business requirements, design process flows, evaluate architectural trade-offs, identify edge cases and guide iterative implementation and testing. I use AI-assisted development for code, SQL and workflow implementation.

My background in industrial operations informs my approach to process reliability, exception handling and practical business requirements. This project is part of my transition into automation and systems integration.

## Public showcase scope

This repository intentionally contains no production code, workflow exports, credentials, live endpoints or patient information. Examples are synthetic, and architectural descriptions are simplified. No clinical outcomes, production uptime or customer adoption are claimed.

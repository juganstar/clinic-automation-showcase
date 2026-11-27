# Clinic Automation Platform
**Engineering portfolio | n8n · PostgreSQL · Supabase · Google Calendar · Docker**

An independent, AI-assisted engineering project building reliable, reusable automation for private healthcare practices. The first pilot is in preparation; this is not a live production deployment.

## The problem
Appointment-related communication must handle changing appointments, missing contact details, duplicate events and service interruptions without compromising patient privacy.

## Architecture
```mermaid
flowchart TD
 A[External calendar / intake] --> B[n8n ingestion and normalization]
 B --> C[(PostgreSQL / Supabase)]
 C --> D[Job processing and eligibility checks]
 D --> E[Communication delivery]
 E --> C
 C --> F[Operational records and audit]
```
PostgreSQL holds operational state and business rules; n8n coordinates integrations and execution. Shared workflows and tenant-scoped data reduce duplication. This diagram is conceptual, not a deployment blueprint.

## Engineering highlights
- Tenant-scoped data model and row-level security policies.
- Persistent job processing and duplicate-prevention mechanisms.
- Calendar synchronization and appointment state management.
- Failure handling, lease-based recovery and operational audit records.
- Modular communication architecture designed to accommodate additional channels.

## Development status
| Area | Status |
|---|---|
| Data model and tenant isolation | Implemented in development; production security validation pending |
| Telegram reminders and response handling | Development testing reported |
| Email follow-up | Development testing reported |
| Calendar cancellation and absence handling | Development testing reported |
| First review-request pilot | In development; full acceptance testing pending |
| WhatsApp and SMS | Planned integrations |

## Engineering case studies
- [Duplicate notification prevention](case-studies/01-idempotency.md)
- [Multi-tenant system design](case-studies/02-multi-tenancy.md)
- [Reliable job processing](case-studies/03-reliability.md)
- [Validation approach and evidence boundaries](testing/validation.md)

## My contribution
I define business requirements, design process flows, evaluate architectural trade-offs, identify edge cases and guide iterative implementation and testing. I use AI-assisted development for code, SQL and workflow implementation. This project combines operational problem-solving experience with integration and automation engineering.

## Scope of this showcase
This repository intentionally contains no production code, workflow exports, credentials, live endpoints or patient information. Examples are synthetic and architectural descriptions are simplified. No clinical outcomes, production uptime or customer adoption are claimed.

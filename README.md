

# Clinic Automation Platform

**Process automation · Systems integration · PostgreSQL · n8n**

![n8n](https://img.shields.io/badge/n8n-Orchestration-EA4B71)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-State%20%26%20Jobs-4169E1)
![Supabase](https://img.shields.io/badge/Supabase-Multi--tenant%20Backend-3ECF8E)
![Status](https://img.shields.io/badge/Status-DEV%20%2F%20Pilot%20Preparation-5D7590)

**A clinic appointment changes. What happens to the reminder that was already scheduled?**

That apparently simple question reveals the real challenge behind business automation: keeping calendars, messages, customer-specific rules and external services consistent **when data changes or something fails**.

I am building this independent, AI-assisted engineering project to explore that challenge in a reusable platform for private clinics. It combines **n8n workflow orchestration** with **PostgreSQL/Supabase as the persistent source of business state**.

> **Current status:** Development and pilot preparation — not a production deployment. This is a technical portfolio, not a claim of live clinic results.

## Clinic Automation — Platform Overview (1:49)

A quick introduction to how the platform brings together appointments, database-driven business rules, communications and failure handling. The footage illustrates the **architecture and workflows developed in DEV**; it is not a recorded end-to-end live test or a production demonstration.

<video src="https://github.com/user-attachments/assets/3b7b9b7e-39dd-4306-8d49-9ca040b63574" controls width="100%" title="Clinic Automation — Platform Overview"></video>

![Simplified architecture of Clinic Automation](assets/platform-architecture.svg)

## What the platform is designed to do

1. **Synchronize appointments** from Google Calendar and normalize incoming changes.
2. **Apply clinic-specific rules** to decide whether a reminder or follow-up should be prepared.
3. **Process scheduled work** from a persistent database-backed queue rather than relying on long-running workflow waits.
4. **Send and interpret communications** through channel-specific integrations, recording outcomes and avoiding blind retries.
5. **Handle exceptions** such as cancellations, repeated events, interrupted jobs and situations requiring a human operator.

The development environment currently contains **29 n8n workflows** across calendar integration, reminders, messaging, review follow-ups and operational recovery. A workflow count is not evidence that every integration is production-ready; the status distinctions below matter.

## Why this is more than a collection of automations

| Real-world challenge | Engineering decision | Why it matters |
|---|---|---|
| A calendar sends the same event again | Stable external identifiers, uniqueness constraints and state checks | Avoids duplicating appointments and scheduled work |
| A clinic cancels an appointment after a reminder was scheduled | Re-evaluate the current state before delivery | Prevents acting on stale information |
| A worker stops midway through a job | Persistent job states, leases and recovery paths | Work can be inspected and handled after interrupted executions |
| Several clinics share one automation system | Tenant-scoped records, configuration and PostgreSQL RLS | Reduces workflow duplication while requiring explicit access controls |
| A provider accepts a message but confirmation is lost | Distinguish known failure from ambiguous delivery; reconcile or escalate | Blind retries can create duplicate patient communications |
| An exception cannot be resolved safely | Audit records and human-intervention tasks | The system can stop and request a decision rather than guess |

See the [idempotency](case-studies/01-idempotency.md), [multi-tenancy](case-studies/02-multi-tenancy.md) and [reliability](case-studies/03-reliability.md) case studies for limitations and proposed validation.

## Under the hood

**n8n — orchestration:** scheduled jobs, calendar synchronization, API requests, messaging providers, branching and result handling.

**PostgreSQL / Supabase — durable state:** tenants, tenant configuration and authorization, patients, calendars, appointments, messages, reminder jobs, inbound events, tasks, follow-up records and audit logs. Database functions support state transitions and scheduling; transactional job claims help coordinate workers.

**Operational safety:** tenant boundaries, idempotency, job leases, exception routing and human escalation are designed into the process rather than appended after the happy path.

This division is intentional: an automation execution is temporary; the **business operation must have a durable history and an explicit state**.

## Walk through the project

| Start here | What you will learn |
|---|---|
| [Architecture overview](architecture/overview.md) | How integrations, orchestration, state and operations fit together |
| [Appointment scenario](demo/scenario.md) | A plain-language walkthrough of an appointment, reminder and exception |
| [Duplicate prevention](case-studies/01-idempotency.md) | Why event deduplication is different from guaranteed exactly-once message delivery |
| [Multi-tenant design](case-studies/02-multi-tenancy.md) | How shared workflows and clinic isolation are approached |
| [Recovery and reliability](case-studies/03-reliability.md) | Why persistent queues, leases and controlled retries matter |
| [Validation and open gaps](testing/validation.md) | Reported DEV tests, unverified behaviors and what remains before a pilot |

## Implementation / validation status

| Component | Current evidence and limitations |
|---|---|
| PostgreSQL data model and tenant-scoped design | Implemented in DEV; production security and tenant-isolation validation pending |
| Google Calendar integration | Sync and reconciliation workflows developed; end-to-end pilot validation pending |
| Reminder jobs and message preparation | Database-backed processing workflows developed; complete end-to-end proof not included publicly |
| Telegram confirmation / cancellation | Development testing reported |
| Email sending and follow-ups | Development testing reported; full pilot acceptance pending |
| Reviews after an eligible visit | Eligibility/preparation workflows developed; full delivery acceptance pending |
| WhatsApp | Webhook, reply-processing and sender-adapter workflows exist in DEV; **end-to-end operational readiness not established** |
| SMS | Planned; not presented as implemented |
| Recovery, errors and human tasks | Development workflows and selected recovery tests reported; production recovery validation pending |

**The public material describes design and reported development work.** It is not a reproducible test package, external audit, or guarantee of availability or exactly-once delivery.

## My role and approach

I own the process analysis: identifying the business problem, mapping the appointment lifecycle, translating exceptions into requirements, choosing system boundaries, evaluating trade-offs and coordinating iterative tests.

I use AI-assisted development to help implement and review code, SQL and n8n workflows. I do **not** present the software as wholly hand-coded without assistance.

My prior work in industrial operations shaped the focus on process consistency, traceability, failure handling and measurable operational improvements. This project is my practical bridge into **automation, business/process analysis and systems integration**.

## Privacy and portfolio boundaries

This repository intentionally excludes private workflow exports, live endpoints, credentials, patient records and production infrastructure details. Diagrams are simplified and examples are synthetic. No live clinical outcomes, customer adoption figures or production uptime are claimed.

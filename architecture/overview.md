# Architecture overview

This is a simplified, public-facing view of the system. It illustrates separation of responsibilities rather than internal topology, database structure or deployment configuration.

```mermaid
flowchart LR
    A["External systems"] --> B["Integration and validation"]
    B --> C[("Persistent operational state")]
    C --> D["Eligibility and job processing"]
    D --> E["Delivery service"]
    E --> F["External communication"]
    D --> G["Operational records"]
    E --> G
    G -.-> H["Monitoring and recovery"]
```

## Responsibilities

| Layer | Responsibility |
|---|---|
| Integration | Read external events and normalize incoming information |
| Persistence | Maintain operational state and tenant-scoped records |
| Business logic | Evaluate eligibility and scheduling rules |
| Execution | Process eligible work and communicate with external services |
| Operations | Record outcomes, surface exceptions and support recovery |

## Engineering decisions

- **Database-backed state:** separates the lifecycle of a business operation from an individual automation execution.
- **Shared components:** reduces repetitive configuration and maintenance across practices.
- **Explicit validation:** prioritizes safe handling of incomplete and ambiguous data.
- **Channel abstraction:** a design direction for supporting additional communication providers without duplicating business rules.
- **Development isolation:** synthetic data and controlled testing precede deployment.

The platform uses n8n for integration and orchestration and PostgreSQL through Supabase for operational state. Docker supports the development environment. The diagrams do not expose production configuration or implementation details.

[Return to the project overview](../README.md)

# Demonstration scenario — appointment lifecycle

This is an illustrative walkthrough using entirely synthetic data. It is not a recording of a live execution, a test report or evidence of production deployment.

## Scenario A — eligible appointment

A fictional appointment is imported from a calendar. The system validates the event, associates it with an eligible record and schedules a communication. Before delivery, it rechecks the current appointment state. A successful provider response is recorded.

```mermaid
sequenceDiagram
    participant C as Calendar
    participant W as Automation
    participant D as Operational database
    participant M as Delivery service
    C->>W: Appointment event
    W->>D: Validate and synchronize
    W->>D: Evaluate eligibility
    Note over W,D: Scheduled processing
    W->>D: Recheck current state
    W->>M: Request delivery
    M-->>W: Provider outcome
    W->>D: Record outcome
```

## Scenario B — appointment did not take place

An update indicates that the appointment did not occur. The operational state changes, so an otherwise pending communication becomes ineligible. The expected outcome is no outbound message.

## Scenario C — repeated or ambiguous input

Repeated events should not produce additional communications. If patient identity or delivery status cannot be established safely, the system should stop or escalate rather than guess.

## What this demonstrates

Process modeling, data validation, state management, API integration, idempotency and failure-aware design.

For the distinction between reported development results and pending tests, see [Validation approach](../testing/validation.md).

[Return to the project overview](../README.md)

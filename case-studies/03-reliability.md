# Reliable job processing and failure recovery

## Problem
Scheduled communications must survive temporary service interruptions and changes to appointments. Concurrent processing can also cause duplicate work.

## Approach
Store scheduled tasks in PostgreSQL. Claim eligible work using transaction-safe locking, track processing states, and use time-limited leases to identify interrupted work. Revalidate eligibility before delivery. Keep an operational record of outcomes.

## Validation strategy
Interrupt a synthetic job after it is claimed, test lease expiry and recovery, and verify that a cancelled or missed appointment is excluded before delivery. Test ambiguous provider outcomes separately.

## Trade-off
Persistent queues improve inspectability and recovery but introduce state management and reconciliation requirements. Retries must distinguish a confirmed failure from an unknown delivery outcome.

## Status
Development tests of stale leases and calendar cancellation/absence handling have been reported. Full pilot acceptance and production recovery testing remain pending.

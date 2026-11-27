# Designing a multi-tenant automation platform

## Problem
Duplicating every workflow for each practice increases maintenance overhead and the risk of configuration drift.

## Approach
Use a shared data model with tenant-scoped records and per-tenant configuration. Apply row-level security and design workflows to resolve the appropriate tenant context. Separate business rules from integration and delivery responsibilities.

## Validation strategy
Create synthetic tenants with overlapping identifiers and verify that each tenant can access only authorized records. Validate configuration differences and test privileged service paths separately.

## Trade-off
Shared infrastructure reduces duplication but increases the importance of authorization, operational isolation and correct tenant resolution. Privileged database connections require explicit safeguards because they may bypass RLS.

## Status
Tenant-aware schema and RLS policies implemented in development; production isolation and credential management require final verification.

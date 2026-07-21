# ADR-0003: Use a Database per Service

**Status:** Accepted  
**Date:** 2026-07-21

## Context

FlowSmith services own different domains and state models.

Sharing one database schema would allow convenient joins and transactions, but it would couple service deployment, persistence models, and ownership boundaries.

## Decision

Every stateful FlowSmith service will own its database and schema.

A service must not directly access another service's database.

Initial ownership:

- Workflow Definition Service: workflow definitions and versions.
- Workflow Engine Service: workflow executions, task executions, task attempts, and execution history.
- Task Dispatcher Service: durable delivery state if persistent dispatcher state is required.

PostgreSQL will be the initial database technology.

## Consequences

Positive consequences:

- clear data ownership;
- independent schema evolution;
- reduced cross-service coupling;
- service boundaries are enforceable.

Negative consequences:

- cross-service joins are not available;
- distributed transactions cannot be used;
- data duplication may be required;
- eventual consistency must be handled explicitly.

## Alternatives Considered

### Shared PostgreSQL Schema

Rejected because it would weaken service ownership and make independent evolution difficult.

### Separate Schemas in One Database Instance

Acceptable for local development infrastructure, provided ownership remains isolated and services do not access one another's schemas.

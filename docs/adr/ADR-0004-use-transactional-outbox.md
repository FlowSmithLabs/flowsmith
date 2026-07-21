# ADR-0004: Use the Transactional Outbox Pattern

**Status:** Accepted  
**Date:** 2026-07-21

## Context

A service often needs to update its local database and publish a Kafka message as one logical operation.

Updating the database and publishing independently creates failure windows:

- the database commits but the message is not published;
- the message is published but the database transaction rolls back;
- process failure occurs between both operations.

Distributed transactions across PostgreSQL and Kafka are not part of the FlowSmith design.

## Decision

FlowSmith services that publish messages derived from durable state changes will use the transactional outbox pattern.

The service will:

1. Persist the domain state change.
2. Persist an outbox record in the same local database transaction.
3. Publish pending outbox records asynchronously.
4. Mark or remove successfully published records according to the retention strategy.

Consumers must remain idempotent because publishing may occur more than once.

## Consequences

Positive consequences:

- local state and publication intent are committed atomically;
- service crashes do not silently lose required messages;
- distributed transactions are avoided;
- failed publications can be retried.

Negative consequences:

- duplicate publication is possible;
- an outbox publisher must be implemented and monitored;
- cleanup and retention policies are required;
- consumers need inbox or equivalent idempotency mechanisms.

## Alternatives Considered

### Publish Directly After Database Commit

Rejected because a crash between commit and publication can permanently lose the event.

### Publish Before Database Commit

Rejected because consumers may observe an event for state that does not exist.

### Distributed Transactions

Rejected due to operational complexity, coupling, and limited compatibility across the selected infrastructure.

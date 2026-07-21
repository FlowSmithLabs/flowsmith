# ADR-0002: Use Kafka for Asynchronous Communication

**Status:** Accepted  
**Date:** 2026-07-21

## Context

Task dispatch and task result processing must remain decoupled from synchronous request lifecycles.

The communication mechanism must support:

- durable messages;
- consumer groups;
- replay where appropriate;
- horizontal consumer scaling;
- at-least-once delivery;
- partition-based ordering.

## Decision

FlowSmith will use Apache Kafka for asynchronous communication between the Workflow Engine, Task Dispatcher, and Worker Services.

REST remains available for synchronous client-facing operations and selected service lookups.

## Consequences

Positive consequences:

- durable asynchronous communication;
- scalable consumers;
- strong ecosystem and operational tooling;
- support for event replay and inspection;
- realistic handling of duplicate delivery.

Negative consequences:

- additional infrastructure is required;
- delivery semantics require idempotent consumers;
- topic and schema governance must be established;
- ordering is limited to records within the same partition.

## Alternatives Considered

### RabbitMQ

A viable task-delivery broker, but Kafka better supports the selected event-driven execution model and replay-oriented operational scenarios.

### Direct REST Calls

Rejected for task dispatch because worker availability should not block engine processing and transient failures should not create synchronous orchestration chains.

### Database Polling Only

Rejected as the primary communication mechanism because it would couple transport behavior to shared or cross-service database access.

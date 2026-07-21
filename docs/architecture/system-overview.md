# System Overview

## Purpose

This document describes the high-level structure of the FlowSmith platform without defining internal implementation details.

FlowSmith is a distributed workflow orchestration platform. It coordinates workflow execution across independently deployed services and workers.

## Architectural Style

FlowSmith uses a microservice architecture with separately deployable components and service-owned persistence.

The platform separates:

- workflow definition management;
- workflow execution state management;
- task delivery;
- domain-specific task execution.

## Core Components

### Workflow Definition Service

The source of truth for workflow definitions and their versions.

### Workflow Engine Service

The source of truth for workflow executions, task state, and orchestration decisions.

### Task Dispatcher Service

Responsible for reliable task delivery and forwarding task results back to the engine.

### Worker Services

External task executors containing domain-specific business logic.

### Central Product Repository

The `flowsmith` repository contains shared product documentation, deployment configuration, examples, and integration scenarios. It does not contain the source code of the core microservices.

## Data Ownership

Every core service owns its database and schema.

A service must not directly read or modify another service's database.

Data is exchanged through explicit APIs and asynchronous events.

## Communication Model

The platform uses two communication styles:

### Synchronous Communication

REST is used where an immediate response is required, including:

- registering and reading workflow definitions;
- starting workflow executions;
- querying workflow status;
- resolving a workflow definition when an execution starts.

### Asynchronous Communication

Kafka is used for task dispatch, task results, and other execution events that require decoupling and resilient delivery.

## Consistency Model

FlowSmith does not use distributed transactions.

Each service commits changes to its local database. Messages derived from those changes are published using the transactional outbox pattern.

Consumers must process messages idempotently because asynchronous delivery is at least once.

## Deployment Model

Each service is independently deployable.

The local development environment is coordinated from the central `flowsmith` repository through Docker Compose.

Production deployment tooling may be added later.

## Technology Baseline

The initial implementation is expected to use:

- Java 21;
- Spring Boot 3.x;
- PostgreSQL;
- Apache Kafka;
- Docker;
- Prometheus;
- Grafana;
- OpenTelemetry.

These choices are documented separately through Architecture Decision Records.

## Architectural Constraints

- Business logic must not be implemented inside the orchestration engine.
- Services must not share database schemas.
- Critical state transitions must be durable.
- Message consumers must tolerate duplicates.
- Components should remain horizontally scalable where their state model permits it.
- Observability must be included in the implementation from the beginning.

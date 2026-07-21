# Product Scope

**Project:** FlowSmith  
**Version:** 1.0  
**Status:** Draft  
**Last Updated:** 2026-07-21

## 1. Vision

FlowSmith is an open-source workflow orchestration platform designed to reliably execute long-running distributed business processes.

It enables development teams to coordinate work across multiple independent services and workers without embedding orchestration logic into business applications.

## 2. Problem Statement

Distributed business processes are often implemented through direct service-to-service calls, loosely coordinated events, scheduled jobs, and custom retry logic.

As the system grows, this approach creates recurring operational and architectural problems:

- workflow state becomes scattered across multiple services;
- retries are implemented inconsistently;
- partial failures require manual recovery;
- duplicate task execution is difficult to handle safely;
- long-running processes are difficult to inspect;
- orchestration logic becomes mixed with business logic;
- service restarts can leave processes in unknown states;
- troubleshooting requires correlating logs from many systems.

FlowSmith centralizes workflow orchestration while allowing business services to remain focused on their own domain responsibilities.

## 3. Target Users

Primary users:

- Backend Engineers
- Platform Engineers
- Software Architects
- DevOps and Site Reliability Engineers

Target environments:

- microservice architectures;
- event-driven systems;
- internal enterprise platforms;
- SaaS products;
- systems containing long-running or failure-prone business processes.

## 4. Core Principles

### 4.1 Reliability First

A workflow execution must not be lost because of a process restart, temporary infrastructure failure, or worker outage.

FlowSmith should preserve durable state and continue execution from a known point after recovery.

### 4.2 Orchestration, Not Business Logic

FlowSmith coordinates business operations but does not implement them.

Business logic remains inside external services and workers. FlowSmith is responsible for scheduling tasks, tracking state, applying execution policies, and determining what happens next.

### 4.3 Developer Experience Matters

Developers should be able to understand, start, and test FlowSmith without complex infrastructure or extensive platform knowledge.

Local installation should require minimal configuration and should be supported by practical examples.

### 4.4 Observable by Design

Every workflow execution should expose enough information to answer:

- What is currently running?
- Which tasks have completed?
- Which task failed?
- Why did it fail?
- How many attempts were made?
- What will execute next?
- When did each state transition happen?

Observability is a platform capability, not an optional later addition.

## 5. Product Goals

FlowSmith should provide:

- durable workflow execution;
- persistent workflow and task state;
- automatic retry policies;
- task and workflow timeout handling;
- sequential and parallel task execution;
- event-driven task dispatch;
- execution recovery after service restart;
- complete workflow execution history;
- horizontal scalability of stateless processing components;
- clear separation between orchestration and business logic;
- practical local development experience.

## 6. Non-Goals for the MVP

The initial release intentionally excludes:

- graphical workflow designer;
- production web dashboard;
- authentication and authorization;
- multi-tenancy;
- BPMN compatibility;
- cron-based scheduling;
- Kubernetes Operator;
- workflow definition migration;
- compensation and Saga DSL;
- language SDKs beyond the initial integration approach;
- arbitrary user code execution inside the FlowSmith platform;
- exactly-once execution guarantees for external business operations.

Some of these capabilities may be introduced after the core execution model is proven.

## 7. MVP Scope

The MVP must support:

- registering a workflow definition;
- versioning workflow definitions;
- starting a workflow execution from a registered definition;
- executing sequential tasks;
- executing independent tasks in parallel;
- persisting workflow execution state;
- persisting task execution state;
- dispatching tasks asynchronously;
- receiving task completion and failure results;
- retrying failed tasks according to a configured policy;
- enforcing task execution timeouts;
- recovering unfinished workflows after service restart;
- maintaining an immutable execution event history;
- querying the current status of a workflow execution;
- querying task attempts belonging to a workflow execution.

## 8. Example Workflow

An order-processing workflow may contain the following tasks:

1. Reserve inventory.
2. Charge payment.
3. Generate invoice.
4. Book shipment.
5. Notify the customer.

FlowSmith does not perform these operations itself.

Instead, it:

- determines which task is ready;
- dispatches the task to an external worker;
- records the task attempt;
- waits for completion or failure;
- applies retry and timeout policies;
- persists the resulting state transition;
- schedules the next task when dependencies are satisfied.

## 9. High-Level Product Components

### Workflow Definition Service

Stores, validates, versions, and exposes workflow definitions.

### Workflow Engine Service

Owns workflow execution state and determines state transitions.

### Task Dispatcher Service

Coordinates reliable task delivery and task result forwarding.

### Worker Services

Execute domain-specific business operations outside the FlowSmith platform core.

### Infrastructure

The initial platform is expected to use:

- PostgreSQL for durable service-owned state;
- Kafka for asynchronous communication;
- Prometheus for metrics;
- Grafana for visualization;
- OpenTelemetry for distributed tracing and telemetry correlation.

## 10. Reliability Model

FlowSmith aims to provide durable orchestration with at-least-once task delivery.

Because task delivery may occur more than once, workers must support idempotent processing or use an idempotency mechanism.

FlowSmith must:

- persist state before acknowledging critical transitions;
- avoid distributed database transactions;
- use transactional outbox and idempotent consumers where required;
- tolerate duplicate messages;
- recover incomplete executions after restart;
- retain enough history to explain the current state.

## 11. Success Criteria

The MVP is considered successful when it can demonstrate that:

- a workflow completes across multiple workers;
- sequential and parallel dependencies are respected;
- a failed task is retried according to policy;
- a timed-out task transitions into a defined state;
- duplicate messages do not corrupt workflow state;
- the engine resumes an unfinished workflow after restart;
- the execution history explains every workflow transition;
- additional worker instances can process tasks without changing workflow definitions;
- the complete platform can be started locally through the central repository.

## 12. Future Vision

Future releases may introduce:

- web-based execution dashboard;
- workflow visualization;
- Java SDK and additional language SDKs;
- scheduled workflow execution;
- workflow cancellation and signals;
- compensation workflows;
- advanced rate limiting;
- multi-tenancy;
- role-based access control;
- Kubernetes deployment tooling;
- workflow definition migration;
- worker capability discovery;
- advanced operational controls.

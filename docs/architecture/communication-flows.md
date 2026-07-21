# Communication Flows

## Purpose

This document describes the primary interactions between FlowSmith components.

The flows are expressed as ordered text to keep the documentation simple and maintainable.

## 1. Register a Workflow Definition

1. A client sends a workflow definition to the Workflow Definition Service.
2. The service validates the structure and supported fields.
3. The service creates a new immutable definition version.
4. The definition and version metadata are stored in PostgreSQL.
5. The service returns the definition identifier and version.

```text
Client
  -> Workflow Definition Service
  -> PostgreSQL
  -> Client
```

## 2. Start a Workflow Execution

1. A client sends a start request to the Workflow Engine Service.
2. The engine requests the selected workflow definition version from the Workflow Definition Service.
3. The engine validates the execution input.
4. The engine creates the workflow execution and initial task state.
5. The engine stores state and an outbox event in one local transaction.
6. The outbox publisher sends ready-task events to Kafka.
7. The engine returns the workflow execution identifier.

```text
Client
  -> Workflow Engine Service
  -> Workflow Definition Service
  -> Workflow Engine PostgreSQL
  -> Outbox Publisher
  -> Kafka
```

## 3. Dispatch a Task

1. The Task Dispatcher Service consumes a task-ready event.
2. The dispatcher validates and deduplicates the message.
3. The dispatcher routes the task to the appropriate worker destination.
4. A compatible worker consumes the task.

```text
Workflow Engine
  -> Kafka
  -> Task Dispatcher
  -> Kafka worker topic
  -> Worker
```

## 4. Complete a Task Successfully

1. The worker completes the business operation.
2. The worker publishes a task-completed result with correlation and idempotency identifiers.
3. The Task Dispatcher Service consumes and forwards the result.
4. The Workflow Engine Service consumes the result.
5. The engine ignores the message if it has already been processed.
6. The engine updates task and workflow state in one local transaction.
7. The engine records execution history.
8. Newly ready tasks are written to the outbox.
9. The outbox publisher sends new task-ready events.

```text
Worker
  -> Kafka
  -> Task Dispatcher
  -> Kafka
  -> Workflow Engine
  -> Engine PostgreSQL and Outbox
```

## 5. Handle a Failed Task

1. The worker publishes a task-failed result.
2. The result reaches the Workflow Engine Service through the dispatcher.
3. The engine records the failed attempt.
4. The engine evaluates the retry policy.
5. If another attempt is allowed, the task transitions to a retry-wait state.
6. When the retry delay expires, a new task attempt is dispatched.
7. If retries are exhausted, the task and workflow transition to their configured terminal states.

## 6. Handle a Task Timeout

1. The engine records a task execution deadline when an attempt starts.
2. A timeout processor detects an overdue running task.
3. The engine applies the timeout transition idempotently.
4. The engine evaluates the retry policy.
5. A late worker result is accepted or ignored according to the task attempt state and result-handling rules.

## 7. Recover After Engine Restart

1. The Workflow Engine Service starts.
2. It reads non-terminal workflow executions and pending outbox records from PostgreSQL.
3. Pending outbox messages are republished.
4. Scheduled retries and timeouts are restored from durable state.
5. Workflow execution continues from persisted state.

## Delivery Semantics

Kafka delivery is treated as at least once.

Therefore:

- every message contains a stable message identifier;
- task attempts contain stable correlation identifiers;
- consumers maintain idempotent processing;
- workers must handle repeated task delivery safely;
- duplicate results must not produce duplicate workflow transitions.

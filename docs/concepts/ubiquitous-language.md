# Ubiquitous Language

## Purpose

This document defines the canonical terminology used across FlowSmith source code, APIs, events, database schemas, and documentation.

New terms should not be introduced when an existing term already represents the same concept.

## Workflow Definition

A versioned, immutable description of a workflow structure.

It defines tasks, dependencies, execution policies, and supported input.

Preferred code name: `WorkflowDefinition`

## Workflow Definition Version

A specific immutable version of a Workflow Definition.

Existing workflow executions remain bound to the version with which they started.

Preferred code name: `WorkflowDefinitionVersion`

## Workflow Execution

A concrete runtime instance created from one Workflow Definition Version.

Do not use `workflow instance`, `workflow run`, and `execution` interchangeably in public APIs.

Preferred canonical term: `WorkflowExecution`

## Task Definition

The static description of one step inside a Workflow Definition.

It identifies the task type, dependencies, retry policy, timeout policy, and configuration.

Preferred code name: `TaskDefinition`

## Task Execution

The runtime state of a Task Definition within one Workflow Execution.

Preferred code name: `TaskExecution`

## Task Attempt

One concrete attempt to execute a Task Execution.

Retries create additional Task Attempts but do not create additional Task Executions.

Preferred code name: `TaskAttempt`

## Worker

An external process that executes one or more supported task types.

A Worker contains business logic and is not part of the orchestration engine.

## Task Type

A stable logical identifier used to route a task to a compatible Worker.

Example: `payment.charge`

## Dependency

A condition requiring another task to reach a specified state before the dependent task may become ready.

## Ready Task

A Task Execution whose dependencies are satisfied and which is eligible for dispatch.

## Dispatch

The act of making a Task Attempt available to a compatible Worker.

Dispatch does not mean that the business operation has completed.

## Task Result

A success or failure message produced by a Worker for one Task Attempt.

## Retry Policy

Rules defining whether a failed or timed-out Task Execution may be attempted again.

A Retry Policy may include:

- maximum attempt count;
- initial delay;
- backoff strategy;
- maximum delay;
- retryable failure types.

## Timeout Policy

Rules defining how long a Task Attempt or Workflow Execution may remain active before a timeout transition is applied.

## Execution State

The current persisted state of a Workflow Execution, Task Execution, or Task Attempt.

## State Transition

A validated change from one Execution State to another.

State transitions must be durable and idempotent.

## Execution Event

An immutable historical record describing a meaningful workflow or task state change.

Preferred code name: `ExecutionEvent`

## Execution History

The ordered collection of Execution Events belonging to one Workflow Execution.

## Terminal State

A state from which no normal state transition is possible.

Example workflow terminal states may include:

- `COMPLETED`
- `FAILED`
- `CANCELLED`
- `TIMED_OUT`

## Correlation Identifier

An identifier used to associate messages and telemetry with a Workflow Execution or Task Attempt.

## Idempotency Key

A stable identifier used to detect and safely ignore duplicate operations or messages.

## Outbox Record

A durable record stored in the same local transaction as a state change and later published as a message.

## Inbox Record

A durable record indicating that an incoming message has already been processed.

## Orchestration

Central coordination of task ordering, state, policies, and process progression.

## Business Logic

Domain-specific work performed outside the FlowSmith core by Worker Services.

## Terms to Avoid

Avoid using these ambiguous terms in public contracts unless explicitly defined:

- Job
- Process
- Run
- Step
- Instance
- Handler

Prefer the canonical FlowSmith terms defined above.

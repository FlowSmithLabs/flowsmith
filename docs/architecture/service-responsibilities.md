# Service Responsibilities

## Purpose

This document defines the responsibility boundaries of the FlowSmith services.

These boundaries are intended to prevent duplicated logic, tight coupling, and accidental ownership overlap.

## Workflow Definition Service

### Responsibilities

- Accept workflow definition registration requests.
- Validate workflow definition structure.
- Assign and maintain workflow definition versions.
- Store immutable published workflow definitions.
- Return a specific definition version.
- List available definitions and versions.
- Reject unsupported or invalid workflow structures.

### Must Not

- Start or execute workflows.
- Track workflow execution state.
- Dispatch tasks.
- Execute business logic.
- Modify a definition version after it has been published.

## Workflow Engine Service

### Responsibilities

- Start workflow executions.
- Resolve and bind a workflow execution to a definition version.
- Persist workflow execution state.
- Persist task execution state and attempts.
- Determine which tasks are ready to execute.
- Apply workflow state transitions.
- Apply retry and timeout policies.
- Handle task completion and failure results.
- Resume incomplete executions after restart.
- Maintain execution history.
- Expose workflow execution status.

### Must Not

- Execute domain-specific business operations.
- Directly publish messages without durable state coordination.
- Read another service's database.
- Assume task delivery occurs exactly once.
- Store mutable workflow definitions owned by the Definition Service.

## Task Dispatcher Service

### Responsibilities

- Receive task dispatch requests from the engine.
- Route tasks to the appropriate worker queue or topic.
- Track delivery metadata where required.
- Forward worker results to the workflow engine.
- Apply delivery-level retry behavior where appropriate.
- Isolate the engine from worker transport details.
- Support idempotent message processing.

### Must Not

- Decide workflow state transitions.
- Determine task dependency readiness.
- Execute business logic.
- Own workflow definitions.
- Treat successful message delivery as successful business execution.

## Worker Services

### Responsibilities

- Subscribe to supported task types.
- Execute domain-specific business operations.
- Return success or failure results.
- Preserve correlation and idempotency identifiers.
- Handle duplicate task delivery safely.
- Expose useful telemetry.

### Must Not

- Determine the next workflow task.
- Directly modify workflow execution state.
- access FlowSmith service databases;
- assume that a task is delivered only once.

## Central `flowsmith` Repository

### Responsibilities

- Present the FlowSmith product.
- Maintain product and architecture documentation.
- Provide local deployment configuration.
- Provide integration examples.
- Coordinate end-to-end scenarios.
- Document compatible component versions.
- Link to component repositories.

### Must Not

- Duplicate core service source code.
- Become a shared library repository.
- Contain business logic.
- hide service ownership boundaries.

## Database Ownership

Each stateful service owns its database.

Initial database boundaries:

- Workflow Definition Service database: definitions and versions.
- Workflow Engine Service database: workflow executions, task executions, attempts, and execution history.
- Task Dispatcher Service database: dispatch and delivery state, if persistent dispatcher state is required.

Workers own their own domain data outside the FlowSmith platform.

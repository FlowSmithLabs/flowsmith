# FlowSmith

FlowSmith is an open-source workflow orchestration platform for reliably executing long-running distributed business processes.

The platform coordinates work across independent services and workers while keeping workflow state durable, recoverable, and observable.

## Status

FlowSmith is currently in the early design and foundation phase.

## Core Principles

- **Reliability First** — workflow executions must remain durable and recoverable.
- **Orchestration, Not Business Logic** — FlowSmith coordinates work but does not implement domain-specific operations.
- **Developer Experience Matters** — local setup and integration should be straightforward.
- **Observable by Design** — every workflow execution should be inspectable and traceable.

## Repository Purpose

This repository is the central product repository for the FlowSmith platform. It contains:

- product and architecture documentation;
- local deployment configuration;
- integration examples;
- end-to-end scenarios;
- release coordination;
- links to component repositories.

The source code of individual microservices is maintained in separate repositories under the FlowSmithLabs organization.

## Planned Components

- Workflow Definition Service
- Workflow Engine Service
- Task Dispatcher Service
- Demo Worker Service

## Documentation

- [Product Scope](docs/product/product-scope.md)
- [System Overview](docs/architecture/system-overview.md)
- [Service Responsibilities](docs/architecture/service-responsibilities.md)
- [Communication Flows](docs/architecture/communication-flows.md)
- [Ubiquitous Language](docs/concepts/ubiquitous-language.md)
- [Architecture Decision Records](docs/adr/README.md)

## License

This project is licensed under the MIT License.

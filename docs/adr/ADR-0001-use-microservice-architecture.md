# ADR-0001: Use a Microservice Architecture

**Status:** Accepted  
**Date:** 2026-07-21

## Context

FlowSmith contains several responsibilities with different scaling, ownership, and consistency characteristics:

- workflow definition management;
- workflow execution state management;
- task transport and delivery;
- domain-specific task execution.

Combining all responsibilities into one deployable application would simplify the initial implementation but would hide service boundaries that are central to the product's distributed-systems goals.

## Decision

FlowSmith will use independently deployable services with explicit responsibility boundaries.

Initial services:

- Workflow Definition Service
- Workflow Engine Service
- Task Dispatcher Service
- Demo Worker Service

Each core service will be maintained in its own repository under FlowSmithLabs.

The central `flowsmith` repository will coordinate documentation, deployment, examples, and integration scenarios.

## Consequences

Positive consequences:

- service ownership boundaries are explicit;
- components can evolve and scale independently;
- failures can be isolated;
- the project demonstrates realistic distributed-system concerns;
- individual repositories remain focused.

Negative consequences:

- local development requires orchestration of multiple services;
- integration testing becomes more complex;
- API and event compatibility must be managed;
- operational overhead is higher than for a modular monolith.

## Alternatives Considered

### Modular Monolith

Rejected for the initial product direction because independent delivery, message reliability, and service-level ownership are important learning and portfolio objectives.

### Single Repository Monorepo

Rejected for component source code. A central product repository is retained, while service source code remains in separate repositories.

# Architecture Decision Records

Architecture Decision Records document important technical decisions that affect the FlowSmith platform.

## When to Create an ADR

Create an ADR when a decision:

- affects multiple components;
- is difficult or expensive to reverse;
- introduces a major technology;
- changes consistency or reliability guarantees;
- establishes a platform-wide convention;
- requires future contributors to understand why an approach was selected.

Do not create an ADR for routine implementation details.

## Status Values

- `Proposed`
- `Accepted`
- `Superseded`
- `Deprecated`
- `Rejected`

## Naming Convention

```text
ADR-0001-use-microservice-architecture.md
ADR-0002-use-kafka-for-asynchronous-communication.md
```

## ADR Structure

Every ADR should contain:

- Title
- Status
- Date
- Context
- Decision
- Consequences
- Alternatives Considered

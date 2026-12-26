---
name: software-architecture
description: Designs maintainable software architecture, module boundaries, data flows, dependency rules, and evolution strategies.
---
# Software Architecture

Design for the actual product, team, platform, and expected evolution—not abstract architectural fashion.

Identify system boundaries, actors, domain concepts, data ownership, persistence, security boundaries, failure modes, and deployment constraints. Define cohesive modules, dependency direction, public interfaces, state transitions, error handling, observability, and migration strategy.

Prefer simple modularity over premature microservices or plugin systems. Avoid circular dependencies, god modules, hidden global state, and duplicated business rules. Use ports/adapters only where they clarify boundaries. Document important alternatives, trade-offs, risks, and decisions.

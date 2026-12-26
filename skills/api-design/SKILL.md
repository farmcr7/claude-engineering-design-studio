---
name: api-design
description: Designs stable APIs and module interfaces, contracts, validation, versioning, errors, and reliability behavior.
---
# API Design

Define the consumer, use cases, data ownership, trust boundary, and compatibility requirements before shaping an API. Prefer explicit names, predictable semantics, cohesive resources or commands, and typed request/response contracts.

Specify validation, defaults, pagination, idempotency, timeouts, retries, cancellation, error categories, and versioning where relevant. Avoid leaking internal implementation details or returning ambiguous success states. Validate inputs at trusted boundaries and make failure behavior part of the contract.

Provide examples and contract tests where useful. Keep API documentation synchronized with implementation.

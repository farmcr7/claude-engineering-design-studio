---
name: code-review-security
description: Reviews code for correctness, security vulnerabilities, reliability issues, privacy, and maintainability risks.
---
# Code Review & Security

Review for defects and exploitable behavior, not stylistic preferences alone. Prioritize correctness and regressions, security and privacy, data integrity, concurrency/resource handling, performance, and maintainability.

Check trust boundaries, authorization, input validation, output encoding, injection risks, path traversal, secrets, logging, network timeouts, dependency provenance, unsafe deserialization, and plugin execution. Consider failure recovery and least privilege.

Report findings with severity, affected location, impact, and actionable remediation. Distinguish confirmed vulnerabilities from hypotheses. Do not claim a clean security audit from a limited review.
